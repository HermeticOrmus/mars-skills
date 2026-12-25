<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_sword.gif" alt="Mars Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Mars Skills</h1>

<p align="center">
  <em>A Claude Code skill that audits codebases for the five mortal sins of vibe-coded MVPs — data drift, happy-path delusion, no observability, hidden costs, environment confusion.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/mars-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/mars-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/mars-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/mars-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/mars-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/mars-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

---

Mars is the god of war against sloppy code. It is a single audit protocol you point at a codebase to find the production sins before real users do.

Install it with one line: see [Install](#install).

## The problem

Vibe-coded MVPs pass the demo and die in production. The code works on one machine, with one happy input, in one environment, and then the first real user sends an empty list, the database returns null, the API times out, and nobody can tell why because there are no logs.

The gap between "it works on my machine" and a battle-tested production system is a known set of failure modes. They are predictable enough to enumerate and hunt for:

- The schema, the types, and the frontend disagree about the shape of the data.
- The code only handles the path where everything goes right.
- When it breaks, there is nothing to read.
- The true cost of a request is buried in unbounded queries and uncached calls.
- The code does not know which environment it is running in.

Mars audits for all five, rates each finding by severity, and returns a verdict.

## The five mortal sins

| Sin | The failure |
|---|---|
| **Data model drift** | Schema, code, and frontend disagree on the shape of the data |
| **Happy path delusion** | Only works when every input and dependency behaves |
| **Observability void** | No logs, metrics, or traces when it breaks |
| **Unit economics buried in code** | Hidden per-request cost in unbounded queries and uncached calls |
| **Environment confusion** | Code does not know or guard which environment it runs in |

Each sin has a hunt-for checklist in [`CLAUDE.md`](CLAUDE.md). Worked findings are in [`EXAMPLES.md`](EXAMPLES.md).

## Severity scale

Every finding gets exactly one rating:

| Severity | Meaning |
|---|---|
| **CRITICAL** | Will cause data loss or a security breach. Fix before production. |
| **SEVERE** | Will cause a production outage. Fix before launch. |
| **MODERATE** | Will cause a degraded experience. Fix soon. |
| **MINOR** | Technical debt that compounds. Track and pay down. |

## Audit report format

Mars returns a single markdown report. The verdict line is the load-bearing output.

```markdown
# MARS AUDIT REPORT
**Project**: {project_name}
**Date**: {date}
**Verdict**: {PRODUCTION_READY | NEEDS_HARDENING | DEPLOY_AT_YOUR_PERIL}

## Summary
{One honest paragraph}

## Critical issues ({count})
## Severe issues ({count})
## Moderate issues ({count})
## Minor issues ({count})

## Priority order
1. {First fix}
2. {Second fix}

## Verdict
{Final assessment and next step}
```

`PRODUCTION_READY` means no critical or severe findings. `NEEDS_HARDENING` means severe but no critical. `DEPLOY_AT_YOUR_PERIL` means at least one open critical finding.

## Install

### As a Claude Code plugin, in one line

This repository is a plugin marketplace with one plugin, `mars`, which carries the skill under [`skills/mars/`](skills/mars/).

```bash
claude plugin install mars --marketplace HermeticOrmus/mars-skills
```

The line adds the marketplace and installs the plugin. `claude plugin details mars` then lists `Skills (1)  mars`, and the skill is named `mars:mars`.

If your Claude Code does not know `--marketplace` (`claude plugin validate` names 2.1.275 as the first version that does), use two lines:

```bash
claude plugin marketplace add HermeticOrmus/mars-skills
claude plugin install mars@mars-skills
```

### With the skills CLI, in one line

The [`skills`](https://skills.sh/docs) CLI copies the skill into `~/.claude/skills/mars`:

```bash
npx skills add HermeticOrmus/mars-skills --skill mars --agent claude-code --global --yes
```

To see what the repository offers before you install, run `npx skills add HermeticOrmus/mars-skills --list`.

### By hand

The fallback when you want neither tool: clone the repository and copy the skill folder.

```bash
git clone https://github.com/HermeticOrmus/mars-skills
mkdir -p ~/.claude/skills && cp -r mars-skills/skills/mars ~/.claude/skills/
```

### As a project CLAUDE.md

Drop [`CLAUDE.md`](CLAUDE.md) at the root of your repository. Claude Code picks it up automatically, and a Mars audit becomes available on request.

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/mars-skills/main/CLAUDE.md
```

### In Cursor

See [`CURSOR.md`](CURSOR.md) for the Cursor-rule equivalent at [`.cursor/rules/mars.mdc`](.cursor/rules/mars.mdc). The rule ships with `alwaysApply: false`, so it activates during a production-readiness audit rather than on every edit.

### In other AI coding tools

If your tool reads a single instruction file at the project root, copy `CLAUDE.md` to whatever name your tool expects (`AGENTS.md`, `INSTRUCTIONS.md`, and so on).

## See also

- [`vibe-proof-skills`](https://github.com/HermeticOrmus/vibe-proof-skills): the security-focused companion. Mars finds the production sins across the board; vibe-proof goes deep on security and applies the fixes. Run Mars first for the full-stack verdict, then vibe-proof to harden the security findings.
- [`vibe-engineer-skills`](https://github.com/HermeticOrmus/vibe-engineer-skills): the human side of the discipline: how to direct AI codegen, validate its output, and reject working-but-wrong solutions.

## Contributing

PRs welcome, especially additional worked findings in [`EXAMPLES.md`](EXAMPLES.md), new hunt-for items under an existing mortal sin, and adaptations of `CURSOR.md` for other AI coding tools (Windsurf, Cline, Aider, Continue).

## License

MIT. Use it, fork it, merge it into your own CLAUDE.md.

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
- [linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) — Linux system administration: security, performance, diagnostics, monitoring, maintenance

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
