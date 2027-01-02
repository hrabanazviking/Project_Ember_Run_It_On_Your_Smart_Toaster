# Sága Research Ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals for this repository alone. These are research suggestions, not implemented changes or executed tests. A short or empty list reflects the evidence available in that day's review.

## 2026-12-16

Source revision: Not recorded in the original report.

1. `_build_parser`: snapshot subcommand help and exit semantics; catch interface drift.
2. `main`: dispatch table for small command families; compare existing command outputs.
3. `_apply_tool_overrides`: table-test CLI/config precedence and inherited defaults.
4. `_apply_determinism_override`: expose effective settings with source; compare default, profile and CLI.
5. `ember.cli.main:main`: verify entry-point after clean wheel install; avoid source-only successes.
6. `pyproject.toml` extras: resolve min/latest compatible matrix; report unsupported combinations.
7. `mcp` extra: import/entrypoint smoke with supported SDKs; prove unsupported major does not masquerade as valid.
8. `secrets` extra: check default install omits optional keyring dependency; compare dependency metadata.
9. `pyproject.toml` sdist excludes: assert corpus/media files are absent while needed docs/fixtures survive.
10. README first-run path: fake Ollama URL and empty config fixture; verify clear missing model and endpoint diagnostics.

## 2026-12-17

Source revision: Not recorded in the original report.

1. pyproject.toml ember entrypoint: smoke-test both wheel entrypoint and module dispatch for --help parity in an offline base environment.
2. pyproject.toml empty dependencies: verify the base wheel imports without optional drivers and capture a dependency-count budget.
3. pyproject.toml sqlite_vec extra: test missing extension configuration yields distinct repair text from an empty index.
4. pyproject.toml pgvector extra: test a platform without a matching binary Psycopg wheel produces a clear support diagnosis.
5. pyproject.toml keyring split: validate that adding pgvector never installs keyring implicitly; compare resolved metadata across extras.
6. pyproject.toml hatch sdist rules: build the wheel from an isolated sdist and compare importable module inventory to a checkout-built wheel.
7. pyproject.toml YAML extra: test equivalent YAML/TOML configs produce identical normalized settings, including omission of optional fields.
8. pyproject.toml mcp extra: add a locally hosted fake transport for version capability negotiation tests; no real service needed.
9. README doctor: document and test a bounded time budget when config validation passes but local inference is unavailable.
10. README tool audit path: verify a deterministic daily rollover on mocked timestamps at midnight and no loss of previous-day fixtures.

## 2026-12-18

Source revision: Not recorded in the original report.

1. pyproject.toml: Generate docs extras list from package metadata; compare README install syntax against the rendered list.
2. pyproject.toml: Make an inert build artifact inventory enforce expected wheel source and excluded archival corpora.
3. pyproject.toml: Compare sdist and wheel advertised licenses using metadata only; fail drift before publish.
4. pyproject.toml: Test resolution at lower and upper supported dependency windows as separate packaging jobs; record which edge failed.
5. pyproject.toml: Verify isolated examples selecting two extras simultaneously; flag resolver conflicts hidden by individual checks.
6. pyproject.toml: Record wheel size changes against per-release budget and explain changes to included files; check a staged large payload is flagged.
7. pyproject.toml: Inspect metadata compatibility for minimum Python version separately from runtime; verify status on target interpreters.
8. pyproject.toml: Add editable and installed console-entry smoke parity tests for help output, without invoking a model.
9. README.md: Put tested setup version and explicit target model near Quick Start; compare terms to a pinned minimal-config sample.
10. .gitignore: Add sample checks keeping pyproject metadata and lockfiles visible while excluding build and runtime products; verify representative paths.

## 2026-12-19

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. src/ember/cli/main.py _build_parser: Snapshot help sections by command group to flag accidental option moves while ignoring argparse whitespace changes.
2. src/ember/cli/main.py _build_parser: Compare CLI parser constructor results across repeated calls; guard against shared mutable defaults leaking across test invocations.
3. src/ember/cli/main.py _build_parser: Define common diagnostics when a required subcommand is missing; verify a scripted invocation can recognize usage failure independently of wording.
4. src/ember/cli/main.py _build_parser: Consolidate stable display names for aliases at registration time; check user-visible help identifies the canonical command.
5. README.md: Describe what the installation demonstration does without external model access; verify the included help-only path can run in an inert packaging smoke test.

## 2026-12-20

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. `main`: replace the repeated identity check knowledge with per-command metadata shared by dispatch and the startup gate; table-test maintenance commands and ordinary interactive commands under an empty identity fixture.
2. `_apply_tool_overrides`: give contradictory tool flags a single explicit diagnostic at parse time so callers need not infer precedence; check both argument orders in parser tests.
3. `_apply_determinism_override`: use a table for omitted versus supplied seed and the explicit determinism flag so config precedence is stable; check an explicit zero against an omitted seed.
4. `_build_parser`: constrain the diary time-window argument to a documented nonnegative range so invalid lookback is rejected before loading runtime state; exercise negative, zero, and default values.

## 2026-12-21

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. `main`: reconfigure logging from configuration reloaded after first-launch setup, rather than leaving the old profile until process restart; stub a setup change and assert the current chat sees it.
2. `main`: unify initial and post-setup config-load error rendering while preserving an explicit phase label, reducing drift in operator diagnostics; test parse and I/O failures before and after setup.
3. `main` diary path: return a controlled, actionable read error distinct from no saved entries; test an empty store versus an injected I/O fault.
4. `main` first-launch redirect: verify the successful setup return is paired with a usable identity before dispatch to chat; test a stub success that did not publish identity.
5. `_build_parser` well ingest: distinguish a directory from a file before invoking the ingestion backend, so misuse has a command-specific hint; test a temp directory and a temp regular file.
6. `main` mcp dispatch: verify the transport selector and config root reach only serve, not list or ping; use an infrastructure-free spy harness to prevent future dispatch drift.

## 2026-12-22

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. In _build_parser reject an explicitly empty conversation selector with an error that distinguishes it from an omitted selector; check empty input and a valid named conversation before any backend startup.
2. In _build_parser add an example of global option placement to the command-specific help, making the placement constraint discoverable without reading the top-level parser; inspect generated help for chat and ask.
3. In main isolate the diary output serializer from entry retrieval and test an entry that contains internal line endings, ensuring textual boundaries remain legible without altering persisted entries.
4. In _apply_determinism_override explicitly test coexistence with the per-invocation tools override, ensuring dataclass replacement of one nested field cannot discard the other; compare resulting immutable config and original.
5. In _build_parser make the currently single allowed serve transport visible in the generated help and keep the choices driven by a single feature declaration shared with dispatch; snapshot a fake future transport addition without starting a server.

## 2026-12-23

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. In main extract the duplicated config reload and override sequence into one helper returning a phase-labelled result, ensuring setup and initial startup apply equivalent validation; compare a successful and malformed temporary configuration in each phase.
2. In main re-evaluate logging configuration after first-launch setup rewrites operator settings, ensuring the invocation follows the newly selected logging options; inject two synthetic configurations and a recorded configure function.
3. In the diary dispatch make read errors a distinct controlled CLI result from a genuine empty diary; use a temporary unreadable fixture via a mocked diary reader.
4. In main add a dispatcher test asserting first-launch identity prompting applies only to the declared chat and ask commands; verify doctor and diary remain usable with an empty mock identity.
5. In diary dispatch move the positive day-count validation before configuration loading so invalid CLI arguments return stable usage outcomes independent of local config errors; test a negative day count with a mock missing configuration.

## 2026-12-24

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. In _read_file_or_defaults return structured diagnostics alongside effective format when both configuration files exist, letting a UI relay the warning without scraping text; compare a pair of temporary YAML/TOML fixtures.
2. In _read_by_suffix align the supported extension names in its diagnostic with actual dispatch support, avoiding confusion for manually selected .yml files; test all accepted suffixes and a rejected extension.
3. In write_ember_config validate extras section names before rendering so a duplicate identity section cannot make output unreadable or override setup selections; compare a duplicate and a distinct synthetic section.
4. In write_ember_config wrap directory creation and temporary-file initialization errors in the same ConfigError contract as replace failure; mock each failing filesystem operation and verify the CLI receives a controlled outcome.
5. In write_ember_config retain the exact selected output format in a returned receipt or associated helper, reducing ambiguity when later inspection calls ember_config_path after TOML fallback; check both optional-parser availability conditions.
6. In write_ember_config validate the complete emitted body with the matching available loader before publication, retaining the original file if serialization produced invalid syntax; test temporary strings containing punctuation in both supported formats.
7. In ember_config_exists separate regular-file presence from parseability for callers deciding whether setup is required; compare an existing corrupt fixture and an absent file without overwriting either.

## 2026-12-25

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. In src/ember/config/validate.py _coerce_value reject null for a union unless None is a declared member, instead of accepting it for every union; check optional and nonoptional two-type synthetic dataclasses.
2. In _coerce_value mapping branch validate declared key type without stringifying all keys, preventing loss of distinct parsed keys that share a display spelling; check a toy integer-key mapping and a string-key mapping.
3. In _coerce_value union branch favor an exact type match over a lossy primitive conversion when multiple branches accept the same value, preventing annotation ordering from changing an integer into a float unexpectedly; test reordered annotations.
4. In _construct normalize dataclass post-init validation exceptions into field-context ConfigError outcomes without masking unexpected programmer errors; exercise a synthetic field with a bounded range.
5. In apply_env_overrides introduce an explicitly defined empty-but-present environment value behavior in operator documentation, so configuration provenance reports a skipped override rather than silently losing it; compare empty and absent variables in an injected mapping.
6. In _normalise_ollama_host use parsed URL components when adding a default port, making a bracketed IPv6 address and ordinary hostname equally predictable; test valid localhost-shaped strings and a malformed URL without connecting.
7. In merge_dicts either preserve the documented input ownership or produce independently owned nested mapping leaves, preventing later configuration editing from mutating an earlier baseline; test a two-level fixture with an untouched sibling.
8. In load_ember_config inject the environment mapping through the existing override API so file-plus-env precedence tests do not mutate global process variables; compare two sequential independent contexts.

## 2026-12-26

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. In _read_file_or_defaults document and test behavior for a config candidate existing as a directory rather than a file, distinguishing a misconfigured path from defaults; use a temporary directory fixture.
2. In load_yaml distinguish a missing optional package from an import failure inside an installed package so an operator gets the correct recovery hint; check two mock import outcomes.
3. In load_yaml report duplicate mapping keys with a source location rather than silently selecting a value, reducing configuration ambiguity; test a small ordinary YAML fixture.
4. In _INSTALL_HINT explain that switching configuration format requires converting content rather than merely renaming the extension, preventing misleading recovery; verify the help against equivalent small YAML and TOML settings.
5. In load_ember_config expose a fixture-friendly optional environment mapping all the way through the public entry point, reducing test dependence on global environment mutation; check parallel independent synthetic configurations.
6. In config/loader.py add a parity test covering explicit empty YAML and TOML operator files with identical defaults, protecting the two reader contracts against future divergence.

## 2026-12-27

Source revision: Default branch `development` at [`ecdfe8e232f2`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/ecdfe8e232f2eed6417baaf81d76ed352194a307); active.

1. In config/writer.py write_ember_config reject or explicitly merge an extras section named identity rather than emitting duplicate tables/keys; check a small synthetic identity plus colliding extras configuration under both writer formats.
2. In write_ember_config extend cleanup to failure within temporary-file creation or body writing, preserving the original file and avoiding orphan temp artifacts; use a mock file object that fails mid-write.
3. In write_ember_config expose the selected format in a first-run receipt alongside the returned path, allowing setup UI to explain why TOML appeared instead of YAML; check both optional-dependency availability cases.
4. In _format_section constrain or correctly quote mapping keys to the supported tiny YAML subset before writing, avoiding output that renders a key differently from the intended value; check simple and punctuation-bearing synthetic key fixtures.
5. In config/validate.py coerce_to_dataclass exclude fields with init=False from accepted input keys so programmer-owned derived state cannot be configured inadvertently; check a tiny dataclass with one derived field.
6. In _coerce_value validate typed mapping keys before string conversion, preventing collisions between distinguishable raw keys; check a harmless mixed numeric/string fixture against Mapping[str, int].
7. In _coerce_value reject nonfinite floats for fields whose type contract requires a finite number, with a clear field location; check finite and nonfinite synthetic config values.
8. In _coerce_value make exact input-type matches precede widening conversions for multi-type unions, so union annotation ordering does not arbitrarily turn an integer into a float; test reversed union declaration order.

## 2026-12-28

Default branch `development` at [`76569d905e48`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/76569d905e48cb878d9b8b6e49795f2908f0ed34); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned source/document review; static, proposal only; cumulative SAGA_IDEAS.md checked.

1. In src/ember/schemas/config.py CognitionConfig.resolved_num_drafts retain the profile's denied state when the target profile cannot afford cognition even if explicit num_drafts is supplied; check unsupported profile with explicit override and supported profile.
2. In CognitionConfig.resolved_num_drafts compute the lower of explicit and supported cap or explicitly reject a request above cap, preserving the documented cap-not-raise rule; check oversized and smaller values in synthetic configuration only.
3. In ConversationConfig.resolved_token_budget and resolved_max_episodes clarify behavior of zero and negative explicit values consistently with disabled-window semantics, so consuming code does not receive nonsensical negative budgets; test two valid and two invalid fixtures.
4. In MCPServerSpec preserve immutability of env mapping by copying or freezing incoming data on construction, rather than letting caller changes silently alter frozen configuration; compare configuration before/after mutating source mapping.
5. In CognitionConfig.tf_config freeze/copy nested mapping values at the config boundary or state explicitly that the adapter owns a snapshot; check nested mutable config changes after instantiation.
6. In src/ember/well/brunnr/INTERFACE.md add a capability result for backend-supported filter operators instead of interpreting a filter silently as a broad read; compare two synthetic adapters with different filter support (contract proposal).
7. In src/ember/thread/strengr/INTERFACE.md define a reconnect-attempt receipt separate from last successful handle identity; verify fixture returning Disconnected before and after a backend recovers (contract proposal).

Limitations: No execution; no claims of demonstrated failures; fewer than 10 when not justified.

## 2026-12-29

Default branch `development` at [`92cd57ff7f91`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/92cd57ff7f913b11078f5650307afb92bccdc260); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: src/ember/budgets.py; cumulative SAGA_IDEAS.md checked.

1. In src/ember/budgets.py check_against reject nonfinite and negative measured costs before ceiling comparisons so an invalid measurement cannot be reported as fitting; test NaN, infinity and a legitimate zero fixture.
2. In projected_monthly_growth_mib validate turns_per_day as a nonnegative integer rather than permitting negative or Boolean demand; check negative, true and ordinary workloads.
3. In projected_monthly_growth_mib accept an explicit bounded day count labeled separately from the 30-day default, so real calendar estimates can be compared without mislabeling; check 28/30/31-day fixtures.
4. In budget_for return a descriptive typed error for unsupported profile IDs before dictionary access; check valid enum, unknown identifier and wrong type.
5. In check_against expose an optional structured result with dimension, measured value, ceiling and status while preserving existing text output; verify boundary and overrun fixtures.
6. In measured_shape_fits label VM anchors separately from hardware-specific proof grade in its result metadata; check two reports using identical numbers but distinct measurement origins.
7. In ProfileBudget add consistency validation for positive finite ceilings and reference host RAM at least the stated turn ceiling; check a synthetic inconsistent profile.
8. In all_budgets add a coverage test asserting PROFILE_ORDER and _BUDGETS contain each ConversationProfile exactly once, preventing a new profile being silently omitted.
9. In storage_bytes_per_turn add an explicit projected temporary pending-journal contribution separately from steady growth, preventing a backlog from being mistaken for permanent growth; check an offline backlog then drain.

Limitations: Static proposal-only inspection; no code executed, fewer than ten where warranted.


## 2026-12-30

Default branch `development` at [`1d5281f8a214`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/1d5281f8a2144d0027a4c963a3da8cd99502a519); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static sample: src/ember/spark/funi/windowing.py, src/ember/well/pending_journal.py; cumulative SAGA_IDEAS.md reviewed; no execution.

1. **src/ember/spark/funi/windowing.py estimate_tokens** — Inject a lightweight backend-specific estimator while retaining cheap default.
   - Payoff: Better admission for non-English prompts.
   - Check: Compare fake tokenizer estimates for ASCII and multilingual samples.
2. **src/ember/spark/funi/windowing.py episode_cost** — Account for message framing overhead separately from episode text.
   - Payoff: Avoid systematic history underestimation.
   - Check: Use many short turns with fake known framing cost.
3. **src/ember/spark/funi/windowing.py window_history** — Expose explicit overbudget-newest status when newest kept despite budget.
   - Payoff: Make deliberate exception visible to admission.
   - Check: One long episode under tiny configured budget.
4. **src/ember/spark/funi/windowing.py WindowedHistory** — Track summary token estimate separately and total incl summary.
   - Payoff: Prevent summary from bypassing window budget accounting.
   - Check: Compare same kept history with and without summary.
5. **src/ember/spark/funi/windowing.py ExtractiveSummariser.summarise** — Stop constructing additional snippets after bounded capacity is reached, preserving omitted count.
   - Payoff: Avoid transient unbounded string assembly.
   - Check: Compare outputs on many synthetic dropped turns.
6. **src/ember/spark/funi/windowing.py window_history** — Document and test zero episode cap versus zero token budget precedence.
   - Payoff: Make newest preservation contract unambiguous.
   - Check: Exercise cap 0/budget 0 with a nonempty history.
7. **src/ember/well/pending_journal.py episode_from_payload** — Reject booleans and fractional values before converting cited_chunk_ids.
   - Payoff: Prevent accidental identifier coercion.
   - Check: Compare integer, boolean and fractional fixture entries.
8. **src/ember/well/pending_journal.py episode_from_payload** — Differentiate missing optional timestamp from malformed supplied timestamp.
   - Payoff: Retain durable replay diagnostics.
   - Check: Decode absent and malformed timestamp fixtures.
9. **src/ember/well/pending_journal.py PendingJournal._claim** — Differentiate vanished entry from filesystem error in drain receipt.
   - Payoff: Avoid reporting permission problem as another worker's claim.
   - Check: Mock FileNotFoundError vs PermissionError.
10. **src/ember/well/pending_journal.py PendingJournal.files** — Add bounded batch iteration and deterministic continuation key to drain workflow.
   - Payoff: Limit memory for large backlogs.
   - Check: Synthetic backlog sorted across two batches.

Coverage note: Ten proposals from sampled source, not exhaustive; no runtime proof.



## 2026-12-31

Default branch `development` at [`e1f253afa449`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/e1f253afa449645b3c69807f0a8480b5879c2653); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/ember/config/yaml_loader.py load_yaml** — Correct the TOML migration error hint to require actual syntax conversion rather than simply renaming the file.
   - Payoff: Prevents generating another parser failure.
   - Check: Fake missing optional YAML package and inspect the remediation text.
2. **src/ember/config/yaml_loader.py load_yaml** — Distinguish an empty document from explicit null at the root if they are intended to have different semantics.
   - Payoff: Prevents accidental null configuration being treated as an empty file.
   - Check: Compare empty, comments-only, explicit null and mapping.
3. **src/ember/config/overlay.py apply_env_overrides** — Allow a diagnostics accessor reporting the source layer for redirected inference and embedding endpoint without recording values.
   - Payoff: Makes environment overrides explainable.
   - Check: Use synthetic env mapping, compare source tags with no override.
4. **src/ember/config/toml_loader.py load_toml** — Define reproducible path/error diagnostics for Unicode decoding failures as well as parser errors.
   - Payoff: Makes malformed operator config actionable.
   - Check: Use an invalid-UTF8 temporary file.

Coverage note: 4 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `development` at [`0f09be69f565`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/0f09be69f565138a51d638236f0ba3cdf80a6a59); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/ember/api.py api_manifest** — Unique canonical paths: Distinguish alias exports and reject duplicate exact manifest paths.
   - Payoff: Compatibility manifest remains a set of independent contracts.
   - Check: Mock overlapping frozen and generated path..
2. **src/ember/api.py _parse_version** — Strict version grammar: Use documented ASCII decimal version grammar, reject excessive components and malformed numeric strings without raising.
   - Payoff: Malformed compatibility declaration fails predictably.
   - Check: Unicode superscript and oversized numeric component..
3. **src/ember/api.py verify_api_surface** — Missing export list diagnostic: Check absence or invalid type of __all__ before iterating.
   - Payoff: Broken module produces structured compatibility problems.
   - Check: Mock module with missing and non-list __all__..
4. **src/ember/api.py verify_api_surface** — Frozen signature comparison: Compare callable signature against explicit prior-major manifest independently of simple attribute presence.
   - Payoff: Detect incompatible edits retaining the same name.
   - Check: Fake function with removed keyword..
5. **src/ember/api.py api_manifest** — Version consistency fixture: Check version integer and string major agree and distinguish core version from package version.
   - Payoff: Versioning errors are caught before binding.
   - Check: Mock mismatched major literals..
6. **src/ember/diary.py record** — Short-write accounting: Handle short writes explicitly under the existing lock; report incomplete line as failed.
   - Payoff: Receipt accurately tracks durable completion.
   - Check: Mock os.write returning fewer bytes..
7. **src/ember/diary.py read_recent** — Bound read processing: Keep only the requested recent entries using a bounded deque or reverse scan while preserving chronological output.
   - Payoff: Avoid large transient diary list.
   - Check: Thousands of synthetic entries, max_entries=3..
8. **src/ember/diary.py read_recent** — Invalid encoding outcome: Handle corrupt UTF-8 page under the documented unreadable-file contract.
   - Payoff: A damaged page cannot crash reader.
   - Check: Fixture with valid neighboring day and invalid bytes..
9. **src/ember/diary.py record** — Date zone clarity: Record UTC offset separately or expose it in rendered metadata, while retaining daily local grouping.
   - Payoff: Distinguishes ambiguous local time during fallback.
   - Check: Two different instants sharing clock time..
10. **src/ember/diary.py record** — Portable lock capability: Expose whether locking is supported rather than claiming equivalent concurrent behavior on all OSs.
   - Payoff: Operators understand weaker append guarantee.
   - Check: Mock missing fcntl and POSIX lock..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-02

Default branch `development` at [`e3187b0b9fbd`](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/tree/e3187b0b9fbd985eb1b3b9df23a77778d514d49d); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/ember/well/pending_journal.py** — Versioned payload reader: Set an explicit payload schema version while distinguishing versionless legacy files
   - Payoff: Supports deliberate migration rather than ambiguous future interpretation
   - Check: Decode legacy and current mock episode files.
2. **src/ember/well/pending_journal.py** — Strict disconnect flag: Validate JSON boolean semantics rather than accepting arbitrary truthiness in the payload parser
   - Payoff: Avoids accidental misclassification of a journaled turn
   - Check: Compare false, true and an invalid textual flag.
3. **src/ember/well/pending_journal.py** — Temporal ordering validation: Check that both supplied times are valid and completion does not precede start
   - Payoff: Keeps duration and replay metadata coherent
   - Check: Test valid and reversed fictional times.
4. **src/ember/well/pending_journal.py** — Stable sequence tiebreak: Record an explicit insertion ordinal when available rather than assuming a random suffix represents temporal order at equal timestamps
   - Payoff: Preserves journal ordering on coarse clocks
   - Check: Append a toy pair with identical timestamp and verify stable order.
5. **src/ember/well/pending_journal.py** — Prepublish temporary cleanup: Cover exceptions occurring during temporary-file write and fsync, not only final rename
   - Payoff: Avoids accumulation of unused fragments during ordinary storage faults
   - Check: Use a fake temporary filesystem and simulated short write.
6. **src/ember/well/pending_journal.py** — Corrupt metadata format: Separate parser error category and human-readable message in CorruptEntry
   - Payoff: Lets callers group failures without parsing exception prose
   - Check: Compare malformed JSON and valid JSON with wrong shape.
7. **src/ember/config/overlay.py apply_env_overrides** — Config source receipt: Return optional metadata indicating which fields were overridden by the environment, without storing environment values
   - Payoff: Helps operator explain apparently ignored config values
   - Check: Compare empty environment and deliberate override with fake endpoints.
8. **src/ember/well/pending_journal.py PendingJournal.drain** — Claim release outcome: Return an explicit result for successful versus unsuccessful claim release so a failed requeue cannot be mistaken for a queued episode
   - Payoff: Makes interrupted journal intake auditable
   - Check: Stub a Well refusal and separate mock rename failure; distinguish both outcomes.
9. **src/ember/well/pending_journal.py PendingJournal.drain** — Quarantine outcome accounting: Record confirmed quarantine disposition separately from parser diagnosis and retain uncertain paths visibly
   - Payoff: Prevents a failed quarantine move looking like completed cleanup
   - Check: Use mock corruption with successful and unsuccessful move.
10. **src/ember/well/pending_journal.py PendingJournal.drain** — Accepted but cleanup-pending receipt: Track accepted journal episodes with an outstanding local cleanup outcome distinctly from fully drained episodes
   - Payoff: Makes recovery state legible when post-accept deletion fails
   - Check: Inject a mock accepted episode and local unlink failure.

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
