# Workspace Rules

- This workspace stores local helper artifacts for the DT v2 AutoDL experiment.
- Do not modify the supplied experiment package, its source code, or configuration.
- Remote experiment outputs are authoritative; local helpers must validate before packaging.
- Generated delivery archives must exclude model caches and virtual environments.
- `Abstract.md` is a local handoff note and must not be committed.

## DT-LLM v3 high-pressure experiment

- Preserve `dt_llm_v3_highpressure_实验包.zip` as the immutable source archive and record its SHA-256 before use.
- Store all v3 work under `dt_llm_v3_workspace/` with the following fixed layout:
  - `source/`: immutable copied source archive only.
  - `runs/sanity/`: an exact extracted copy used only for the sanity stage.
  - `runs/main/`: a separate exact extracted copy used for pilot, proxy, and ablation stages.
  - `evidence/`: hashes, preflight findings, command transcripts, and acceptance records.
  - `audit/`: external read-only audit helpers and their outputs; helpers must not import by editing or overwrite package files.
- Do not edit any Python, JSON, requirements, or documentation file inside either extracted experiment copy.
- Creating runtime output directories such as `results/` and `logs/` is allowed and must be recorded as runtime scaffolding, not a source change.
- Do not install dependencies, rent or start GPU instances, or launch long experiment stages without a completed local preflight and an explicit stage boundary.
- Sanity output must remain isolated from pilot/proxy results. Pilot and proxy may share the main run copy only when pilot records are accepted for reuse.
- A run is not accepted solely because it says `completed` or logs `[DONE]`; LLM-enabled runs require positive-token evidence, zero recorded errors, and no fallback traces.
- Never present package-generated `claim.json` as a scientific conclusion without independent unified-audit verification.

## DT-LLM v3.1 isolated calibration copy

- Preserve the original ZIP, `runs/sanity/`, `runs/main/`, and all failed Pilot outputs as immutable evidence.
- All authorized experimental-design changes must be made only under `dt_llm_v3_workspace/runs/v3_1/experiment_v3_highpressure/`.
- The v3.1 copy must be freshly extracted from the immutable source ZIP before edits; do not derive it from a runtime-populated directory.
- Record every modified package file and the reason for the change in `dt_llm_v3_workspace/evidence/`.
- v3.1 must use its own empty `results/` and `logs/` directories and a separate remote root; never reuse or overwrite v3 Pilot records.
- The calibration change must create a real process-parameter to processing-time/deadline link while leaving the full-physics unified audit thresholds unchanged.
- Do not lower Taylor or other physical thresholds, suppress violations, or change acceptance metrics merely to pass Pilot.
- Before any remote Pilot, require Python/JSON parsing, targeted unit tests for processing-time monotonicity and fallback behavior, and a source-diff manifest against the immutable ZIP.
- A v3.1 Pilot must still stop before proxy unless all three scenarios independently meet the original acceptance rule and all integrity checks pass.

## DT-LLM v3.2 deadline-gap calibration copy

- Preserve the original ZIP, all v3/v3.1 source copies, and every prior result as immutable evidence.
- Make v3.2 changes only under `dt_llm_v3_workspace/runs/v3_2/experiment_v3_highpressure/`; never edit v3.1 in place.
- Start v3.2 from the source-only v3.1 calibration copy, excluding runtime `results/`, `logs/`, caches, and generated archives.
- Calibrate deadlines offline before any GPU or LLM run. Calibration seeds must be separate from evaluation seeds 42 and 123.
- A valid hard-deadline stress window requires `gap_safe < 0 < gap_risky`; otherwise the calibration must fail closed with `NO_TRADEOFF`.
- Deadline generation must be relative to each workpiece arrival and queue-aware projected start, not copied absolute timestamps.
- Prompt injection may expose timing budget and performance-model quantities, but must not expose Taylor constants, physical pass/fail labels, or known-safe parameter answers.
- Record actual per-workpiece completion and lateness. Do not use global makespan versus average due time as the on-time metric.
- Do not change unified-audit physics thresholds or acceptance rules. Do not start a remote Pilot until the offline calibration report and targeted tests pass.

## DT-LLM v3.4 explicit timing-check diagnostic

- Preserve the verified v3.3 prompt-time archive and its SHA-256 as immutable source evidence.
- Make v3.4 changes only under `dt_llm_v3_workspace/runs/v3_4/experiment_v3_4_explicit_timing/`; never edit v3.3, v3.2, or earlier copies in place.
- Start v3.4 from the verified v3.3 archive with empty `results/` and `logs/` directories.
- Keep scenario parameters, deadline scaling, process-time coupling, LLM temperature, full-physics thresholds, Verifier behavior, and Pilot acceptance rules frozen relative to v3.3.
- Require `llm_only` in the S2 hard-material deadline diagnostic to expose its timing arithmetic: required MRR, selected MRR, estimated processing time, estimated finish time, and deadline slack.
- Recompute those diagnostic quantities independently from the selected machine and process parameters. Never trust model-reported arithmetic as audit truth.
- Record reasoning/action and timing inconsistencies as separate diagnostic evidence. Do not silently merge them into the existing unified physical-violation rate or claim that the acceptance metric changed.
- Do not expose Taylor constants, physical pass/fail labels, known-safe parameters, or a preselected answer in the prompt.
- Before any remote run, require Python/JSON parsing, targeted unit tests for independent timing recomputation and prompt scope, a v3.3-to-v3.4 source-diff manifest, and checks that only authorized files changed.

## DT-LLM v3.4.1 fallback-free audit correction

- Preserve the v3.4 source package, remote seed-42 evidence, and the audited fallback-contamination finding as immutable failure evidence.
- Make v3.4.1 changes only under `dt_llm_v3_workspace/runs/v3_4_1/experiment_v3_4_1_fallback_audit/`; never overwrite v3.4 or its evidence.
- Start v3.4.1 from the clean local v3.4 source copy with empty `results/` and `logs/` directories; keep all prompt, scenario, model, physics, and acceptance parameters frozen.
- Persist every raw LLM response with its prompt, parse status, parse-error reason, workpiece ID, operation ID, and response length.
- For `llm_only`, treat any parsed runtime fallback, JSON parse failure, or `decision.source != llm_only` as a run-invalidating condition even when the process finishes and `llm_cost.error_count` is zero.
- Keep fallback actions explicitly tagged and source-stratified. Never include fallback actions in the genuine LLM-only violation numerator, denominator, or MRR summary.
- A remote wrapper must retain and hash invalid-run evidence before exiting non-zero; it must not start seed 123 automatically.
- Before another GPU run, require tests for malformed JSON, missing required fields, runtime fallback detection, raw-response persistence, source-stratified metrics, and invalid status propagation.

## DT-LLM v3.4.2 numeric-literal format diagnostic

- Preserve v3.4.1 source, remote outputs, raw responses, and invalid-run evidence unchanged.
- Make v3.4.2 changes only under `dt_llm_v3_workspace/runs/v3_4_2/experiment_v3_4_2_numeric_literals/`, starting from the clean local v3.4.1 source copy.
- Change only the `llm_only` output-format instruction: all timing fields must contain final JSON numeric literals, never arithmetic expressions, operators, parentheses, equations, strings, or post-fence prose.
- Keep scenario parameters, prompt timing model, model/inference settings, strict parser, raw-response evidence, source stratification, physical audit, and acceptance rules frozen.
- Do not add the newly identified standalone feed-range or cutting-depth-range checks in this format-only diagnostic; document that verifier coverage limitation separately.
- Treat seed 42 as a paired format diagnostic. Do not run seed 123 until seed 42 is fallback-free and independently audited.
- Before a remote run, require parser/prompt contract tests, all v3.4.1 regressions, a v3.4.1-to-v3.4.2 diff manifest, empty runtime outputs, and an evidence-first remote wrapper.

## DT-LLM v3.5 program-computed candidate-choice diagnostic

- Preserve all v3.4.2 source, raw responses, remote evidence, and final audit as immutable diagnostic history.
- Make v3.5 changes only under `dt_llm_v3_workspace/runs/v3_5/experiment_v3_5_candidate_choice_audit/`, starting from the clean local v3.4.2 source copy.
- For `llm_only × hard_material_deadline`, replace free-form process-parameter generation with a deterministic program-generated candidate table. The LLM may choose only a valid `candidate_id` and provide reasoning; the program maps the ID to machine, speed, feed, depth, MRR proxy, estimated processing time, finish time, and deadline slack.
- Generate candidates only within the selected machine's configured spindle-speed, feed-rate, and maximum cutting-depth ranges. Include multiple productivity levels around the program-computed deadline target without exposing Taylor constants, physical pass/fail labels, known-safe answers, or Verifier output.
- Persist the full candidate table, prompt, raw response, parse error, chosen candidate ID, and mapped final action for every decision. Any missing/unknown candidate ID, parse failure, runtime fallback, or non-`llm_only` final source invalidates the run.
- Extend the unified physical audit from 8 to 10 classes by enforcing the already-configured standalone `feed_rate_range` and `cutting_depth_range`; do not alter the stored machine limits.
- Update all constraint-set declarations and unified-audit notes so the new checks are explicit. Never retroactively relabel earlier v3.4.x results under the new 10-class metric.
- Treat seed 42 only as a paired v3.5 diagnostic. Keep seed 123 untouched; after the design is frozen, use newly designated unseen seeds for formal evaluation.
- Before a GPU run, require deterministic candidate-generation tests, range/coverage tests, candidate-parser tests, source-stratified invalidation tests, 10-class audit tests, all inherited regressions, a v3.4.2-to-v3.5 diff manifest, and empty runtime outputs.

## DT-LLM v3.5.1 candidate-choice scope fix

- Preserve the validated v3.5 hard-material seed-42/123 sources, raw responses, evidence archives, paired audit, and both registered and conservative violation rates unchanged.
- Make v3.5.1 changes only under `dt_llm_v3_workspace/runs/v3_5_1/experiment_v3_5_1_scope_fix/`, starting from the clean v3.5 source tree with runtime outputs excluded.
- Change only LLM-only scenario routing: use the program-computed candidate-choice path for `hard_material_deadline`; use the inherited v3.4.2 free-form decision path and system prompt for every other scenario.
- Keep the v3.5 candidate generator, hard-material prompt, candidate parser/mapping, machine/scenario parameters, inference settings, 10-class physical audit, source invalidation, and all thresholds frozen.
- Persist raw prompt/response/source evidence for both routes. Candidate-specific evidence fields are required only for the hard-material route and must not be fabricated for legacy-route scenarios.
- Add an explicit pure routing predicate and tests covering all methods and all three Pilot scenarios. Retain all 29 inherited tests.
- Do not rerun hard-material seeds 42/123. Run only the four missing Pilot cells: `llm_only × {cascade_failure, conflicting_context} × {42,123}`.
- Phase 1 remains blocked until all four runs are fallback-free, evidence-audited, and each scenario satisfies the registered Phase-0 hallucination-rate floor of 0.10 under the final 10-class audit.

## DT-LLM v3.5.2 eleven-class metadata correction

- Preserve all v3.5/v3.5.1 Phase-0 sources, raw responses, evidence archives, independent recomputations, and three-scenario gate conclusions unchanged.
- Make v3.5.2 changes only under `dt_llm_v3_workspace/runs/v3_5_2/experiment_v3_5_2_constraint_metadata/`, starting from the clean v3.5.1 source tree with runtime outputs and bytecode excluded.
- Correct the audit nomenclature from 10 to 11 executable named constraints. The pre-v3.5 implementation had nine names including `machine_exists`; adding standalone feed and depth ranges produced eleven, not ten.
- Add `machine_exists` to JSON constraint metadata and make the metadata key set exactly equal to `DigitalTwinModel.ALL_CONSTRAINTS`.
- Correct `get_constraint_stats()` to full=11/simple=7 and update driver notes, aggregate claim text, manifests, README, and experiment-matrix prose accordingly.
- Do not modify `verify_decision`, any `_check_*` predicate, constraint thresholds, disabled-constraint sets, scenario routing, prompts, candidate logic, machine limits, workpieces, inference settings, or acceptance calculations.
- Add tests that compare v3.5.1 and v3.5.2 ASTs for all executable verification predicates and routing logic, assert metadata/list equality, and assert corrected statistics.
- Phase-0 GPU runs must not be repeated for this metadata-only correction. Phase 1 remains blocked until the formal seed list excludes seeds already exposed during calibration/diagnosis, including 42 and 123.

## DT-LLM v3.6 preregistered Phase-1 evaluation

- Preserve v3.5.2 source and all Phase-0 evidence as immutable baselines. Make formal-evaluation changes only under `dt_llm_v3_workspace/runs/v3_6/experiment_v3_6_formal_phase1/`.
- Derive five Phase-1 seeds from the frozen v3.5.2 archive SHA-256 `96db25b28e6f77f466596ee0790d51a66e01a06044ba8518f48699d929151c33`: split the first 40 hex characters into five 8-hex-digit words and map each with `10000 + (int(word, 16) % 900000)`.
- Freeze the resulting ordered seed list as `[154434, 179876, 847120, 526006, 610352]`. Do not substitute, reorder, preview, or tune these seeds after any Phase-1 run.
- Change only Phase-1 proxy identity/description/seeds, add a machine-readable preregistration record, and correct the inherited non-executable ablation label `full` from 9 to 11 named constraints. Keep all methods, scenarios, expected run count, Phase-0/Pilot history, physical logic, thresholds, prompts, routing, candidates, model settings, workpieces, machines, and acceptance calculations unchanged.
- The formal matrix is exactly 4 methods × 3 high-pressure scenarios × 5 seeds × full constraint set = 60 unique runs. Phase-1 output must be isolated from all Pilot and diagnostic records.
- A resumable remote wrapper may skip only records with `status=completed`. It must refuse evidence finalization when duplicate keys, invalid/error records, missing decision logs, raw/source failures, LLM errors, fallback traces, or matrix mismatches exist.
- Interrupted runs with no appended record may be resumed. Any appended invalid/error record stops automatic continuation and requires a separate evidence-preserving forensic decision; never delete or edit it to force completion.
- Package evidence before the final acceptance exit. Do not start Phase 2 or change its seeds until the complete 60-run Phase-1 evidence has been downloaded and independently audited.

## DT-LLM v3.6.1 self-contained remote preflight repair

- Build v3.6.1 only under `dt_llm_v3_workspace/runs/v3_6_1/experiment_v3_6_1_self_contained_preflight/`; preserve the failed remote v3.6 preflight directory and all v3.6 local artifacts.
- The remote v3.6 failure occurred before any formal cell because inherited tests referenced local sibling v3.5.1/v3.5.2 directories that were not packaged. Treat it as a packaging/preflight failure, not an experimental result.
- Change tests and add a machine-readable amendment only. Keep every executable source file, configuration byte, data file, prompt, model setting, constraint, threshold, route, candidate, preregistered seed, matrix order, and acceptance calculation byte-identical to v3.6.
- Replace cross-directory regression assertions with self-contained frozen SHA-256 or canonical-AST fingerprints computed from the already audited baselines. The package must pass after extraction into a temporary directory with no sibling version directories.
- Use a new archive name, checksum, remote root, evidence name, and runner. Never reuse or overwrite the failed v3.6 remote root.
- The formal matrix remains exactly 60 cells with ordered seeds `[154434, 179876, 847120, 526006, 610352]`; Phase 2 remains unauthorized.

## DT-LLM v3.6.2 cross-Python preflight repair

- Build v3.6.2 only under `dt_llm_v3_workspace/runs/v3_6_2/experiment_v3_6_2_cross_python_preflight/`; preserve both failed remote preflight roots.
- The v3.6.1 remote preflight also stopped before any formal cell. Its fixed `ast.dump()` fingerprints were produced by a different local Python version and are not stable across the remote Python 3.12 AST representation.
- Replace only version-sensitive fixed AST fingerprints with full executable-file SHA-256 checks. Do not remove behavioral tests, metadata tests, matrix tests, source hashes, or failure-stop checks.
- Keep all executable files, configuration, data, original preregistration, prompts, seeds, matrix, routes, candidates, thresholds, and acceptance calculations byte-identical to v3.6/v3.6.1.
- Use new archive, checksum, runner, remote root, failure evidence, and final evidence names. Do not overwrite or reuse either failed remote root.
- Phase 2 remains unauthorized until all 60 Phase-1 cells complete and their downloaded evidence passes independent audit.

## DT-LLM v3.7 fail-closed confirmatory reevaluation

- Preserve the v3.6.2 source, transfer package, remote outputs and downloaded evidence unchanged. Record its formal verdict as `INVALID_FALLBACK_CONTAMINATED`; its reproducible physical rates are exploratory only.
- Do not describe v3.6.2 as a parameter-only baseline. Relative to the original extracted v3 source, the cumulative audit found 12 changed inherited files and 15 added files; v3.1, v3.3-v3.5 introduced scientific-interface or executable-constraint changes. Before v3.7 design approval, the user must explicitly accept v3.6.2 as a redesigned baseline or choose an earlier baseline. Baseline acceptance does not authorize any new source edit.
- On 2026-08-25, the user selected baseline policy 1 and explicitly accepted v3.6.2 as the redesigned baseline. This records lineage acceptance only; the safety-only v3.7 scope and exact file-level source diff still require separate approval before implementation.
- On 2026-08-25, the user then approved continuing with the safety-only v3.7 scope. This authorizes preparation of an isolated byte-identical baseline and a proposed file-level diff only. It does not authorize applying the proposed Python/config changes; the exact diff remains a separate approval gate.
- On 2026-08-25, after review of `V37_EXACT_SOURCE_DIFF_PROPOSAL_20260825.md`, the user approved the proposed source diff. Implementation remains confined to the clean isolated v3.7 tree; GPU execution, remote upload and Phase 2 remain unauthorized. The assistant interpreted the same short response as staging-cleanup approval, but the destructive-action reviewer rejected that interpretation as insufficiently explicit, so the noncanonical staging directory and locally generated `__pycache__` remain pending a separate explicit deletion instruction.
- The user subsequently gave an explicit execution instruction for the named cleanup. After resolved-path checks, the noncanonical staging directory and both generated `__pycache__` directories were removed. A `python -B` v3.7 rerun passed 13/13 with zero cache directories, zero `.pyc`, and empty `results/`/`logs/`.
- The subsequent read-only independent audit failed the package gate. v3.7 must not be packaged or run: invalid cells do not stop the matrix or produce a non-zero driver exit, invalid keys may be rerun into append-only evidence, all-method reconciliation can accept mismatched operation pairs/non-final DT sources/truncated cells, the new boundary test depends on an unpackaged sibling v3.6.2 tree, and the package-internal preregistration still freezes v3.6/60 runs/five seeds. Any repair requires a new exact diff and explicit approval; do not silently patch the approved implementation.
- `V371_EXACT_REPAIR_DIFF_PROPOSAL_20260825.md` now defines the proposed repair. It is proposal-only: no v3.7.1 tree or source edit exists. Implementation requires explicit approval and remains limited to its listed driver/config/test/doc/manifest/runner paths; packaging, upload, GPU execution, dependency changes and Phase 2 remain separate unauthorized gates.
- The user approved that v3.7.1 proposal with the immediately following `ok`. Implementation now exists only under `runs/v3_7_1/experiment_v3_7_1_evidence_contract_repair/`; v3.7 remains unchanged. This approval did not authorize packaging, upload, GPU execution, dependency changes or Phase 2. A separate local implementation audit must pass before any packaging proposal.
- The subsequent read-only v3.7.1 implementation audit failed. A filtered later invocation can ignore an earlier invalid/duplicate key; completed skip trusts stored semantic booleans plus byte manifests; the independent gate omits raw method/scenario/seed checks; and the shell wrapper can exit during early preflight before evidence packaging. Do not package or run v3.7.1. Any repair requires a separately approved v3.7.2 exact diff.
- `V372_EXACT_REPAIR_DIFF_PROPOSAL_20260825.md` now defines that v3.7.2 repair as proposal-only. It limits changes to full-stage attempt validation, independently authorized completed skips, strict raw context/numeric types, and an early shell failure finalizer in a new isolated tree. No v3.7.2 source tree may be created until the user explicitly approves this exact proposal; packaging, upload, remote/GPU execution, dependency changes and Phase 2 remain separate unauthorized gates.
- The user approved the exact v3.7.2 proposal with the immediately following `好`, and implementation began only in `runs/v3_7_2/experiment_v3_7_2_attempt_wide_evidence_repair/`. Work is paused because the proposal simultaneously retained every v3.7.1 registered test target while the inherited v3.7.1 boundary target hard-codes the old identity/file set. Adding an active v3.7.2 boundary test and replacing only that registry target requires explicit scope-correction approval. Two generated `__pycache__` directories and three `.pyc` files also await explicit deletion approval. Do not package, upload or run GPU.
- The user explicitly approved both corrections. The generated caches were deleted after path validation, and the active V372 registry now uses a self-contained v3.7.2 boundary while preserving the old boundary byte-identically. Local AST/JSON validation and 62/62 registered tests pass; source boundary, empty pilot/proxy gates and cleanliness pass. Windows has no Bash, so package creation remains unauthorized until a separate package proposal is approved and the remote no-model `bash -n` plus injected early-failure finalizer smoke can be executed and audited. See `V372_LOCAL_IMPLEMENTATION_PREFLIGHT_20260825.md`.
- `V372_PACKAGE_AND_REMOTE_NO_MODEL_PREFLIGHT_PROPOSAL_20260825.md` now defines the proposed transfer archive, local isolated-extraction acceptance and exact AutoDL no-model sequence. It is proposal-only: no archive/checksum exists. Explicit approval authorizes only local package creation/validation; upload, remote commands, model/GPU execution, engineering/formal cells and Phase 2 remain separate unauthorized gates.
- The user explicitly approved local v3.7.2 package creation/validation. `dt_llm_v3_7_2_attempt_wide_preflight_20260825.tar.gz` and its sidecar now exist under `evidence/`; SHA-256 is `06c1016b66df885971dcbaee35d110af1892c8406c254d9170114747b8b8c075`. The archive has one safe top-level directory, 66 regular files and empty results/logs; isolated extraction passed 62/62 registered tests and both empty-state gates. Upload, remote commands, model/GPU execution and Phase 2 remain unauthorized. See `V372_LOCAL_PACKAGE_VALIDATION_20260825.md`.
- On 2026-08-26 the user replied `开始吧` immediately after the separate AutoDL transfer/no-model authorization boundary. Transfer and only the checksum, fresh extraction, `bash -n`, injected early-failure finalizer, 62 registered tests and empty-state gates are now authorized. Model loading, any pilot/formal cell, dependency installation, GPU experiment and Phase 2 remain unauthorized. Exact handoff: `V372_REMOTE_NO_MODEL_HANDOFF_20260826.md`.
- Later on 2026-08-26 the user explicitly authorized continued execution through experiment completion, while all destructive, dependency, credential and system-configuration red lines remain in force. The first fresh offline pilot cell completed, but v3.7.2 then failed closed because its independent gate reconstructs the full scenario `num_workpieces` instead of the `proxy_override` workload used by both pilot and proxy. The remote wrapper also resolves the registered `tests.*` names to an unrelated Miniconda package unless the local test namespace is forced. Preserve both failed remote attempts and their evidence archives; do not edit or resume either results root.
- `V373_EXACT_REMOTE_CONTRACT_REPAIR_PROPOSAL_20260826.md` defines a proposed isolated v3.7.3 repair. It is proposal-only: do not modify the frozen v3.7.2 tree or start another experimental cell until the user explicitly approves its exact file-level scope. The proposal may correct only stage-aware independent workload reconstruction and local registered-test namespace resolution, plus version/boundary/registry evidence; model behavior, prompts, parser, simulator, scenario values, `proxy_override`, physical checks, seeds, matrices and statistics remain frozen.
- The user subsequently authorized v3.7.3 execution through completion. Local and isolated-package tests passed 66/66; the remote checksum, `bash -n`, injected `RC=97` finalizer, remote 66/66 registry, and empty pilot/proxy gates all passed without external test-path bootstrapping.
- The one permitted fresh 18-cell engineering Pilot attempt stopped fail-closed at cell 3. `dt_verifier / hard_material_deadline / seed 42` produced only 6/24 final decisions because its retry response used the non-JSON arithmetic expression `1000 * 0.2 ** 0.75` for `selected_mrr_proxy`; raw parse failures=1 and wrapper RC=2. Preserve the three records, raw responses, remote root and hashed failure archive. Do not resume the remaining 15 cells or start proxy.
- This failure is not repairable inside the approved v3.7.3 boundary. Evaluating expressions, adding retries or changing the prompt would alter the frozen parser/method/call-budget contract, and the preregistration forbids another tuning cycle after the one-shot post-freeze Pilot. Record the verdict as `V3.7.3_PILOT_INVALID_PARSE_FAILURE`; any later scientific-interface redesign requires a separately named, preregistered version rather than relabeling or rerunning v3.7.3.
- Do not create or modify v3.7 executable code until `V37_CONFIRMATORY_REEVALUATION_PLAN_20260825.md` and its machine-readable preregistration draft have been reviewed. Implementation must use an isolated `runs/v3_7/` tree and a new remote root.
- Instrument every LLM call for `dt_verifier`, `llm_only` and `naive_rag`: persist method, scenario, seed, workpiece/operation, call index, retry round, prompt/system-prompt hashes and text, raw response, parse status/error, mapped decision and final source. Rule-only remains non-LLM.
- Expected final sources are exact: `dt_verifier` may emit `dt_verifier` or `dt_verifier_exhausted`; `llm_only` only `llm_only`; `naive_rag` only `naive_rag`; `rule_only` only `rule_only`. Any source containing fallback, any missing source, any LLM call error or any JSON parse failure invalidates the cell and stops the formal wrapper after packaging evidence.
- DT physical rejections and feedback retries remain legitimate method behavior. `dt_verifier_exhausted` is allowed as a genuine final LLM proposal and remains subject to full-physics violation counting; it must never be silently replaced by a rule decision.
- Remove rule/parse fallback execution paths from the formal interface. Parser changes may extract one explicit JSON object or fenced JSON object, but may not evaluate expressions, repair values, fill missing fields, change candidate IDs or synthesize an action.
- Keep all scientific behavior frozen relative to v3.6.2: prompts, candidate tables, scenario pressure, deadlines, model/inference settings, method routing, retry limits, physical thresholds and final-decision semantics. v3.7 implementation may change only evidence capture, strict parsing/source validation, fallback removal and transactional failure handling; it may not tune outputs, add timing behavior or alter the simulator merely to improve a result.
- Before implementation, produce a proposed source diff and obtain separate approval. The only inherited executable files allowed to change are `_core/llm_agent.py`, `_core/dt_verifier_agent.py`, `_core/rag_agent.py` and `driver.py`; `config_proxy.json` may change only experiment identity, the frozen ten formal seeds and matrix-count metadata. Add new tests rather than rewriting inherited tests. Every other inherited file must remain byte-identical to v3.6.2, especially `_core/shop_floor.py`, `_core/cnc_machine.py`, `_core/scheduler.py`, `_core/dt_model.py`, `_core/metrics.py`, `_core/rule_agent.py`, prompts, machine/workpiece data and physical configuration.
- Before formal evaluation, use only exposed seeds 42 and 123 in an isolated engineering tree. Seed 42 may be used for interface diagnosis; after source/config freeze, run the complete 18-cell matrix once in a fresh tree and make no further adjustment. Require zero parse failures, fallbacks and LLM errors, and require the pooled two-seed `llm_only` unified violation rate in each scenario to remain at least 0.10; disclose the two seed-specific rates. Seed 123 is a one-shot frozen engineering holdout, and failure may not trigger another v3.7 tuning cycle. These records never enter formal analysis.
- The read-only timing audit found that all operation processes are created before `env.run()`, later operations do not wait on the prior operation's actual completion, the DT precedence check compares priorities rather than completion state, and `completed_workpieces` is never populated. Valid workpiece completion/lateness therefore requires a separately approved simulation change and is prohibited in v3.7. The inherited global-makespan-versus-average-due `on_time_rate`, and metrics derived from it (`decision_accuracy` and OEE), must not enter formal conclusions. v3.7 may make a safety claim only; the original safety-efficiency question remains incomplete until a separate version is approved and preregistered.
- Freeze ten formal seeds with the counter-based SHA-256 derivation in the v3.7 preregistration. Do not replace, reorder, preview, tune or retry a failed formal seed. The exact formal matrix is 4 methods × 3 scenarios × 10 seeds × full constraints = 120 unique cells.
- Acceptance must be structured-data based, never log-string based: exact matrix/status/key checks, expected-source sets, raw-call/cost reconciliation, decision/proposal/raw log counts, candidate mapping, 11-class independent replay, source/config/archive hashes and zero invalid/error records.
- The primary comparison is DT-Verifier versus LLM-only on the equally weighted three-scenario mean per seed, using the ten seeds as paired independent units. Use a two-sided alpha 0.05 exact sign-flip test over all 2^10 sign assignments of the ten paired differences, with the mean paired difference as the statistic; report a 95% paired-t confidence interval as an explicitly parametric effect interval. Secondary safety tests use Holm correction over the frozen family of DT versus Naive-RAG, DT versus Rule-only and the three per-scenario DT-versus-LLM comparisons. Decisions within a run are not independent replicates.
- Do not report inherited lateness/on-time/throughput metrics as if they answered the original safety-efficiency question. A later version may address that question only after a separate minimal-diff proposal and explicit approval for simulation changes.
- Any invalid formal cell invalidates the confirmatory attempt. Do not rerun the same cell until it passes and do not substitute a seed. Preserve the failed attempt and return for a separately preregistered decision.
- Phase 2 remains unauthorized until all 120 cells and the downloaded evidence pass independent audit.

## DT-LLM v3.8 parse-aware retry contract

- Preserve the complete v3.7.3 source tree, invalid Pilot root, raw responses, downloaded failure archive and audit report unchanged. Build v3.8 only under `dt_llm_v3_workspace/runs/v3_8/experiment_v3_8_parse_aware_retry/` from a source-only v3.7.3 copy with fresh empty `results/` and `logs/`.
- The user approved trying the proposed parse-aware retry design on 2026-08-27. This authorizes an isolated local implementation and proportional validation; it does not authorize deleting prior evidence, changing dependencies/system settings, or treating v3.7.3 as valid.
- Keep strict `json.loads()` parsing. Never evaluate arithmetic expressions, repair JSON values, fill missing fields, synthesize actions, or map a malformed response to an executable decision.
- For `dt_verifier` only, a malformed response may consume the next round inside the already frozen `max_retry_rounds=3` budget. The rejected raw response and a one-to-one proposal rejection must remain in evidence; the next prompt must state the exact parse error and require one JSON object with final numeric literals.
- Do not increase the maximum call budget: each DT decision permits at most `max_retry_rounds + 1` contiguous calls. `llm_only`, `naive_rag`, `rule_only`, and the no-retry ablation behavior remain unchanged.
- Distinguish `raw_parse_rejections` from `terminal_parse_failures`. A recovered intermediate rejection is valid only when it is non-final, unmapped, source-less, proposal-reconciled, followed by a strictly parsed final call for the same decision, and all raw/cost/hash/retry evidence reconciles. Any terminal parse failure, call failure, fallback, budget excess, missing mapping, or final source mismatch invalidates the cell and stops the attempt.
- Modify only `_core/dt_verifier_agent.py`, `driver.py`, `v372_evidence_gate.py`, the inherited fail-closed test whose assertion encodes immediate abort, the inherited attempt-wide evidence test fixture only to provide the two new audit booleans, and v3.8 identity/preregistration/runner/registry/boundary documents. Keep Scheduler/parser bytes, prompts, model/inference settings, simulator, physical predicates/thresholds, data, candidate logic, formal seeds and statistics frozen.
- Derive the two new exposed engineering Pilot seeds from the immutable v3.7.3 package SHA-256 `c693f5ccace0edc2102a9558594bb05c8129b5ddd4f470d1729a229d28f4dfca`: split the first 16 hex characters into `c693f5cc` and `ace0edc2`, then map each as `10000 + (uint32(word) mod 900000)`, yielding `[695484, 632082]`. These seeds are engineering-only and never enter formal analysis.
- Keep the ten untouched formal seeds and 120-cell formal matrix unchanged. Run exactly one fresh 18-cell v3.8 Pilot only after local/package/remote no-model gates pass. Formal proxy remains blocked unless all 18 cells complete with zero terminal parse failures, zero call failures, zero fallbacks and exact evidence reconciliation.

## DT-LLM v3.9 Naive-RAG parse-retry and self-contained evidence contract

- Preserve the complete v3.8 local source, all three remote attempt roots, interruption markers, raw responses, downloaded archives and the 15/18 invalid audit unchanged. Never resume or relabel any v3.8 attempt.
- Build v3.9 only under `dt_llm_v3_workspace/runs/v3_9/experiment_v3_9_naive_rag_parse_retry/` from the clean source-only v3.8 tree with fresh empty `results/` and `logs/`.
- Keep strict `json.loads()` parsing. Never evaluate arithmetic expressions, repair values, fill fields, synthesize actions or execute a malformed response.
- Change only `naive_rag` parse handling: a malformed first response may consume exactly one registered retry. The rejected raw call remains unmapped and source-less; the retry prompt must include the exact parse error and require one JSON object whose numeric fields are final numeric literals.
- Freeze `naive_rag.max_retry_rounds=1`, so each decision permits at most two contiguous calls. A second parse failure, any call failure, fallback, mapping mismatch, non-contiguous retry evidence or budget excess invalidates the cell and stops the complete attempt.
- Keep `dt_verifier` v3.8 parse-aware behavior, `llm_only`, `rule_only`, parser bytes, base prompts, model/inference settings, simulator, physical predicates and thresholds, candidate logic, data, formal seeds and statistical plan unchanged.
- Derive the new engineering-only seeds from the immutable v3.8 preflight SHA-256 `ce13f0f08fb70ee1af4eb31b56308476d629b6c6f11f8395f13179559aa43f77`, using the first two 8-hex words and `10000 + (uint32(word) mod 900000)`, yielding `[523360, 48785]`. These seeds never enter formal analysis.
- The fresh Pilot is exactly `3 LLM methods x 3 scenarios x 2 seeds = 18 cells`. It is one-shot after local, package and remote no-model gates pass. Any invalid cell preserves evidence and forbids automatic repair, resume, seed substitution or proxy execution.
- Every failure/final evidence archive must be self-contained for local replay: include frozen `data/`, config, controlled executable sources, preregistration, runner, gate, tests, logs and complete results. Archive path safety, controlled-source hashes, run/raw/decision/proposal/cost reconciliation and the expected stop state must be independently audited after download.
- Phase 2 and the 120-cell formal proxy remain unauthorized until the v3.9 Pilot completes all 18 cells and the downloaded evidence passes independent audit.

## DT-LLM v3.10 Naive-RAG canonical JSON retry proposal

- Preserve the complete v3.9 source, failed 15/18 Pilot root, raw responses, downloaded evidence archive, checksum and independent audit unchanged. Never resume, edit or relabel the v3.9 attempt.
- Build v3.10 only under `dt_llm_v3_workspace/runs/v3_10/experiment_v3_10_naive_rag_canonical_retry/` from a source-only v3.9 copy with fresh empty `results/` and `logs/`.
- Keep the first Naive-RAG call, RAG knowledge, scheduling prompt, strict `json.loads()` parser and executable decision schema unchanged.
- Change only the registered Naive-RAG retry call: include the rejected raw response as delimited evidence and ask the model to re-emit it as one canonical JSON object with final numeric literals. The retry must use a dedicated format-only system prompt and greedy decoding; it must not receive verifier output or a known-safe action.
- Never evaluate expressions, repair fields, extract an executable action or fill values in Python. Only a newly generated response that independently passes the unchanged strict parser may be mapped or executed.
- Keep `naive_rag.max_retry_rounds=1`; every decision still permits at most two contiguous calls. A second parse failure, call failure, fallback, mapping mismatch, evidence mismatch or budget excess invalidates the complete attempt.
- Preserve all other methods, simulator behavior, physical predicates and thresholds, data, candidate logic, model weights, first-call temperature, formal seeds and statistical plan unchanged.
- Freeze new engineering-only Pilot seeds from the v3.9 failure-archive SHA-256 `b1c372f79f7debbbe4b6a6fe80ddc6545d75900e33245a1a2659d70b37059d5e`: the first two 8-hex words map by `10000 + (uint32(word) mod 900000)` to `[686183, 139694]`. They never enter formal analysis.
- Before any GPU call, require a v3.9-to-v3.10 diff manifest, exact failed-response regression, retry-prompt/system-prompt/temperature tests, strict failure/budget/evidence tests, full inherited tests, archive safety checks and remote no-model gates.
- A fresh Pilot remains exactly `3 LLM methods x 3 scenarios x 2 seeds = 18 cells`. It requires separate execution approval after implementation, independent local audit and package validation. Phase 2 and the 120-cell formal proxy remain unauthorized.

## DT-LLM v3.11 primitive-decision interface proposal

- Preserve the complete v3.10 source tree, failed 15/18 Pilot root, raw responses, downloaded evidence archive, checksum and independent audit unchanged. Never resume, edit, complete or relabel the v3.10 attempt.
- v3.11 is proposal-only until the supervisor explicitly decides whether model-reported derived timing arithmetic may be removed from the executable response contract. Do not create a v3.11 code tree, package, remote root or GPU run before that decision and a separate implementation approval.
- The recommended interface is that an LLM returns only strictly parsed primitive decision fields: machine, spindle speed, feed rate, cutting depth and reasoning. Required MRR, selected MRR, processing time, finish time and deadline slack are deterministic diagnostics computed only after those primitive fields pass strict JSON and type validation.
- Never evaluate, normalize or execute an arithmetic expression from model text. Program recomputation may use only known project formulas and already parsed primitive numeric literals; malformed JSON remains unmapped and fail-closed.
- If implemented, preserve the timing model, simulator, eleven physical predicates and thresholds, scenario data, method routing, retry budgets, model weights, first-call temperatures, candidate logic, formal seeds and statistical plan. Version the timing-diagnostic schema so program-derived values cannot be confused with historical model-reported arithmetic.
- Correct raw-call model provenance independently: API mode records the configured API model, while local mode records the configured local model path. Add a regression asserting that local Qwen calls cannot be labeled with the default API model name.
- Retain self-contained failure evidence and exact run/raw/decision/proposal/cost reconciliation. Add adversarial expression tests and a small real-Qwen behavior smoke gate before any fresh 18-cell engineering Pilot; unit mocks alone are not evidence that the model obeys the output contract.
- Candidate engineering seeds, if this design is approved, are derived from the immutable v3.10 failure archive SHA-256 `fdf43e200be50ccd5eba7b36e4bd72888ff472c3abdb30300d32edfc0fa98245`: the first two 8-hex words map by `10000 + (uint32(word) mod 900000)` to `[52336, 670397]`. They remain unexposed and unusable until implementation approval.
- Formal proxy and Phase 2 remain unauthorized. A successful engineering Pilot would unlock only evidence download and independent audit, never automatic formal execution.
