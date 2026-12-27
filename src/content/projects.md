---
entries:
  - slug: cxstatusline
    title: "cxstatusline"
    company: "Open Source"
    date: "Sep 2026 - Present"
    year: 2026
    link: "https://cxstatusline.adrijshikhar.dev"
    github: "https://github.com/adrijshikhar/cxstatusline"
    builtWith: ["TypeScript", "Bun", "Ink", "Rust"]
  - slug: binsight
    title: "Binsight"
    company: "Open Source"
    date: "Aug 2026 - Present"
    year: 2026
    link: "https://binsight.adrijshikhar.dev"
    github: "https://github.com/adrijshikhar/binsight"
    builtWith: ["Go", "React", "Astro", "Tailwind CSS", "SQLite", "MySQL", "MariaDB"]
  - slug: aim
    title: "aim"
    company: "Open Source"
    date: "Sep 2026 - Present"
    year: 2026
    link: "https://github.com/adrijshikhar/aim"
    github: "https://github.com/adrijshikhar/aim"
    builtWith: ["Go", "Bubble Tea", "CLI", "TUI"]
  - slug: catalyst
    title: "Catalyst"
    company: "Open Source"
    date: "May 2026"
    year: 2026
    link: "https://github.com/adrijshikhar/catalyst"
    github: "https://github.com/adrijshikhar/catalyst"
    builtWith: ["Agent Skills", "Python", "Shell", "JSON Schema"]
  - slug: actr
    title: "actr"
    company: "Open Source"
    date: "Nov 2026 - Present"
    year: 2026
    link: "https://github.com/adrijshikhar/actr"
    github: "https://github.com/adrijshikhar/actr"
    builtWith: ["Go", "GitHub Actions", "TUI", "OpenTelemetry"]
  - slug: htmx-tools
    title: "htmx-analyzer"
    company: "Open Source"
    date: "Nov 2026 - Present"
    year: 2026
    link: "https://github.com/adrijshikhar/htmx-analyzer"
    github: "https://github.com/adrijshikhar/htmx-analyzer"
    builtWith: ["Rust", "LSP", "TypeScript", "VS Code API", "Zed"]
  - slug: agstatusline
    title: "agstatusline"
    company: "Open Source"
    date: "Oct 2026 - Present"
    year: 2026
    link: "https://github.com/adrijshikhar/agstatusline"
    github: "https://github.com/adrijshikhar/agstatusline"
    builtWith: ["TypeScript", "React", "Ink"]
  # Hidden until open sourced:
  # - slug: sshdiag
  #   title: "sshdiag"
  #   company: "Open Source"
  #   date: "Aug 2026 - Present"
  #   year: 2026
  #   link: "https://github.com/adrijshikhar/sshdiag"
  #   github: "https://github.com/adrijshikhar/sshdiag"
  #   builtWith: ["Go", "Bubble Tea", "Linux", "Homebrew"]
  - slug: resume-ops
    title: "resume-ops"
    company: "Personal"
    date: "May 2026"
    year: 2026
    builtWith: ["Claude Code", "Agent Skills", "GitHub API", "Jira API"]
  - slug: retry-thread-pool
    title: "Retry Thread Pool"
    company: "Maven Central"
    date: "Jun 2026"
    year: 2026
    link: "https://central.sonatype.com/artifact/io.github.adrijshikhar/retry-thread-pool"
    github: "https://github.com/adrijshikhar/retry-thread-pool"
    builtWith: ["Java 17", "Concurrency", "Maven Central"]
  - slug: observatory
    title: "adrijshikhar.dev"
    company: "Personal"
    date: "Aug 2026 - Present"
    year: 2026
    link: "https://github.com/adrijshikhar/adrijshikhar.github.io"
    builtWith: ["Astro", "React", "Canvas", "Tailwind"]
  - slug: scraperql
    title: "ScraperQL"
    company: "Dgraph Labs"
    date: "Oct 2020"
    year: 2020
    link: "https://github.com/adrijshikhar/scraper-ql"
    builtWith: ["GraphQL", "Slash GraphQL", "Node.js"]
  - slug: college-projects
    title: "College projects"
    company: "SDSLabs and IIT Roorkee"
    date: "Dec 2018 - Dec 2021"
    year: 2021
    builtWith: ["Go", "React", "Python", "Django", "Laravel", "Flutter", "Docker"]
  - slug: darkdev
    title: "DarkDev"
    company: "SDSLabs"
    date: "Apr 2020"
    year: 2020
    link: "https://github.com/adrijshikhar/darkdev"
    builtWith: ["VS Code Theme"]
  - slug: kill-zee
    title: "Kill-Zee"
    company: "Global Game Jam 2020"
    date: "Jan 2020"
    year: 2020
    link: "https://github.com/adrijshikhar/kill-zee"
    builtWith: ["Lua", "LÖVE"]
---

<!-- binsight -->

A local, read-only MySQL and MariaDB binlog viewer, decoder, and transaction analyser.

- Indexes decoded binlogs in SQLite and presents a filterable, virtualized event stream with transaction grouping and row-image inspection.
- Compares `go-mysql` decoding with native `mysqlbinlog` output, and runs eight anomaly detectors over transactions, schema changes, and binlog positions.
- Supports local file watching and optional replication streaming; releases are available through Homebrew, Docker, a shell installer, and `go install`.

<!-- aim -->

A CLI and interactive TUI for running AI coding assistants in isolated profiles.

- Gives each profile a separate virtual home, configuration, token state, and history.
- Supports Antigravity CLI, Gemini CLI, Claude Code, and OpenAI Codex, with agent-aware profile selection and quota telemetry.
- Includes browser OAuth PKCE login, session browsing and resumption, diagnostics, and Bubble Tea controls.

<!-- catalyst -->

A cross-agent coding-session handoff harness.

- Stores typed, schema-validated handoff briefs in the repository so work can resume across sessions and agents.
- Documents verified handoff and hook behavior for Claude Code and Codex CLI, plus verified Antigravity CLI support with its documented registration step.
- Uses a shared brief format for checkpointing, scoped subagent work, and drift checks.

<!-- actr -->

A self-hosted GitHub Actions runner in pure Go, with a terminal dashboard.

- Runs jobs directly on the machine from a single static binary, as a background service on macOS or Linux.
- Registers itself by reading the repository from the Git remote and getting a token through the `gh` CLI.
- Shows workflows, live logs, and CPU, memory, network, and disk use in the terminal, and keeps past runs for later.
- Reads secrets from the macOS Keychain, encrypted files, HashiCorp Vault, or AWS Secrets Manager, and withholds them from untrusted fork pull requests by default.

<!-- htmx-tools -->

An HTMX 2.0 language server in Rust, with editor extensions built on it.

- Completes `hx-*` attributes, shows documentation on hover, and jumps from a target selector to the element it names, across templates.
- Flags deprecated HTMX 1.x patterns, invalid swap and trigger syntax, and targets that don’t exist, with quick fixes for some of them.
- Works in HTML and nine template languages, including Jinja2, Django, Blade, Astro, Svelte, and Templ.
- Used by the [VS Code extension](https://github.com/adrijshikhar/vscode-htmx) and the [Zed extension](https://github.com/adrijshikhar/zed-htmx).

<!-- agstatusline -->

A configurable, multi-row statusline for Google’s Antigravity CLI.

- Shows the model, thinking effort, context window, Git state, quota, subagents, and session cost.
- Uses Antigravity’s own `statusLine` setting, so nothing is patched.
- Comes with a terminal editor for arranging widgets, colours, and Powerline separators. Based on [ccstatusline](https://github.com/sirmalloc/ccstatusline).

<!-- sshdiag -->

SSH tunnel diagnostics for Linux hosts, with a separate capture analyser.

- `sshdiag` records host and tunnel measurements; `sshanalyse` reads a capture and reports a verdict with explicit missing checks.
- Requires no root for ordinary collection and records unavailable measurements as `null` rather than fabricating a zero.
- Ships static Linux collectors, a host-native analyser, Homebrew distribution, and checksum-verified release installation.

<!-- cxstatusline -->

A configurable one-to-three-row statusline for OpenAI Codex CLI.

- Shows documented session telemetry including model, context, Git state, usage, and reset timers.
- Provides an interactive terminal configuration UI and a browser playground for layouts, widgets, and ANSI themes.
- Adds telemetry through a versioned Rust patch and renders the statusline locally with Node/TypeScript; supported Codex releases are listed explicitly in the project’s compatibility matrix.

<!-- resume-ops -->

A Claude Code skill that reads four years of engineering history and writes it back as evidence.

- Pulls from GitHub, Jira, Confluence and Slack, reconciles the sources against each other, then synthesises the result.
- Every claim traces to a link, and the counting traps are recorded alongside the numbers.

<!-- retry-thread-pool -->

A retrying task executor for Java 17+. Wrap any `ExecutorService` and get retries without rewriting the task.

- Backoff, retry predicates, per-attempt timeouts, listeners and stats.
- Zero runtime dependencies. Published to Maven Central, with the [source on GitHub](https://github.com/adrijshikhar/retry-thread-pool).

<!-- observatory -->

This site: an observatory instrument rather than a page, with computed astronomy behind the content.

- Star positions, planets, the Moon’s terminator, and the Sun are computed from observer coordinates and the current Julian date.
- Every star is a catalogued object; on the home page with a mouse, it can be identified by hovering.
- Text legibility is checked against the rasterised page.

<!-- scraperql -->

Dgraph Labs hosted the Hack and Slash GraphQL hackathon to showcase Slash GraphQL.

- Developed a GraphQL web scraper that uses a `scrape` query resolver taking a URL and returning a generic HTML-node entity.

<!-- kill-zee -->

A small tactical Lua game about protecting a tower from zombies.

- Spearheaded core features and performance optimisation.

<!-- darkdev -->

A hand-crafted VS Code theme for dark-mode users.

<!-- college-projects -->

What I built as a student, mostly with SDSLabs.

- **Issue Labeler Bot:** labels GitHub issues with a BERT model fine-tuned on about 20,000 of them ([code](https://github.com/sdslabs/SDSLabs-Issue-Labeler)).
- **Coderunner 2.0:** compiles and runs programs in Docker, managed by a central agent over gRPC.
- **Accounts:** a multi-provider OAuth 2.0 login service.
- **Cerebro:** a platform for data hackathons ([blog post](https://blog.sdslabs.co/2018/12/cerebro)).
- **Slackbot:** a Go bot with a plugin layer.
- **Cognizance and E-Summit:** web apps for two IIT Roorkee festivals.
- **Smaller ones:** a COVID-19 tracker, Vega charts in VS Code, a React and Webpack starter, and evem, a venue-booking site.
