# Using this repo with Cursor

This project includes a Cursor project rule so the Linux sysadmin workflows are available when you work here.

## Rules in this repository

The combined rule lives under [`.cursor/rules/`](.cursor/rules/). There is one rule, [`.cursor/rules/linux-sysadmin.mdc`](.cursor/rules/linux-sysadmin.mdc), which summarizes all five workflows (security, performance, diagnose, monitor, maintain) and the confirm-before-destructive safety rule.

## In this repository

1. Open the folder in Cursor.
2. The rule is committed with `alwaysApply: false`, so it loads when its description matches the work rather than on every turn. Reference it explicitly when you want it.
3. In Cursor, confirm under Settings, then Rules, where `linux-sysadmin` should appear.

## Use the same workflows in another project

Copy `.cursor/rules/linux-sysadmin.mdc` into that project's `.cursor/rules/` directory, creating the folder if needed. Merge with existing rules as you like.

## Other AI coding tools

If a tool only supports a single root instruction file, copy [`CLAUDE.md`](CLAUDE.md) into that project instead, or merge its contents into your existing instructions.

## Personal Agent Skills

For the same content as reusable skills, copy the directories under [`skills/`](skills/) into your personal skills directory (`~/.claude/skills/` or `~/.cursor/skills`).
