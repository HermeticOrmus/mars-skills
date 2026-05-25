# Using this repo with Cursor

This project includes a Cursor project rule so the Mars audit protocol is available when you work here.

## In this repository

1. Open the folder in Cursor.
2. The rule [`.cursor/rules/mars.mdc`](.cursor/rules/mars.mdc) is committed with `alwaysApply: false`, so it does not fire on every edit. It applies when you are running a production-readiness audit: reference the rule or ask for a Mars audit to activate it.
3. In Cursor, confirm under **Settings**, where `mars` should appear under Rules.

## Use the same rule in another project

**Cursor (recommended)**: Copy `.cursor/rules/mars.mdc` into that project's `.cursor/rules/` directory (create the folders if needed). Keep `alwaysApply: false` so the audit is on-demand rather than a constant presence in context.

**Other AI coding tools**: If a stack only supports a root instruction file, copy [`CLAUDE.md`](CLAUDE.md) into that project instead (or merge its contents into your existing instructions). Most modern AI coding tools (Claude Code, Continue, Cline, Windsurf, Aider) read a root-level instruction file.

## Optional: personal Agent Skills

If you want the same content as a reusable skill under `~/.cursor/skills`, use [`skills/mars/SKILL.md`](skills/mars/SKILL.md). Copy or symlink it into your personal skills directory.
