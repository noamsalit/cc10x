### Sanity task graph

This file governs a QA workflow whose `qa.qa_scope` is `sanity`. It is read after `references/qa-workflow.md`, and `qa-workflow.md` still governs everything this file does not restate: the selection paragraph and the override list that put a run here, step 0a, the grant gate, the source-contradiction gate, Rule 1 (planning phases mutate nothing) and the QA-specific rules. Sanity is the lean scope: a user-fenced feature map, a click-and-check checklist, one fresh plan review, the user's approval, then one agent that runs the checklist with the session's own tools and verifies it put everything back. It builds no harness and writes no test code.

```
qa-researcher × N (one code lane per fenced repo; ticket and spec lanes only when named)
  → router-owned consolidation into feature-map.md (limited to the fence)
  → qa-plan (test-plan.md only)
  → plan-gap-reviewer (fresh, anti-anchoring)
  → [qa-re-plan → plan-gap-reviewer, only when pass 1 returns FINDINGS]
  → test-plan approval gate
  → qa-sanity-executor
  → Memory Update
```

Every dispatch below carries the literal line `Scope fence: {qa.scope_fence}` before its `Denied reads` line, so the fence travels with every phase and survives compaction. When `qa.scope_fence` is `null`, the line renders as `Scope fence: no fence stated: the feature named in the request`, never as the word `null`. Step 2a of `qa-workflow.md` fills `Denied reads: {quarantine}` at every dispatch, and its fill rule is keyed on `phase:qa-*`, so it covers every dispatch in this file. Every dispatch here also ends with the `## Grants` block and its one sentence, acting or planning, exactly as the QA-specific rules in `qa-workflow.md` define them; the sentences are owned there and are repeated here only because a dispatch carries them verbatim. The `## Grants` bullet in SKILL.md lists the standard agents; it does not shorten this rule, which is "every QA-agent dispatch".

Sanity runs no `resolve` call at 0b and skips the environment topology gate, so `results.topology` stays null. The memory-time rule in `qa-workflow.md` for a null or absent `results.topology` therefore applies as written: that write is skipped and `topology_written` is appended with `status: skipped`. There is no `env-plan.md` and no topology record.

#### Dispatches

**Research.** One task per source marked `available` in `qa_sources`; `code` is always one, and `tickets` or `spec_docs` appear only when the user's words or the fence name them. Split the `code` lane per repository inside the fence.

```text
TaskCreate({
  subject: "CC10X qa-researcher: Scan {source} inside the fence",
  description: "wf:{workflow_uuid}\nkind:agent\norigin:router\nphase:qa-research\nplan:N/A\nscope:{source}\nreason:Build feature understanding from {source}, limited to the fence\n\nScan ONLY the {source} surface, and only the part of it inside the fence below. For a code source run one lane per repository inside the fence. Report what this source says the feature does, from the user's side and the system's side, with the gaps and anything this source contradicts. Report an adjacent finding outside the fence in one line and go no further into it. Do not read the other sources.\n\nScope fence: {qa.scope_fence}\n\nDenied reads: {quarantine}\n\n## Grants\n{one line per qa.negotiation.grants entry: name: granted|denied|ask}\nDo NOT ask the user anything — act within the grants; outside them return STATUS: BLOCKED, NEXT_ACTION: \"gate\", GRANT_NEEDED naming the grant, and stop.",
  activeForm: "Scanning {source}"
}) -> researcher_task_id_{source}
```

**Consolidation** is router-inline into `.cc10x/qa/{workflow_uuid}/feature-map.md` from `templates/qa-feature-map.template.md`, exactly as in `qa-workflow.md`, limited to the fence. A section that does not apply to a lean run is marked `N/A` with a reason, never deleted. If consolidation surfaces a contradiction that changes what should be checked, the source-contradiction gate in `qa-workflow.md` applies unchanged.

**Plan.** The router copies the sanity checklist template into place, then dispatches `cc10x:planner` with `cc10x:qa-strategy` in `SKILL_HINTS`:

```text
Bash(command="mkdir -p .cc10x/qa/{workflow_uuid} && cp \"${CLAUDE_PLUGIN_ROOT}/templates/qa-sanity-plan.template.md\" .cc10x/qa/{workflow_uuid}/test-plan.md")
```

```text
TaskCreate({
  subject: "CC10X qa-plan: Design the sanity checklist for {feature}",
  description: "wf:{workflow_uuid}\nkind:agent\norigin:router\nphase:qa-plan\nplan:N/A\nscope:N/A\nreason:Design a click-and-check checklist inside the fence\n\nRead the feature map at .cc10x/qa/{workflow_uuid}/feature-map.md and the capability discovery results from the workflow artifact. test-plan.md has been copied from templates/qa-sanity-plan.template.md: fill that file in place, keep every heading, and mark a section that does not apply N/A with a reason. Write ONLY .cc10x/qa/{workflow_uuid}/test-plan.md. Do NOT write env-plan.md, harness files, test code or anything under docs/plans/, and create no file outside .cc10x/. Every check names its observation point (UI, DB or log); the DB and log observation points section and the restore section are mandatory; every row sits inside the fence; every expected result must be able to fail; no DB or log point names a secret-bearing field (a token, credential, cookie or personal-data column), and DB points are SELECT-only. This phase plans a checklist that an agent will click through with the session's own tools; it builds nothing and repairs nothing.\n\nScope fence: {qa.scope_fence}\n\nDenied reads: {quarantine}\n\n## Grants\n{one line per qa.negotiation.grants entry: name: granted|denied|ask}\nPlan within these grants; they bound what the harness builder may do. A plan that needs a grant marked denied or ask is an open decision: the planner returns STATUS: NEEDS_CLARIFICATION naming the grant in USER_INPUT_NEEDED; the reviewer records it as a FINDING. Neither asks the user.",
  activeForm: "Designing sanity checklist"
}) -> qa_plan_task_id
TaskUpdate({ taskId: qa_plan_task_id, addBlockedBy: [researcher_task_id_{source}, ...] })
```

**Plan review (pass 1).** `cc10x:plan-gap-reviewer`, unchanged, fresh-context and read-only.

```text
TaskCreate({
  subject: "CC10X plan-gap-reviewer: Fresh review of the sanity checklist",
  description: "wf:{workflow_uuid}\nkind:agent\norigin:router\nphase:qa-plan-review\nplan:.cc10x/qa/{workflow_uuid}/test-plan.md\nscope:N/A\nreason:Anti-anchoring review of the saved sanity checklist\n\nRead ${CLAUDE_PLUGIN_ROOT}/skills/qa-strategy/SKILL.md first, in particular its sanity tier section: it is the lens for this review, and it arrives as a file because you load no skills. Review the saved checklist against the original user request, the fence and the feature map. Judge: does every check name an observation point; are the DB and log observation points present and actually used by the rows; is the restore section present, with a start-value source and a read-back for every state a row changes; does every row sit inside the fence; could every expected result actually fail, or is some unfalsifiable. Reconcile the Totals section against the rows: the checks total is the row count, and the by-point line is a per-point tally that may exceed it, because the Checks column may list several observation points for one row. Judge also whether the DB and log observation points name any secret-bearing field (a token, a credential, a cookie, personal data); they must not. Do NOT ask for waves, tiers, coverage rollups or an env-plan.md: a sanity checklist has none of them by design.\n\nScope fence: {qa.scope_fence}\n\nDenied reads: {quarantine}\n\n## Grants\n{one line per qa.negotiation.grants entry: name: granted|denied|ask}\nPlan within these grants; they bound what the harness builder may do. A plan that needs a grant marked denied or ask is an open decision: the planner returns STATUS: NEEDS_CLARIFICATION naming the grant in USER_INPUT_NEEDED; the reviewer records it as a FINDING. Neither asks the user.",
  activeForm: "Fresh-reviewing sanity checklist"
}) -> qa_plan_review_task_id
TaskUpdate({ taskId: qa_plan_review_task_id, addBlockedBy: [qa_plan_task_id] })
```

**Amendment (only on FINDINGS).**

```text
TaskCreate({
  subject: "CC10X qa-plan: Revise the sanity checklist after fresh review",
  description: "wf:{workflow_uuid}\nkind:agent\norigin:router\nphase:qa-re-plan\nplan:.cc10x/qa/{workflow_uuid}/test-plan.md\nscope:N/A\nreason:Revise the checklist if fresh review finds blocking issues\n\nOnly run if pass 1 finds blocking issues. Amend test-plan.md and feature-map.md using the structured review findings. Verify every finding against the cited source before accepting it, and record which findings were the plan's error versus the reviewer's. SWEEP BOTH artifacts for every restatement of each corrected fact, including the scope fence section, the observation points and the restore section. Re-run the Totals arithmetic (total = row count; the by-point tally may exceed it). Report AMENDED_FILES, STALE_SWEEP and RECONCILIATION_RERUN: the pass-2 gate fails closed without all three. Write only test-plan.md and feature-map.md. Do NOT write env-plan.md, harness files or test code, and create no file outside .cc10x/.\n\nScope fence: {qa.scope_fence}\n\nDenied reads: {quarantine}\n\n## Grants\n{one line per qa.negotiation.grants entry: name: granted|denied|ask}\nPlan within these grants; they bound what the harness builder may do. A plan that needs a grant marked denied or ask is an open decision: the planner returns STATUS: NEEDS_CLARIFICATION naming the grant in USER_INPUT_NEEDED; the reviewer records it as a FINDING. Neither asks the user.",
  activeForm: "Revising sanity checklist"
}) -> qa_replan_task_id
TaskUpdate({ taskId: qa_replan_task_id, addBlockedBy: [qa_plan_review_task_id] })

TaskCreate({
  subject: "CC10X plan-gap-reviewer: Fresh review of the revised sanity checklist",
  description: "wf:{workflow_uuid}\nkind:agent\norigin:router\nphase:qa-plan-review-2\nplan:.cc10x/qa/{workflow_uuid}/test-plan.md\nscope:N/A\nreason:Anti-anchoring review of the amended sanity checklist (pass 2)\n\nOnly run if qa-re-plan produced revised artifacts after pass 1 findings. Read ${CLAUDE_PLUGIN_ROOT}/skills/qa-strategy/SKILL.md first, in particular its sanity tier section. Apply the same lens as pass 1, and additionally judge the AMENDMENT ITSELF: does every corrected fact now read consistently across the checklist and the feature map, or does some section still state the retracted position as current? Does the Totals arithmetic reflect the new row count, and does every row the amendment added carry an observation point, a fence tag and, where it changes state, a restore entry? A half-propagated correction is the specific failure this pass exists to catch.\n\nScope fence: {qa.scope_fence}\n\nDenied reads: {quarantine}\n\n## Grants\n{one line per qa.negotiation.grants entry: name: granted|denied|ask}\nPlan within these grants; they bound what the harness builder may do. A plan that needs a grant marked denied or ask is an open decision: the planner returns STATUS: NEEDS_CLARIFICATION naming the grant in USER_INPUT_NEEDED; the reviewer records it as a FINDING. Neither asks the user.",
  activeForm: "Fresh-reviewing revised sanity checklist"
}) -> qa_plan_review_pass2_task_id
TaskUpdate({ taskId: qa_plan_review_pass2_task_id, addBlockedBy: [qa_replan_task_id] })
```

#### Review, sweep and the approval gate

The review shape is the bounded shape of the plan review section of `qa-workflow.md`, by pointer: one pass by default and a second only when pass 1 returns `FINDINGS`; maximum 2 fresh passes; a plan-phase-only stop makes pass 2 mandatory. **Pass 1 returns `PASS`**: prune `qa-re-plan` and `qa-plan-review-2` as that section says. A blocker naming a deleted task is a dependency the task system cannot resolve, so the execute task's blockers change with the prune. `qa_execute_task_id` is created blocked on `[qa_plan_review_task_id, qa_replan_task_id, qa_plan_review_pass2_task_id]`; after a pass-1 `PASS` prune it is left blocked on `[qa_plan_review_task_id]` alone, and on `FINDINGS` it stays blocked on all three.

**The amendment sweep gate applies** with the artifacts `feature-map.md` and `test-plan.md` (there is no `env-plan.md`). Before `qa-plan-review-2` is dispatched, the `qa-re-plan` report MUST carry `AMENDED_FILES`, `STALE_SWEEP` and `RECONCILIATION_RERUN`, where `RECONCILIATION_RERUN` restates the template's `## Totals` arithmetic after the amendment. If any of the three is missing or empty the gate fails closed: do not create the pass-2 task, and send `qa-re-plan` back until the sweep is supplied.

**Test-plan approval gate — `pending_gate="qa_test_plan_approval"`.** When the last review pass returns `PASS` (pass 1, or pass 2 after an amendment) and `qa.negotiation.test_plan_approval` is `wait`: present the checklist ON SCREEN (the fence, every check with its observation point, the DB and log observation points, the restore section and the total with its arithmetic), set `pending_gate="qa_test_plan_approval"`, raise exactly one `AskUserQuestion`, and halt. Do not unblock `qa_execute_task_id` until the answer is recorded (`test_plan_approved` in the event log, `pending_gate` cleared). When the policy is `run`, append `test_plan_approval_skipped` and continue. Either event carries `checklist_total`: the `Checks total` from the approved checklist's `## Totals` section, which is the row count. The executor's `SCENARIOS_TOTAL` must equal it for a PASS. **`checklist_total` fails closed.** At dispatch the router recounts the `## Checks` rows of `test-plan.md` and compares the count to the recorded `checklist_total`; if the recorded value is missing, not an integer, 0 or unequal to the recount, the router refuses to dispatch `qa-execute` and says why in its own message. Without this a lost or zero total leaves the executor's PASS gate unconstrained. A checklist the user never looked at is not an approved checklist.

#### Execute

The router MUST set `phase_cursor="qa-execute"` after the approval gate clears (or `test_plan_approval_skipped` is appended) and BEFORE dispatching `qa-execute`: sanity has no `qa-preflight`, so nothing else moves the cursor off the bare `qa` value, which is a planning phase under Rule 1 of `qa-workflow.md`, and a resumed session would read the executor phase as planning.

Before the dispatch, record for each repository inside the fence the output of `git status --porcelain`, the `git rev-parse HEAD` and a content fingerprint: a hash of `git diff HEAD` plus a hash of the content of every untracked file outside `.cc10x/` (`git ls-files -o --exclude-standard -z -- . ':!.cc10x' | xargs -0 -r shasum`, the names alone cannot see a second edit to an untracked file). Store all three per repository in the workflow artifact as a durable baseline, so a compaction or resume between dispatch and return still has it; the porcelain output alone cannot see a second edit to a file that was already dirty, the fingerprint can. **Never overwrite an existing baseline for this workflow:** a re-dispatch or a resume keeps it, because re-recording would launder a crashed earlier attempt's writes into the baseline; it is re-recorded only after the user has adjudicated the stray writes a returned compare reported, and a leak re-dispatch is never that adjudication (it keeps the baseline and the first run's `OUT_OF_RUN_WRITES`, as the return rule below says). Run the fingerprint pipeline under `set -o pipefail` (or check the `git ls-files` exit status): a failed listing is the compare-could-not-run gap below, never an empty fingerprint. After the executor returns, record the same three again and compare. Any difference outside `.cc10x/` is a write the executor never declared: add it to `OUT_OF_RUN_WRITES`, force `STATUS: FAIL`, and report it in the router's own message. The executor's own `OUT_OF_RUN_WRITES` (an MCP write tool call outside a checklist step, any write outside `.cc10x/qa/{workflow_uuid}/`) is merged into the same list; non-empty forces FAIL. **A status the router forces is written down:** it rewrites the persisted `STATUS` in `results.qa_executor` and notes the override and its reason in `report.md`, so the artifact and the report never disagree with the verdict the user was given. If the compare could not run because a git command fails or a fenced directory is not a git repository, add a `COVERAGE_GAPS` entry naming that, which forbids PASS and forces `STATUS: BLOCKED` (`missing-input`): an unchecked compare is not a clean one. **A status the router forces only raises severity** (BLOCKED to FAIL), never lowers it: a compare gap on an executor `FAIL` leaves the `FAIL` as it is, and the gap is added to `COVERAGE_GAPS` alongside it. A fence with no repository in it (a remote environment only) has nothing to compare: record the compare as "N/A (no repository in the fence)", which is not a gap and does not forbid PASS. Gitignored files are outside this check's reach; the report names that as a known limit rather than implying the compare covers them.

Lay the report shape down before the executor runs, as the standard route does:

```text
Bash(command="cp \"${CLAUDE_PLUGIN_ROOT}/templates/qa-report.template.md\" .cc10x/qa/{workflow_uuid}/report.md")
```

```text
TaskCreate({
  subject: "CC10X qa-sanity-executor: Run the sanity checklist and report",
  description: "wf:{workflow_uuid}\nkind:agent\norigin:router\nphase:qa-execute\nplan:.cc10x/qa/{workflow_uuid}/test-plan.md\nscope:N/A\nreason:Run the approved sanity checklist and produce the report\n\nChecklist total: {checklist_total} (recounted by the router against test-plan.md Checks rows before this dispatch)\nState ledger: .cc10x/qa/{workflow_uuid}/runs/state-ledger.md\n\nRun the readiness check first: the named environment and every tool the checklist needs must be reachable (load deferred tools through ToolSearch), otherwise return STATUS: BLOCKED with failure class missing-input. Read the state ledger at .cc10x/qa/{workflow_uuid}/runs/state-ledger.md first if it exists: its recorded start values are authoritative on a re-dispatch or a resume. Then record the STATE_LEDGER start values in that file before the first change, execute every in-fence check in the checklist, observe at the UI, DB and log points each row names (database access read-only), capture expected/actual/exit-code evidence per check, restore every state you changed and read each one back against its start value (on every exit path, including a readiness BLOCKED, a grant gate and an environment-blocked check, restore and read back first), never read a credential file or print a secret, query the database with SELECT only, and write .cc10x/qa/{workflow_uuid}/report.md, which has been seeded from templates/qa-report.template.md: fill that shape and keep every heading, including the ones whose answer is None. Write nothing else: no harness, no test code, no product code, nothing outside .cc10x/qa/{workflow_uuid}/. Any such write, and any state that does not read back equal to its start value, makes the run a FAIL. A check outside the fence is not executed; report it in COVERAGE_GAPS. Emit BUG_CANDIDATES for defect-class failures only, each with siblings_swept and a measured_on you measured yourself at report time. Classify every failing check with failure_class (missing-input | wrong-guess | defect). Do NOT edit test code or product code to make a run pass.\n\nScope fence: {qa.scope_fence}\n\nDenied reads: {quarantine}\n\n## Grants\n{one line per qa.negotiation.grants entry: name: granted|denied|ask}\nDo NOT ask the user anything — act within the grants; outside them return STATUS: BLOCKED, NEXT_ACTION: \"gate\", GRANT_NEEDED naming the grant, and stop.",
  activeForm: "Running sanity checklist"
}) -> qa_execute_task_id
TaskUpdate({ taskId: qa_execute_task_id, addBlockedBy: [qa_plan_review_task_id, qa_replan_task_id, qa_plan_review_pass2_task_id] })
```

The sanity executor reuses `results.qa_executor` and `evidence.qa_executor` for its return; no new artifact slot exists. **On `qa-sanity-executor` return, write its `BUG_CANDIDATES` verbatim into the workflow artifact at `qa.bug_candidates` and append a `bug_candidates_recorded` event, before any DEBUG offer**, exactly as the executor-return rule of the bug handoff in `qa-workflow.md` says; the user may decline now and want the bugs tomorrow, and a candidate that only ever existed in conversation is lost at compaction. **Leaks are surfaced first.** When `LEAKED_RESOURCES` is non-empty, or `TEARDOWN_STATUS` is `leaked` or `not_run`, the router's own message to the user names each entry with its start value and its current value (from the ledger file; when the ledger is unreadable, the message says the start and current values are unavailable and names the ledger path instead of guessing them), whether or not any bug candidate exists, before any DEBUG offer; a leak the user never heard about is a state change nobody owns. After a leak the router offers a re-dispatch of the SAME workflow (the Resume rule below), so the executor finishes the restore against the ledger's authoritative start values. The re-dispatch reopens this workflow's `qa-execute` task and keeps the baseline and the first run's `OUT_OF_RUN_WRITES`: a FAIL that carries stray writes stays a FAIL until the user adjudicates those writes, and only a restore-only leak (empty `OUT_OF_RUN_WRITES`) can clear to PASS on re-dispatch; a fresh sanity run is offered only after the named entries are restored, because a fresh run gets a new ledger and would baseline the leaked value as its start. When the return carries a non-empty `GRANT_NEEDED` alongside a leak (a gate-with-leak FAIL), the same message names each `GRANT_NEEDED` entry and offers that same-workflow re-dispatch once the grant is given; a gate carrying only `OUT_OF_RUN_WRITES` (no leak) is likewise a `FAIL` with `NEXT_ACTION: "complete"`, the `GRANT_NEEDED` alongside and never `gate`, and the same message names the stray writes. The router offers DEBUG from `qa.bug_candidates` whenever `BUG_CANDIDATES` is non-empty, on FAIL or BLOCKED alike, in its own message and never automatically, under the same restraint as that handoff.

**Memory.** The topology write is skipped by the null rule stated above. Router-inline, never an agent.

```text
TaskCreate({
  subject: "CC10X Memory Update: Persist sanity QA learnings",
  description: "wf:{workflow_uuid}\nkind:memory\norigin:router\nphase:memory-finalize\nplan:N/A\nscope:N/A\nreason:Persist captured Memory Notes\n\nROUTER ONLY: execute inline. Read the workflow artifact and THIS task description payload, persist to .cc10x/*.md, then remove the matching [cc10x-internal] memory_task_id line from activeContext.md ## References. Before the write, set phase_cursor=memory-finalize and append memory_finalized to status_history in the workflow artifact (SKILL.md section 12 step 3): the terminal phase is what marks the workflow finished for resume. Never spawn Agent() for this task.",
  activeForm: "Persisting sanity QA learnings"
}) -> memory_task_id
TaskUpdate({ taskId: memory_task_id, addBlockedBy: [qa_execute_task_id] })
```

#### Omissions in the sanity graph

The standard graph has nodes this graph deliberately drops. Dropping each is argued here, against the comparand and with what catches the loss instead, so the next editor does not re-add one for want of a reason or widen the cut. The sibling to measure against is `build_scope=trivial`, not PLAN, for the same reason the probe block in `qa-workflow.md` gives: PLAN mandates its full review DAG for every saved plan, so measured against PLAN every reduced graph is simply a violation, whereas a trivial BUILD drops the separate reviewer and folds the review into the verifier.

- **No `qa-preflight`.** Its job is to measure whether the environment can run what the harness will build. Sanity builds nothing, and the executor's readiness check runs first and is the cheapest test of the founding assumption that the named environment and tools exist. A failure there is `STATUS: BLOCKED` with failure class `missing-input`, never a PASS and never a product verdict.
- **No harness build (`qa-build`).** There is nothing to build: the session's own tools drive the run. What replaces review of harness code is the no-test-code law with its automatic FAIL: any write of test or product code makes the run a FAIL.
- **No `qa-review` and no `qa-hunt`.** They review and hunt harness code that does not exist. What catches the loss instead: the plan review pass over the checklist, the approval gate where the user reads it, and the executor's evidence protocol (a check without expected and actual evidence did not pass, and every changed state is read back against its `STATE_LEDGER` start value).
- **No `env-plan.md`.** The environment is the existing one the user named. The checklist's `## Scope fence` and `## Restore` sections name it and say what must be put back, which is all a lean run needs.
- **No regression run (`re-qa-execute`).** No harness exists to re-run. This is the real cost of the scope, named plainly: a sanity run is not repeatable by `re-qa-execute`; a fresh sanity run is.

#### Resume and refusal rules

- **Resume.** On resume read `qa.qa_scope`; when it is `sanity`, read this file again and re-render `Scope fence: {qa.scope_fence}` from the artifact, never from a stored task description. The state ledger at .cc10x/qa/{workflow_uuid}/runs/state-ledger.md survives the resume: a re-dispatched executor reads it first, so start values recorded before the interruption stay authoritative and a half-finished restore is finished, not re-measured. The cursor rule above holds on a resumed run: if the approval gate has already cleared and the executor has not returned, `phase_cursor` is `qa-execute`.
- **`re-qa-execute` is refused for a sanity source.** A request to run the regression phase against a workflow whose `qa.qa_scope` is `sanity` is declined: say there is no harness to re-run and offer a fresh sanity run instead. The DEBUG loop-closing offer follows the same rule: for a sanity source it offers a fresh sanity run, never `re-qa-execute`.
- **No escalation.** A sanity workflow never becomes `standard` or `probe`; a user who wants the harness starts a new QA workflow with a different scope.
- **No remediation path.** A sanity run has no harness builder and no harness reviewer, so a FAIL ends in the report plus the advisory DEBUG offer above; there is no harness remediation, and the only re-dispatch is the same-workflow restore re-dispatch after a leak.
- **Phases that never exist for sanity:** `qa-preflight`, `qa-build`, `qa-review`, `qa-hunt`, `re-qa-build` and `re-qa-execute`.
