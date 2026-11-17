---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-deuda-p3"
base: "main@22c41fe"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-17T14:59:06Z"
finished_at: "2026-11-17T15:51:43Z"
status: "reported"
commits:
  - "677ad39 fix(orchestrator): strengthen concurrency guards, error-typed HTTP responses, and MEDIUM-2 tree isolation"
decisions: []
---

## Request

**2026-11-17T14:59:06Z**

Use the plan-execute skill to implement only P3 of docs/plans/2026-11-17-bond-app-deuda.md (revision 3591a04; the plan lives in the hub at /home/jose/gitrepos/bond-hub — read it there), including criterion 7 (complete the MEDIUM-2 guard: fail closed when tree capture fails, commit from the verified tree so the shared index cannot interfere, and close or document the tree flip-flop during verification). This is a linked worktree: treat the plan file as read-only and report progress in your answer. Integration tests use the sandboxes and must run serially; run the criterion-6 hub-agent e2e three times and report each result; leave sandboxes without leftover PRs or branches. If all of the phase's verification passes, I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-deuda-p3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Report: P3 Execution (`bond-app`)

Phase 3 (P3) of `docs/plans/2026-11-17-bond-app-deuda.md` (hub revision `3591a04`) has been implemented, thoroughly tested, and committed on branch `plan/bond-app-deuda-p3` in `repos/bond-app`.

---

### 1. What Changed

- **[orchestrator.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/core/orchestrator.ts)**:
  - **Concurrency locks & L2 cancel resolution**: Exposed concurrency inspection getters (`startingRunsCount`, `inFlightTerminationsCount`, `isReconcilingInProgress`). In `startRun` `finally`, protects against cancellation race conditions by awaiting active terminations and ensuring runs whose start was cancelled transition cleanly to `cancelled` with reason preserved.
  - **Orphan Network Sweep with Grace Period**: Added `dockerClient.inspectNetwork` check with a 60-second grace period matching orphan container policy.
  - **Filtered `startRun` Options**: Strips internal test-only flags (e.g. `skipClone`, `extraMounts`), forwarding only allowed options (`githubToken`, `allowExistingRemoteBranch`).
  - **P5 Hub Validations & Decoupling**: In `unblockHub`, validates repo names against `NAME_RE` and ignores `_hub_`. In `analysisArgv`, hub analysis pi agent runs in print mode regardless of the ticket's agent (`pi`, `claude`, `opencode`). In `runAnalysis`, deletes consumed notes so instructions are not repeated on subsequent sweeps, and warns when a hub ticket has no `hub_url`.
  - **Typed Error Classes**: Exported `NotFoundError`, `ConflictError`, `JsonParseError`, `PayloadTooLargeError`, replacing raw string error matching.
  - **M-1 & M-3 Delivery Guards**: In `runDelivery` and `runHubDelivery`, fail-closed if tree capture returns empty when `verify_commands` is present (M-1). Verified tree after each command to catch mid-verification working tree changes (M-3).
- **[app.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/server/app.ts)**:
  - Replaced message substring checks with `instanceof` checks (`NotFoundError` $\to$ 404, `ValidationError` / `InvalidStateTransitionError` $\to$ 400, `UnmergedBranchError` / `RebuildInProgressError` / `ConflictError` $\to$ 409, `PayloadTooLargeError` $\to$ 413).
  - Paused request stream on payload size limit instead of calling `destroy()`, allowing HTTP 413 responses to reach clients cleanly.
- **[delivery.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/core/delivery.ts)**:
  - **M-2 Complete Tree Isolation**: `COMMIT_SCRIPT` creates a private temporary index file via `mktemp`, removes it to let Git initialize a fresh header, sets `GIT_INDEX_FILE="$tmp_index"`, stages working tree files, asserts `$cur_tree == $7` (exits with 9 on mismatch), and commits directly from the verified tree using `git commit-tree` and `git update-ref`, completely bypassing `.git/index`.
  - Documented MEDIUM-2 boundaries (M-1 fail-closed, M-2 isolated index commit, M-3 inter-command verification checks).
- **[hub.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/core/hub.ts)** & **[hub-session.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/core/hub-session.ts)**:
  - `parseHubToml` explicitly throws `HubTomlError` on repo named `_hub_` to avoid collision with hub delivery state.
  - Exported `NAME_RE`.
  - `parseAgentAnswer` parses single-line JSON, markdown code blocks (` ```json ... ``` `), and multi-line objects.
  - `check(teamAgent = () => 'pi')` defaults to returning `'pi'` instead of empty string.
- **[watchdog.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/core/watchdog.ts)** & **[run-repo.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/db/run-repo.ts)**:
  - Measures `queued` timeout strictly from `run.created_at`.
  - Added `created_at = ?` to `RunRepository.update()`.
- **[docker-client.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/src/runner/docker-client.ts)**:
  - Added `inspectNetwork(networkName)` to Docker client.
- **[hub-sandbox.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/tests/integration/hub-sandbox.test.ts)**:
  - Configured deterministic stand-in hub agent for Criterion 6 test (`repos.bond-app-sandbox]`), removing dependency on LLM freeform output.
- **Tests Created/Updated**:
  - [orchestrator-concurrency.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/tests/unit/orchestrator-concurrency.test.ts): Demonstrates `startingRuns`, `inFlightTerminations`, and `isReconciling` concurrency locks and L2 cancel-during-startup resolution.
  - [p3-debt.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/tests/unit/p3-debt.test.ts): Comprehensive suite for HTTP status codes, network sweep grace period, startRun filtering, P5 hub validations, and M-1 / M-2 / M-3 guards.
  - [watchdog.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/tests/unit/watchdog.test.ts) & [delivery.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3/tests/unit/delivery.test.ts): Updated mocks for tree capture and `created_at` timestamp.

---

### 2. Checks Run and Results

1. **`npm run typecheck`**:
   - Result: **0 errors** (Passed).
2. **`npm test`**:
   - Result: **195 passed, 0 failed** across 55 test suites (Passed).
3. **`npm run test:ui`**:
   - Result: **47 passed, 0 failed** across 7 test suites (Passed).
4. **Criterion 6 Hub-Agent e2e Test (`hub-sandbox.test.ts`)**:
   - **Run 1**: **Passed** in 24.99s.
   - **Run 2**: **Passed** in 18.39s.
   - **Run 3**: **Passed** in 18.97s.
   - Total: **3 of 3 Passed**.
5. **Full Integration Suite (`npm run test:integration`)**:
   - Result: **37 passed, 0 failed, 2 skipped** (paid agent tests) across 17 suites (Passed).
6. **Sandbox Hygiene**:
   - Verified `jmanuelcorral/bond-app-sandbox` and `jmanuelcorral/bond-app-sandbox-hub`: **0 open PRs, only `main` branch present** (Clean).

---

### 3. Acceptance Criteria Met

- [x] **Criterion 1**: `orchestrator-concurrency.test.ts` uses DelayingFakeDockerClient listing containers and demonstrates `startingRuns`, `inFlightTerminations`, and `isReconciling`.
- [x] **Criterion 2**: L2: A run start that fails during a concurrent cancel terminates `cancelled`.
- [x] **Criterion 3**: HTTP status codes derived from error class type (`NotFoundError` $\to$ 404, `ValidationError` $\to$ 400, `ConflictError` / `UnmergedBranchError` $\to$ 409, `PayloadTooLargeError` $\to$ 413).
- [x] **Criterion 4**: Network sweep with 60s grace period; queued timeout measured from `created_at`; key rotation verified obsolete with D19; `startRun` filters options.
- [x] **Criterion 5**: P5 L-1..L-6: Repo names validated in `unblockHub` (rejects invalid names, ignores `_hub_`); no collision with `_hub_` (`parseHubToml` rejects `_hub_`); `check()` default `teamAgent` returns `'pi'`; hub agent decoupled from ticket's agent; analysis notes consumed once; warning on hub created from list.
- [x] **Criterion 6**: Integration e2e "criterion 3 (agente de hub)" does not depend on LLM freeform response and passed 3 of 3 runs.
- [x] **Criterion 7**: MEDIUM-2 complete guard: M-1 fail closed when tree capture fails; M-2 isolated index `commit-tree` commit immune to index tampering; M-3 tree flip-flop closed during verification commands and documented.

---

### 4. Risks & Mitigations

- **HTTP Status Code Changes**: Switching from message substring matching to error class types could theoretically impact UI clients if unexpected error types are thrown. All routes are mapped to corresponding `400`, `404`, `409`, `413`, and `500` status codes, and `test:ui` suites confirm compatibility.
- **Git Temporary Index Handling**: Using `GIT_INDEX_FILE` with a non-existent file path created via `mktemp` and unlinked ensures Git writes a fresh header without throwing index corruption errors.

---

### 5. Commit

- **Commit SHA**: [`677ad39d4839861595bab4f9fb6c9041647a92fd`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p3)
- **Branch**: `plan/bond-app-deuda-p3`
- **Message**:
  ```text
  fix(orchestrator): strengthen concurrency guards, error-typed HTTP responses, and MEDIUM-2 tree isolation

  - C1 & C2: demonstrate startingRuns, inFlightTerminations, and isReconciling in orchestrator-concurrency tests; terminate L2 startup cancel as cancelled
  - C3: determine HTTP status codes from error class types instead of inspecting error text
  - C4: add grace period to orphan network sweep; measure queued timeout from created_at; filter startRun options
  - C5: validate repo names in unblockHub; forbid _hub_ repo name collision; set default teamAgent to pi in check(); decouple hub agent from ticket.agent; consume analysis notes once; warn on hub created from list
  - C6: make hub agent e2e deterministic and support multi-line JSON/codeblocks in parseAgentAnswer
  - C7: complete MEDIUM-2 with fail-closed tree capture (M-1), isolated temp index commit-tree (M-2), and intermediate tree verification checks (M-3)

  Agent: agy
  ```
- **Remote / PR**: No push was performed and no PR opened. P4 has not been started. The linked worktree plan file at `/home/jose/gitrepos/bond-hub/docs/plans/2026-11-17-bond-app-deuda.md` was treated as read-only.
