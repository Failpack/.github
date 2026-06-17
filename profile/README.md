<div align="center">

<img src="https://failpack.dev/icon-512.png" alt="FailPack logo" width="120" height="120" />

# FailPack

**AI-ready failure reports from your CLI.**

FailPack captures the exact failure context behind broken builds, command errors and regressions — then turns it into clean, redacted reports that are ready for AI assistants, GitHub issues, teammates and support.

</div>

---


<p>
  <a href="https://failpack.dev">
    <img src="https://img.shields.io/badge/website-failpack.dev-111827?style=for-the-badge" alt="FailPack website" />
  </a>
  <a href="https://failpack.dev/docs">
    <img src="https://img.shields.io/badge/docs-failpack.dev%2Fdocs-2563eb?style=for-the-badge" alt="FailPack documentation" />
  </a>
  <a href="https://www.npmjs.com/package/@failpack/cli">
    <img src="https://img.shields.io/npm/v/@failpack/cli?style=for-the-badge&label=npm&color=cb3837" alt="npm package version" />
  </a>
  <a href="https://status.failpack.dev">
    <img src="https://img.shields.io/badge/status-status.failpack.dev-16a34a?style=for-the-badge" alt="FailPack status page" />
  </a>
</p>

* FailPack Dashboard
<p>
  <a href="https://status.failpack.dev">
    <img src="https://uptime.betterstack.com/status-badges/v3/monitor/2ph1a.svg" alt="FailPack dashboard uptime" />
  </a>
</p>

* FailPack API
<p>
  <a href="https://status.failpack.dev">
    <img src="https://uptime.betterstack.com/status-badges/v3/monitor/2ph96.svg" alt="FailPack API uptime" />
  </a>
</p>

---

## What is FailPack?

FailPack is a local-first developer tool for packaging useful bug context without turning your project into a messy secret dump.

It helps you collect failed command output, logs, Git state, project metadata and sanitized environment context into structured reports that are easy to review, share and reuse.

Use it when you want to send a clean failure package to:

* an AI coding assistant,
* a teammate,
* a GitHub issue,
* a support channel,
* or your FailPack Cloud workspace.

---

## Install

Install the CLI globally:

```bash
npm install -g @failpack/cli
```

Then run FailPack inside the project you want to debug:

```bash
failpack
```

On first run, FailPack asks whether you trust the current folder and creates a local `.failpackrc.json` when accepted.

---

## Quick start

Capture a failing command:

```bash
failpack capture --cmd "npm run build"
```

Capture test output without creating a ZIP bundle:

```bash
failpack capture --cmd "npm test" --project ./my-app --no-zip
```

Generate AI-ready context from an existing error log:

```bash
failpack ai --error ./error.log --include-diff
```

Check the current report state:

```bash
failpack status
```

Mark a report version as fixed:

```bash
failpack fix v1
```

---

## What FailPack captures

FailPack can collect and organize:

* failed command output,
* error logs,
* project metadata,
* Git branch and diff context,
* relevant runtime information,
* selected configuration signals,
* report status and version history,
* optional source context when explicitly enabled.

The goal is simple: give humans and AI enough context to understand the failure without manually pasting random terminal output, files and screenshots.

---

## Output files

By default, FailPack writes local reports to:

```txt
.failpack/reports
```

A capture can produce:

### `failpack-report.md`

A readable bug report for teammates, GitHub issues, support channels and internal debugging.

### `failpack-ai-prompt.md`

A prompt-shaped version of the failure context for AI assistants and coding agents.

### `failpack-context.json`

Structured metadata for automation, dashboards and repeatable analysis.

### `failpack-bundle.zip`

An optional portable bundle for private sharing when a teammate or support channel needs the full package.

---

## Common commands

```bash
failpack
failpack capture --cmd "npm run build"
failpack capture --cmd "npm test" --project ./my-app --no-zip
failpack ai --error ./error.log --include-diff
failpack report --github --discord
failpack status
failpack fix v1
failpack unfix v2
failpack doctor
failpack init
failpack clean --yes
```

Cloud and AI commands:

```bash
failpack login
failpack whoami
failpack cloud upload
failpack cloud sync
failpack cloud open <id>
failpack cloud delete <id>
failpack analyze
failpack security
```

---

## Local-first by default

FailPack is designed to work locally first.

By default:

* reports are generated on your machine,
* cloud upload is always explicit,
* local commands work without login,
* generated Markdown can be reviewed before sharing,
* optional bundles are created only as part of the report flow.

Cloud features are available when you want report history, workspace visibility, AI analysis or team workflows.

---

## Security model

FailPack is built to collect debugging context without exposing sensitive project data by accident.

Security-focused defaults include:

* common keys, tokens and credentials are redacted,
* `.env` files are ignored by default,
* private keys are ignored by default,
* cloud upload requires an explicit command or confirmation,
* AI and Cloud actions require a logged-in FailPack account.

You should still review generated reports before sharing them outside your machine or team.

---

## Cloud and AI

FailPack Cloud adds workspace history, report versions, fixed/unfixed status tracking, team visibility and AI-assisted analysis.

Use Cloud when the debugging context needs to leave your machine safely:

```bash
failpack login
failpack cloud upload
failpack cloud sync
failpack analyze
failpack security
```

Local capture remains the default starting point.

---

## Status

FailPack service status is available at:

**https://status.failpack.dev**

Current monitored services:

* FailPack Dashboard
<p>
  <a href="https://status.failpack.dev">
    <img src="https://uptime.betterstack.com/status-badges/v3/monitor/2ph1a.svg" alt="FailPack dashboard uptime" />
  </a>
</p>

* FailPack API
<p>
  <a href="https://status.failpack.dev">
    <img src="https://uptime.betterstack.com/status-badges/v3/monitor/2ph96.svg" alt="FailPack API uptime" />
  </a>
</p>

---

## Links

* Website: https://failpack.dev
* Documentation: https://failpack.dev/docs
* Status page: https://status.failpack.dev
* NPM package: https://www.npmjs.com/package/@failpack/cli
* GitHub repository: https://github.com/Failpack/cli

---

## Development status

FailPack is currently in early development.

The CLI, Cloud dashboard, AI analysis and security tooling are being improved continuously. Expect fast changes while the product moves toward a stable public release.
