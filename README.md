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

### The whole bundle

Copy the five skill directories into your personal skills folder so all five workflows are available in any session.

```bash
git clone https://github.com/HermeticOrmus/linux-sysadmin-skills.git
cp -r linux-sysadmin-skills/skills/sysadmin-* ~/.claude/skills/
```

### Individual skills

Copy only the workflows you want.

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
