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

### As a project CLAUDE.md

Drop [`CLAUDE.md`](CLAUDE.md) at the root of your repository. Claude Code picks it up automatically, and a Mars audit becomes available on request.

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/mars-skills/main/CLAUDE.md
```

### As a Claude Code skill

The same content is packaged as a skill under [`skills/mars/`](skills/mars/) for `~/.claude/skills/`. See the `SKILL.md` inside for installation.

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
