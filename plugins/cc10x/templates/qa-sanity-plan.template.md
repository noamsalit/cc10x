# Sanity Checklist: {feature}

**Workflow:** wf:{workflow_uuid} · **Feature map:** `.cc10x/qa/{workflow_uuid}/feature-map.md`
**Status:** draft | reviewed@r{n} | approved@r{n}
**verification_rigor:** standard | critical_path
**Differences from agreement:** <!-- how this checklist departs from what was requested or confirmed; "none" is a valid answer, absence is not -->

> A sanity checklist is a short list of click-and-check rows run by one agent with the session's own tools against an environment that already exists. It has no harness, no test code and no environment plan. Every row names where its result is observed, and every change a row makes to the environment is put back by the `## Restore` section. A section that does not apply is marked `N/A` with a reason, never deleted: an omitted section reads as one that was considered and came back clean.

---

## Scope fence

<!-- The user's fence, verbatim from `qa.scope_fence` (for example "only the billing setting", "one client", "one environment"). When no fence was stated, write exactly: no fence stated: the feature named in the request. Then name the environment this run uses and what it must not touch. -->

**Fence:** {the fence, verbatim}
**Environment:** {the existing environment the user named: its address and which account or tenant}
**Must not touch:** {everything the fence excludes}

## Environment mechanics

<!-- Every environment mechanic the plan asserts (how a flag is set locally, the shape of a log line, whether a control renders under the current settings), with its basis: a code path you read, the output of a read-only probe, or the word `assumption`. An unproven mechanic is marked `assumption` here and shown to the user at the approval gate; it is never stated as fact elsewhere in the checklist. -->

| Claim | Basis (code path, probe output or `assumption`) |
| ----- | ----------------------------------------------- |
| {the mechanic} | {where it was verified, or `assumption`} |

## Prerequisites

<!-- Every setup step the run needs: a local flag override, a service start, a stub, a config swap, a backend a UI row needs. A Checks row only drives and observes; it never performs setup. `main session` rows are environment, config and service state only, never source code: a source-level override is a `user` row. The router reads each row back before applying it and records the start value, applies each `main session` row after approval, checks `Expected after apply`, undoes it after the final return and reads it back against the recorded start value; a `user` row is read back and the user is asked to undo it. Every read-back must print something even when the state is absent, so a command that cannot run or prints nothing is a leak. Never list this state under Restore. -->

| What | Who (`user` or `main session`) | Expected after apply | Undo after the run | Read back with |
| ---- | ------------------------------ | -------------------- | ------------------ | -------------- |
| {the setup step} | {user or main session} | {the read-back observation that shows it applied} | {the exact undo} | {a read-only command that exits 0 and prints an explicit observation in every state, the absent one included (for example `... || echo absent`), run before the apply, after it and after the undo} |

## Checks

<!-- One row per check, in execution order. Observation point is UI, DB or log, and a row that changes state says so in the action. The fence tag is `in` for a row inside the fence; a row outside it does not belong here. Every expected result must be able to fail: "page looks right" is not a result, "the saved value reads 25 and the audit log carries one update line" is. -->

| ID | Action | Expected result | Observation point (UI / DB / log) | Fence tag |
| -- | ------ | --------------- | --------------------------------- | --------- |
| C1 | {what to click, enter or call} | {a specific, falsifiable result} | {UI \| DB \| log, comma-separated when a row has several} | in |

## DB and log observation points

<!-- Mandatory. Name every query and every log source the Checks rows rely on, so the executor reads the same places the plan assumed. Database access is read-only. If this run has no database or no logs to observe, say so here with the reason; the section stays. Never name a secret-bearing field (a token, credential, cookie or personal-data column) as something to look for or print: name the non-secret field that proves the same fact, or say the point is not observable. -->

| Point | Where it is read | What to look for | Used by |
| ----- | ---------------- | ---------------- | ------- |
| {DB or log} | {table and query, or log source and filter} | {the row, value or line} | {check ids} |

## Restore

<!-- Mandatory. For every piece of state a check changes, name its start value source and how it is put back. The executor records the start values before the first change and reads each one back after the restore. A state that does not read back equal to its start value makes the run a FAIL. -->

| State changed | Start value read from | How it is restored | Read back with |
| ------------- | --------------------- | ------------------ | -------------- |
| {setting, record or flag} | {where the start value is read} | {the exact steps} | {the same read} |

## Totals

<!-- Show the arithmetic. The checks total is equal to the number of rows in Checks. The by-point line is a per-point tally and may exceed the total, because the Checks column may list several observation points for one row, comma-separated (for example `UI, DB`). The executor's scenario accounting must reconcile with the total. -->

**Checks total:** {n}
**By observation point:** UI {a} · DB {b} · log {c} (a per-point tally: a row observed at several points counts once per point here and once in the total)
**Arithmetic:** {rows C1..Cn = n; the total is the row count}
