# Examples

A sample Mars audit on a fictional app, `quicklist`, a Next.js + Supabase task tracker that passed its demo and is about to launch. The report shows findings across three of the five mortal sins, each with a `file:line` reference and a concrete fix, ending with a verdict.

---

```markdown
# MARS AUDIT REPORT
**Project**: quicklist
**Date**: 2026-05-24
**Verdict**: DEPLOY_AT_YOUR_PERIL

## Summary
quicklist works in the demo because the demo has one user, one project, and a fast
network. Under real load it will lose data on concurrent edits, leak its service-role
key to anyone who reads the bundle, and fall over the first time the task list grows
past a few hundred rows. There is one critical finding that blocks launch outright,
two severe findings that will cause outages, and assorted debt. Do not deploy until
the critical and severe items are closed.

## Critical issues (1)

### [Environment confusion] Service-role key shipped to the browser
`lib/supabase.ts:8`

    export const supabase = createClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL,
      process.env.NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY  // <-- shipped to client
    )

The service-role key bypasses row-level security and is prefixed `NEXT_PUBLIC_`, so
Next.js inlines it into the client bundle. Anyone who opens devtools has full
read/write to every row in the database.

**Fix**: Use the anon key (`NEXT_PUBLIC_SUPABASE_ANON_KEY`) in the browser client and
enforce row-level security. Keep the service-role key server-side only, in a non-public
env var, used exclusively from route handlers. Rotate the leaked key after the change
since it is already in the git history (see minor finding below).

## Severe issues (2)

### [Data model drift] Optional DB column treated as required in code
`types/task.ts:11`, `components/TaskRow.tsx:24`

The `tasks.due_date` column is nullable in the schema, but the type declares it
`dueDate: string` and the row renders `task.dueDate.split('T')[0]` with no guard. Any
task created without a due date renders `undefined.split` and crashes the list.

**Fix**: Type it `dueDate: string | null`, and branch on null in `TaskRow.tsx:24`
before calling `.split`. A null due date should render an empty cell, not throw.

### [Unit economics buried in code] Unbounded query plus N+1 on the list endpoint
`app/api/tasks/route.ts:17-29`

    const tasks = await supabase.from('tasks').select('*')        // no limit
    for (const task of tasks.data) {
      task.assignee = await supabase                              // N+1
        .from('users').select('name').eq('id', task.assignee_id).single()
    }

The list query has no `LIMIT` and no pagination, so the payload grows linearly with
total tasks, and each task triggers a separate user lookup. At a few hundred tasks this
is hundreds of round trips per page load.

**Fix**: Paginate with `.range(offset, offset + pageSize - 1)` and a sane page size.
Replace the per-task lookup with a single join: `select('*, users(name)')`. Add an
index on `tasks.assignee_id` if one is not present.

## Moderate issues (1)

### [Happy path delusion] Fetch with no error path or timeout
`hooks/useTasks.ts:14`

    const res = await fetch('/api/tasks')
    return res.json()

No check on `res.ok`, no timeout, no handling for a rejected promise. A 500 from the
API or a dropped connection produces an unhandled rejection and a blank screen with no
message.

**Fix**: Check `res.ok` and surface an error state to the caller; wrap the fetch with
an `AbortController` timeout; render an explicit error UI instead of relying on the
happy path.

## Minor issues (1)

### [Environment confusion] Secret committed to git history
`.env` (tracked), commit `a1b2c3d`

The `.env` file containing the Supabase keys was committed. Even after the critical fix
above, the old service-role key remains recoverable from history.

**Fix**: Rotate the key in the Supabase dashboard, add `.env` to `.gitignore`, commit a
`.env.example` with placeholder values, and purge the secret from history (or treat the
key as permanently compromised and rely on the rotation).

## Priority order
1. Remove the service-role key from the client bundle and rotate it (critical, env).
2. Guard the nullable `due_date` to stop the list crash (severe, data drift).
3. Paginate and de-N+1 the tasks endpoint (severe, unit economics).
4. Add an error path and timeout to the task fetch (moderate, happy path).
5. Gitignore `.env`, add `.env.example`, confirm the rotated key (minor, env).

## Verdict
DEPLOY_AT_YOUR_PERIL. One critical finding (a fully exposed service-role key) makes the
database world-writable; that alone blocks launch. Two severe findings will cause a
crash and a slowdown under ordinary use. Close items 1 through 3, re-run Mars, and the
verdict moves to NEEDS_HARDENING or better.
```

---

## How to read the report

- The **verdict** is the first thing to read and the last thing to change. It is driven entirely by the highest open severity: one open critical means `DEPLOY_AT_YOUR_PERIL`, severe-but-no-critical means `NEEDS_HARDENING`, neither means `PRODUCTION_READY`.
- Every finding names its **mortal sin** in brackets so the pattern is visible, not just the instance.
- Every finding carries a `file:line` and a **concrete fix**, not a direction. "Add validation" is not a Mars fix; "type it `string | null` and branch on null at `TaskRow.tsx:24`" is.
- The **priority order** sequences the fixes by severity first, then by blast radius, so the next action is unambiguous.

For the security findings specifically (the exposed key, the committed secret), the deep-dive companion is [`vibe-proof-skills`](https://github.com/HermeticOrmus/vibe-proof-skills), which audits security in depth and applies the fixes.
