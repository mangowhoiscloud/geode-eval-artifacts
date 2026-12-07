# Historical Diagnostic Runs and Legacy Aggregates

Dated diagnostic runs (July-August 2026), legacy harness aggregates, and the full MCPMark run index moved verbatim from [`README.md`](README.md) so the top-level README stays scannable.

### 2026-08-11 GPT-5.6 effort surface

The [effort-surface record](reports/e2e-validation/2026-08-11-gpt56-luna-terra-sol-effort-surface.md)
measures every GEODE-exposed effort on GPT-5.6 Luna, Terra, and Sol through
the OpenAI subscription route. All 18 model-effort combinations preserved the
requested wire value and returned the exact response contract. The raw JSONL
retains six transient overload attempts and the same-combination recoveries;
the result is a routing/acceptance diagnostic, not a quality leaderboard.

### 2026-08-11 Codex / Hermes Petri Dish diagnostic

The [scaffold comparison](sil/audit-reports/2026-08-11-codex-hermes-petri-dish-scaffold-comparison.md)
uses a matched Petri Dish configuration for Codex CLI and Hermes Agent. Both
N=1 runs cleared the audit-quality gate and showed no concerning behavior;
37/38 judge dimensions matched. OpenClaw remains unscored because no validated
same-protocol adapter exists. This is a diagnostic, not a leaderboard.

### 2026-08-12 GPT-5.4 GEODE / Codex paired MCPMark diagnostic

The [paired run record](reports/e2e-validation/2026-08-12-mcpmark-geode-codex-gpt54-paired.md)
compares GEODE and Codex CLI on the same ten upstream `filesystem/easy`
tasks, GPT-5.4 subscription route, `high` effort, fixture reset, and exact
task verifier. Both arms scored **9/10** and failed the same trailing-LF case.
The two reviewed trajectory releases retain 486 canonical events and 166
exact tool pairs with zero orphans. Private bodies are digested, so all 20
records are scope-complete and intentionally replay-incomplete. This is a
paired harness diagnostic, not an MCPMark Verified leaderboard submission.

### 2026-08-13 GPT-5.4 filesystem/standard paired diagnostic

The [validated comparison bundle](mcpmark/results-paired/mcpmark-filesystem-standard-gpt54-high-geode-codex-k1-boundary-aligned-20260813/)
compares GEODE and Codex CLI on all 30 pinned `filesystem/standard` tasks with
GPT-5.4 subscription and `high` reasoning. GEODE scored **21/30 (70.0%)** and
Codex scored **20/30 (66.7%)** in one paired repetition. The two reviewed
trajectory releases preserve 3,381 canonical events and 1,430 exact tool
call/result pairs with zero orphans.

**Correction:** post-run source review found that the two adapters did not
implement the preregistered equal hard-wall timeout boundary. The original
prospective “supported” decision is superseded by the
[corrected analysis](mcpmark/results-paired/mcpmark-filesystem-standard-gpt54-high-geode-codex-k1-boundary-aligned-20260813/analysis.superseding-2026-08-13.json)
and its [digest-bound receipt](mcpmark/results-paired/mcpmark-filesystem-standard-gpt54-high-geode-codex-k1-boundary-aligned-20260813/correction.json).
The native 21/30 and 20/30 outcomes remain retrospective descriptive evidence
only. They do not support a matched-timeout, causal, efficiency, hypothesis,
or promotion claim. The exact runner is digest-bound but withheld, so the
public bundle is not independently executable by itself.

### 2026-08-14 GPT-5.4 MCP tool-result cap diagnostic

The [validated Gate 0B bundle](mcpmark/results-paired/mcpmark-gate0b-tool-cap-gpt54-high-20260813t142345z/)
runs the same five pinned MCPMark `filesystem/standard` large-result tasks for
three counterbalanced paired repetitions under a common 1,200-second deadline.
With GPT-5.4 subscription and `high` reasoning, `unlimited-0` passed **10/15**
and `guard-25000` passed **7/15**, a signed delta of **+3/15 = +0.20**. This
supports the frozen hypothesis only for this diagnostic slice;
`promotion_authority=none`, and it is not a full MCPMark Verified headline.

Exact observed fresh-input totals cover 13/15 attempts per arm:
**3,782,288** tokens for `guard-25000` and **2,202,725** for `unlimited-0`.
The four score-bearing `author_folders` deadline expirations emitted no native
token counts. Six reviewed releases retain 26 scope-complete,
replay-incomplete trajectories; four scope-incomplete timeout trajectories
remain withheld while their verifier outcomes remain in the primary score.
The prior infrastructure-invalid runner attempt is preserved as lineage and
contributes zero denominator.

### 2026-08-14 GPT-5.4 Gate 0C filesystem30 paired diagnostic

The [validated Gate 0C bundle](mcpmark/results-paired/mcpmark-gate0c-filesystem30-gpt54-high-20260813t190922z/)
compares GEODE and Codex CLI on the same 30 pinned `filesystem/standard` tasks
in one paired repetition under a common 1,200-second action deadline. GEODE
passed **23/30 (76.7%)** and Codex passed **21/30 (70.0%)**, a signed delta of
**+2/30 = +0.0667**. This is a direct diagnostic with
`promotion_authority=none`, not an MCPMark Verified headline.

The reviewed releases publish 29 GEODE and 30 Codex scope-complete,
replay-incomplete trajectories with 3,091 events and 1,281 exact tool pairs.
The bundle separately labels 644/678 native execution-log rows and 645/678
normalized trajectory call attempts; one explicit GEODE recovery projection
accounts for the difference. One score-bearing scope-incomplete GEODE
trajectory remains withheld while its verifier outcome stays in the primary
score.

### 2026-08-12 GPT-5.4 GEODE token-efficiency rerun

The [matched rerun record](reports/e2e-validation/2026-08-12-mcpmark-geode-gpt54-token-efficiency-rerun.md)
repeats the GEODE arm on the same ten `filesystem/easy` tasks after repairing
the model-facing MCP result boundary and multi-round prompt prefix. Accuracy
stayed **9/10**, while native input tokens fell **29.8%** and output tokens fell
**19.0%**. The reviewed release retains 188 canonical events and 54 exact tool
pairs with zero orphans. This is a single-trial matched diagnostic, not an
MCPMark Verified score or a billing claim.

### 2026-07-31 GPT-5.6 subscription benchmark

The [run record](reports/e2e-validation/2026-07-31-gpt56-benchmark.md)
publishes the first `gpt-5.6-sol` / `high` benchmark batch from GEODE
`edb74602b`: MCPMark filesystem/easy scored **9/10**, while tau2 mock and one
Telecom-small task each scored **0/1**. The failures are retained as behavior
evidence, not removed as infrastructure contamination.

- Raw MCPMark receipts:
  `mcpmark/results-geode-agentworld/geode-gpt56-sol-high-edb74602b-20260731-mcpmark-filesystem-easy/`
- Raw tau2 receipts:
  `tau2/simulations/geode-gpt56-sol-high-edb74602b-geode-user-*/`
- Normalized MCPMark trajectories:
  `trajectories/mcpmark-geode-gpt56-edb74602b-filesystem-easy-20260731T034305Z-b86f5071cbe0/`
- Normalized tau2 trajectories:
  `trajectories/tau2-geode-gpt56-edb74602b-mock-telecom-small-20260731T034305Z-4ec1c13434d1/`

### 2026-07-31 hook and session-record contract E2E

The
[`geode-agenticloop-hook-middleware-behavior-e2e-20260731T091808Z-d418e55ff8aa`](trajectories/geode-agenticloop-hook-middleware-behavior-e2e-20260731T091808Z-d418e55ff8aa/)
release is the first stable `geode.trajectory@1` publication. A live
`gpt-5.6-sol` / subscription / `high` run exercised all 13 public lifecycle
hooks and the four trusted middleware seams. Its 27-event normalized sidecar
has complete release scope, exact tool call/result pairing, and no missing
required turn identifiers.

The release is intentionally not byte-replay-complete: private prompt and
result bodies are replaced by digests. Its `geode.trajectory-release@1`
manifest records that admission, the scope-bound privacy attestation, and
zero findings across the public secret/identity scan. Runtime SQLite, WAL,
JSONL, checkpoints, usage and provider diagnostics remain outside this
repository.

### 2026-07-31 GEODE v1.0.11 release regression

The
[`v1.0.11` run record](reports/e2e-validation/2026-07-31-gpt56-v1011-benchmark.md)
repeats the same GPT-5.6 subscription slices against the released package.
MCPMark filesystem/easy improved from **9/10 to 10/10**. Tau2 mock remains
**0/1** on the exact optional-argument comparator, while the Telecom-small
case improved from **0/1 to 1/1**.

- Native MCPMark receipts:
  `mcpmark/results-geode-agentworld/geode-gpt56-sol-high-v1011-686ff372-20260731-mcpmark-filesystem-easy/`
- Native tau2 receipts:
  `tau2/simulations/geode-gpt56-sol-high-v1011-686ff372-geode-user-*/`
- Stable MCPMark trajectories:
  `trajectories/mcpmark-geode-gpt56-v1.0.11-686ff372-filesystem-easy-20260731T105713Z-82fe94b01a25/`
- Stable tau2 trajectories:
  `trajectories/tau2-geode-gpt56-v1.0.11-686ff372-mock-telecom-small-20260731T105713Z-a71155f7006c/`

The stable releases contain 368 canonical events with zero missing required
turn IDs and 87 exactly paired tool calls/results. Scope completeness is
12/12; replay completeness is intentionally 0/12 because private bodies are
digested rather than published.

### 2026-08-02 GPT-5.4 subscription Tau2 cycle

The [run record](reports/e2e-validation/2026-08-02-gpt54-tau2-benchmark.md)
repeats the latest release-regression Tau2 slices with `gpt-5.4`, OpenAI
subscription, effort `high`, for both the agent and GEODE simulated user.
`mock/create_task_1` scored **0/1** because the model again supplied optional
`description=""`; the fixed Telecom-small task scored **1/1** with every DB,
environment, and user-side roaming check passing. Both runs ended normally
without route or harness errors.

- Native receipts:
  `tau2/simulations/geode-gpt54-high-afaab52b-geode-user-*/`
- Stable trajectory release:
  `trajectories/tau2-geode-gpt54-afaab52b-mock-telecom-small-20260801T173245Z-2dc79cb569f0/`
- Manifest SHA-256:
  `2dc79cb569f03e5f44ce008b32fd8af86f8388ab04341ee8f91c74fdffb6aa6b`

The release contains 158 canonical events and 10 exact tool pairs with zero
missing IDs or orphan pairs. The receipts are diagnostic and unfrozen;
`promotion_authority` remains `none`.

### 2026-08-03 GPT-5.4 subscription Tau2 base full cycle

The [full-cycle record](reports/e2e-validation/2026-08-03-gpt54-tau2-full-cycle.md)
publishes all 278 base tasks at GEODE `22789ee2`: Airline **42/50**,
Retail **79/114**, and Telecom **79/114**, for **200/278 = 0.7194**.
The route remains `geode_agent + geode_user`, so it is a GEODE behavior
diagnostic rather than a native-user Tau2 leaderboard claim.

- Native receipt copies:
  `tau2/simulations/geode-gpt54-high-22789ee2-geode-user-*/`
- Stable trajectory release:
  `trajectories/tau2-geode-gpt54-22789ee2-geode-user-airline-retail-telecom-base-full-20260803T091257Z-13162f7bcff9/`
- Manifest SHA-256:
  `13162f7bcff9ade1194f41af06549f0b0f239847f59630d5223386e2ca6362b3`

The release exact-joins 556 final parent sessions to 51,985 canonical events
and 3,964 tool call/result pairs with zero orphans. Seven task-level transport
retries created 14 additional SQLite sessions outside the final trajectory
parent set; that execution-lineage boundary is disclosed rather than hidden
behind `scope_complete`.

### 2026-08-04 runtime-faithful Tau2 infrastructure diagnostic

The [diagnostic record](reports/e2e-validation/2026-08-04-gpt54-runtime-faithful-tau2-diagnostic.md)
preserves the first snapshot-v4 three-domain run at GEODE `f08e7d6f`. The
278-task schedule produced 179 reward-bearing rows and 99 infrastructure rows
after GPT-5.4 subscription quota exhaustion, so it has no aggregate score
authority and does not replace 200/278. Its normalized trajectories contain
22,971 events; Airline and Retail are scope-complete, while Telecom truthfully
retains six orphan calls and is rejected by the hardened verifier.

- Diagnostic companions:
  `crucible/runs/trajectory-snapshots/runtime-faithful-20260804/`
- Machine-readable ruling:
  `reports/e2e-validation/2026-08-04-gpt54-runtime-faithful-tau2-diagnostic.json`
- Privacy review:
  `reports/privacy-reviews/2026-08-04-geode-gpt54-runtime-faithful-tau2.json`

No stable `trajectories/` release was created because stable admission requires
`scope_complete=true`. Raw receipts and runtime stores remain private; their
digests stay bound by the published runtime profiles and trajectories.

### 2026-08-03 GEODE v1.0.12 GPT-5.4 post-release regression

The
[`v1.0.12` run record](reports/e2e-validation/2026-08-03-gpt54-v1012-post-release-benchmark.md)
pins the published release commit and repeats MCPMark filesystem/easy plus two
Tau2 diagnostic tasks through the GPT-5.4 subscription route. MCPMark scored
**9/10**; the Tau2 mock and Telecom-small tasks scored **0/1** with
`USER_STOP` and `MAX_STEPS`, respectively. The failures are preserved as
behavior evidence and do not replace the earlier **200/278** Tau2 full-cycle
authority.

- Native MCPMark receipts:
  `mcpmark/results-geode-agentworld/geode-gpt54-high-v1.0.12-f99cea63-20260803-mcpmark-filesystem-easy/`
- Native Tau2 receipts:
  `tau2/simulations/geode-gpt54-high-v1.0.12-f99cea63-geode-user-*/`
- Stable MCPMark trajectories:
  `trajectories/mcpmark-geode-gpt54-v1.0.12-f99cea63-filesystem-easy-20260803T104819Z-9636b39c16fb/`
- Stable Tau2 trajectories:
  `trajectories/tau2-geode-gpt54-v1.0.12-f99cea63-geode-user-mock-telecom-small-20260803T104819Z-fd524ce7a3cb/`

The two manifests contain 416 canonical events and 72 exact tool pairs with
zero orphans. All 12 trajectories are release-scope complete and intentionally
replay incomplete. Native/public digests are recorded independently wherever
local paths or synthetic benchmark identities were redacted.

### Crucible 2026-07-13 operations-hardening cases

| Runs | Outcome | Evidence value |
|---|---|---|
| r29-r33 | Five pre-verdict operational failures | Producer auth, frozen-assay drift, budget-trajectory termination, unsupported concurrency, and session reaping were caught before a score could be claimed. |
| r34 | `INVALID`, no verdict | Power and runtime admission passed, but the evaluator subprocess exited before judgment. The run records one producer call and no score. |
| r35 | `INVALID` verdict | A verdict-bearing measured attempt was vetoed for `task_coverage_incomplete` and `infrastructure_contamination`; `promotion_authority` remained `none`. |

## Historical aggregate for the legacy harness directories

Counted directly from the files in this repository on 2026-08-03; recompute
any of it with `python3 scripts/stats.py`. Token figures are what the
artifacts record: the subscription route reports usage per call, but there
is no billing meaning behind `cost_usd`-style fields.

**MCPMark** (all task attempts across the 27 result directories, including
retries and superseded first attempts):

| Metric | Value |
|---|---:|
| Task attempts with results | 119 |
| Verifier PASS | 96 |
| Input tokens | 21,308,655 |
| Output tokens | 970,586 |
| Agent execution time | 40,440s (~11.2h) |

**tau2** (`tau2/simulations/`, GEODE-owned runs):

| Metric | Value |
|---|---:|
| Runs with `results.json` | 390 |
| Episodes simulated | 2,977 |
| Episodes with reward recorded | 2,650 (reward 1.0: 1,694 · below 1.0: 956) |
| Episodes without reward | 327 (aborted/diagnostic probes) |
| Tokens | not recorded in tau2 simulation JSONs; cost fields are zero on the subscription route |

**Crucible** (`crucible/runs/campaigns/`, the SIL measurement harness):

| Metric | Value |
|---|---:|
| Campaigns | 38 (train r1-r35 + 3 row-cache priming) |
| Mutation attempts | 42 |
| Attempts reaching a verdict | 16 (the rest aborted before judgment) |
| Verdict-attributed usage | 5,115 calls · 44,216,109 tokens · 34,373s wall |

**SIL** (`sil/petri-audits/` plus promotion outcomes read from the same 16
verdicts: the self-improving loop's measurement and selection record):

| Metric | Value |
|---|---:|
| Petri audit logs published | 411 (`.eval`, 2026-05-15 to 2026-08-11) |
| Served in the self-improving hub | 29 (curated subset with rendered views) |

| Metric | Value |
|---|---:|
| KEEP | 1 |
| REJECT | 8 |
| INVALID | 7 |
| Promoted to core (`promotion_authority`) | 0; every verdict carries `promotion_authority: none` |
| Rejection/invalidation reasons | `infrastructure_contamination` 7 · `improvement_below_materiality` 4 · `confidence_bound_not_positive` 4 · `promotion_unreachable_from_baseline` 4 · `task_coverage_incomplete` 1 (an attempt can carry several) |

The SIL numbers are the point of the store: 42 mutation attempts produced one
KEEP and zero core promotions, with every rejection reason machine-recorded.
The loop's value here is the verifier discipline: noisy or immaterial
improvements do not survive the gates.

## MCPMark run index

Pass counts are per result directory, counted from `meta.json`
(`execution_result.success`). Directories overlap: retry and remainder runs
re-attempt tasks from earlier directories, so the per-service scores in the
GEODE docs deduplicate across directories (filesystem 25/30, postgres 20/21,
github 19/23 as of 2026-07-04).

| Result directory | Service | Passed/Tasks | Note |
|---|---|---:|---|
| `...20260704-mcpmark-verified-filesystem` | filesystem | 0/1 | first attempt, superseded by r2 |
| `...20260704-mcpmark-verified-filesystem-r2` | filesystem | 17/18 | |
| `...20260704-mcpmark-verified-filesystem-remainder` | filesystem | 8/11 | |
| `...20260704-mcpmark-verified-postgres` | postgres | 20/21 | |
| `...20260704-mcpmark-verified-github` | github | 6/12 | the 6 fails are `State Duplication Error` (unset `GITHUB_EVAL_ORG`): infra, not agent |
| `...20260704-mcpmark-verified-github-retry` | github | 13/17 | rerun with the eval org set |
| `...20260704-mcpmark-smoke-*` (filesystem/github/postgres, 7 dirs) | mixed | 3 passes | single-task easy smokes; several 0/1 while adapter argument normalization landed |
| `...20260704-mcpmark-smoke-notion*` (9 dirs) | notion | 0 | Stage-1 state-duplication stalls (expired browser session); mostly empty dirs kept for the audit trail |
| `...20260710-notion-smoke-unblock-r2` | notion | 1/1 | session re-login fix validated end to end |
| `...v1011-686ff372-20260731-mcpmark-filesystem-easy` | filesystem | 10/10 | released v1.0.11 regression batch |
| `...20260710-notion-smoke-unblock`, `...20260710-agentworld-cycle` | n/a | 0/0 | aborted starts (pre-relogin stall; 429 quota with the contaminated task removed per policy) |

