# Local source protocol 1

Maintained fork: `https://github.com/audiodude/funes`. AI-assisted implementation by OpenAI Codex. This interface is separate from ranked search and MCP; it never accesses a remote memory or stores raw transcripts. The existing search index and bridge remain independently usable.

## Invocation and scope

`funes source` reads one JSON request from stdin and writes one JSON response to stdout. No source text or paths are logged to stderr. Requests are limited to 64 KiB. Every request has `protocol: 1`, `op`, `corpus` (an absolute local directory) and `scope` (an absolute local enrollment JSON file). Remote selectors, relative paths and symlink escapes are rejected. No environment-default corpus or roots are used. Enrollment file schema: `{"version":1,"roots":{"claude":["/absolute/root"],"codex":["/absolute/root"],"omp":["/absolute/root"]}}`. All three keys are required, empty arrays explicitly enroll no sources for that harness. Files and metadata database are private (0600), directories 0700. Enrollment is independently managed, not created or modified by Actomasto. Scope identity is SHA256 of canonical parsed enrollment; changes invalidate old cursors.

Successful responses: `{"protocol":1,"ok":true,"result":{...}}`. Errors: `{"protocol":1,"ok":false,"error":{"code":"..."}}`. Error codes are content-free. Exit 0 on success, nonzero on error. Unknown operations/protocol/fields fail closed. A consumer must validate every response before using it.

## Operations

- `capabilities`: result contains `protocol:1`, `build_revision` (full committed fork SHA), `identity:"actomasto-v1"`, `harnesses:{"claude":"claude-schema2","codex":"codex-0.144.1-schema1","omp":"omp-session3-schema1"}`, `local_only:true`, `metadata_only:true`, `revision_bound:true`, `snapshot_enumeration:true`, `coverage_freshness:true`. Does not open originals.
- `refresh`: independent operator/indexer request. Discovers all enrolled *.jsonl sources, including empty/malformed/unsupported/unsearchable sources, fingerprints originals and records a metadata-only immutable inventory snapshot. Does not require embeddings or an OMP session. Result contains `snapshot`, `sources`, `scope_id`. This is NOT an Actomasto operation. Repeated periodic refresh is the independent source-index lifecycle; semantic indexing may run separately.
- `enumerate`: optional `cursor` (null or opaque string), `limit` (1..128; default 64), optional `harness` (claude/codex/omp). Result: `snapshot`, `scope_id`, `sources:[{id,harness,revision,state}]`, `next_cursor` (null when complete), `coverage` (`current`, `lagging`, or `unavailable`), `refreshed_at`, and `lag_seconds`. `state` is `present` or `missing`. IDs are opaque SHA256 values, no paths or prompts. Snapshots are stable across pages; late discovery and source mutations appear on subsequent refreshed snapshots regardless of session dates/search chunks. Cursor expiry or scope/index rebuild returns `invalid_cursor`; restart at null with durable unit deduplication, never skip to present. No refreshed inventory returns `coverage_unavailable`.
- `turns`: `source_id`, `revision`, optional `offset` (nonnegative integer, default 0), `limit` (1..128). Reads source metadata and returns complete normalized turn metadata, not original text: `turns`, `next_offset` (null when done), `status`, `pending_turns`. Every turn has `ordinal`, `id`, `session_id`, `user_id`, `start`, `end`, `invalid`, `boundaries:[{cwd,time,end,invalid}]`, `items:[{id,message_id,role,time}]`, `message_ids`, `bytes`. `role` is `user` or `assistant`; timestamps are epoch seconds or null (not inferred), end is null if absent. `bytes` measures the full ordinary text after harness framing removal, before policy filtering. Boundary list includes all project/time-relevant excluded/control records along the turn lineage, including the next user boundary when that completes a previous turn. Status distinguishes `complete`, `incomplete_turn`, `incomplete_write`, `deferred_future`, `malformed_record`, `oversized_source`, `unsupported_version`, and other typed schema/lineage errors. Completed prefix turns are retained for per-stream malformed/oversize outcomes. Unknown schema/version/provenance/lineage pauses that harness. EOF is never a completion signal. A metadata request may transiently parse original records in Funes but cannot return content.
- `read`: `source_id`, `revision`, `ordinal`. Returns `{turn: <same turn metadata with each item additionally containing text>}`. Returns the complete ordinary text, never reasoning/tool payloads or search excerpts. Must validate the source file and dependency inputs before and after processing; no mixed revisions. No durable raw-source cache. Maximum ordinary turn size 32 MiB, maximum complete response 256 MiB; oversized turns are terminal metadata outcomes, never excerpts. Temporary buffers only.

`source_changed`, `source_missing`, `source_unavailable`, `invalid_cursor`, `coverage_unavailable`, `unsupported_protocol`, `invalid_scope`, `invalid_request`, `oversized_response` distinguish failures; never substitute search text. Source revision hashes complete original bytes and file identity/size/mtime/ctime so rewrites, rotation, truncation and partial writes cannot alias. Inventory snapshot metadata contains private locators; response metadata does not expose them. Pagination is bounded and an expired cursor requires explicit replay with stable IDs.

### Resource bounds

Every request scans its revision-bound original in bounded records; turn pagination limits materialized output, not the discoverable prefix. Temporary private SQLite stores only identity, cwd, time, lineage, offsets and hashes. It never stores ordinary text, tool payloads, reasoning, or raw JSON; original ordinary text is reread from the pinned descriptor for the requested turn and checked against its record digest. Scratch metadata is removed at request completion. RAM is bounded independently of transcript length; scratch disk and scan time scale with metadata volume. Actual resource exhaustion is a retryable `source_capacity` error. A selected metadata turn/page beyond the 256 MiB response budget is `oversized_response`, not a terminal ordinary-text exclusion. Original records and ordinary turns retain their existing 32 MiB limits. Inventory retains 32 immutable snapshots; older cursors explicitly expire.

Coverage reports `refreshed_at` (epoch seconds) and `lag_seconds` for the latest independently refreshed inventory. More than 300 seconds without refresh, or a backwards wall clock, reports `coverage:"lagging"` rather than claiming no activity. Source capabilities explicitly include `coverage_freshness:true`. Consumers pause affected conversation work on lag while Git continues. Refresh at least once per minute for normal operation; no active agent session is required.

An enrolled root that is missing or unreadable reports `coverage:"unavailable"` for its harness, not successful empty activity; restoring the root and independently refreshing recovers it. Empty enrollment arrays intentionally enroll nothing. Missing originals remain visible as tombstones until restored or an independently rebuilt corpus replaces the inventory; rebuilding never resets Actomasto's own terminal markers.

## Legacy identity and normalization

Unit ID is SHA256 of UTF-8 `client:session:user-message-id`; item ID is SHA256 of UTF-8 `client:session:message-id`. Native identifiers and session IDs are original strings. Without a native ID, use SHA256 of UTF-8 `session:turn-context:record-index:raw-record-digest`; raw-record-digest is SHA256 of UTF-8 lowercase hex of original bytes INCLUDING newline. Record index is zero-based, counting complete parsed records, parser context after the record; absent turn-context is empty string. Never normalize JSON before hashing. Metadata preserves native/fallback message IDs for legacy adapter-unit marker continuity. Source IDs/revisions are independent and never used as conversation identities.

Each ordinary item also carries `identity:{native_id,record_index,turn_context,raw_record_digest}`. `native_id` preserves the original JSON identifier or null; `record_index` is its original zero-based position; `turn_context` is the parser context after that record; `raw_record_digest` is the SHA256 of original lowercase hex bytes including newline. These are metadata, not source text. Actomasto checks that these inputs reproduce each message identity before accepting the turn. Missing session identity remains invalid metadata; its legacy hash input is the literal Python spelling `None`, not JSON `null`.

Harness mappings are the existing Actomasto `claude-schema2`, `codex-0.144.1-schema1`, `omp-session3-schema1` contracts: Claude positive origin human/typed provenance and linked parents with end_turn completion; Codex canonical response_item user confirmed by matching user_message or native UserMessage completion plus exact active turn association and task_complete; OMP v3 explicit user attribution, message timestamps (milliseconds), linked parents and stop with completedAt. Framing/injected records, unknown authorship, reset/compaction/synthetic boundaries and excluded tool time/cwd boundaries retain existing exclusions. Linked shared ancestors are not emitted twice by consumers. Missing metadata remains invalid, never inferred from text. Future times remain retryable, not terminal.

The Codex capability label preserves the identity contract, not a single CLI
version: observed versions `0.142.5`, `0.144.1`, and `0.154.0-alpha.6.2` are
supported. Ordinal-bearing records and native `item_completed` / `UserMessage`
confirmations are accepted only with matching session, active turn, and exact
raw text. CLI and VSCode sessions require `thread_source: "user"`; unknown
provenance facets still fail closed. Image-bearing messages whose generated
canonical wrappers do not exactly match the user confirmation remain excluded;
matching text suffixes are not sufficient.

OMP child `session_init` and agent-attributed prompts are provenance barriers,
not human input. Known usage/recovery metadata and excluded `bashExecution` /
`fileMention` records no longer reject an otherwise supported stream; excluded
records still contribute lineage and time boundaries. Unknown schemas and
missing originals remain errors. No enrollment, tombstones, or durable identities
are changed by this compatibility repair.

Current compatibility also includes Claude `2.1.280`, Codex `ImageView`
completion records, and client-authored function-call-output bookkeeping
(`client_authored` and `fallback_token_limit_override`). That bookkeeping is
accepted only on tool outputs, never on user/assistant messages. OMP accepts
string `upstreamModel` and unsigned-integer `credentialId` metadata. These fields
are excluded from evidence; unknown fields, malformed types, attribution rules,
and completion gates still fail closed. This does not restore deleted originals
or clear inventory tombstones.

OMP 18.3.1 assistant `requestControls` records are provider replay bookkeeping,
not conversation evidence. The accepted shape is an unsigned `messageIndex`,
optional `tools` with string-array `declared`/`deferred`/`active` fields, and
optional `effort` with `topLevel`/`tail` values of null or
`low`/`medium`/`high`/`xhigh`/`max`. Unknown fields, malformed values, missing
required nested fields, and non-assistant carriers remain rejected. Completion,
human attribution, lineage, and project/time boundary gates are unchanged.

OMP user messages also accept boolean `liveSteered` display metadata. It does
not establish human attribution or complete an unfinished turn; malformed values
and non-user carriers remain errors. `mode_change` settings records accept a
string `mode` and optional object `data`, with native ID/parent lineage. They
preserve time and lineage boundaries without resetting the conversation or
exposing mode-specific data. Unknown top-level fields still fail closed.

The October 2 steering/mode compatibility repair was exercised through the real
`source` CLI with synthetic originals and read-only existing-session checks.
Across one 657-source inventory, all 43 sources rejected by the deployed reader
for `unknown_content_schema` became readable: 36 complete and seven with pending
turns still excluded. Three concurrently changed originals remained rejected by
the revision guard. No live enrollment, source inventory, or service configuration
was changed by these checks. Implementation and verification assisted by OpenAI Codex.

## Consumer durability and permissions

Actomasto checks gates before all requests and before durable updates. It maps every cwd boundary to the unique deepest discovered repository, including ineligible nested repositories; applies whole interval and per-message eligibility; checks existing source_markers and `adapter-unit:*` markers before read; applies whole-turn secret/blocklist filters before persistence or transmission. It records a terminal marker only after durable exclusion or enqueue. Enumeration cursor advances only after all source turns are durably handled; pending or unavailable activity is revisited on subsequent passes without changing collection/expiry times. Full metadata re-enumeration is safe with exact unit deduplication. No adapter stream offsets/inodes are converted into cursors. Configuration/database migration preserves old terminal markers and pending timestamps, initializes conversation health closed, and rejects old binaries via database/config versioning.

Off/login/budget/revoke controls govern Actomasto source use, not independent indexing. Actomasto purge affects neither original files nor the independent Funes corpus. Generation remains hosted and separately consented. No live memory installation, enrollment, indexing, migration or deployment is part of implementation verification.

## Verification

Initial integration runtime: `69387f12dca29c2c8e939b0d9890e5768cc2067c`. [Actomasto evidence](https://github.com/audiodude/actomasto/blob/feat/funes-source/verification/funes-integration.json) records 210 passing tests against that executable, 32 exact legacy-equivalence cases, real CLI migration/reopen checks, daemon outage/recovery, and a separately authorized synthetic Anthropic run. [Bridge evidence](https://github.com/audiodude/omp-funes-bridge/blob/feat/funes-source/verification/fork-source.json) records its fresh pinned checkout build, repeatable installation/removal, indexing catch-up, and native MCP live-reader retrieval. These are historical records, not evidence for later dependency builds.

Re-run source regressions with `cargo test --locked --lib --bin funes --test local_source_normalize`; consumer regressions require `FUNES_TEST_BIN=/absolute/fork/funes uv run pytest -q` in Actomasto. All source fixtures are authored synthetic data. No live-memory installation, enrollment, deployment, or posting was performed.

The September 2026 dependency refresh uses stable `hf-hub` 1.0.0, updates compatible locked dependencies, and retains Lance 11.0.0 and source protocol 1. Actomasto's 210 tests and native OMP 18.1.17 completed/aborted-turn consumption passed against the refreshed build with synthetic originals; completed turns preserved text and provenance, aborted turns remained pending, and restart and eligibility checks emitted no replay or excluded units. Consumers must pin the committed build revision they verify. Local-only commits must be built from the supplied worktree with `cargo build --locked`; they cannot be fetched from the public fork until separately published. No live Hub publication or hosted generation was exercised for this refresh.

### September 16, 2026 compatible dependency refresh

The `update-local-20260916` branch starts from maintained-fork `origin/main` at
`e1e398c`; fetching and pulling main required no source changes. `cargo update`
refreshed 25 locked packages within the existing manifest constraints, including
Clap 4.6.7, Rustls 0.23.45, and Quinn 0.11.12, and removed `tinyvec_macros`.
This includes the six lockfile updates from `update-local-20260912`; no parser
changes or unrelated upstream features were imported. Lance remains pinned to
11.0.0, `hf-hub` remains 1.0.0, and local source protocol 1 and `actomasto-v1`
capabilities are unchanged.

Dependency resolution succeeded; builds, linting, and tests are deferred to the
local rollout and the earlier verification results above do not cover this
lockfile. Build the committed revision with `cargo build --locked`, then run the
source regressions and consumer checks described above before activating it.
GitHub source publication does not publish a release or a Hugging Face artifact;
this refresh does not authorize either, and creates no release tag.

### September 17, 2026 upstream and dependency refresh

The `update-local-20260917` branch starts from maintained-fork `origin/main` at
`e1e398c` and preserves the completed `update-local-20260916-evening` branch at
`6a96776`. Pulling origin main required no changes. Upstream main through
`0612fce1a05450366bf2160f3dae5dcfcd3d48ce` adds the Linux BLAS exponential
underflow fix, boundary/softmax regressions, and a five-iteration ragged-batch
backend benchmark. Masked attention weights now underflow to zero instead of
leaving tiny weights that can cause subnormal arithmetic stalls. The only merge
conflicts were the package version in the manifest and lockfile; the fork keeps
`1.4.0+dev` rather than upstream's `1.3.1+dev`.

`cargo update` advanced `unicode-ident` from 1.0.25 to 1.0.26 within the existing
manifest constraints. Lance stays pinned to 11.0.0 and `hf-hub` remains 1.0.0.
OMP parsing, local source protocol 1, and `actomasto-v1` capabilities are unchanged.
The inference change affects extremely small exponential results on Linux;
upstream's added regressions and consumer checks still need to run against this
committed revision before rollout.

Dependency resolution succeeded. All builds, tests, formatting, linting, and
runtime checks are explicitly deferred to the integration owner; historical
results above do not verify this revision. Use system `protoc`, run
`cargo build --locked`, then the source and consumer regressions described above.
The source regression command includes the new BLAS unit tests. No local service
or configuration was changed, and no release tag, deployment, or Hugging Face
publication is part of this refresh.

### September 21, 2026 upstream and dependency refresh

The `update-local-20260921` branch starts from maintained-fork `origin/main` at
`94edc7b`; pulling main required no changes. Upstream
`https://github.com/huggingface/funes` is merged through
`f120a742ce485668e0ca2744cc1d3819564d5c43`. This adds the
[`.funes.jsonl` input format](funes-jsonl.md), `index --check`, arbitrary harness
facets in recall, per-turn cwd/repo resolution, duplicate-chunk suppression within
one append, and release-workflow hardening. The fork retains version `1.4.0+dev`,
its OMP indexing budgets and scanner receipts, revision-bound local source
protocol 1, and the existing Codex/OMP provenance compatibility fixes. The new
serialized turn format is independent of the local source protocol; it does not
enroll third-party exports as Actomasto originals.

OMP turns now carry their recorded cwd through the shared turn model, preserving
repository facets after the upstream indexing refactor. `index --check` also
supports explicit OMP input without writing graph sidecars; incomplete OMP
coverage rejects the checked unit rather than reporting a clean partial parse.
The existing indexing path still persists its graph metadata.

`cargo update` refreshed seven packages within the existing manifest constraints:
`cc` 1.4.6 → 1.4.7, `find-msvc-tools` 0.1.12 → 0.1.13,
`generator` 0.8.9 → 0.8.10, `hyper-rustls` 0.27.9 → 0.27.10,
`libredox` 0.1.24 → 0.1.25, `rand` 0.10.2 → 0.10.3, and
`stop-words` 0.10.0 → 0.10.1. Lance remains pinned to 11.0.0 and `hf-hub`
remains 1.0.0.

Revision `0c443bf8d22ec0a0a1c731681b8efefdeeb3e189` was built with system
`protoc`, the default BLAS backend, an optimized dev profile (opt-level 1,
debug info and incremental compilation disabled), and lld. Its exact build
revision passed the bridge capability gate. Reusing a target cache still requires
rebuilding and checking `source` capabilities; source commits are not binaries.

Verification passed 314 tests across the library, binary, `local_source_normalize`,
`funes_jsonl_index`, `index_check`, `index_recall`, and `reindex_incremental`.
Direct CLI checks accepted complete OMP input, rejected malformed input, and
left a disposable Funes home empty. Normal OMP indexing produced usable receipts.
Actomasto passed 221 tests against this binary. Native OMP 18.2.8 completed and
aborted turns passed consumer checks, and the bridge passed installation,
indexing, native MCP recall/get, and warm-reader refresh probes.
Formatting and linting were not rerun. The removed Hugging Face publication step
stays removed; only the source branch was pushed, without a release tag or artifact.
Verification assisted by OpenAI Codex.

### September 25, 2026 compatible dependency refresh

The `update-all-20260925` branch preserves `update-all-20260924` at `c6396271`
and the later current-schema normalization changes at `1c4e2fc2`. Both source
worktrees were clean. Fetching maintained-fork `origin/main` and upstream
`huggingface/funes` main required no merge: upstream remains at `8c7c5ca`
(after stable v1.3.3), already included in the fork.

`cargo update` refreshed twelve compatible locked packages, including
`encoding_rs` 0.8.42, `hyper-util` 0.1.21, `rustls-platform-verifier` 0.7.1,
`smallvec` 1.16.2, and the WebAssembly bindings, and removed the unused
`multiversion`/`multiversion-macros` 0.9.0 dependency pair. Lance remains pinned
to 11.0.0; the manifest, local source protocol 1, and `actomasto-v1` identity
remain unchanged. Current Claude, Codex, and OMP metadata normalization is
retained.

Verify the committed build with `cargo test --locked --lib --bin funes --test
local_source_normalize`, then exercise `source` capabilities and a synthetic
refresh/enumerate/turns/read round trip before consumer activation. Earlier
verification above does not cover this lockfile. This source refresh does not
switch installations or services, publish a release or Hugging Face artifact,
or upload memory.

### September 29, 2026 upstream integration

The `update-all-20260929` branch starts from the deployed custom revision
`c27917ac833c34b9f5b7f39e397efc56f6d59899`; maintained-fork `main` was clean
and already current. Upstream `huggingface/funes` main through `9712c6f` adds
external integration spools, rows-first indexing, refreshed search indexes,
streamed inference-weight loading, and pooled MCP reads.

The fork retains native OMP indexing behind an explicit local path and
`--harness omp`, including bounded embedding, committed coverage receipts,
scanner history, graph dependencies, full citations, and dry-run isolation.
Native OMP obligations survive the upstream retirement of other native indexing
sources. Claude, Codex, and OMP normalization through `funes source` remains
independent of integration spools; protocol 1, parser capability labels,
`actomasto-v1`, identity derivation, and fail-closed evidence gates are unchanged.

The regenerated compatible lockfile uses RMCP 3.5.0 (following upstream's
RMCP 3 migration), `serde_with` 3.24.0, `cc` 1.5.1, `zerocopy` 0.8.59, and
`tokio-rustls` 0.26.6. Lance remains pinned to 11.0.0, Arrow to the 58 series,
and `hf-hub` to 1.0.0. The obsolete YAML dependency and unused release-bucket
helper are removed; software updates still use the fork's GitHub Releases,
not a Hugging Face deployment.

Builds use the default BLAS backend and the existing optimized dev-profile
convention (opt-level 1, debug information and incremental compilation disabled,
lld). Consumers must check `source` capabilities against the exact committed
build revision before switching their pinned executable. No live Hugging Face
tests, uploads, or deployments are authorized by this refresh.

Verification of the integrated source passed formatting, warning-free Clippy for
both the default and ONNX backends, the offline installer regression, and
`cargo test --locked --all-targets -- --test-threads=1`: 347 reported passes,
including five live-Hub tests that returned early because `HF_FUNES_TEST_TOKEN`
was empty. No remote-memory or publication coverage is claimed.

Runtime probes exercised source capabilities and a synthetic
refresh/enumerate/turns/read round trip, bounded native indexing and resumed
coverage, semantic recall, and a real MCP initialize/tools-list/get exchange.
Native OMP 18.4.3 fixtures retained three parent/child/advisor sessions and nine
chunks while excluding reasoning, tool results, and control text. Its completed
lifecycle emitted one valid source turn; its aborted lifecycle stayed pending.
Live services are switched separately by the integrating operator.

### September 30, 2026 upstream and dependency refresh

The `update-all-20260930` branch preserves custom revision `eb7babe` and merges
upstream main through `86fb8e1`. Upstream now refreshes installed integrations
after a software update while retaining explicit-source installs and their
bindings. The fork still fetches software binaries only from GitHub Releases.
This maintenance operation does not run `funes update`, change installed
integrations, upload memory, or publish release artifacts.

The compatible Cargo refresh advances `async-compression` to 0.4.49 and
`compression-codecs` to 0.4.44. Lance, Arrow, and the source protocol retain their
existing constraints. Native OMP parsing, lineage/provenance, bounded indexing,
and source protocol 1 are preserved without parser changes. Build the committed
revision before consumer verification; activation remains a separate operator
step using the unchanged enrollment and corpus.

### October 1, 2026 upstream and dependency refresh

The `update-all-20261001` branch preserves custom revision
`116500583749fc70c31084d514f8007c61d88d6d` and incorporates upstream main through
`4d3b5413230139aa1791bdb707b50ac4225d80d1`. Upstream fixes release of copied
memory locks, missing remote indexes on push, host binding status, and removal
of old secret-bearing Lance versions during scrub. Native OMP normalization,
lineage/provenance, source protocol 1, and `actomasto-v1` remain unchanged.
The imported remote-cache regression borrows its repository identifier to
match the stable `hf-hub` 1.0.0 builder API used by this fork.

The compatible lockfile refresh advances `async-compression` to 0.4.50,
`compression-codecs` to 0.4.45, `quinn-proto` to 0.11.19, `quinn-udp` to 0.5.16,
and `yoke-derive` to 0.8.4 without changing manifest constraints. Lance remains
pinned to 11.0.0 and Arrow to the 58 series.

Standalone verification uses `cargo fmt --check`,
`cargo clippy --locked --all-targets -- -D warnings`,
`cargo clippy --locked --all-targets --no-default-features --features onnx -- -D warnings`,
and `cargo test --locked --all-targets -- --test-threads=1`. Keep
`HF_FUNES_TEST_TOKEN` empty: live-Hub tests publish scratch datasets and are
not authorized by this refresh. The final executable is rebuilt after commit
and its source capabilities must report that exact committed revision before
consumer activation. A synthetic source refresh/enumerate/turns/read round trip
checks strict normalization and provenance without using or changing live
memory. Activation and service restarts belong to the integrating operator;
this source update does not run `funes update` or publish Hugging Face artifacts.

### October 2, 2026 upstream and compatible dependency refresh

The `update-20261002-stable18410` branch starts from custom revision
`eee23d57b6a5895b23898792728c880b3fdd25f8` and merges upstream main through
`767122709efffb98931801f8d664e318abe8d443`. Recall now ranks by relevance
without a recency half-life and accepts exact `YYYY-MM-DD` `--since` / `--until`
bounds through the CLI and MCP. The merge retains native OMP ingestion,
graph provenance, revision-bound source protocol 1, `actomasto-v1`, and the
GitHub-only software release workflow. It keeps the local-source inventory
dependency and subcommand while adopting upstream's updated recall description.

`cargo update` resolved zero package changes: the existing lockfile already
contains the latest versions compatible with its manifest constraints. Lance
remains pinned to 11.0.0 and `object_store` to 0.13.2, with Arrow in the 58 series.
No dependency bounds were widened. Verification below covers only local builds
and synthetic fixtures; `HF_FUNES_TEST_TOKEN` remains empty so credential-gated
Hub tests cannot publish scratch datasets.

Verification used Rust/Cargo 1.98.1, system `protoc`, the default BLAS backend,
two build jobs, dev opt-level 1 with debug info and incremental compilation
disabled, lld, and `RUST_MIN_STACK=16777216`. `cargo fmt --check` and both
warning-free Clippy commands from the October 1 section passed. Library and
binary tests passed 278 and 1 tests respectively. The first all-targets run then
stopped at terminal integration tests because `expect` was absent. Extracting
Arch's Expect 5.45.4 package into a disposable `/tmp` directory supplied that
test prerequisite without a system installation. The resumed
`cargo test --locked --test "*" --examples -- --test-threads=1` passed all 78
reported integration tests and compiled the five example test targets. Total:
357 reported passes, zero remaining failures; six token-gated early returns
are included in that count and their live-Hub behavior remains unverified.
The default executable built with `cargo build --locked --bin funes`.

Actual CLI smoke checks passed capabilities/refresh/enumerate/turns/read with
synthetic OMP originals, preserving full ordinary Unicode text, native
session/message/unit identities, exact raw-record digests, timestamps, and
completion provenance. Metadata responses exposed neither source text nor
private paths; reasoning and provider bookkeeping stayed excluded. Aborted
turns remained pending, repeated reads retained unit identities, unknown request
fields failed closed, changed/missing originals were rejected, and missing
sources remained inventory tombstones. Separate native OMP CLI checks wrote
nothing under `index --check`, resumed bounded indexing from partial to complete
coverage, retained graph parent citations through `get`, and exercised inclusive
same-day recall bounds, exclusion by a future lower bound, and rejection of
noncanonical date spelling. Runtime evidence is retained locally under
`/tmp/funes-update-20261002-{source-smoke,native-smoke}.json`; integration output
is `/tmp/funes-update-20261002-integration-tests.log`.

These checks exercised implementation commit
`ba44cd529d70149c262fbb3a2739361238fffdef`; this follow-on commit changes only this
verification record. Rebuild it and require source capabilities to report the
final full committed SHA before consumer activation. No live installation,
configuration, service, enrollment, memory, hosted generation, release tag,
software release artifact, or Hugging Face upload was changed or published.
Only the dated origin source branch is pushed. Verification assisted by
OpenAI Codex.

### October 2, 2026 OMP 18.4.12 consumer refresh

The `update-20261002-stable18412` branch starts from
`e5783df5eaa5cde5c38e2f0d8c808f0448ff48d9`, not the older root `main` or
the previous `d03a2fc` upgrade. The active Actomasto source exporter reports
that exact steering/mode parser revision; the installed OMP bridge still pins
`d03a2fc`. The new branch preserves both histories and merges upstream through
`33c3c58`. Recall now skips cross-encoder reranking when its candidate pool is
less than four times the requested hits; larger pools retain reranking.
The CLI, MCP descriptions, and recall documentation retain upstream's matching
contract. The merge preserves the fork's `source` subcommand and all native OMP
ingestion, attribution, completion, revision, lineage, and identity gates.

`cargo update` refreshes only `bon`/`bon-macros` 3.10.2 and `libc` 0.2.190
within existing manifest constraints. Lance remains 11.0.0, Arrow remains in
the 58 series, and local source protocol 1 and `actomasto-v1` are unchanged.

Focused verification uses `cargo nextest run --locked` with the local-source
normalizer, OMP parser, index/coverage, and recall unit tests plus
`local_source_normalize`, `omp_index`, `index_check`, `reindex_incremental`,
`recall_without_rerank`, `recall_rerank_line`, and `recall_since_until`.
The runnable default-BLAS executable is built after the final source commit
with the existing optimized dev/lld convention. Consumer probes must require
that executable's capabilities to report the exact final committed revision.
An isolated synthetic CLI smoke covers steering/mode parsing, source metadata
and full-text reads, bounded native indexing and resumed coverage, full
citations, and both fused and reranked recall. These are local checks, not
authorization to publish or upload Hugging Face artifacts or memory.
Installation/configuration cutover and service restarts remain separate
operator-owned steps. AI-assisted integration by OpenAI Codex.

### October 2, 2026 OMP 18.5.0 stable consumer refresh

The `update-stable1850` branch starts from the latest completed custom upgrade,
`65611ba8f0fc486ce4bfd8ad92953b82b86b8037`, preserving the steering/mode parser
revision `e5783df` and all previous maintained-fork upgrades. Fetching origin and
pulling `origin/main` in the isolated worktree required no merge. Upstream main
and its latest stable tag `v1.6.0` both resolve to
`33c3c589ecda7b758e18d52d447f8b37212336c2`, already included in the custom base.
Upstream's tagged manifest still identifies the package as `1.5.0+dev`; the fork
retains that version rather than inventing a different package release.

`cargo update` advances `uuid` from 1.26.1 to 1.27.0. A subsequent verbose
resolution reports no additional compatible updates. The supported upstream
dependency family remains Lance 11.0.0, Arrow/Parquet 58, and `object_store`
0.13.2; separately upgrading those coupled storage APIs or the optional ONNX
backend would require an upstream migration, not a compatible consumer refresh.
The fork retains stable `hf-hub` 1.0.0 and its bundled SQLite local-source
inventory. No source protocol, capabilities, normalization, enrollment, memory
format, or installed integration changes are introduced.

Build and verification use the documented Cargo commands with
`HF_FUNES_TEST_TOKEN` empty, so token-gated live-Hub tests do not publish scratch
datasets. Runtime smoke uses only disposable synthetic originals and an
independently authored temporary enrollment. Consumer activation must pin the
final committed build revision returned by source capabilities. Installation
and user-service restarts remain the integration owner's responsibility. No
`funes update`, release artifact, tag, Hugging Face upload, live enrollment
change, or memory publication is authorized. AI-assisted by OpenAI Codex.

### October 3, 2026 OMP 18.6.0 stable consumer refresh

The isolated `update-stable1860` branch preserves custom revision
`d88337d51a9c58ba8952eeeecce374dc7427b97a` from `update-stable1850`.
Fetching origin and pulling `origin/main` required no merge; fetching upstream
`huggingface/funes` main likewise required no merge. Upstream main and latest
stable `v1.6.0` remain `33c3c589ecda7b758e18d52d447f8b37212336c2`.

The compatible `cargo update` advances `async-recursion` 1.1.1 to 1.2.0,
`cc` 1.5.1 to 1.6.0, `mio` 1.2.3 to 1.2.4, and `tokio` 1.53.1 to 1.53.2.
No manifest bounds, source protocol, parser capabilities, or storage dependency
family change. All custom OMP steering/mode normalization, native indexing,
local-source inventory, and GitHub-only software-release changes are retained.

Verification follows the Cargo commands above, using the existing target cache
with one build job, lld, dev opt-level 1, no debug info or incremental compilation,
and `RUST_MIN_STACK=16777216`. `HF_FUNES_TEST_TOKEN` stays empty: credential-gated
Hub tests return early and do not verify remote-memory behavior. CLI smoke uses
disposable synthetic originals and enrollment only. Local installation must use
the final committed binary and its exact source capability revision; service
definitions and restarts remain the integration owner's responsibility.
No `funes update`, release tag/artifact, Hugging Face upload, or live memory
publication is part of this refresh. AI-assisted by OpenAI Codex.

### October 6, 2026 OMP 18.7.0 stable consumer refresh

The isolated `update-stable1870` branch starts from custom revision
`3f4019407f76bea057910d2fd3651261c41e083a` (`update-stable1860`); origin had no
newer commits. Upstream `huggingface/funes` main (`fe60450`, 25 commits past
`v1.6.0`: recall `--role` filtering, index fragment compaction, and remote
push/reindex fixes) merged without conflicts. The compatible `cargo update`
refreshes 28 locked packages, including hf-xet/xet 1.7.0, hyper 1.12.0,
rmcp 3.5.1 and (transitively) sysinfo 0.39. Custom OMP steering/mode
normalization and the local source protocol are unchanged.

Verification uses the Cargo commands above with lld, dev opt-level 1, no debug
info or incremental compilation, `RUST_MIN_STACK=16777216`, and one test thread:
clippy and fmt pass, and all 376 tests across 44 suites pass. The
`add_fifth_integration` suite drives a terminal through `expect`; this host has
no system `expect`, so that suite ran against a locally built Expect 5.45.4.
`HF_FUNES_TEST_TOKEN` stays empty, so credential-gated Hub tests return early.
No `funes update`, release tag/artifact, Hugging Face upload, or memory
publication is part of this refresh. AI-assisted by Claude.

### October 8, 2026 OMP 18.8.4 stable consumer refresh

The isolated `update-stable1884` branch starts from custom revision
`f158631a303e396440476b9f16b1c23fd9407620` (`update-stable1870`); origin had no
newer commits. Upstream `huggingface/funes` main (`b04007f`, 18 commits past
`v1.7.0`: multilingual-e5-small memories, standalone `compact`, per-memory
locks, and the dropped `vendored-openssl` feature) merged with conflicts in
`Cargo.toml`, `src/main.rs`, `src/commands/index.rs` and
`src/commands/update.rs`. The fork keeps stable `hf-hub` 1.0.0, the explicit
`--harness omp` indexing path (`--omp-max-chunks`, which now also honors
`--multilingual`), GitHub-only software updates, and its refusal to treat an
unreadable local memory as absent. A local memory classified as empty is
reopened before indexing so the embedding model stamped at creation survives
the first write (covered by upstream's `multilingual_index` test). `cargo
update` changed only `zerocopy` 0.8.62 and dropped `openssl-src`. The custom
source protocol and OMP normalization are unchanged.

Verification uses the Cargo commands above with lld, dev opt-level 1, no debug
info or incremental compilation, `RUST_MIN_STACK=16777216`, and one test thread:
fmt and clippy (`-D warnings`) pass, and all 405 tests across 52 suites pass.
`add_fifth_integration` ran against Arch's Expect 5.45.4 extracted under
`/tmp`. `HF_FUNES_TEST_TOKEN` stays empty, so credential-gated Hub tests return
early. No `funes update`, release tag/artifact, Hugging Face upload, or memory
publication is part of this refresh. AI-assisted by Claude.

### October 9, 2026 OMP 18.8.7 stable consumer refresh

The isolated `update-stable1887` branch starts from custom revision
`626a8b5ffaed2f00da5f066cdd4253310e67422f` (`update-stable1884`); origin had no
newer commits. Upstream `huggingface/funes` main (`727d2f1`, the `1.8.0+dev`
version bump after tagging `v1.8.0` at the previously merged `b04007f`) merged
without conflicts. `cargo update` changed only `indoc` 2.0.8 and `tokio-util`
0.7.20. The custom source protocol, OMP normalization and `--harness omp`
indexing path are unchanged.

Verification uses the Cargo commands above with lld, dev opt-level 1, no debug
info or incremental compilation, `RUST_MIN_STACK=16777216`, and one test thread:
fmt and clippy (`-D warnings`) pass, and all 405 tests pass.
`add_fifth_integration` ran against Arch's Expect 5.45.4 extracted under
`/tmp`. `HF_FUNES_TEST_TOKEN` stays empty, so credential-gated Hub tests return
early. No `funes update`, release tag/artifact, Hugging Face upload, or memory
publication is part of this refresh. AI-assisted by Claude.

### October 11, 2026 OMP 18.9.1 stable consumer refresh

The isolated `update-stable1891` branch starts from custom revision
`2c02f637ebbb18cdaff789f0a377a7cbba4428d0` (`update-stable1887`); origin had no
newer commits. Upstream `huggingface/funes` main is still `727d2f1`, already
merged, so no upstream merge was needed. `cargo update` changed only `cc`
1.7.0, `serde_json` 1.0.152, `smallvec` 1.16.3, `syn` 3.0.7, `uuid` 1.28.0 and
`zstd-sys` 2.1.1+zstd.1.5.7. The custom source protocol, OMP normalization and
`--harness omp` indexing path are unchanged.

Verification uses the Cargo commands above with lld, dev opt-level 1, no debug
info or incremental compilation, `RUST_MIN_STACK=16777216`, and one test thread:
fmt and both clippy configurations (`-D warnings`) pass, and all 405 tests
across 52 suites pass. `add_fifth_integration` ran against Arch's Expect 5.45.4
(signature-verified package) extracted under `/tmp`. `HF_FUNES_TEST_TOKEN`
stays empty, so credential-gated Hub tests return early. No `funes update`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### October 12, 2026 OMP 18.10.1 stable consumer refresh

The isolated `update-stable18101` branch starts from custom revision
`976c897b2010f93f3793f2b1ca068d4526520376` (`update-stable1891`). It merges
upstream `huggingface/funes` main `93e6999` (Metal GPU embedding on macOS and
macOS CI); the only conflict was `Cargo.lock`, re-resolved from ours. `cargo
update` changed `cc` 1.8.0, `litrs` 1.0.1, `serde_json` 1.0.154, `syn` 3.0.8
and `unicode-ident` 1.0.27. The custom source protocol, OMP normalization and
`--harness omp` indexing path are unchanged; the new macOS-only dependencies do
not build on Linux.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` passes all 405
tests across 48 suites. `add_fifth_integration` needs the `/tmp`-extracted Arch
Expect 5.45.4 on both `PATH` and `LD_LIBRARY_PATH`
(`usr/lib/expect5.45.4`); without the library its 23 tests fail at launch.
`HF_FUNES_TEST_TOKEN` stays empty, so credential-gated Hub tests return early.
No `funes update`, release tag/artifact, Hugging Face upload, or memory
publication is part of this refresh. AI-assisted by Claude.

### October 14, 2026 OMP 18.11.0 stable consumer refresh

The isolated `update-stable18110` branch starts from custom revision
`32a1f5f351d40aa40fc7f063212ec9e26f5b9533` (fork `main`). It merges upstream
`huggingface/funes` main `ea8945cd6bb4db972be557df30d69d01271720d1`: `funes
bind` and host-bound reads (a read naming no `--memory` reads the memory in
`$FUNES_HOME/bound`; an explicit `--memory` or `funes mcp <path>` still reads
exactly that memory, and an unbound `FUNES_HOME` still reads its local
memory), `funes/<version>` and an anonymous install id
(`~/.funes/install-id`, kept out by `DO_NOT_TRACK` or `FUNES_NO_TELEMETRY`) in
the Hub User-Agent, installer User-Agent stamping, and push/sessions/add fixes.

Conflicts: `src/main.rs` keeps the fork's exit-code `main` (local `funes
source` dispatch, exit 75 for a busy writer, redacted OMP index errors) on
upstream's explicit Tokio runtime, so the User-Agent origin is configured
before worker threads start; `funes source` returns first, so the source
protocol neither mints an install id nor touches the Hub origin. `README.md`
and `scripts/install.sh` keep the fork's GitHub Releases installer, with
upstream's `INSTALL_REV` User-Agent added. `Cargo.lock` merged cleanly.
`cargo update` changed `aws-lc-rs` 1.18.2, `aws-lc-sys` 0.46.0, `deranged`
0.5.9, `equivalent` 1.0.3, `generator` 0.8.11, `rustls` 0.23.46,
`rustls-native-certs` 0.8.5, `schemars`/`schemars_derive` 1.2.3, `sha2`
0.11.1, `syn` 3.0.9, `tokio` 1.53.3 and `zerocopy`/`zerocopy-derive` 0.8.63.
The custom source protocol, OMP normalization and `--harness omp` indexing
path are unchanged.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 427 tests across 48
suites, including the 28 `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4 on `PATH` and `LD_LIBRARY_PATH`.
`scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty, so
credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### October 16, 2026 OMP 18.11.3 stable consumer refresh

The isolated `update-stable18113` branch starts from custom revision
`3525066248b028b25339a67f1f178a88fc5d835f` (fork `main`). It merges upstream
`huggingface/funes` main `90c43de9bdbffbc867af6dfd51951bce73f50439` (version
`1.9.0+dev`): `src/main.rs` reduced to the CLI's definitions and dispatch with
the index, add, bind, remove and update flows moved under `src/commands`,
`src/home.rs` owning every path under `~/.funes`, every Lance call behind
`memory/dataset`, the sketch selector under `commands/sketch`, `funes update`
also bringing installed integrations forward, recall ending a missed query
with what to try, add/bind fixes, a streamed sessions fold, and removal of
uncalled code and overlapping tests. Chunk ids are unchanged, so no reindex is
needed; the install id and `DO_NOT_TRACK` handling are unchanged.

Conflicts: upstream moved `funes index` dispatch into `commands::index::run`,
so the fork's `--harness omp` explicit-path check, `--omp-max-chunks`, OMP
`--check` and `run_index_omp` dispatch now live there (`IndexArgs` carries
`omp_max_chunks`); the fork's exit-code `main` (local `funes source`
dispatch, exit 75 for a busy writer, redacted OMP index errors) is unchanged.
`src/commands/index.rs` opens the local dataset through upstream's
`Memory::local().dataset()`, which already reopens an empty local dataset, and
keeps the OMP scanner-state, shared append and source chunk count on
upstream's `dataset` helpers; OMP coverage receipts and provenance sidecars
are named by `home::omp_coverage_file()` and `home::omp_provenance_dir()` at
their previous paths. `get`'s OMP provenance note reads through
`dataset::has_column`/`eq`/`strs`. `src/commands/update.rs` keeps upstream's
integration update and the fork's GitHub Releases download. `Cargo.lock`
merged cleanly. `cargo update` changed `combine` 4.6.9,
`defmt`/`defmt-macros` 1.2.0, `defmt-parser` 1.1.0, `frostem`
1.20260821.8, `libc` 0.2.191, `schannel` 0.1.30, `unicode-normalization`
0.1.26 and `zstd-sys` 2.1.2+zstd.1.5.7.

OMP 18.11.3 seance forks add an optional `seanceSource` session header field
and rewrite inherited `session_init` entries as
`{"type":"custom","customType":"source_session_init","data":…}`. Neither the
indexer nor the source normalizer rejects unknown header fields, and both
accept `custom` entries without reading their payload; regression tests in
`src/traces/omp.rs` and `tests/local_source_normalize.rs` pin that.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 411 tests across 43
suites, including the 31 `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4 on `PATH` and `LD_LIBRARY_PATH`.
`scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty, so
credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### October 18, 2026 OMP 18.12.2 stable consumer refresh

The isolated `update-stable18122` branch starts from custom revision
`0c8ec64` (fork `origin/main`, the macOS 15 CI runner move). Upstream
`huggingface/funes` main is unchanged at
`90c43de9bdbffbc867af6dfd51951bce73f50439` and already merged, so no upstream
merge is part of this refresh. OMP 18.12.2 does not change the session entry
format; sessions staged under `--session-dir` may be symlinks whose writes go
through the link, which needs no Funes change. `cargo update` changed
`arc-swap` 1.9.3, `async-compression` 0.4.51, `compression-codecs` 0.4.46,
`compression-core` 0.4.34 and `ureq-proto` 0.6.5.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld) passes all
411 tests across 43 suites, including the 31 `add_fifth_integration` tests
against the `/tmp`-extracted Arch Expect 5.45.4 on `PATH` and
`LD_LIBRARY_PATH`. `scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN`
stays empty, so credential-gated Hub tests return early. No `funes update`,
`funes push`, release tag/artifact, Hugging Face upload, or memory publication
is part of this refresh. AI-assisted by Claude.

### October 20, 2026 OMP 18.12.3 stable consumer refresh

The isolated `update-stable18123` branch starts from custom revision
`c766de9d63c5dce94fc3b0db9aa24277e63165cf` (fork `main`). It merges upstream
`huggingface/funes` main `2c289f17bdd4f27241102072a3599bcdff2a8b4e`: `funes
index` no longer reads parquet files or Hub trace datasets (the `parquet`
crate, `src/traces/parquet.rs`, the `<org>/<repo>` index target and
`tests/remote_repo_source.rs` are removed, and a path holding no turns files
is refused), and recall gains a repo filter, `funes recall --repo OWNER/NAME`
and the MCP recall tool's `repo` argument, which matches any remote of the
turn's resolved checkout and refuses a memory that predates the `repo` column.
Remote memories (`--memory`, `funes mcp <memory>`) are unaffected.

Conflicts: `src/traces.rs` keeps the fork's `omp` module without `parquet`.
`src/traces/source.rs` keeps the fork's OMP trait hooks (`read_for_check`,
`is_omp`, `omp_coverage`, `dependencies_current`) and `OmpTree` on upstream's
parquet-free source. `src/commands/index.rs` keeps the `--harness omp`
dispatch and `run_index_omp` and drops `run_index_remote`. `docs/index.md`
keeps the native OMP section and drops the fork's Parquet trace format section
with the reader it described. `Cargo.lock` is the fork's lock re-resolved by
Cargo against the merged `Cargo.toml`, which drops `parquet`, `thrift`,
`brotli`, `snap`, `integer-encoding`, `ordered-float` 2 and the `alloc-*`
crates. No consumer reads parquet or Hub trace datasets: Actomasto calls only
`funes source`, and the bridge calls `funes index <path> --harness omp --yes
--omp-max-chunks`, `funes mcp <memory>` and `funes source`; recall's new
`repo` argument is optional. `cargo update` changed `cc` 1.9.0,
`find-msvc-tools` 0.1.15, `multiversion`/`multiversion-macros` 0.8.1,
`rmcp`/`rmcp-macros` 3.6.0, `rustls-webpki` 0.103.16, `tokio` 1.54.0 and
`webpki-root-certs`/`webpki-roots` 1.0.10.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 403 tests across 42
suites, including the 31 `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4 on `PATH` and `LD_LIBRARY_PATH`; the eight
fewer tests and one fewer suite are upstream's removed parquet and Hub trace
tests, net of two new recall tests. `scripts/test-install.sh` passes.
`HF_FUNES_TEST_TOKEN` stays empty, so credential-gated Hub tests return early.
No `funes update`, `funes push`, release tag/artifact, Hugging Face upload, or
memory publication is part of this refresh. AI-assisted by Claude.

### October 21, 2026 OMP 18.12.5 stable consumer refresh

The isolated `update-stable18125` branch starts from custom revision
`5172184da086fcafb8b06c53521f998ac372fc45` (fork `main`). It merges upstream
`huggingface/funes` main `46056c695dc7cb52bdb0ef3be9e35b94ad0ca432`, whose only
change since `2c289f1` bumps the crate version to `1.9.1+dev`; the merge has no
conflicts and no consumer-visible behavior change. Actomasto still calls only
`funes source`, and the bridge still calls `funes index <path> --harness omp
--yes --omp-max-chunks`, `funes mcp <memory>` and `funes source`. OMP 18.12.5
generalizes the session entry `activeLeafId` field from late `model_usage`
markers to any off-branch entry; Funes archives every branch and never read
that field, so the OMP reader is unchanged. `cargo update` changed `crc32fast`
1.5.3 and `ureq` 3.4.3.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 403 tests across 42
suites, including the `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4 on `PATH` and `LD_LIBRARY_PATH`.
`scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty, so
credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### October 21, 2026 OMP 18.12.6 stable consumer refresh

The isolated `update-stable18126` branch starts from custom revision
`5ef3a33bf7d0927bec4e0289bd91edbafb76eddc` (`update-stable18125`). Upstream
`huggingface/funes` main is still `46056c695dc7cb52bdb0ef3be9e35b94ad0ca432`,
so there is nothing new to merge. `cargo update` changed `tokio` 1.54.1 and
`ureq` 3.5.0 and dropped the unused `socks` 0.3.4. OMP 18.12.6 adds a
`fallback` role to temporary `model_change` entries and defers loading
startup-safe extensions until the interactive composer accepts input; Funes
skips `model_change` entries entirely, so the OMP reader is unchanged.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 403 tests across 42
suites, including the `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4. `scripts/test-install.sh` passes.
`HF_FUNES_TEST_TOKEN` stays empty, so credential-gated Hub tests return early.
No `funes update`, `funes push`, release tag/artifact, Hugging Face upload, or
memory publication is part of this refresh. AI-assisted by Claude.

### October 26, 2026 OMP 18.13.0 stable consumer refresh

The isolated `update-stable18130` branch starts from custom revision
`e353255` (fork `main`, the 18.12.6 refresh). It merges upstream
`huggingface/funes` main `37fd7b46170a6047d1cb2f80bfad37b4222b717c` (20
commits): recall now reranks with `Alibaba-NLP/gte-reranker-modernbert-base`
by default (a new ModernBERT forward on the CPU/BLAS backend, downloaded into
the Hugging Face cache on first recall), and the BERT encoders move into their
own modules. The only conflict was the `hf-hub` line in `Cargo.toml`; the fork
keeps its `1.0.0` release with upstream's comment. Clippy's
`chunks_exact_to_as_chunks` lint rejected three upstream `chunks_exact` calls
in `src/inference/blas/modernbert.rs`; they use `as_chunks`, which drops the
same remainder. `cargo update` moved 41 compatible packages (arrow 58.4.1, rmcp
3.8.0, uuid 1.29.0, icu 2.4.0 and patch releases). OMP 18.13.0 adds a
`rewind-report` custom message type and a `reason` on `before_agent_start`;
the session JSONL entry shapes Funes reads are unchanged, so the OMP reader is
unchanged and existing memory needs no reindex.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 406 tests across 42
suites, including the `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4 (its package hash matches pacman's sync
database). `scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty,
so credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### October 28, 2026 OMP 18.13.3 stable consumer refresh

The isolated `update-stable18133` branch starts from `update-stable18130`
(`5c41262`, the installed 18.13.0 refresh). It merges upstream
`huggingface/funes` main `6fe09a3f347d685184f8d124d5c7ee74c22ee2f9` (9
commits): indexing counts the languages a memory's sessions are written in,
stamps the counts in dataset metadata, and `funes status`, `push` and recall
miss lines report them. Memories without counts are scanned once on the next
index; chunk rows are unchanged, so no reindex. The only conflict was in
`src/commands/index.rs`: the fork routes both unembedded and embedded writes
through its `append` helper, so the language count lives there and covers
both write paths. `cargo update` moved 9 compatible packages (aws-lc-rs
1.19.0, hf-xet/xet 1.7.1, globset 0.4.21, rustix 1.1.6). OMP 18.13.3 adds an
optional `continuationOf` session header field and a `prewalk` model-change
role; the OMP reader reads header fields by name, so it is unchanged.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 417 tests across 43
suites, including `add_fifth_integration` against the `/tmp`-extracted Arch
Expect 5.45.4 (package hash matches pacman's sync database).
`scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty, so
credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### October 29, 2026 OMP 18.14.0 stable consumer refresh

The isolated `update-stable18140` branch starts from `update-stable18133`
(`bffa28b`, the installed 18.13.3 refresh). It merges upstream
`huggingface/funes` main `065d894c8dbadb535c6f2a38820ddfb7b8cbc6c7` (8
commits): recall now reranks any fused pool larger than `-k` (previously only a
pool at least four times `-k`), so default recalls (8 hits from 30 candidates)
load the cross-encoder, and `benchmark/sweep_rerank.rs` sweeps pool sizes. The
only conflict was the `Cmd` enum in `src/main.rs`; the fork keeps its `Source`
subcommand with upstream's recall help text. `cargo update` moved 6 compatible
packages (hf-xet/xet 1.8.0, adding crc-fast 1.10.0, spin 0.10.1 and utf_types
1.0.0; utf8_iter 1.1.0). OMP 18.14.0 adds no session entry type or header
field: subagent collection can optionally include advisor and gc-compressed
transcripts, the streaming loader recovers from malformed records with a
bounded parse window, and the `.`/`c` continue shortcuts resume an unanswered
prompt. The OMP reader is unchanged and existing memory needs no reindex.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 417 tests across 43
suites, including the 31 `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4-5 (package hash matches pacman's sync
database). `scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty,
so credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### November 2, 2026 OMP 18.16.0 stable consumer refresh

The isolated `update-stable18160` branch starts from `update-stable18140`
(`73a712d`, the installed 18.14.0 refresh). It merges upstream
`huggingface/funes` main `97f54e677edc6fd5208419e295b207ec30d3719f` (14
commits, version 1.10.0+dev): Hub tokens resolve by hf-hub's rules (token file,
blank disable value) and Lance no longer resolves a token of its own, `funes
bind` skips the first push to a memory this host already published to, and
`funes status` counts a remote's unindexed rows off the manifest, reads a
memory at a path as it stands, and prints the pending-source line for the host
index alone. The merge had no conflicts. `cargo update` moved 23 compatible
packages (async-lock 3.5.0, cc 1.11.0, encoding_rs 0.8.44, openssl 0.10.82,
ureq 3.5.1/ureq-proto 0.7.1, wasm-bindgen 0.2.130, zstd 0.13.4 and patch
releases).

The OMP local-source normalizer rejected every OMP session written since
mid-October: OMP stamps a `runtime` object (writing build `version`, optional
`commit`, `branch`, `diff`, `label`) on each entry it authors, and child
`session_init` entries keep the system prompt as an array of blocks. Against
the live enrollment's OMP inventory (1039 sources), the 18.14.0 build reported
313 `unknown_content_schema`. OMP 18.16.0 also adds `mountedTools`,
`perCallModel`, `perCallModelIdentity` and `perCallThinkingLevel` to
`session_init`. The normalizer now accepts a string-valued `runtime` object
with a `version` on OMP rows, and the 18.16.0 `session_init` fields with string
or string-array system prompts; `session_init` stays a reset barrier whose
contents are never exposed, and unknown keys or malformed values still fail
closed. On the same inventory snapshot the new build reports 17
`unknown_content_schema` OMP sources; those carry assistant `serviceTier`,
`custom`-role or `synthetic` message fields this refresh leaves rejected. No
other 18.16.0 session change touches the shapes Funes reads (title-drift
classification, picker listing and session-lease changes are runtime-only), and
existing memory needs no reindex.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 423 tests across 45
suites, including the 32 `add_fifth_integration` tests against the
`/tmp`-extracted Arch Expect 5.45.4-5 (package hash matches pacman's sync
database). `scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty,
so credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### November 6, 2026 OMP 18.18.0 stable consumer refresh

The isolated `update-stable18180` branch starts from `update-stable18160`
(`5caf4db`, the installed 18.16.0 refresh). It merges upstream
`huggingface/funes` main `31c2a0e27f495317401955c57be3a7d5330e6d5f` (15
commits, version 1.11.0+dev): the vector index refines its shortlist on the
stored vectors, an index whose refresh leaves rows out is rebuilt whole, the
shuffle-dir sweep and model download thread are dropped, Rust is pinned to
1.99.1 in `rust-toolchain.toml`, and lance 13.0.0, hf-hub 1.0.0, rmcp 3.8.0
and async-trait 0.1.92 are bumped. The only conflict was `Cargo.lock`; the
fork's lock was kept and re-resolved against the merged manifests (lance/lance-*
11.0.0 -> 13.0.0, opendal 0.58 -> 0.59.5, object_store 0.14.2, asyncband
0.7.4, quick-xml 0.42.0). `cargo update` then moved 14 compatible packages (cc
1.11.1, flate2 1.1.11, generator 0.8.12, mime 0.3.18, rmcp/rmcp-macros 3.9.0,
smallvec 1.16.5, uuid 1.29.1, and six windows-* 0.100.0 additions).

OMP 18.18.0 adds one session field: an optional `cacheRefresh: {sentAt, hit}`
on `model_usage` entries (cache-warm refresh records, plus off-branch
`model_usage` entries re-journaled for discarded assistant turns). The reader
keeps `model_usage` as metadata without inspecting its fields, so the OMP reader
is unchanged and existing memory needs no reindex. The new
`geminiNativeContent` provider payload sits inside `providerPayload`, which is
likewise not inspected. On one inventory snapshot (1063 OMP sources, none yet
written by 18.18.0) the 18.16.0 build and this build both report 18
`unknown_content_schema` OMP sources: 12 carry assistant `serviceTier`, 5
`custom`-role messages and 1 a `synthetic` developer message, all left
rejected as before.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 422 tests across 44
suites (upstream removed the `shuffle_leftovers` suite), including the 32
`add_fifth_integration` tests against the `/tmp`-extracted Arch Expect
5.45.4-5 (package hash matches pacman's sync database).
`scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN` stays empty, so
credential-gated Hub tests return early. No `funes update`, `funes push`,
release tag/artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### November 9, 2026 OMP 18.18.6 stable consumer refresh

The isolated `update-stable18186` branch starts from `update-stable18180`
(`4d2a8c2`, the 18.18.0 refresh). It merges upstream `huggingface/funes` main
`3cb43ed` (4 commits): `funes recall --neighbors` is retired in favour of
`--oneline`, each recall hit carries its exchange frame (`↳` lines), the cut is
returned as a ranked value, and the bench scores the answering turn. The
fork's OMP citation caveats are kept. `cargo update` then moved 12 compatible
packages (arc-swap 1.9.5, crc32fast 1.5.5, exr 1.74.3, fixedbitset 0.5.9,
io-uring 0.7.16, itoa 1.0.19, jiff/jiff-static 0.2.42, jiff-core 0.1.4, loom
0.7.3, syn 3.0.10, uuid 1.29.2) and dropped duplicate versions.
`funes recall --candidates` is still present.

OMP 18.18.6 marks parent IRC steers delivered to subagents as user messages
carrying `parentIrc: {from, body}`. The OMP reader now allowlists that field on
agent-attributed user messages (regression tests in
`tests/local_source_normalize.rs`). On one inventory snapshot (1077 OMP
sources) the 18.18.0 build (`cb23e953`) and this build report identical
outcomes: 980 complete, 79 `incomplete_turn`, 18 `unknown_content_schema`, no
rejected sources.

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`) pass, and `cargo test --profile ci --no-fail-fast` (lld,
`RUST_MIN_STACK=16777216`, one test thread) passes all 429 tests across 44
suites plus doc-tests, including the 32 `add_fifth_integration` tests against
the `/tmp`-extracted Arch Expect 5.45.4. `scripts/test-install.sh` passes.
`HF_FUNES_TEST_TOKEN` stays empty, so credential-gated Hub tests return early.
No `funes update`, `funes push`, release tag/artifact, Hugging Face upload, or
memory publication is part of this refresh. AI-assisted by Claude.

### November 11, 2026 OMP 18.18.9 stable consumer refresh

The isolated `update-stable18189` branch starts from `update-stable18186`
(`efdde67`, the 18.18.6 refresh). Upstream `huggingface/funes` main has no
commits beyond the last merge (`v1.9.1` is already included), so nothing is
merged. `cargo update` (`ad07a49`) moved 17 compatible packages (bit_field
0.10.4, const-oid 0.10.3, hf-xet/xet-* 1.8.1, jiff/jiff-static 0.2.43,
jiff-core 0.1.5, prost/prost-build/prost-derive/prost-types 0.14.5,
rustls-pki-types 1.16.0, webpki-root-certs/webpki-roots 1.0.12) and dropped
prettyplease.

OMP 18.18.7–18.18.9 add no persisted session-entry or message fields, so the
OMP reader is unchanged. On one copied inventory snapshot (1,087 OMP sources)
the 18.18.6 build (`b0854901`) and this build report the same outcomes: 986–987
complete, 79–80 `incomplete_turn` and 19 `unknown_content_schema`; the
differences are live transcripts that changed between the two passes
(`source_changed`).

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`, default and `onnx`) pass, and `cargo test --profile ci
--no-fail-fast` (lld, `RUST_MIN_STACK=16777216`, one test thread) passes all
429 tests across 45 suites plus doc-tests, including the 32
`add_fifth_integration` tests against the `/tmp`-extracted, signature-checked
Arch Expect 5.45.4 (its library lives in `usr/lib/expect5.45.4`, which must be
on `LD_LIBRARY_PATH`). `scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN`
stays empty, so credential-gated Hub tests return early. No `funes update`,
`funes push`, release tag/artifact, Hugging Face upload, or memory publication
is part of this refresh. AI-assisted by Claude.

### November 12, 2026 OMP 18.19.0 stable consumer refresh

The isolated `update-stable18190` branch starts from `update-stable18189`
(`e69bf11`, the 18.18.9 refresh) and merges upstream `huggingface/funes` main
`7250df3` (`2152045`): 1.12.0+dev, live Hub tests with per-test scratch repos,
and recall pooling that gives each block type an equal share
(`share_by_type`). The only conflict was the `Search::rank` doc comment in
`src/commands/recall.rs`; the resolution keeps both upstream's
`share_by_type` note and this fork's OMP provenance note. `cargo update`
locked no new versions.

OMP 18.19.0 adds no persisted session-entry or message fields, so the OMP
reader is unchanged. On one copied inventory snapshot (1,093 OMP sources) the
18.18.9 build (`ad07a496`) and this build report the same outcomes: 991
complete, 80–81 `incomplete_turn` and 19 `unknown_content_schema`; the
differences are live transcripts that changed between the two passes
(`source_changed`).

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`, default and `onnx`) pass, and `cargo test --profile ci
--no-fail-fast` (lld, `RUST_MIN_STACK=16777216`, one test thread) passes all
432 tests across 45 suites plus doc-tests, with the `/tmp`-extracted,
signature-checked Arch Expect 5.45.4 on `PATH` and `usr/lib/expect5.45.4` on
`LD_LIBRARY_PATH`. `scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN`
stays empty, so credential-gated Hub tests return early. No `funes update`,
`funes push`, release tag/artifact, Hugging Face upload, or memory publication
is part of this refresh. AI-assisted by Claude.

### November 12, 2026 OMP 18.20.0 stable consumer refresh

The isolated `update-stable18200` branch starts from `update-stable18190`
(`c3ad8bf`, the 18.19.0 refresh). Upstream `huggingface/funes` main has
nothing new to merge. `cargo update` (`d58f34e`) refreshes `errno`, `prost`
(and `-build`/`-derive`/`-types`), `rmcp` (and `-macros`), `rustls-webpki`,
`ureq`, `zstd`, `zstd-safe` and `zstd-sys` within semver.

OMP 18.20.0 adds no persisted session-entry or message fields (its session
changes are event-loop phase instrumentation around rewrites), so the OMP
reader is unchanged. On one copied inventory snapshot (1,100–1,101 OMP
sources) the 18.19.0 build (`2152045a`) and this build report the same
outcomes: 999–1,000 complete, 80–81 `incomplete_turn` and 19
`unknown_content_schema`; the differences are live transcripts that changed
between the two passes (`source_changed`).

`cargo fmt --check` and both clippy configurations (`--profile ci`, `-D
warnings`, default and `onnx`) pass, and `cargo test --profile ci
--no-fail-fast` (lld, `RUST_MIN_STACK=16777216`, one test thread) passes all
432 tests across 45 suites plus doc-tests, with the `/tmp`-extracted,
signature-checked Arch Expect 5.45.4 on `PATH` and `usr/lib/expect5.45.4` on
`LD_LIBRARY_PATH`. `scripts/test-install.sh` passes. `HF_FUNES_TEST_TOKEN`
stays empty, so credential-gated Hub tests return early. No `funes update`,
`funes push`, release tag/artifact, Hugging Face upload, or memory publication
is part of this refresh. AI-assisted by Claude.

### November 17, 2026 OMP 18.22.1 stable consumer refresh

Merges 25 upstream `huggingface/funes` commits. Upstream's `perf(index): leave
secret redaction to push` is not taken: this fork keeps index-time TruffleHog
redaction and the per-source scanner receipts the OMP bridge reports, while
adopting upstream's typed `lock::Busy` (exit 75 with its message), per-batch
state writes, and first-piece block dedup. Because an OMP chunk budget can
store a block's later pieces without its first, a re-read block admits only
pieces the memory lacks. `cargo update` refreshes 65 lock entries within
semver (datafusion 54.2, rmcp 3.11, jiff, mio, uuid and others).

OMP 18.22.1 drops the optional `seanceSource` header field and adds no
persisted entry fields the reader depends on. On one copied inventory snapshot
of 1,210 OMP sources the previous build (`d58f34e2`) and this build report the
same outcomes: 1,093–1,094 complete, 86 `incomplete_turn` and 29
`unknown_content_schema`; the difference is a live transcript
(`source_changed`).

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 436 tests across 45 suites (the
contention test was rerun after aligning the busy message), with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4. `scripts/test-install.sh`
passes. `HF_FUNES_TEST_TOKEN` stays empty. No `funes update`, `funes push`,
release artifact, Hugging Face upload, or memory publication is part of this
refresh. AI-assisted by Claude.

### November 20, 2026 OMP 19.0.1 stable consumer refresh

Merges upstream `huggingface/funes` `0d00729` (CI workflow action bump
only; it touches no Rust source, so the pinned build revision predates it).
`cargo update` refreshes 20 lock entries within semver (bstr, clap, regex,
serde_with, smallvec, pin-project and others; jiff 1.0 enters as a new
transitive dependency).

OMP 19.0.0/19.0.1 add optional `model_usage` fields (`duration`, `ttft`,
`judgment`, `completion`) and `custom_message.excludeFromContext`; the reader
already passes both entry types through without indexing their payloads, and
no `message` fields changed. On one copied inventory snapshot of 1,284 OMP
sources the previous build (`b4816cb9`) and this build report the same
outcomes apart from live transcripts: 1,146–1,148 complete, 88
`incomplete_turn`, 29 `unknown_content_schema`, 11 `missing_session_header`,
6 `incomplete_write`, and 2–4 `source_changed`.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 436 tests across 45 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4. `scripts/test-install.sh`
passes. `HF_FUNES_TEST_TOKEN` stays empty. No `funes update`, `funes push`,
release artifact, Hugging Face upload, or memory publication is part of this
refresh. AI-assisted by Claude.

### November 30, 2026 OMP 19.4.0 stable consumer refresh

Merges 15 upstream `huggingface/funes` commits through `851fa8d`, including
the native Windows port, MCP model release after 15 idle minutes, the shared
model cache move, registry refresh fixes, and the `add.md`/`automation.md`
docs fold. Conflict resolutions keep this fork's choices: GitHub Releases stay
the only software distribution target (the upstream Hugging Face bucket
publish step and bucket imports are not adopted), the OMP index error path and
local-source dispatch in `main` are unchanged (upstream's `configure_hf_home`
call, a no-op off Windows, runs after the source early return), and the
index-time scanner batching test keeps its assertions with upstream's
cross-platform scanner stub. Upstream's deletion of `docs/automation.md` is
accepted; `docs/push.md` already states the index-time redaction. `cargo
update` refreshes 44 lock entries within semver (rmcp 3.12, hyper 1.13,
zstd-sys 2.2/zstd 1.6, clap, jiff and others).

OMP 19.1.0–19.4.0 add optional session-header fields (`origin`,
`inheritedThroughEntryId`, `forkBaseline`), AI-credit counters on
`session_init`, and tool-approval records as `custom` entries
(`tool_approval_requested`/`tool_approval_resolved`); no `message` fields the
reader indexes changed. On one copied inventory snapshot of 1,290 OMP sources
the previous build (`fc3aac56`) and this build report the same outcomes apart
from live transcripts: 1,150 complete, 88 `incomplete_turn`, 31
`unknown_content_schema`, 13–14 `missing_session_header`, 6
`incomplete_write`, and 1–2 `source_changed`.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 446 tests across 46 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4. `scripts/test-install.sh`
passes. `HF_FUNES_TEST_TOKEN` stays empty. No `funes update`, `funes
push`, release artifact, Hugging Face upload, or memory publication is part of
this refresh. AI-assisted by Claude.

### December 2, 2026 OMP 19.4.1 stable consumer refresh

Builds on `87289b3` (settled incomplete OMP receipts: a truncated final record,
missing session header or missing owner is recorded as `settled_by` and not
re-read until the source or a recorded dependency changes; copied subagent
transcripts no longer steal each other's provenance sidecar) and merges 17
upstream `huggingface/funes` commits through `274ebcd` (OS tag in the Hub
User-Agent, dropped under `DO_NOT_TRACK`; installation docs gathered in
`docs/installation.md`; `bind local` unbind; empty-memory refusal). The only
conflict is the README install section, which keeps this fork's GitHub
Releases table. `cargo update` refreshes 10 lock entries within semver
(backon, blake3, http, jiff, rustls and others).

Current OMP transcripts carry two fields the reader rejected as
`unknown_content_schema`: `requestId` (the provider request id) on assistant
messages and `parentToolCallId` (the spawning tool call) on a child
`session_init`. Both are accepted as strings and never exposed. On one copied
inventory snapshot of 1,350 OMP sources the previous build (`87289b30`) reports
1,150 complete, 87 `incomplete_turn`, 79 `unknown_content_schema`, 28
`missing_session_header` and 6 `incomplete_write`; this build reports 1,194
complete, 91 `incomplete_turn`, 31 `unknown_content_schema`, 28
`missing_session_header` and 6 `incomplete_write`.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 452 tests across 46 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4. `scripts/test-install.sh`
passes under `/bin/sh`. `HF_FUNES_TEST_TOKEN` stays empty. No `funes update`,
`funes push`, release artifact, Hugging Face upload, or memory publication is
part of this refresh. AI-assisted by Claude.

### December 4, 2026 OMP 19.4.4 stable consumer refresh

Builds on `update-stable1941` (`06fcb9c`) and merges 11 upstream
`huggingface/funes` commits through `3847781` (MCP instructions ask the agent
to recall the user's guidelines before a new action; recall headers slice the
session-id prefix by character; benchmark scorers dropped). The only conflict
is the recall header in `src/ui/render.rs`: OMP hits keep their full session
id (UUIDv7 prefixes collide across OMP sessions) and other harnesses use
upstream's `short_session_id`. `cargo update` refreshes 14 lock entries within
semver (anstream/anstyle, cc, rmcp, rustls and others).

OMP 19.4.4 persists four fields the reader rejected as
`unknown_content_schema`: `richText` (the composer's structured prompt) on
user messages, `errorModelScoped` on failed assistant replies, the
`sampling_change` entry (session sampling overrides), and `memory` on a child
`session_init`. Each is accepted only on its own carrier and with its own
shape, and none is exposed; the user's provider `content` stays the only
evidence. On one copied inventory snapshot of 1,370 OMP sources the previous
build (`2595b78e`) reports 1,207 complete, 90 `incomplete_turn`, 33
`unknown_content_schema`, 34 `missing_session_header` and 6
`incomplete_write`; this build reports 1,208 complete and 32
`unknown_content_schema` (the snapshot's only 19.4.4 transcript moves to
complete; the remaining 32 predate 19.4.2), with the other counts unchanged.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 454 tests across 46 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4. `scripts/test-install.sh`
passes under `/bin/sh`. `HF_FUNES_TEST_TOKEN` stays empty. No `funes update`,
`funes push`, release artifact, Hugging Face upload, or memory publication is
part of this refresh. AI-assisted by Claude.

### December 7, 2026 OMP 19.4.8 stable consumer refresh

Builds on `update-stable1944` (`96c8656`); upstream `huggingface/funes` has no
new commits since `3847781`. `cargo update` refreshes 11 lock entries within
semver (ahash, getrandom, memchr, serde_json, ureq and others).

OMP 19.4.8 records three child `session_init` fields the reader rejected as
`unknown_content_schema`: `skills` and `hiddenSkills` (the subagent's skill
allowlist, string arrays) and `taskEffortCeiling` (a boolean). Each is accepted
with its shape checked and none is exposed. The new header fields
`forkTrigger`, `forkedAt` and `branchOf` were already tolerated, because header
keys are not schema-checked; the reader test now pins that. On one copied
inventory snapshot of 1,414 OMP sources the previous build (`b5f24979`) and
this build report identical outcomes (1,245 complete, 90 `incomplete_turn`, 32
`unknown_content_schema`, 40 `missing_session_header`, 6 `incomplete_write`,
1 `oversized_source`) with the same `unknown_content_schema` sources; no
transcript in the snapshot carries the new child fields yet.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 454 tests across 46 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4. `scripts/test-install.sh`
passes under `/bin/sh`. `HF_FUNES_TEST_TOKEN` stays empty. No `funes update`,
`funes push`, release artifact, Hugging Face upload, or memory publication is
part of this refresh. AI-assisted by Claude.

### December 10, 2026 OMP 19.4.11 stable consumer refresh

Builds on `update-stable1948` (`f02816f`) and merges 17 upstream
`huggingface/funes` commits through `725c363` (`funes export` to ATIF,
`--repo` matching every turn, optional `model`/`is_error` turn fields and
nullable `tool_use_id`/`cwd` chunk columns that evolve an existing dataset on
append, one codegen unit per dependency). The merge was clean; the OMP reader
leaves the new `model` and `is_error` fields unset, so chunk identity is
unchanged. `cargo update` refreshes 30 lock entries within semver (rmcp
3.13.0, serde 1.0.230, hyper 1.13.1, xet 1.8.2 and others).

OMP 19.4.11 records fields the reader rejected as `unknown_content_schema`:
child `session_init` `mcpServers` (the subagent's MCP server allowlist, a
string array) and `cacheRetention` (`auto`, `short`, `long` or `none`);
assistant `errorInternal` (a boolean), `providerRetries` (objects of `at`,
`attempt`, `delayMs` and optional `maxAttempts`, `status`, `reason`) and
`longestSilenceMs` (a number); and tool-result `collapsedAt` (a number, set
when context shaking collapses a tool exchange). Each is accepted only on its
own role with its shape checked, and none is exposed. A collapsed exchange
also appends an OMP-authored `[collapsed N tool calls …]` note to the
assistant's text, which reads as ordinary assistant text. On one copied
inventory snapshot of 1,422 OMP sources the previous build (`63f415df`) and
this build report identical outcomes (1,251 complete, 90 `incomplete_turn`,
32 `unknown_content_schema`, 42 `missing_session_header`, 6
`incomplete_write`, 1 `oversized_source`); no transcript in it carries the
new fields yet. A copy of the live semantic memory (20,526 chunks, 1,309 sessions) was read,
appended with a 19.4.11 transcript and compacted by this build, and the
previous build still read the evolved copy.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 470 tests across 47 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh`. `HF_FUNES_TEST_TOKEN` stays
empty. No `funes update`, `funes push`, release artifact, Hugging Face upload,
or memory publication is part of this refresh. AI-assisted by Claude.

### December 11, 2026 OMP 19.5.1 stable consumer refresh

Builds on `update-stable19411` (`01b89d6`) and merges 9 upstream
`huggingface/funes` commits through `eb580f8` (lance 15.0.0, recall probing
every vector index partition, keeping a re-logged turn's copies apart when
rebuilding blocks, English and multilingual text-index stop words pinned to
NLTK's and lance 13's lists, and no `protoc` build dependency). The only
conflict was `Cargo.lock`, resolved to upstream's lock; `cargo update` then
moves 308 lock entries within semver (rmcp 3.13.0, tokio 1.54.1, hyper
1.13.1, ort 2.0.0-rc.13 and others). The first write with this build
rebuilds an existing memory's text index to align its stop words.

OMP 19.5.1 records fields the reader rejected as `unknown_content_schema`:
child `session_init` `context` (the spawning task call's shared context, a
string carried only by the child's system prompt); tool-result
`collapsedStub` (a boolean on the stub a collapsed tool exchange leaves
behind); and, with refusal dumps enabled, assistant `refusalTimeline` (a
payload-free object of `source` `sse`/`sdk`, `clock` `fetch`/`client`,
numeric `startedAt` and `events` with numeric `elapsedMs`, string `event`
and known counter fields). Each is accepted only on its own role with its
shape checked, and none is exposed. A real 19.5.1 subagent transcript was
`unknown_content_schema` under the previous build (`8444d01b`) and `complete`
under this one. On one copied inventory snapshot of 1,432 OMP sources both
builds report identical per-source outcomes (1,258 complete, 90
`incomplete_turn`, 32 `unknown_content_schema`, 45 `missing_session_header`,
6 `incomplete_write`, 1 `oversized_source`). A copy of the live semantic
memory (20,650 chunks, 1,315 sessions) was recalled, appended with 19.5.1
transcripts and compacted by this build, and the previous build still read
and recalled from the result.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 481 tests across 47 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh`. `HF_FUNES_TEST_TOKEN` stays
empty. No `funes update`, `funes push`, release artifact, Hugging Face upload,
or memory publication is part of this refresh. AI-assisted by Claude.

### December 13, 2026 OMP 19.6.0 stable consumer refresh

Builds on `update-stable1951` (`38ff029`); upstream `huggingface/funes` main
(`eb580f8`) has no new commits. `cargo update` moves 7 lock entries within
semver (aws-lc-rs 1.20.0, aws-lc-sys 0.48.0, indexmap 2.15.0, openssl-macros
0.1.2, socket2 0.6.7, tokio 1.54.2; `fs_extra` dropped).

OMP 19.6.0 lets user content carry `audio` blocks (string `data`, usually a
blob reference, string `mimeType`, optional `format` `{type, sampleRate}`,
numeric `durationSeconds`, string `sourcePath`) and client-backed `video`
references (string `videoId`, `sourcePath` and `mimeType`, optional image
`preview` and numeric/boolean `metadata`). The local source rejected both as
`unknown_content_schema` and the semantic reader marked the source
incomplete. Both are now accepted on user content only, shape-checked in the
local source, and never exposed. Compaction entries gain an `idle` cause,
which the reader already treats as a boundary without inspecting it. A real
OMP 19.6.0 transcript with audio, video and an idle compaction is
`unknown_content_schema` under the previous build (`84c80f4e`) and
`complete` under this one. On one copied inventory snapshot of 1,446 OMP
sources both builds report identical per-source outcomes (1,268 complete, 90
`incomplete_turn`, 49 `missing_session_header`, 32 `unknown_content_schema`,
6 `incomplete_write`, 1 `oversized_source`). A copy of the live semantic
memory (20,777 chunks, 1,325 sessions) was recalled and appended with 19.6.0
transcripts by this build (receipt complete, no issues), and the previous
build still recalled from the result.

`cargo fmt --check` and both clippy configurations pass, and `cargo test
--profile ci --no-fail-fast` passes all 484 tests across 47 suites, with the
`/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh`. `HF_FUNES_TEST_TOKEN` stays
empty. No `funes update`, `funes push`, release artifact, Hugging Face upload,
or memory publication is part of this refresh. AI-assisted by Claude.

### December 15, 2026 OMP 19.7.0 stable consumer refresh

Builds on `update-stable1960` (`04701e9`) and merges upstream
`huggingface/funes` main (`1dd6734`: three CI-only commits for the AWS
runners). `cargo update` moves 18 lock entries within semver (rmcp 3.15.0,
tracing 0.1.45, tracing-subscriber 0.3.24, zlib-rs 0.6.10 among them;
`combine` and the `windows-*` 0.100 crates dropped).

OMP 19.7.0 journals the session's model preset as a `model_preset` entry
(`preset` string or null, optional `roles` map of string-or-null models,
optional string `defaultThinkingLevel`) and records the tool declaration an
OpenAI Responses request kept stable as `responsesToolControls`
(`messageIndex`, string arrays `declared` and `added`) on assistant replies.
The local source rejected both as `unknown_content_schema` and the semantic
reader marked `model_preset` sources incomplete. Both are now accepted,
shape-checked in the local source, and never exposed. The semantic reader
also tolerates `sampling_change` (OMP 19.4.4) and the local source
`service_tier_change`, settings metadata OMP still writes; neither appears in
the local archive yet. Voice `live-transcript`/`live-call` custom entries and
the `committed-head` replay entry are `custom` entries, already retained as
lineage without exposing their data.

A copy of a real OMP 19.7.0 transcript extended with a `model_preset` entry
and a `responsesToolControls` reply is `unknown_content_schema` under the
previous build (`6d501a68`) and `complete` under this one; the previous
semantic reader rejects it and this one indexes it. On one copied inventory
snapshot of 1,456 OMP sources both builds report identical per-source
outcomes (1,275 complete, 91 `incomplete_turn`, 51 `missing_session_header`,
32 `unknown_content_schema`, 6 `incomplete_write`, 1 `oversized_source`). A
copy of the live semantic memory (20,897 chunks, 1,333 sessions) was appended
with that transcript by this build (7 chunks) and recalled, and the previous
build still recalled from the result.

`cargo fmt --check` and both clippy configurations pass with no warnings, and
`cargo test --profile ci --no-fail-fast` passes all 489 tests across 47
suites, with the `/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh`. `HF_FUNES_TEST_TOKEN` stays
empty. No `funes update`, `funes push`, release artifact, Hugging Face upload,
or memory publication is part of this refresh. AI-assisted by Claude.

### December 17, 2026 OMP 19.7.1 stable consumer refresh

Builds on `update-stable1970` (`1171f25`) and merges upstream
`huggingface/funes` main (`3d02a04`: the `cuda` backend, which runs the
embedder and the reranker on an NVIDIA GPU and is part of the default Linux
build, plus its CI and review commits). `cargo update` moves the lock within
semver: `cudarc` 0.19.10 and `libloading` 0.9.1 arrive with the backend,
backon 1.7.1, hmac-sha256 1.1.17 and zune-jpeg 0.5.17.

OMP 19.7.1 persists no new entry or message shapes: its session changes cover
daemon lease grace across reconnects, cold-store cache invalidation and
`task` `wake` arguments, none of which the readers depend on. Real 19.7.1
transcripts carry only shapes the 19.7.0 build already accepts. On one copied
inventory snapshot of 1,465 OMP sources both builds report identical
per-source outcomes (1,282 complete, 91 `incomplete_turn`, 53
`missing_session_header`, 32 `unknown_content_schema`, 6 `incomplete_write`,
1 `oversized_source`). A copy of the live semantic memory (21,038 chunks,
1,339 sessions) was appended with two real 19.7.1 transcripts by this build
(5 chunks) and recalled. On the local RTX 3080 Ti, recall reranked on the
GPU (about 620 MiB of device memory) in 6.1 s, against 13.5 s for the
previous build on the CPU, with the same hits. The previous build still
recalled from the result.

`cargo fmt --check` and both clippy configurations pass with no warnings, and
`cargo test --profile ci --no-fail-fast` passes all 493 tests across 47
suites, including the four GPU tests on that card, with the `/tmp`-extracted,
signature-checked Arch Expect 5.45.4-5. `scripts/test-install.sh` passes
under `/bin/sh` in a clean environment. `HF_FUNES_TEST_TOKEN` stays empty. No
`funes update`, `funes push`, release artifact, Hugging Face upload, or memory
publication is part of this refresh. AI-assisted by Claude.

### December 17, 2026 OMP 19.8.1 stable consumer refresh

Builds on `update-stable1971` (`ecbeafe`, the unreleased 19.7.1 refresh with
the upstream `cuda` backend merge; upstream `huggingface/funes` main has no
newer commits). `cargo update` moves the lock within semver: bon 3.11.0,
generator 0.8.16 and rmcp 3.16.0.

OMP 19.8.0 and 19.8.1 persist no new entry or message shapes: their session
changes cover the omp pass (`stencil`) provider, its service tiers and delta
tunnel, and a cached model catalog. Audio content blocks already existed in
19.7.1. On one copied inventory snapshot of 1,472 OMP sources the 19.7.0
build (`b05427ff`) and this build report identical per-source outcomes (1,284
complete, 93 `incomplete_turn`, 56 `missing_session_header`, 32
`unknown_content_schema`, 6 `incomplete_write`, 1 `oversized_source`). A copy
of the live semantic memory (21,070 chunks, 1,344 sessions) was appended with
a real 19.8.1 transcript by this build and recalled; the previous build
recalled the same hits from the result.

`cargo fmt --check` and both clippy configurations pass with no warnings, and
`cargo test --profile ci --no-fail-fast` passes all 493 tests across 47
suites with the `/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh` in a clean environment.
`HF_FUNES_TEST_TOKEN` stays empty. No `funes update`, `funes push`, release
artifact, Hugging Face upload, or memory publication is part of this refresh.
AI-assisted by Claude.

### December 18, 2026 OMP 19.8.2 stable consumer refresh

Builds on `main` (`ca9143d`, the 19.8.1 refresh; upstream `huggingface/funes`
main `3d02a04` has no newer commits). `cargo update` moves the lock within
semver: cc 1.15.0.

OMP 19.8.2 adds one persisted shape: a `/btw` request passed to the main agent
is now a `custom_message` entry with `customType: "btw-inject"` and
`attribution: "user"`, where it used to be a user message. The OMP reader
already accepts `custom_message` entries without a coverage issue and indexes
only user and assistant message text, so these requests are skipped like
`collab-prompt` and `skill-prompt`. A finished transcript with an appended
`btw-inject` entry and assistant reply reads as complete under both builds; a
copy of the live semantic memory (21,109 chunks, 1,349 sessions) indexed it as
one assistant chunk, and both builds recalled the same top hits. On one copied
inventory snapshot of 1,478 OMP sources the 19.8.1 build (`e361c0e4`) and this
build report identical per-source outcomes (1,289 complete, 93
`incomplete_turn`, 57 `missing_session_header`, 32 `unknown_content_schema`, 6
`incomplete_write`, 1 `oversized_source`).

`cargo fmt --check` and both clippy configurations pass with no warnings, and
`cargo test --profile ci --no-fail-fast` passes all 493 tests across 47
suites with the `/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh` in a clean environment.
`HF_FUNES_TEST_TOKEN` stays empty. No `funes update`, `funes push`, release
artifact, Hugging Face upload, or memory publication is part of this refresh.
AI-assisted by Claude.

### December 22, 2026 OMP 19.8.9 stable consumer refresh

Builds on `main` (`ad66cbf`, the 19.8.2 refresh; upstream `huggingface/funes`
main `3d02a04` has no newer commits). `cargo update` moves the lock within
semver for 11 packages, including rmcp 3.17.0, tokio 1.55.0, openssl 0.10.83
and libc 0.2.192.

OMP 19.8.9 (1,150 commits since 19.8.2) adds no persisted session entry,
custom message or content block types; the transcript-relevant changes are an
optional `titles` flag on thinking blocks, `compactedAt` on tool results and
`parentEffortCeiling` in subagent session init, none of which the OMP reader
indexes. On one copied inventory snapshot of 1,498 OMP sources the 19.8.2 build
(`cbedec6b`) and this build report identical per-source outcomes (1,304
complete, 93 `incomplete_turn`, 62 `missing_session_header`, 32
`unknown_content_schema`, 6 `incomplete_write`, 1 `oversized_source`). A
finished transcript written by OMP 19.8.9 reads as complete under both builds.

`cargo fmt --check` and both clippy configurations pass with no warnings, and
`cargo test --profile ci --no-fail-fast` passes all 493 tests across 47
suites with the `/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh` in a clean environment.
`HF_FUNES_TEST_TOKEN` stays empty. No `funes update`, `funes push`, release
artifact, Hugging Face upload, or memory publication is part of this refresh.
AI-assisted by Claude.

### December 24, 2026 OMP 19.8.14 stable consumer refresh

Builds on `main` (`528f5af`, the 19.8.9 refresh; upstream `huggingface/funes`
main `3d02a04` has no newer commits). `cargo update` moves the lock within
semver for 12 packages, including uuid 1.30.0, thiserror 2.0.24 and zstd
0.14.6.

OMP 19.8.14 (842 commits since 19.8.9) adds no entry, custom message or content
block types, but it persists three new fields that the strict source reader
rejected, discarding the whole transcript: `restoredMarkup` on signed assistant
text blocks, `errorRequiresCompaction` on assistant replies, and per-model
neuron `doses` in `sampling_change`. Two fields already written by 19.8.9 were
rejected the same way: `noop` on tool results and `parentEffortCeiling` in
subagent session init. The 19.8.9 record above listed the latter as merely not
indexed; that was wrong for this reader. All five are now accepted in their
exact shapes, on their own carriers only, and never exposed. `shakeRewriteAt`
is stamped only on in-memory projections and stays rejected.

On one copied inventory snapshot of 1,508 OMP sources the 19.8.9 build
(`222729b5`) reads 1,308 as complete and this build 1,312. The four changed
sources all moved from `unknown_content_schema` to complete; every other
outcome is identical (93 `incomplete_turn`, 64 `missing_session_header`, 32
`unknown_content_schema`, 6 `incomplete_write`, 1 `oversized_source`).

`cargo fmt --check` and both clippy configurations pass with no warnings, and
`cargo test --profile ci --no-fail-fast` passes all 494 tests across 47
suites with the `/tmp`-extracted, signature-checked Arch Expect 5.45.4-5.
`scripts/test-install.sh` passes under `/bin/sh` in a clean environment.
`HF_FUNES_TEST_TOKEN` stays empty. No `funes update`, `funes push`, release
artifact, Hugging Face upload, or memory publication is part of this refresh.
AI-assisted by Claude.
