<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_satellite.gif" alt="Linux Sysadmin Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Linux Sysadmin Skills</h1>

<p align="center">
  <em>A Claude Code skill bundle for Linux system administration — security, performance, diagnostics, monitoring, and maintenance.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/linux-sysadmin-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/linux-sysadmin-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/linux-sysadmin-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/linux-sysadmin-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/linux-sysadmin-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/linux-sysadmin-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

<p align="center">
  <a href="#install">Install with one line</a>
</p>

---

## The problem

Ad-hoc system administration is error-prone. You run a security audit and forget to check SUID files. You chase a slow box and never look at disk I/O wait. You diagnose a dead service by guessing instead of reading the journal. The steps are known, but holding all of them in your head every time is where mistakes happen, and the mistakes that lock you out of SSH or wipe the wrong cache are the expensive ones.

These five workflows turn the steps into checklists Claude runs with you. Each one is read-first, explains what it is about to do, and confirms before anything destructive runs.

## The five skills

| Skill | What it does |
|---|---|
| `sysadmin-security` | Audits and hardens user access, SSH, firewall, ports, permissions, updates, and backups |
| `sysadmin-performance` | Assesses CPU, memory, disk, network, and processes, finds the bottleneck, applies tuning |
| `sysadmin-diagnose` | Diagnoses a failing service or system issue with a hypothesis-driven loop |
| `sysadmin-monitor` | Read-only health sweep with a summary that flags concerns |
| `sysadmin-maintain` | Routine pass: update, autoremove, clean cache, scan logs, check disk and services, verify backups |

Each skill lives under [`skills/`](skills/) with its own `SKILL.md`.

## Target systems

These target Debian and Ubuntu-family systems. Package operations use `apt`; service and log operations use `systemd` and `journalctl` (`systemctl status`, `journalctl -xe`, `journalctl -p 3 -b`). On RHEL, Fedora, Arch, or other families, the structure of each workflow still applies, but the specific commands need translating to `dnf`, `pacman`, and so on.

## Install

### One line, as a Claude Code plugin

This repository is a plugin marketplace with one plugin, `linux-sysadmin-skills`, which holds the five skills. One command adds the marketplace and installs the plugin:

```bash
claude plugin install linux-sysadmin-skills --marketplace HermeticOrmus/linux-sysadmin-skills
```

Checked on Claude Code 2.1.358. `claude plugin validate` says the one-step form needs 2.1.275 or later. The same install in two steps:

```bash
claude plugin marketplace add HermeticOrmus/linux-sysadmin-skills
claude plugin install linux-sysadmin-skills@linux-sysadmin-skills
```

To see what was installed:

```bash
claude plugin details linux-sysadmin-skills
```

It lists `Skills (5)`. Installed this way, each skill carries the plugin name as a prefix, for example `linux-sysadmin-skills:sysadmin-security`.

### One line, with the skills CLI

The [`skills`](https://skills.sh/docs) CLI reads the same `skills/` directory. List the five skills without installing anything:

```bash
npx skills add HermeticOrmus/linux-sysadmin-skills --list
```

Copy all five into `~/.claude/skills/` for Claude Code:

```bash
npx skills add HermeticOrmus/linux-sysadmin-skills -g -y -a claude-code
```

### Manual copy

The fallback when you want neither of the above. Copy the five skill directories into your personal skills folder so all five workflows are available in any session.

```bash
git clone https://github.com/HermeticOrmus/linux-sysadmin-skills.git
mkdir -p ~/.claude/skills
cp -r linux-sysadmin-skills/skills/sysadmin-* ~/.claude/skills/
```

Or copy only the workflows you want.

```bash
cp -r linux-sysadmin-skills/skills/sysadmin-security ~/.claude/skills/
cp -r linux-sysadmin-skills/skills/sysadmin-diagnose ~/.claude/skills/
```

### As slash commands

If you prefer slash commands over skills, drop the workflows under `~/.claude/commands/sysadmin/` and invoke them as `/sysadmin:security`, `/sysadmin:performance`, `/sysadmin:diagnose`, `/sysadmin:monitor`, and `/sysadmin:maintain`.

### In Cursor

See [`CURSOR.md`](CURSOR.md). The combined rule lives at [`.cursor/rules/linux-sysadmin.mdc`](.cursor/rules/linux-sysadmin.mdc).

## See also

- [`vibe-engineer-skills`](https://github.com/HermeticOrmus/vibe-engineer-skills): guidelines for the human directing AI codegen
- [`andrej-karpathy-skills`](https://github.com/HermeticOrmus/andrej-karpathy-skills): how Claude should behave when writing code

## Contributing

PRs welcome, especially additional worked examples in [`EXAMPLES.md`](EXAMPLES.md), command translations for non-Debian families (`dnf`, `pacman`, `zypper`), and adaptations of `CURSOR.md` for other AI coding tools.

## License

MIT. Use it, fork it, merge it into your own toolkit.

---

## Part of the Libre Open-Source Stack for Claude Code

This repository is part of a growing family of open-source toolkits for Claude Code.

### Libre suite — comprehensive plugin bundles

- [LibreUIUX-Claude-Code](https://github.com/HermeticOrmus/LibreUIUX-Claude-Code) — UI/UX development (152 agents, 70 plugins, 76 commands, 74 skills)
- [LibreArch-Claude-Code](https://github.com/HermeticOrmus/LibreArch-Claude-Code) — Software architecture and system design
- [LibreCopy-Claude-Code](https://github.com/HermeticOrmus/LibreCopy-Claude-Code) — Technical writing and documentation engineering
- [LibreDevOps-Claude-Code](https://github.com/HermeticOrmus/LibreDevOps-Claude-Code) — DevOps engineering and infrastructure automation
- [LibreEmbed-Claude-Code](https://github.com/HermeticOrmus/LibreEmbed-Claude-Code) — Embedded systems, firmware, and IoT development
- [LibreFinTech-Claude-Code](https://github.com/HermeticOrmus/LibreFinTech-Claude-Code) — Financial technology development
- [LibreGEO-Claude-Code](https://github.com/HermeticOrmus/LibreGEO-Claude-Code) — AI-search optimization (ChatGPT, Perplexity, Gemini, Google AI Overviews)
- [LibreGameDev-Claude-Code](https://github.com/HermeticOrmus/LibreGameDev-Claude-Code) — Game development across Godot, Unity, Unreal
- [LibreMLOps-Claude-Code](https://github.com/HermeticOrmus/LibreMLOps-Claude-Code) — ML engineering and AI operations
- [LibreMobileDev-Claude-Code](https://github.com/HermeticOrmus/LibreMobileDev-Claude-Code) — Mobile app development (Flutter, React Native, native iOS, native Android)
- [LibreSecOps-Claude-Code](https://github.com/HermeticOrmus/LibreSecOps-Claude-Code) — Security operations
- [LibreSessionFlow-Claude-Code](https://github.com/HermeticOrmus/LibreSessionFlow-Claude-Code) — Session lifecycle: handoff, pickup, absorb, explore, close

### Skills mini-repos — single CLAUDE.md drop-ins

- [vibe-engineer-skills](https://github.com/HermeticOrmus/vibe-engineer-skills) — Direct AI codegen well: hypothesis before help, scoped prompts, validate before accepting
- [markdown-discipline-skills](https://github.com/HermeticOrmus/markdown-discipline-skills) — Strip AI-slop from markdown (no em dashes, no marketing fluff)
- [shell-safety-skills](https://github.com/HermeticOrmus/shell-safety-skills) — `set -euo pipefail` discipline plus 15 failure-mode examples
- [commit-standard-skills](https://github.com/HermeticOrmus/commit-standard-skills) — Ormus Commit Standard v1.0 plus commit-msg hook and commitlint
- [unwoke-skills](https://github.com/HermeticOrmus/unwoke-skills) — Strip AI theater (ten sins to eliminate, symmetric engagement)
- [python-conventions-skills](https://github.com/HermeticOrmus/python-conventions-skills) — Modern Python 3.11+ (types, pathlib, async, ruff, mypy, uv)
- [typescript-conventions-skills](https://github.com/HermeticOrmus/typescript-conventions-skills) — TypeScript strict mode, discriminated unions, Result types
- [hermetic-laws-skills](https://github.com/HermeticOrmus/hermetic-laws-skills) — Seven Hermetic Principles applied to engineering
- [riper-workflow-skills](https://github.com/HermeticOrmus/riper-workflow-skills) — Research / Innovate / Plan / Execute / Review systematic dev
- [six-day-cycle-skills](https://github.com/HermeticOrmus/six-day-cycle-skills) — Sustainable shipping cadence with mandatory rest
- [token-optimization-skills](https://github.com/HermeticOrmus/token-optimization-skills) — Claude Code token and context optimization
- [osint-skills](https://github.com/HermeticOrmus/osint-skills) — OSINT research methodology (multi-wave investigative spiral)
- [calcinate-skills](https://github.com/HermeticOrmus/calcinate-skills) — Stage 1 of the Magnum Opus (burn project bloat)
- [claude-md-overhaul-skills](https://github.com/HermeticOrmus/claude-md-overhaul-skills) — Audit CLAUDE.md and MEMORY.md against caps
- [session-handoff-skills](https://github.com/HermeticOrmus/session-handoff-skills) — Session handoff and pickup discipline
- [naming-skills](https://github.com/HermeticOrmus/naming-skills) — Product naming methodology (mine the brand's vocabulary)
- [magnum-opus-skills](https://github.com/HermeticOrmus/magnum-opus-skills) — Seven-stage alchemy applied to project transformation
- [mem-search-skills](https://github.com/HermeticOrmus/mem-search-skills) — Search claude-mem cross-session memory: search, filter, fetch
- [hypothesis-debugging-skills](https://github.com/HermeticOrmus/hypothesis-debugging-skills) — Hypothesis-driven debugging: reproduce, isolate, test, fix
- [vibe-proof-skills](https://github.com/HermeticOrmus/vibe-proof-skills) — Security hardening for vibe-coded full-stack apps
- [tdd-skills](https://github.com/HermeticOrmus/tdd-skills) — Test-driven development (Red-Green-Refactor) for JS/TS and Python
- [mars-skills](https://github.com/HermeticOrmus/mars-skills) — Production-readiness audit: the five mortal sins of vibe-coded MVPs
- [git-workflow-skills](https://github.com/HermeticOrmus/git-workflow-skills) — Clean git workflow: branch, atomic commits, reviewable PRs
- [code-review-skills](https://github.com/HermeticOrmus/code-review-skills) — Domain-aware code review: classify the code, then focus
- [code-comprehension-skills](https://github.com/HermeticOrmus/code-comprehension-skills) — Understand an unfamiliar codebase fast
- [dx-audit-skills](https://github.com/HermeticOrmus/dx-audit-skills) — Audit developer experience: docs, onboarding, tooling friction
- [setup-env-skills](https://github.com/HermeticOrmus/setup-env-skills) — Set up a project's development environment
- [automate-skills](https://github.com/HermeticOrmus/automate-skills) — Turn repetitive tasks into reliable automation scripts
- [quick-fix-skills](https://github.com/HermeticOrmus/quick-fix-skills) — Fast troubleshooting for common issues
- [prime-context-skills](https://github.com/HermeticOrmus/prime-context-skills) — Prime project context at the start of a session
- [auto-docs-skills](https://github.com/HermeticOrmus/auto-docs-skills) — Generate and maintain project documentation
- [learning-skills](https://github.com/HermeticOrmus/learning-skills) — Learn any technology: roadmaps, explanations, practice, cheatsheets, comparisons

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
