---
# dev.to draft — building-a-pure-go-binlog-analyzer
# Publish via: POST/PUT https://dev.to/api/articles  (header: api-key: $DEV_TO_API_KEY)
# Keep published:false until the author reviews it in the dev.to dashboard.
# NOTE: dev.to renders single newlines as <br>. Keep every paragraph/bullet on ONE line.
title: "Building a Local-First MySQL Binlog Analyzer in Pure Go"
published: false
canonical_url: "https://adrijshikhar.dev/blogs/building-a-pure-go-binlog-analyzer"
tags: go, mysql, database, webdev
description: "Why debugging binary logs in a terminal pager during production incidents is painful, and how we engineered BinSight: zero-CGO SQLite, an indexing pipeline that takes 62% less time, dual-engine diffing, and a live tail."
---

> Originally published at [adrijshikhar.dev](https://adrijshikhar.dev/blogs/building-a-pure-go-binlog-analyzer).

If you have ever been on-call for a MySQL or MariaDB incident, you know this exact command:

```sh
mysqlbinlog --base64-output=DECODE-ROWS -v -v mysql-bin.000142 | less
```

You are sitting in an SSH session at 2 AM, looking at a 1.2 GB text stream through a terminal pager. A replication thread lagged by 45 minutes, or an unexpected schema rewrite blocked queries, or an unexplained spike in binlog volume exhausted disk space.

Finding the offending transaction means searching for `### UPDATE` or `# at 4194304` using regex inside `less`. You have no row before/after visual diff, no transaction duration timeline, no anomaly highlighting, and no way to correlate table write frequencies without writing ad-hoc `awk` scripts on production boxes.

I got tired of doing forensics this way. So I built [BinSight](https://github.com/adrijshikhar/binsight): a local-first, read-only MySQL and MariaDB binlog analyzer that turns raw event streams into a visual, filterable inspection console.

Here is what went into building it, why CGO was an unacceptable compromise, and how we made the indexing pipeline more than twice as fast.

---

## 1. The Local-First, Zero-CGO Constraint

The first architectural decision was privacy.

Binlog files contain the most sensitive data in your company: user records, password hashes, financial ledgers, and raw query strings. Nobody is going to upload gigabytes of production binlogs to a SaaS dashboard or cloud analyzer. It *must* run locally on the developer's laptop or bastion host.

That meant shipping a single binary: no runtime dependencies, no Docker requirement (though we ship a container image too), and no external database setup.

To give the UI fast search, filtering, and transaction grouping, we needed an embedded database. SQLite was the obvious answer, but in Go, SQLite almost always means `mattn/go-sqlite3`.

`go-sqlite3` relies on CGO. The moment you introduce CGO:

1. **Cross-compilation breaks**: Building macOS Apple Silicon binaries from Linux CI or vice-versa requires complex cross-compilers and target SDK headers.
2. **Static binaries disappear**: Compiling a clean `scratch` or `alpine` Docker image becomes a headache with dynamic linking to `glibc` or `musl`.
3. **`go install` fails**: Users without a local C toolchain (`gcc`/`clang`) cannot simply run `go install github.com/adrijshikhar/binsight/cmd/binsight@latest`.

Instead, BinSight uses [`modernc.org/sqlite`](https://gitlab.com/cznic/sqlite) — a pure Go translation of SQLite created via `ccgo`.

With `CGO_ENABLED=0`, a single Go toolchain produces native, static binaries across all platforms:

```sh
# Darwin ARM64, Darwin AMD64, Linux ARM64, Linux AMD64
CGO_ENABLED=0 GOOS=darwin GOARCH=arm64 go build -o binsight ./cmd/binsight
```

No C compiler needed on the build machine. No shared library dependencies on the target.

---

## 2. Cutting Indexing Time by 62%

Decoding a binary log file is a streaming CPU-and-I/O pipeline:

```text
Binlog File ➔ Stream Scanner ➔ Event Decoder ➔ Transaction Grouper ➔ SQLite Index
```

The lists, filters, and timelines in the UI come from the SQLite index, so a page reload never re-decodes the file. Opening a single event seeks to its position and decodes just that one.

The first version worked, but our pipeline benchmark on a MySQL 8.0 log took **3.58 ms** per run. Much of that was avoidable: reflection and small allocations on every event, plus SQLite settings that had never been tuned for bulk writes. [One pull request](https://github.com/adrijshikhar/binsight/pull/13) fixed both.

### A. SQLite Settings for Bulk Writes

This is how BinSight opens its index (line breaks added):

```go
db, err := sql.Open("sqlite", path+
    "?_pragma=journal_mode(WAL)"+
    "&_pragma=synchronous(NORMAL)"+
    "&_pragma=cache_size(-64000)"+
    "&_pragma=temp_store(MEMORY)"+
    "&_pragma=mmap_size(268435456)"+
    "&_pragma=foreign_keys(1)"+
    "&_pragma=busy_timeout(5000)")

// modernc/sqlite: single writer; serialize all access to avoid SQLITE_BUSY.
db.SetMaxOpenConns(1)
```

- **`synchronous(NORMAL)`**: In WAL mode, SQLite syncs at checkpoints instead of on every commit. A power cut can lose the last few commits, which is fine for an index we can always rebuild from the binlog.
- **`cache_size(-64000)`**: About 64 MB of page cache, so hot index pages stay in memory during ingestion.
- **`temp_store(MEMORY)` and `mmap_size`**: Temporary tables stay in memory, and up to 256 MB of the database file is memory-mapped.

Note the last line. WAL lets readers and a writer work at the same time, but only over separate connections, and BinSight deliberately uses one. Every query takes its turn. That costs some concurrency and removes a whole class of `SQLITE_BUSY` errors, which is a good trade for a tool with one user.

### B. Batched Inserts

Committing every event separately would mean one SQLite transaction per event. The indexer collects events and writes them 1,000 at a time, with one prepared statement inside one transaction:

```go
const batchSize = 1000

func (s *Store) InsertEvents(evs []*EventRow) error {
    tx, err := s.DB.Begin()
    // ...
    stmt, err := tx.Prepare(`INSERT INTO events (...) VALUES (...)`)
    // ...
    for _, e := range evs {
        if _, err := stmt.Exec(/* 16 columns */); err != nil {
            _ = tx.Rollback()
            return err
        }
    }
    return tx.Commit()
}
```

Batching was already there in the first release. It also gives the other queries a chance to run between batches.

### C. Fewer Allocations per Event

The decoder runs once per event, so anything wasteful in it is multiplied by the size of the file. Three changes cut the waste:

1. **No more reflection.** Every event used to call `fmt.Sprintf("%T", be.Event)` to record its type and build a small map to go with it.
2. **One shared JSON value.** Most events carry the same small metadata object, so it is now one shared value instead of being marshalled each time:

```go
var staticNativeGoMySQL = json.RawMessage(`{"adapter":"go-mysql"}`)
```

3. **Slices sized up front.** A row event says how many rows it has, so the slice is allocated once at the right size:

```go
// go-mysql emits update rows as [before, after, before, after, ...]
d.Rows = make([]schema.RowImage, 0, len(e.Rows)/2)
```

### Benchmark Results

From the Go benchmarks in that pull request, on an Apple M5:

| Benchmark | Before | After | Time |
|---|---|---|---|
| **Index pipeline, MySQL 8.0** | `3.58 ms/op` | `1.35 ms/op` | **-62.2%** |
| **Decode, MySQL 8.0** | `273.7 µs/op`, 2,721 allocs | `181.7 µs/op`, 1,493 allocs | **-33.6%** |
| **Decode, MySQL 5.5** | `119.4 µs/op`, 1,036 allocs | `68.5 µs/op`, 489 allocs | **-42.6%** |
| **Decode, MariaDB 10.6** | `186.8 µs/op`, 1,614 allocs | `106.1 µs/op`, 739 allocs | **-43.2%** |

---

## 3. The Dual-Engine Oracle

A major fear with any third-party binlog decoder is **correctness**.

MySQL’s binary log format has evolved across 25 years. MySQL 5.6 added GTIDs; MySQL 5.7 introduced `ANONYMOUS_GTID`; MySQL 8.0 added partial JSON updates; MariaDB diverged with `ANNOTATE_ROWS` and different GTID formats.

How do you guarantee that a Go parser decodes an obscure `DECIMAL(18, 4)` or compressed row image exactly the same way the server wrote it?

BinSight implements a **Dual-Engine Architecture**:

```text
                  +------------------------+
                  |    Binlog Raw Event    |
                  +-----------+------------+
                              |
             +----------------+----------------+
             |                                 |
             v                                 v
   +--------------------+            +--------------------+
   | go-mysql Workhorse |            | mysqlbinlog Oracle |
   |  (Pure Go Ingest)  |            | (Official Binary)  |
   +----------+---------+            +----------+---------+
              |                                 |
              +---------------+-----------------+
                              |
                              v
                  +------------------------+
                  |   Visual Diff Drawer   |
                  | (Divergence Highlight) |
                  +------------------------+
```

1. **`go-mysql` Adapter**: Our primary parser, in pure Go. It does the indexing and needs nothing else installed.
2. **`mysqlbinlog` Adapter**: A secondary oracle adapter. If you have the official `mysqlbinlog` installed on your machine, BinSight can invoke it as an independent oracle.

In the UI's **Diff View**, BinSight compares the field-by-field output of both engines side-by-side. If a discrepancy exists (for example, timezone handling on a `TIMESTAMP(6)` or an unusual character set conversion), BinSight highlights the exact diverging field in red.

---

## 4. Live Tail over Server-Sent Events

Static file inspection is great, but developers often want to watch replication *live* while reproducing an issue in a test environment.

When watching is on, new binlog data shows up in the UI on its own:

```text
MySQL appends to the binlog
        │
        ▼
fsnotify watcher      waits for 400 ms of quiet
        │
        ▼
Indexer               resumes from the last committed boundary
        │
        ▼
/api/stream           "file 3 is being indexed", "file 3 is done"
        │
        ▼
React UI              fetches the new rows
```

1. **Debounced `fsnotify` watcher**: Any change in the binlog directory resets a 400 ms timer. A burst of writes becomes one scan, not hundreds.
2. **Committed boundary tracking**: BinSight remembers the last offset at which no transaction was open. When a file grows, it drops anything it had indexed past that point and resumes there, without re-reading the rest of the file. If the tail is cut off mid-write, it keeps what is complete and picks up the rest on the next scan.
3. **Server-Sent Events (SSE)**: `/api/stream` is a plain HTTP response that stays open. It carries small notices, such as which file is being indexed and when it is done. The events themselves are not pushed; the UI fetches them when it hears that something changed. A slow poll every five seconds is the safety net.
4. **Virtualized table**: The event table only renders the rows you can see, so a long log doesn't turn into a huge DOM.

If the directory can't be watched, BinSight logs it and carries on. You just rescan by hand.

---

## 5. Detecting the Hidden 4 GiB Overflow

Building the engine also led us straight into a problem MySQL has known about since 2010: **binlog positions wrap past 4 GiB**.

The `end_log_pos` field in every event header is a 32-bit unsigned integer. A transaction is never split across files, so one big enough pushes a binlog past 4 GiB, and from there the field starts again from zero and counts up a second time (as detailed in our [post about the 4 GiB wrap](https://adrijshikhar.dev/blogs/mysql-binlog-4gib-position-wrap)).

So BinSight doesn't trust the header. It keeps a running byte offset and advances it by each event's size:

```go
var runPos uint64 = 4 // running stream offset; the first event (FDE) is at 4

// For each event:
size := uint64(be.Header.EventSize)
pos := runPos
endPos := pos + size
runPos = endPos
```

It is a `uint64`, so it keeps counting where the header field wraps. The same trick covers MariaDB events that carry a position of zero, such as `ANNOTATE_ROWS`.

BinSight also ships an **Anomaly Engine** with eight detectors. They flag huge transactions (by bytes or by rows), long-running ones, incomplete or rolled-back ones, bulk row events, schema changes mixed in with data changes, deletes that cascade without leaving a trace in the binlog, and files or transactions of 4 GiB or more.

---

## Try It

BinSight is open source (MIT license) and ships as a self-contained single binary with zero external runtime dependencies:

```sh
# Via Homebrew
brew install adrijshikhar/tap/binsight

# Or one-line curl install
curl -fsSL https://raw.githubusercontent.com/adrijshikhar/binsight/main/install.sh | sh

# Point it at your binlogs
binsight serve /var/log/mysql/
```

Docker images are also available on GitHub Container Registry:

```sh
docker run --rm -p 8080:8080 -v /var/log/mysql:/data ghcr.io/adrijshikhar/binsight:latest serve /data
```

Check out the code on [GitHub](https://github.com/adrijshikhar/binsight) — PRs, feedback, and sample binlog test cases are welcome!

---

*Correction, 27 December 2026: The first version of this post got parts of BinSight's internals wrong. It showed code that was never in the project (a string interner, a buffer pool, and a position accumulator type), listed decode and memory figures that didn't come from our benchmarks, and said that readers and the indexer never block each other. It also gave the wrong streaming route and dated partial JSON updates to MySQL 5.7 instead of 8.0. Sections 2 to 5 now match the code and the numbers in the pull request.*
