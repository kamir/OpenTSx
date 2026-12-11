# Changelog

All notable changes to OpenTSx are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Releases are tagged `v<version>`;
entries before 3.0.0 are grouped by date.

## [Unreleased]

- Serialize pinned local KafScale metadata snapshots and refresh durable metadata before public reads. Proxy metadata
  responses retain acknowledged topic changes without waiting for watchers and propagate durable read failures.

### Changed

- The `doc` of the Avro envelopes `PortMessage`, `Barrier` and `Intervention` (`opentsx-twin`, `twin/avro/`) names
  no topic, and the `opentsx-twin-live` docs no longer list `.msgs`, `.barrier` and `.interventions` next to the event
  topic: no code writes these records to a topic. The event topic is the only topic a twin run writes; an applied
  intervention appears there only as an event of type `intervention`. Fields and the wire format are
  unchanged. `AtomSchemasTest` and `EventTopicLiveTest` fail when these docs name a topic that no code writes. The
  example event in the twin-live README and in `EventTopic` is the record the h2-chain reference run writes. The
  `opentsx-twin` docs call the envelopes the message contract, as TWIN-COUPLING-SPEC section 7 does, and the
  twin-live README names the Studio controls by their element ids.
- `LooseRunnerTest` checks variant L conformance for every scenario in the modes `SHADOW`, `WHAT_IF` and `FORECAST`:
  staleness 0 gives the run id, hash, events, KPIs, port messages and commit barriers of variant T and no stale read,
  for every what-if alternative, a forecast from mid-run and every Studio forecast, not only the run hash of
  `h2-chain`. Its per-atom transports stress atoms that exist and slow the run. Of the replaced transports, one put a
  slow processor on `balance`, which is an atom type and not an atom, and an outage on `market`, which delays no
  reader in `h2-chain` and is not an atom of `haus` and `boot`; it took the ticks of `bsp()` in every scenario.
  Another put a lag on `ely`, which is not an atom of `haus` and `boot`, so that lag added no tick there. A combined
  transport applies lag, jitter, a slow processor and an outage at once. The test fails when a stressor names no atom
  of the plan or adds no tick. TWIN-COUPLING-SPEC §10 states that `lag`, `stepTicks` and `outages` keys that are not
  atoms are not rejected and slow no atom, and a test covers it. `LooseRunner` behavior is unchanged.
- Breaking for operators: the retrieval server does not start with `--kafscale` and `--dag-runs true` without a run
  token. Set `--dag-run-token <token>` or `OPENTSX_DAG_RUN_TOKEN`; a blank value counts as none. The server fails with
  `--dag-runs true needs a run token: set OPENTSX_DAG_RUN_TOKEN or --dag-run-token` instead of printing
  `dag deployments: OPEN` and accepting `POST /v1/dags/deploy`, `/v1/dags/stop` and `/v1/systems/<id>/generate` from
  every caller. The k3s setup is unchanged: `20-configure.sh` generates the token for `RETRIEVAL_DAG_RUNS=true`. A
  `RetrievalServer` built with `Dags` and `dagWrites` true but without a token throws an `IllegalArgumentException`;
  `generatedSeries` on a server without a token throws an `IllegalStateException`. The startup line names DAG
  deployments, stops and generated series. The operator docs, the backend README and SYSTEM-DOCUMENT-SPEC 7.3 say
  that `DAG_RUN_ROLE=user` (`SAAS_DAG_RUN_ROLE` in k3s) also opens demo generators and Wayang runs to every account.
  With `DAG_RUN_ROLE=user` the SaaS backend prints at startup that every signed-in account may deploy and stop DAGs,
  run demo generators and run Wayang deployments, and that sign-up is open.
- **Breaking for operators.** `opentsx-twin-live` names the event topic of a twin run through `TopicLayout`:
  `TopicLayout.twinEvents(twin, run)` gives `tsx.<domain>.twin.<twin>.<run>.events.v1`, for example
  `tsx.wind.twin.h2-chain.h2-chain-6734f91571b28b83.events.v1`. Two deployments with different domains on one shared
  broker write different topics. `twin-live publish`, `bridge` and `demo` take `--domain` (default `wind`, as
  the other tools). The bridge serves only event topics of its domain (`TopicLayout.isTwinEvents`) and answers 400
  for every other name. The k3s component `event-bridge` passes `--domain $(OPENTSX_DOMAIN)`. The Smart Topics Studio
  has a field "Domain" in the view Event topic, takes `?domain=` and builds the name of `TopicLayout.twinEvents`.
  Twin and run ids in the name must match `[a-z0-9][a-z0-9-]*`. `EventTopic.name` and `EventTopic.isEventTopic` are
  removed; `EventPublisher` and `EventBridge` take a `TopicLayout`. `TopicLayoutTwinEventsTest` and
  `EventTopicLiveTest` pin the name, and `tools/test_twin_topic_names.py` fails when code other than `TopicLayout`
  and the Studio builds a twin event topic name. CLAUDE.md states the topic rule as `tsx.<domain>.<kind>.v<n>`, with
  `.v2` for Avro and `.v1` for JSON records.
  Migration: `twin.<twin>.<run>.events` is no longer written, and the bridge no longer serves it. Topics with that
  name stay on the broker; delete them only on a broker where you created them. The new name keeps the twin id and
  the run id: `twin.<twin>.<run>.events` becomes `tsx.<domain>.twin.<twin>.<run>.events.v1`, where `<domain>` is the
  `--domain` of the publisher (`wind` without it, `OPENTSX_DOMAIN` on k3s).
  `bin/opentsx twin-live demo --domain <domain>` prints the topic of every scenario without a broker. Start the
  bridge with the publisher's domain, open the Studio with `?domain=<domain>`, and point every consumer that reads
  the topic by name at the new name. See
  [Move consumers to the domain topic](opentsx-twin-live/README.md#move-consumers-to-the-domain-topic).

- TASK-020 U01 decisions D-T16 to D-T22 (owner, 2026-11-21). `TsxCompileContext.Boundary` loses `admitsRaw` (D-T22):
  no raw series, pair or vector and no operator with merge class `none` can feed a federated sink. Spec S1.10, S2.2
  and S2.4 state that a site has exactly one node (D-T17) and that the local worker's capabilities are trusted-local
  without a fleet qualification claim (D-T18).

- Line citations in the specs and docs point at the current code.
- Documentation, comments and example files describe the current code. Chapter 15 drops the pair windows from the
  open items, links PAIR-WINDOWS-SPEC from P8 and lists the twin variants T and L as proofs of concept. The worked
  example of chapter 16 counts twelve components and sixteen signals and names the five flows that run. The `maxAge`
  description of `opentsx.decision.v1`, rule C7 of the Wayang concept, the javadoc of `TopicLayout.clean()`, `jobs[]`
  of `GET /v1/dags`, the features topic of the KafScale feed and the five places of the Systems shell match the code.
  References to the removed German drafts, task files and their decision ids point to the English specifications or
  are removed. Links to the 2025 documentation point to the tag `v3.0.1`; the 2025 release summary of
  `opentsx-saas-backend` is removed and stays at that tag. Pages about measurement runs say that the raw files are not
  in this repository.
- OpenTSx is maintainer-led: issues are welcome, pull requests are reviewed after the change was agreed in an
  issue ([`GOVERNANCE.md`](GOVERNANCE.md), `CONTRIBUTING.md`, `.github/CODEOWNERS`).
- `tools/test_wayang_track_a_results.py` checks the public Track A record (matrix, 306 raw-file names and SHA-256
  digests, no raw files committed). The check of the raw files against the record runs when `OPENTSX_TRACK_A_DATA`
  points to them. `tools/test_public_scope.py` fails when a tracked file points to the private companion repository.
- The `metadata.json` records of three measurement runs show `~/` instead of a personal home directory.
- AGENTS.md rule 15 and CLAUDE.md: research, paper planning, task plans, roadmaps, design drafts and raw measurement
  data stay out of the repository. `tools/test_public_scope.py` also fails on tracked files in `docs/research/`,
  `docs/business/`, `docs/roadmap/`, `archive/` and `EVOLUTION/` other than TASK-020, and on files of a measurement
  run other than its reports and records. The orbit testbed and situation center plans (TASK-021, TASK-022) left
  with the other task files; `lascaris-space/README.md` and the README section on LASCARIS for Space stay.
- Align operator lessons with D-T14, D-T15 and the 81-condition ARM64
  board plan.
  Check the lesson's condition count against the executable planner; keep the
  physical ARM64 measurement open and ARMv7 outside hardware qualification.
  Bind the verified library-learning version to the current release.
  Keep conversion expressions copyable as inline code in generated lessons.
- Retain a response correlation in the validation observer until its response
  is forwarded and flushed or its client has ended the connection.
- Resolve Central dependencies and plugins in CI through a Google Cloud-hosted
  mirror. Verify endpoint selection and permanent errors offline, including a
  Central 404 response with a long Retry-After value.
- Align the Maven reactor, runtime producer identities and built-JAR launchers.
  Reject unstable or mismatched internal versions in source and staged
  JARs before publication. Use the existing CI Maven mirror, scoped dependency
  cache and retained download diagnostics in the image build.
- Pin the classpath plugin and stage compile/runtime dependencies without
  provided or test JARs in the Tools image.
- Retain Maven execution exception details, selected transport and sanitized
  cache reports before and after every Maven CI job. Check missing-plugin
  failure diagnostics offline and distinguish fresh HTTP failures from cached
  failures in the pinned Resolver tests. Historical statusless download
  failures remain undiagnosed.
- Record actual Wayang and BOM HTTP response statuses and sanitized metadata
  in CI before retry handling. Verify capture without requests or sleeps and
  preserve permanent-error handling and response content.
- Suppress native cookie-parser logging that can include complete cookie values.
  Exercise the bundled handler with a malformed-cookie fixture without network
  requests or sleeps.
- Scope Maven dependency-cache keys by workload and runtime inputs so a smaller
  job cannot freeze another job's dependency subset under an immutable key.
- Execute Rust CLI prefix fixtures through the installed shell without temporary files. Regressions rerun the exact
  fixture with an unusable temporary-directory path and retain runner-prefix and spaced-argument checks.
- Reuse separate verified caches for locked Python dependencies, the application
  wheel and the Workbench frontend. Record their input keys with current source
  provenance; execute package tests on every test invocation.
- Pin all Maven CI jobs to checksum-verified Maven 3.9.8 and check the existing download retry policy against its
  bundled HTTP transport before builds. Retain Java build and classpath log files in Wayang Compose artifacts
  after failed builds.
- Select pull request CI jobs from Maven dependencies and shared runtime/test inputs. Keep full validation on
  `master` and manual runs, run documentation links with learning checks, and require a final result that rejects
  selection failures and unexpected job skips. Unmapped paths and shared build, contract or manual changes select
  all jobs. Frontend changes also select the Python launcher checks.
- Disable the unimplemented native `persist TSB` control with an explanatory tooltip. Both panel constructors
  prevent click dispatch from this control.
- Prepare PFD JSON before writing and export it as strict UTF-8 through atomic replacement. Failed preparation,
  encoding or replacement preserves existing files; destination symbolic links are rejected and temporary files
  are cleaned up. Relative destinations and missing parent directories are supported; existing POSIX permissions
  are retained where supported.
- Stage and close SequenceFile bucket exports before replacement. Preparation failures preserve existing data
  and checksums; primary failures retain additional close and cleanup errors. Local data and checksum replacement
  remain separate atomic operations, with explicit diagnostics when checksum publication or staging cleanup fails
  after data is saved. Unsupported filesystems fail before writing; the label/Y format is retained.
- Exclude the public Proxy port and already selected private ports from isolated KafScale fixture allocation.
  The pinned build runs deterministic launcher regressions and records their source hash.
- Keep committed offsets monotonic in the pinned local KafScale metadata overlay.
  Conditional updates retain newer flush progress and propagate storage failures.
- Route local KafScale producers and test fixtures through the v1.6.0 Proxy. Build the pinned broker, Proxy and
  isolated metadata launcher without building an image. Compose exposes the Proxy endpoint; the development
  MinIO stack requires private `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` environment values.
- Route Track A evaluation clients through the same guarded Proxy bundle and record its transport provenance.
  Archived measurement samples retain their recorded source and runtime hashes.
- Require a verified Proxy bundle and private MinIO environment before the k3s probe starts local KafScale.
- Show the plant explorer prototype (`docs/prototypes/anlagen-explorer.html`) in English. The page no longer links
  to the removed concept document.
- Remove unused frontend plotting packages and their mapping dependencies.
  Workbench charts use browser Canvas and SVG; the lockfile regression rejects
  unsupported MapLibre runtime releases.

### Added

- The Workbench package in `deploy/local-cp` runs on `linux/amd64` as well as `linux/arm64`. `workbench.py` reads
  the platform from the Docker server for `lock`, `build` and `test` and fails with `unsupported Docker platform`
  for any other platform. `settings.json` has no `platform` key and pins one Python image per platform in
  `python_image`. Each platform has its own lock: `requirements.lock` is now `requirements.linux-arm64.lock` with
  unchanged content, `requirements.linux-amd64.lock` is new, and `lock` writes only the lock of the Docker server
  platform. The build writes `OPENTSX_WORKBENCH_PLATFORM` to the generated env file and both Compose files take the
  service platform from it. An env file of an earlier build needs a new `build` before `up`. The standalone analysis
  CI job runs the browser acceptance on native AMD64 and ARM64 runners and uploads the artifacts
  `standalone-analysis-linux-amd64` and `standalone-analysis-linux-arm64`.

- Shared execution assignment: optional `outputs` (D-T21) with `binding`, `topic`, `partitionCount`, `port` and
  `kind` (`sink` or `repartition`), in the schema, Java `ExecutionAssignments`, Rust `tsx-contracts` and 14 new
  shared vectors (91 in total). New refusal code `assignment.output`; a set refuses an output topic with two
  writers as `assignment.ownership`. The Rust worker, signed runs, Rust sites and JVM sites refuse assignments with
  `outputs` until the fragment cutter and the runtimes write them.

- Catalog cards declare `key` (D-T20, spec S1.4, `opentsx.processor.v1` schema): `preserve` for decode, segments,
  SAX, DQ results and statistics; `derive-1to1` for the cleaning, model and feature operators; `regroup` for
  `align.vector`, `pair.xcorr` and `pair.es`. `SystemDocTest` requires the field on every catalog 1 operator and
  exactly these three regrouping operators. The frozen vector hashes do not change.

- TASK-020 U01 data edges: tests that a Rust fragment naming a second source topic is refused
  (`a_fragment_reading_two_topics_is_refused`), that the bounded Rust lowering refuses `pair.xcorr`, `pair.es` and
  `align.vector` with an exact message, and that a raw pair or vector cannot feed a federated sink. No production
  code changes.

- TASK-020 U01 membership: expected membership (`federation.expectedAssignments`) refuses one node listed for two
  sites, in Java `RunnerPlan` and Rust `site_plan.rs` (spec S2.4). `ConformanceMembershipTest` covers a
  report from another node, reports outside the plan or from the future, an unknown or extra check, repeated topic
  rows and repeated or unsorted series IDs.

- TASK-020 U01 delivery cursor: `TsxPlanServiceDeliveryCursorTest` and the Rust agent test
  `agent_cursor_follows_the_site_sequence_across_jobs_through_restart_and_duplicate_ack` deliver job A at version 10
  and then job B at version 1 to one site, restart, and repeat the acknowledgement. Job B is delivered and run, the
  cursor is the site's delivery sequence, and a repeated identical acknowledgement is accepted while a changed one is
  refused. Both tests fail when the cursor follows `planVersion`. No production code changes.
- `tsx-runner` site configuration field `profile` (`ground` or `orbit`). In the `orbit` profile `agent` and
  `run --plan` keep a plan running when a status record cannot reach the plan service: the record goes to a durable
  outbox in the state directory, bounded to 5,760 records, and buffered records are sent oldest first before newer
  and terminal records. A full outbox stops the plan. The `ground` profile, also used without the field, still
  stops a plan when a heartbeat fails.
- The workbench Deployments panel lists the `jobs` of `GET /v1/dags` apart from the deployments: job id, track, site
  when present, state, input record count and report age. A job in any state but `stopped` or `failed` without a
  report for 120 s is flagged. Jobs have no Stop, because Track A and B do not read the control topic.
- English normative specifications for the rules that code, tests and `systems/` cite:
  [`VECTOR-AND-DAG-SPEC.md`](docs/datamodel-2026/VECTOR-AND-DAG-SPEC.md),
  [`SYSTEM-DOCUMENT-SPEC.md`](docs/datamodel-2026/SYSTEM-DOCUMENT-SPEC.md),
  [`DECISION-CARD-SPEC.md`](docs/datamodel-2026/DECISION-CARD-SPEC.md),
  [`TWIN-COUPLING-SPEC.md`](docs/datamodel-2026/TWIN-COUPLING-SPEC.md) and
  [`PAIR-WINDOWS-SPEC.md`](docs/datamodel-2026/PAIR-WINDOWS-SPEC.md). Each states the implemented behavior, verified
  against the code with file and line references. Code comments, schema descriptions, `systems/` YAML and READMEs
  that cited the German design documents 07, 11, 14 and 15 or TASK-015 now cite these files.

- `lascaris-space/`: home of the OpenTSx components for in-orbit computation on LASCARIS for Space, with the
  components it holds, the modules that stay responsible for the runner, Wayang and the Workbench, and the contracts
  it keeps. It contains no code yet. The README section "Take time series into orbit with LASCARIS for Space" states
  the direction: series from orbit in the ground Workspace, identity by series key, provenance to the declared source,
  and what provenance and signed downlink chunks do and do not guarantee for training data.
- Planned task TASK-022, situation center: in-orbit nodes
  with a KafScale and `tsx-runner` sidecar, the ground station as hub and discovery point, a component state model
  whose liveness follows predicted passes, a Workbench situation page, and later a decentralized registry and
  cooperating situation centers. Phase L0 is an orbit profile in which a failed status report no longer stops a plan.
- Planned task TASK-021, orbit testbed: a homelab testbed with a
  Jetson Nano as onboard computer and a Synology NAS as ground station, a satellite simulator writing an onboard
  ring buffer, an emulated space-ground link driven by computed passes, and phases P0 to P6 up to the D-T13 CPU
  fallback path. Phase P0 prepares the board with the Jetson runbook and board tools of D-T14. No implementation
  yet.
- Lag for the B4.2 board sampler: `BoardWorkload track-a` and `track-b` take `--lag-file` and write the run's lag,
  input records minus processed records, twice per second. `tools/board_lag.py` (Python 3.6) prints it for
  `board_resource_sampler.py --lag-command` and fails on a stale or malformed value.
- `opentsx-wayang`: output proof for the B4.2 board measurement. `BoardOutputProofTest` reads a condition's output
  topic, requires that every output series equals the first records of the reference output of the same feed, field
  for field (`BoardOutputs`, `BoardReference`), checks the input digest, and only then writes JUnit XML with the
  binding properties `opentsx.sourceCommit`, `opentsx.conditionId`, `opentsx.artifactSha256` and `opentsx.inputSha256`.
  `BoardWorkloadIntegrationTest` now holds both tracks to that reference instead of comparing record counts.
- `opentsx-wayang`: workload driver `org.opentsx.wayang.board.BoardWorkload` for the B4.2 board measurement. It
  writes the paced deterministic feed, runs the pass-through, clean or statistics chain on Track A (Wayang increments
  through the new `DagToWayang.incrementPlan`) or on Track B (`tsx-runner serve --profile measurement`), and reports
  the measured process id, the first fetch and the first output as JSON lines.
- TASK-020 D-T15 (owner, 2026-11-20): B4.2 measures three chains (pass-through, clean, statistics) on a paced
  feed of one sample per series and second. `wayang_board_evaluation.py` plans 81 conditions with a `chain`
  field and the feed rate in its protocol, and refuses evidence with a missing chain or a different feed between
  comparable conditions.
- `tsx-runner serve --profile measurement`: an opt-in worker profile for the B4.2 board measurement. It admits
  requests of up to 4,390,912 bytes with 16,384 series, 100,000 records, 4,000,000 samples, 64 MiB of input and
  output and 256 MiB of state; `GET /v1/capabilities` reports the profile. Requests cannot select or widen it, and
  the default `standard` profile keeps its ceilings (`tests/measurement_profile.rs`).
- Shared execution-assignment contract: a source or fragment DAG text may have 524,288 UTF-8 bytes (was 32,768)
  and the envelope 2,162,688 bytes (was 65,536), equally in Java `ExecutionAssignments`, Rust `tsx-contracts`
  and the schema. A source inventory of 16,384 series ids fits, which B4.2 needs at 10,000 series. Runtime
  request limits and the UI rollout's 32,768-byte DAG limit are unchanged. Size-boundary vectors store their
  padding as an `expand` marker, so the vector file the Rust runner embeds stays small; new cases cover a
  source and a fragment text exactly at and one byte above the limit.
- `tsx-runner`: regression test `tests/stats_increments.rs` shows that B2 statistics run as local increments:
  across a worker restart the increments emit the closed windows byte for byte as one bounded run, without its
  final flush. The B2 request ceilings (1,024 series, 1 MiB state) are unchanged.
- TASK-020 D-T14 (owner, 2026-11-20): B1.2 and B4.2 need no ARMv7 hardware. The native x86_64 and ARM64 CI
  jobs meet B1.2; the ARMv7 artifact stays built and QEMU-tested but is not hardware-qualified. B4.2 is measured
  on one physical ARM64 board. Under D-T15, `wayang_board_evaluation.py`
  plans 81 conditions and refuses ARMv7 and AArch32 boards. The
  `tools/board_identity.py` and `tools/board_resource_sampler.py` tools record
  the board and the one-second
  RSS, CPU and lag samples in the validator's formats (Python 3.6, for JetPack 4.6), and the
  [Jetson runbook](docs/devguide/integration/wayang-board-jetson.md) prepares a Jetson Nano 4 GB for B4.2.
- Artifact-embedded WASM `convert.unit` in the local Rust cleaning pipeline,
  with Wasmtime 50.0.1/Pulley, fixed fuel, memory and stack bounds, no host
  imports and no native conversion fallback. Resource-limit and shared-vector
  regressions retain existing numerical, record and checkpoint contracts.
  Manual and generated conversion lessons distinguish this local binding
  from signed fleet admission and open physical ARM64/ARMv7 acceptance.

- Catalog `tsx-catalog/1` records the SHA-256 of each operator's vector file, with the new schema
  `opentsx.catalog.v1`. `SystemDocTest` fails when a vector file changes without a new operator version and a new
  catalog (S1.1.3). No operator, version or vector file changes.

- Demo entry page linking local thermal, finite forecast and Windpark
  journeys to prerequisites, acceptance checks and a recording tied to its
  tested revision.

- Record the finite Workbench browser journey as WebM video and a Playwright
  trace. Require matching clean source and runtime identities before and after
  capture, verify numerical exports and hash the evidence in a recording manifest.

- Bounded mixed W3 acceptance harness with two Java sites and an actual
  qualified Rust CLI site, runtime-bound aggregate admission, complete
  partial/window evidence and six canonical-merge arrival orders. Separate
  exact-binary64 sketch cases retain shared vectors and identify boundary,
  zero-bucket and collapsed-tail accuracy domains without widening the
  moments criterion. Board evaluation tooling prepares the fixed 81-condition
  ARM64 matrix and validates supplied evidence integrity. The physical ARM64
  B4.2 measurement remains open under D-T14. Manual and learning
  metadata keep these execution and hardware scopes separate.

- Check tools-image identity, packaged Windpark startup and numerical replay
  before publication. Pull published digests on native AMD64 and ARM64 runners
  and retain receipts and cleanup evidence. Supply a named Hadoop account while
  retaining runtime UID and GID 10001.

- Add a deterministic local windpark demo with healthy, fault and curtailed
  turbines. Persist real Iceberg episodes through a SQLite catalog and verify
  replay against full payload hashes and recalculated underperformance results.

- Standalone analysis package through the existing launcher with
  `--profile finite`, its own Compose project, network and runtime volume.
  Locked artifacts serve the Workbench and finite numerical API without CP
  or MLflow. Browser acceptance fits and exports a checked synthetic result.

- Owner decision D-T13 in
  [`EVOLUTION/TASK-020-wayang-ts-operators.md`](EVOLUTION/TASK-020-wayang-ts-operators.md), accepted on 2026-11-20:
  FPGA kernels on raw sensor data run as Tier 3, behind the Rust runner and for data reduction only. The record states
  the concept 09 boundary it changes, the partial and finish numerics, the `runtimes.fpga` key, the `raw` port, signed
  kernel packages, the first kernel pack, the admission gate per kernel, and that the contract changes ship with the
  first kernel.
- Study on running OpenTSx operators in orbit
  (`docs/research/02-WAYANG-FPGA-OPERATORS-FOR-SPACE.md`):
  no tool compiles the Python operators to FPGA logic; a bounded streaming subset can be reimplemented as FPGA kernels
  behind the Rust runner, with Wayang planning and signing on the ground. Covers toolchains, space-grade hardware,
  in-orbit platform services, onboard logs, space-ground transport, pre-flight test environments and a roadmap.
- Study on earth-plus-orbit data product architecture
  (`docs/research/03-EARTH-ORBIT-DATA-PRODUCT-ARCHITECTURE.md`):
  ground service APIs (SQL, graphs, key-value, Flink or Spark, Kubernetes, S3) are not a cross-tier standard for orbit;
  standardize a contract-first boundary of sealed, signed log segments and signed plans, and allow small embedded
  engines inside the payload partition. Includes a two-sided debate with fact checks, six options and a decision guide.
- Standalone finite numerical service through `serve-finite`, with optional
  built Workbench assets and no broker or model-registry clients at startup.
  API requests retain bounded numerical execution and explicit errors;
  unavailable connected functions return HTTP 503.

- Local frontend type, lint and related-test checks through `check:local`.
  Empty selections and failing stages return an error without a fallback run.

- Signed bounded Rust statistics sites with TLS 1.3 mutual authentication,
  job-bound conformance and explicit local policy. Owner-local qualification
  binds actual executable, vector, broker-protocol and producer-placement
  evidence. Durable delivery outcomes and acknowledged aggregate outboxes
  support offline catch-up with deterministic key/revision deduplication.
  Later job generations wait for every previous site's durable stopped status
  and accepted delivery acknowledgement, preserving recovery after lost responses.
  Certificate-forced SSH launch fixes the executable and local configuration.
  Acceptance failures retain the actual unexpected server exit status.
  OpenSSH authentication-attempt exit 5 is accepted only for verified certificate denials.
  The profile admits decode-to-statistics only; broader B2 operators, mixed
  continuous fleets, production release enrollment and physical ARM64 B4.2
  acceptance retain separate gates. Documentation, operational and learning references
  describe these boundaries.

- Isolated local Rust B2 catalog execution with typed SeriesStats, vector and DQ
  output, model and feature chains, segmentation, SAX and bounded XCorr.
  Explicit local context admits the extended resource ceilings; legacy local
  and signed B1 profiles retain their separate contracts. Shared vectors,
  restored-state regressions and actual full-windpark Java/Rust parity cover
  the operators. Manual, learning metadata and generated lessons describe the
  qualified scope. The physical ARM64 B4.2 measurement remains open under D-T14.

- Standalone thermal Workbench entry through `npm run demo`, with deterministic
  synthetic episodes, local computation and preserved analysis across display
  modes. Explicit demo links reject competing imports and preserve existing
  work. A focused local test command and service-free browser acceptance check
  verify source evidence, exported values and snapshot integrity.

- Isolated signed continuous pass-through in `tsx-runner` 0.1.0: Ed25519 plan
  verification, local site policy, whole-topic authority, explicit cut caps and
  acknowledgement-before-checkpoint recovery. Checkpoint and worker locks
  release in their acquiring process even with inherited descriptors open.
  Trusted-local replay and HTTP
  cleaning workers retain their separate contracts. Production fleet activation
  remains outside this profile.
- Rust shared-vector coverage for xxHash64, bucket checksums and time deltas,
  plus native x86_64/ARM64 and three-target static
  musl CI gates with ELF and test-report validation. ARMv7 QEMU execution is
  supplementary and does not establish physical ARMv7 qualification. Native
  x86_64/ARM64 CI satisfies TASK-020 B1.2 under D-T14.

- Local publication fencing for three whole-topic Rust workers. A private, single-owner Java gateway serializes
  publication and epoch rotation, validates captured grants and retains unknown broker outcomes without blind
  resend. Segregated KafScale proxies, remote-address broker ACL and controller-peer worker checks enforce the path.
  Explicit resume preserves state/cursors; changed-DAG restart replays complete inputs into a distinct fresh output.
  The gateway is capped at 64 groups, 64 operation receipts, 256 requests and a 4 MiB ledger; it has no automatic failover.

- A rerunnable TASK-020 A5 evaluation harness for bounded centralized and
  federated statistics at 1, 3 and 10 sites, and Java catch-up comparisons
  at 1, 4 and 12 partitions. It records throughput, Produce-clock latency,
  RSS, CPU, artifact sizes and source/runtime provenance without thresholds.
  The [report and raw samples](docs/datamodel-2026/measurements/wayang-track-a-evaluation-2026-11-18/REPORT.md)
  retain all 63 completed conditions over the complete synthetic W scenario.
  Paced increment, recovery and Track B measurements remain separate.

- Qualified bounded W3 JVM federation measurement for TASK-020 A4.9. The
  [report and raw samples](docs/datamodel-2026/measurements/wayang-federation-2026-11-17/REPORT.md)
  retain per-site Kafka, HTTP and TLS counters, 420 window comparisons and
  2,520 exact merge-order checks, with source/runtime hashes and commands.

- Reviewed MLflow registration and immutable fitted-state JSON artifacts, prediction without refitting,
  verified Kafka training capture, and persistent ARIMA/SARIMA Smart Topic scoring on the local CP profile.
  The Workbench exposes registration, measured approval thresholds, start/stop, actual worker state and
  acknowledged predictions. Checkpoints preserve numerical state and source position after publication.
  SARIMAX supports artifact reuse and continuous scoring with verified immutable known-ahead context,
  explicit availability cutoffs, visible context waits and durable context/target cursors.
  Continuous statistical scoring requires whole one-partition input/context topics and rejects topology expansion.

- Selectable Signal Engineer and Data Worker presentations with Instrument
  Console, Diagnostic Bench, Pipeline Studio and Recipe Notebook layouts.
  The Legacy mode retains the classic controls. Switching preserves the
  shared graph, scope and modelling editor. Modern tools provide a searchable
  operator library, staged settings, bounded FFT/ACF diagnostics and actual
  sample previews. A deterministic thermal fixture exposes units and gaps.

- Workbench modelling for finite regular targets: ARIMA, SARIMA and SARIMAX, reference forecasts,
  rolling-origin backtests, prediction intervals and JSON result export. Context values carry availability
  times checked at each origin. The local CP Compose profile serves the UI and bounded Python forecasting
  API from one locked bundle.

- Workbench pair-result tables and matrices, typed analysis-result JSON inspection, episode quality and lineage, and integrity-checked finite input/graph snapshots. Properties distinguish browser, Java processor and Wayang capabilities. Deployment preflight checks every published sink and path; browser-only pair drafts are marked experimental.

- Continuous workbench execution through Wayang on fixed whole-topic Rust workers. Each acknowledged increment
  supplies the next complete partition cursors and retained operator state. PostgreSQL persists plans before
  dispatch, retains ownership through idle and uncertain outcomes, and records durable stop requests. Worker
  head/candidate storage and completed cycle history stay bounded. The continuous Compose/browser profile checks
  live input, data arriving during execution-service downtime, stateful restart, an isolated worker outage, later
  input and Stop against Java.
  Publication remains at least once. Explicit local fenced replacement is specified separately; automatic
  failover, signed fleet activation, broker-restart qualification and durable Iceberg publication remain separate.

- Regression guards for the Wayang/Rust Compose profile's existing required
  credential interpolation and the helper's private per-run environment.
  Mutated fallback and empty-value fixtures reject without printing credentials.

- `pair.es` runs on Wayang through `TsxPair` with `q_total`, `q_ab`, `q_ba`
  and `q_rand` outputs. The four shared series cases execute through real plans.
  Parameters and surrogate seeds follow the workbench implementation.

- Explicit bounded workbench deployment through the authenticated backend, PostgreSQL journal and standalone
  coordinator to Apache Wayang's custom Rust platform. Connected topic sources, unions, a fused clean chain and
  sink execute as one stage; complete topics are assigned statically to one to three HTTP workers. All workers
  prepare privately and expose series ownership before any activation. Exact UI text, source cuts, clock, fragments
  and request bytes survive retry. Uncertain activation retains topic ownership and retries saved output; completed
  requests return stored receipts. A separate three-worker Compose/browser acceptance helper compares the shared
  output with Java. Activation remains at least once and can expose partial output; signed fleet execution,
  continuous processing, automatic failover and durable Iceberg publication remain outside this local profile.

- A rerunnable Wayang increment-latency harness for TASK-020 A1.7: real
  passthrough and `dq.checks` plus `resample PT1M` plans, paced complete simulator
  input, a pinned disposable KafScale broker, private runtime snapshots and
  per-increment/raw output timing samples. The
  [measurement report](docs/datamodel-2026/measurements/wayang-increment-latency-2026-11-17/REPORT.md)
  records its metric definitions, configuration and isolation limits.

- `tsx-runner` 0.1.0 for trusted-local bounded whole-topic Kafka replay. Pass-through and a linear chain of
  `dq.checks` (`PLAUSIBLE_RANGE`), `convert.unit` and an optional trailing `resample` use the shared Avro, identity
  and cleaning vectors. Explicit resource caps and positive Kafka transport timestamps reject before publication.
  Derived-series ownership prevents conflicting packets from distinct source series. Local checkpoints retain
  lossless operator state and commit after every output acknowledgement; exact completed retries return their
  saved receipts. A standalone Compose helper runs three independent topics with one, two and three partitions
  against Java reference output. This standalone replay fixture remains distinct from the UI-to-Wayang rollout
  acceptance helper; continuous processing and production fleet activation remain separate.

- Bounded JVM federation for TASK-020 A4: complete-catalog local compilation,
  exact rejection messages and Workbench export fixtures; signed immutable site
  assignments, job-bound conformance, TLS 1.3 client certificates, durable
  delivery outcomes and strict continuation identities. Retained acknowledgements
  recover lost requests and responses after conformance expiry without repeating
  execution. Bounded JVM admission rejects missing or unused fragment sources.
  Site statistics carry
  width-aware keys and closed-cut evidence through either acknowledged Kafka
  forwarding or the authenticated aggregate endpoint. Canonical central merges
  retain immutable completeness revisions and an acknowledged publication outbox.
  This qualification uses three site instances in one JVM and four independent
  brokers. Production enrollment, continuous fleet activation and ownership
  takeover remain separate.

- Frozen `tsx-catalog/1` with 16 versioned native Java entries, complete
  processor descriptions and membership/version/metadata regressions.
  Stream/batch parity covers 61 native numerical cases and four explicit
  ES kernel cases in six chunk/order combinations. README, SPEC, manual
  and learning contracts describe runtime scope and comparison boundaries.

- Wayang operators for threshold and extremum segmentation, SAX words, and
  data-quality signals (TASK-020 A3.4 and the retrieval part of A3.5). Segments
  checkpoint their retained samples and detector state per series. All 26
  shared cases run through Wayang and all 156 chunk/order comparisons match.
  The topic sink validates and writes JSON `opentsx.signal.v1` records.
  DQ signal identities include the check and window bounds; result messages
  use `Locale.ROOT`. README, manual, and processor descriptions are updated.

- `opentsx-wayang` A3.2 (TASK-020): `pair.xcorr` runs on Wayang as `TsxPair`, with the pair windows of the workbench
  (`pairs.ts`) ported to `ops/TsxPairWindows`. Episodes of A and B are paired (`same` or `intersect`) as they arrive
  and wait in the checkpoint for their counterparts; each pair range gives one episode per field
  (`pair.xcorr.max`, `lag`, `strength`). All five shared `pair.xcorr` cases pass through a Wayang plan. Specification
  S6.2 gives the id of a pair result episode.
- `opentsx-wayang` A3.1 (TASK-020): `align.vector` runs on Wayang as `TsxAlignVector` through `VectorStream`; inputs
  are marked with `TsxTagged` and joined with a union, open ticks pass from increment to increment in the checkpoint,
  and `TsxVectorSink` writes `opentsx.vector.v1` records to a vector topic. All six shared `align.vector` cases pass
  through a Wayang plan, in one run and in two increments.
- `opentsx-retrieval`: `VectorStream` accepts named inputs that read series of their own
  (`new VectorStream(expectedByInput, params, lateness)`, `add(input, seriesId, ...)`). The state format of a stream
  without named inputs is unchanged.

- `opentsx-wayang` phase A2 (TASK-020): the clean chain (`dq.checks`, `convert.unit`, `resample`,
  `model.wind-shear`, `model.power-curve`, `feature.lag`, `feature.rolling`) runs on Wayang as one operator per run
  of consecutive nodes (`TsxSeriesChain`, through `SeriesStream`), and `stats.welford-ddsketch` as `TsxStatsWindow`
  (through `StatsEngine`). Operator state passes from increment to increment in the checkpoint. `TsxStatus` writes
  `opentsx.dag-status.v1` records with `track`, `job` and `planVersion`; `TsxIncrement.loop` runs increments at an
  interval. Specification S2.3 states why a run of clean operators is one Wayang operator.
  `DagToWayang` validates local clean DAG parameters from processor descriptions.
  Statistics accept episodes and observations, bounded streams, and explicit
  keyed windows including empty input. All five shared statistics cases run
  through Wayang. The parity test deploys the same clean DAG to the existing
  `VectorProcessor` on KafScale and compares episode ids and values. Status
  heartbeats run every 30 seconds during long increments and idle intervals,
  include progress fields, and preserve the original error if reporting fails.

- Five shared Java reference vector files for statistics windows, threshold
  and extremum segments, SAX words, and data-quality results. Owning-module
  tests replay all 31 cases exactly. `tools/java_operator_vectors.py`
  regenerates the files from the existing implementations (TASK-020 A2/A3).

- Pure Java `pair.xcorr` in `opentsx-wayang`: lagged cross-correlation,
  signed absolute peak, link strength, and centred pair windows. The five
  shared vector cases and invalid-lag regression tests cover TASK-020 A3.2.
- Pure Java `pair.es` in `opentsx-wayang`: local-maximum event detection,
  directional synchronisation, interval-shuffle surrogates, and `Mulberry32`.
  The eight shared vector cases and exact random sequence cover TASK-020 A3.3.

- `opentsx-wayang` phase A1 (TASK-020): Wayang source and sink for KafScale topics (`TsxTopicSource`,
  `TsxTopicSink`) with manual assignment, a schema-fingerprint check per record and the KafScale client settings;
  `TsxCheckpoint` and `TsxIncrement` run a plan over the offsets since the last checkpoint and write the new
  checkpoint only after every record was acknowledged. The sink writes maps in UTF-8 key order, so an episode that is
  read and written again keeps its bytes. `LogReader` in `opentsx-kafka-v2` is public. The CI job "KafScale
  conformance" runs the three new integration tests and requires them to execute.

- Shared execution-assignment schema and offline Java/Rust validators for exact source/fragment identities,
  decimal-string offsets, execution modes and whole-topic ownership with complete internal cursor checks.
  Generated fixtures are consumed directly by both runtimes. The unified delivery plan covers
  UI-to-Wayang-to-Rust orchestration and a separate
  bounded storage profile. The validators perform no network deployment or production fencing; the separate
  Rust runner and local Wayang rollout execute only their trusted-local bounded profiles.

- Add the bounded `physical` deployment profile with unchanged assignment v1 texts, separate computation identity,
  complete typed channels and scoped whole-topic ownership. Compare pinned capabilities, topic incarnations and
  residency with host-owned facts before work, and retain located refusals through the UI. The default Rust
  provider refuses unavailable incarnation evidence. Shared Java/Rust vectors, execution/admission regressions,
  an explicit offline ownership upgrade, startup refusal for partial journals and generated lessons cover the contract.
  U06 production operation and the physical ARM64 B4.2 measurement remain open.

- Versioned learning workloads for all 30 executable UI/DAG operators and 25 documented library/infrastructure
  families, including MFDFA and RIS. Tests execute UI workloads and numerical library examples. Student lessons
  are generated with source-content hashes; synchronization rejects missing, edited or stale material.
  Manual chapter 17 links the contracts and verification commands. The project rules require coordinated
  operator, manual, SPEC, exercise and test updates and preserve whole-topic deployment ownership.

- Module `opentsx-wayang` (TASK-020 phase A0, [`opentsx-wayang/README.md`](opentsx-wayang/README.md)): Apache
  Wayang 1.1.1 (`wayang-core`, `wayang-basic`, `wayang-java`) in the root `dependencyManagement` without the cloud
  storage SDKs and the `log4j-slf4j-impl` binding; Hadoop from the managed shaded client 3.5.0; `TsxJavaPlugin`
  registers the Java platform with only the mappings OpenTSx uses; `WayangSmokeTest` runs a plan on the Java
  platform. The owner decisions D-T1 to D-T12 are recorded in TASK-020, and concept 20 documents the checked
  security features of KafScale v1.6.0 (no TLS or SASL on the Kafka listener; KafScale ACLs).

- `ESCalcTest` (`opentsx-core`) covers the event synchronization of `ESCalc` and `ESCalc2`: identical series give
  `(M - 2) / (M - 1)`, a series that follows the first gives a negative delay, an event halfway between two events of
  the other series is not matched twice, and sync and delay stay in [0, 1] and [-1, 1] on random event series.

- Related-work study for the IEEE paper (`docs/research/01-RELATED-WORK-AND-POSITIONING.md`):
  188 candidates in nine clusters, high and medium candidates checked against primary sources on 2026-11-16, a comparison
  matrix over 14 dimensions, a concept mapping to commercial historians and cloud services, a claim check of what
  distinguishes OpenTSx, and the evaluation a federated variant would need before it can be claimed.

- Data model `v2.1`: analysis results as records of their own. `AnalysisResult` holds method, version, typed
  parameters, input episodes and series, and the parts `ResultScalar` (for example a DFA exponent with its fit range),
  `ResultCurve` (for example F(s)) and `ResultMatrix` (for example an event-synchronization matrix over series ids).
  `resultId` is the xxHash64 of a canonical form of method, version, parameters and inputs, computed the same way in
  Java (`AnalysisResults`), Python (`opentsx.model.analysis`) and the workbench (`resultIds.ts`) and checked against
  `testvectors/result-id.json` and the new `analysisResults` entries of `wire-format.json`. Python converts DFA and
  event-synchronization output with `opentsx.algorithms.results`. The `v2.0` records are unchanged. The
  specification [`04-MODELL-V2-SPEC.md`](docs/datamodel-2026/04-MODELL-V2-SPEC.md) is now in English and covers 2.1.

- `pair.es` in the web workbench (`docs/datamodel-2026/PAIR-WINDOWS-SPEC.md`, section 12, operator "Event synchronisation"): event synchronisation after
  Quiroga, Kreuz and Grassberger per pair window, ported from `event_sync.py`, with the fields `q_total`, `q_ab` (B
  after A), `q_ba` and `q_rand`, the mean `q_total` against copies of B with shuffled intervals between its events.
  The Python package gets the same surrogate (`EventSynchronization.surrogate_sync`, `Mulberry32`, `isi_shuffle`);
  both run the shared vectors `docs/datamodel-2026/testvectors/pair-es.v1.json` (`tools/pair_es_vectors.py`).

- Concept and draft specification for OpenTSx time-series operators on Apache Wayang
  ([`docs/datamodel-2026/20-WAYANG-TS-OPERATORS.md`](docs/datamodel-2026/20-WAYANG-TS-OPERATORS.md),
  [`20-WAYANG-TS-OPERATORS-SPEC.md`](docs/datamodel-2026/20-WAYANG-TS-OPERATORS-SPEC.md), proposal, not implemented)
  in two tracks with one operator catalog, one topic and schema contract and one set of test vectors. Track A,
  TSOperators for Java: native Wayang operators on the Java platform in a new module `opentsx-wayang` that reuses
  `opentsx-model`, `opentsx-stats` and `opentsx-retrieval`. Track B: a Rust runner for low-capacity hardware. The
  specification covers the operator catalog (S1), plan translation from the workbench DAG with exact rejection
  messages (S2), the site contract and conformance handshake (S3), federation and merge laws (S4), the runner
  interface (S5), delivery and checkpoints on KafScale (S6) and security (S7). New draft schemas
  `opentsx.runner-plan.v1`, `opentsx.site-conformance.v1` and `opentsx.signal.v1`; `opentsx.processor.v1` gains
  the runtimes `wayang` and `rust` and the optional fields `state`, `merge` and `tolerance`. Tasks with numbered
  acceptance criteria: [`EVOLUTION/TASK-020-wayang-ts-operators.md`](EVOLUTION/TASK-020-wayang-ts-operators.md).

- Concept for graph layers on KafScale and Iceberg
  (`docs/datamodel-2026/19-GRAPH-LAYERS.md`, proposal, not implemented):
  one node table and one edge table for twin wiring, inventory, measured dependencies, expert influence matrices,
  GeoQB location context on H3 cells and software architecture; immutable layer versions sealed with a checksum and
  Iceberg snapshot IDs; serving to QGIS, ArcGIS and graph tools; an eight-step implementation plan.

- `pair.xcorr` in the web workbench (`docs/datamodel-2026/PAIR-WINDOWS-SPEC.md`, section 11, operator "Cross-correlation"): per pair window the lagged
  cross-correlation CC(k) for k = -lags..lags clock ticks, with the fields `max` (peak of |CC|, sign kept), `lag` (in
  seconds, > 0 when B follows A) and `strength` ((|max| - mean) / std of CC). Ported from `KreuzKorrelation` and
  `CCFunction` of kamir/WikiExplorer.NG (Apache License 2.0); `tools/pair_xcorr_vectors.sh` runs the original code
  for the test vectors `docs/datamodel-2026/testvectors/pair-xcorr.v1.json`, which the port matches to 12 decimals.

- Pair windows in the web workbench (`docs/datamodel-2026/PAIR-WINDOWS-SPEC.md`, sections 3 to 9, `src/workbench/pairs.ts`): a pair method compares two series
  window by window and stamps each result at the window centre. Episodes of A and B are paired by the same range or
  on their intersection; `window: episode` gives one point per pair range, a width and step give a regular series per
  pair range. A and B go onto one clock by the rules of `align.vector`; a window below the minimum coverage keeps its
  place as NaN with quality 1. Results carry the metric `pair.<method>.<field>`, the tags a, b, window and step, the
  series id from xxHash64 in the browser (`seriesKeys.ts`, checked against the shared vectors) and episodes labelled
  with both inputs. First method: "Pair coverage" in the new tab "Multi-variate Analysis".
- The web workbench keeps the episode ranges of loaded episodes (`Bucket.episodes`): series, episode id, [start, end)
  from `tStart`/`tEnd` to the microsecond, and the segmentation strategy. Operators that keep the time axis hand them
  on; the Properties tab shows how many episodes a bucket holds. First step of the pair windows (`docs/datamodel-2026/PAIR-WINDOWS-SPEC.md`, section 1).

- `WireRoundTripTest` (`opentsx-legacy-bridge`) checks success criterion 2 of TASK-011 in one chain:
  `TimeSeriesObject` to `Episode` to Kafka in single-object and in Confluent framing to `Episode` to
  `TimeSeriesObject`, regular and irregular, through the Kafka client records and, with `KAFSCALE_BOOTSTRAP`,
  through KafScale (now part of the KafScale CI job).
- `PatternBenchmarkTest.recallAtTenMeetsTheSuccessCriterion` asserts recall@10 of at least 0.95 for 10 planted gusts
  with z-normalized Euclidean distance (criterion 7, D87). The recall@12 report stays.

- `StatsJob` in `opentsx-flink-core` (`org.opentsx.flink.stats`) runs the v2 statistics engine as a Flink job:
  `KafkaSource` without offset commits, one `StatsEngine` per series in keyed state with its own state serializer,
  GLOBAL on a timer, all windows closed at the end of a bounded run, `KafkaSink` at least once. It writes the same
  `SeriesStats` as `StatsProcessorApp`. Launcher verb `bin/opentsx stats-flink`; main class of the shaded jar.

- Smoke test against a real OpenMetadata 2.0.5: the workflow `openmetadata-smoke.yml` (nightly, by hand, and on pull
  requests that change `opentsx-openmetadata/`) starts the server from the pinned compose file of the release, gets
  the token of `ingestion-bot`, and `OpenMetadataSmokeTest` publishes the simulated wind farm and reads back topics,
  tables, lineage, the latest profile and data-quality results.

- The KafScale conformance suite probes `Admin.listOffsets` with `OffsetSpec.earliest()` and `OffsetSpec.latest()`,
  which the Flink Kafka source uses for end offsets and bounded runs. Both answer correctly on KafScale v1.6.0.

- Data model `v2.2`: the `resultId` of an `AnalysisResult` binds the content of its input episodes. The new field
  `inputDigests` holds a SHA-256 content digest per input episode over the series key, unit, time range, timestamps,
  values and quality (Java `Episodes.contentDigest`, Python `opentsx.model.content_digest`). The digests enter the
  canonical form as a `{...}` section, so a result on a revised episode with the same episode id gets another id.
  `opentsx.algorithms.results` fills the digests; the Python builder `analysis_result` requires `input_digests`.
  Records written with `v2.1` decode in Java, Python and the workbench with empty `inputDigests` and keep their ids.
  Python now ships the `v2.1` writer schema of `AnalysisResult` to read them. New vectors `episode-digest.json` and
  `analysis-result-wire.json` (`v2.2` bytes). `wire-format.json` stays byte-identical because catalog
  `tsx-catalog/1` pins it; its `analysisResults` entries are now the `v2.1` vectors and the generator rebuilds it from
  `schema-history/v2.1`. The workbench result view shows the digests and says when a record has none.

- Sealed buckets carry a content checksum. `BucketWriter` seals with `Buckets.contentChecksum`: `sha256:` and the
  SHA-256 over every episode id with its content digest. It rejects an episode id that is already in the bucket with
  other content before sending it. `ReplayService` verifies a bucket replay against the episode contents, so an episode
  that comes back with other values under the same id no longer passes as verified. Manifests sealed with the id-only
  `Buckets.checksum` (no `sha256:` prefix) still verify, by their ids. Python gets `bucket_content_checksum`; new
  vectors `bucket-content-checksum.json`. `bucket-checksum.json` and the Rust id-only helper are unchanged.

### Changed

- User manual 11.3 no longer lists `overall_sync` above 1 as a known issue of `EventSynchronization`: the local
  window of Quiroga et al. fixed it (93499604). It describes the local window and `surrogate_sync` instead.
- TASK-011 (data model v2, KafScale, stores, wind farm, statistics, OpenMetadata, retrieval) is completed: all seven
  success criteria are met, criterion 4 by D86 (`docs/datamodel-2026/18-CLOSING-TASK-011.md`, section 9).
- `EVOLUTION/TASK-011-datamodel-refresher-2026.md` is in English. Its phases 6 to 9 and its backlog moved to the new
  tasks TASK-015 to TASK-019 and to TASK-010 (D90 in `docs/datamodel-2026/18-CLOSING-TASK-011.md`). TASK-015 adds
  the design of pair windows for multivariate analysis.

### Removed

- Owner-only material left the public repository: research studies (`docs/research`), market and campaign
  material (`docs/business`), the roadmap briefing, the 2026 documentation inventory, the German design drafts 01
  to 19 of `docs/datamodel-2026` (their normative parts are the English specs of that folder), the task files in
  `EVOLUTION` except TASK-020, and `archive/`. The 2025 archive is available at the tag `v3.0.1`. The raw files of the
  measurement runs are no longer in the repository; each run keeps its report and its record with the SHA-256 of
  every raw file ([`measurements/README.md`](docs/datamodel-2026/measurements/README.md)).
- Files that `.gitignore` excludes are no longer tracked: `config/private/ccloud.props` (the credentials in it
  no longer exist), `.idea/workspace.xml` and every `.DS_Store`. The unreachable commented block after `exit` in
  `bin/010_build.sh` is gone. `tools/test_repo_hygiene.py` fails if such files are tracked again.

- `TimeSeriesAnalysisJob`, the 2.x Flink example job. `StatsJob` is the v2 Flink job. `TimeSeriesAggregateFunction`
  stays, because the PFD runtime `DynamicTopologyJob` uses it.

### Fixed

- The CI jobs "Rust static aarch64-unknown-linux-musl" and "Rust static armv7-unknown-linux-musleabihf" install
  `qemu-user` 1:8.2.2+ds-0ubuntu1.20 from the Ubuntu snapshot service at `20261211T000000Z` and check its SHA-256.
  The Ubuntu archive pool deleted the pinned revision 1:8.2.2+ds-0ubuntu1.18 on 2026-12-04, one day after revision
  1:8.2.2+ds-0ubuntu1.20 replaced it in `noble-updates`, and the download failed with HTTP 404. A snapshot keeps a
  superseded revision. The service intends to keep each snapshot available for at least two years.
  `tools/test_rust_runner_artifacts.py` fails when the job reads the package from the archive pool.
- The run hash of `opentsx-twin` is the same on every conforming JVM. Code whose values reach the hash called
  `Math.sin`, `cos` and `pow`, whose results may differ between JVMs in the last bit: with `-XX:-UseLibmIntrinsic` all
  48 Studio runs gave other run hashes on the same JVM, and a house plan calibrated on bills got another run id.
  Hash-relevant code now uses `StrictMath` for transcendental functions and multiplies by `Math.PI / 180` instead of
  calling `Math.toRadians`. The synthetic weather noise, the variant L jitter and the simulated bills draw from
  `SplitMix64`, which gives the values of OpenJDK's `SplittableRandom`, whose values the JDK fixes only within one
  program. The balance node and the bill calibration add with `+` in a fixed order instead of with `DoubleStream`,
  whose summation the JDK leaves open. `TwinPlan.hash()`, the delivery reasons of `HouseScenario`, the lever reasons of
  `BoatDemo` and `StudioExport` write doubles with Jackson's shortest-decimal writer, because `Double.toString` writes
  some doubles with other digits on Java 17 (`2e23` as `1.9999999999999998E23`). Run ids are unchanged, apart from
  plans calibrated on bills, whose run id no longer depends on the JVM. Run hashes change where the JVM's `Math`
  differed from fdlibm, for example the house and boat reference runs in `docs/devops/demos.md`. Compared with the
  old code without libm intrinsics (`-XX:-UseLibmIntrinsic`), H2 chain runs change too where the balance sum of
  OpenJDK's `DoubleStream.sum`, a compensated summation, differed from plain addition in the same order: the forecasts
  `now-90-aware` and `now-130-aware` and variant L runs such as async with jitter 3 and seed 1 or -5. The names of the
  H2 chain alternatives and forecasts in the Studio export are formatted with `Locale.ROOT`; with the default locale
  `ar-EG` their times had Arabic-Indic digits. Section 8 of `TWIN-COUPLING-SPEC.md` states the rules.
  `PortableRunHashTest` checks the code of the sources outside comments, the run hashes pinned in
  `twin/run-hashes.v1.json` and a child JVM without libm intrinsics; `BoatDemoTest` checks the lever reason.
  `StudioExport` writes the run hash of every run again, and `StudioPageTest` checks it and the names under `ar-EG`.
- The simulated example bills of the house twin (`twin/beispiel/haus-abrechnungen-simuliert.csv` and
  `haus-tagesmittel-simuliert.csv`) have English notes and header lines; every note starts with `SIMULATED` instead of
  `SIMULIERT`. The values and the column names are unchanged. `SimulatedBills` generates them.
- `tsx-runner`: the WASM test `scoped_fixture_is_cleared_after_unwinding` unwinds with `resume_unwind`, so it no
  longer prints a panic message. With `--nocapture 2>&1` that message could split another test's `test ... ok` line,
  and the B3 qualification then reported `guest_stack_is_bounded_by_the_configured_limit` as not executed.
- The Smart Topics Studio is in English. `docs/prototypes/smart-topics-studio.html` declares `lang="en"`; menus,
  views, tooltips, event texts, the scenario titles, labels, KPIs, alternatives and forecasts (`H2ChainScenario`,
  `HouseStudioScenario`, `BoatStudioScenario`) and the guides `twin/h2-chain.guide.yaml` and
  `twin/haus-erzgebirge.guide.yaml` are English. Numbers use English notation and dates read `1 Oct 02:29`. The
  downloads are named `<twin>-own.yaml`, `inventory-<twin>.yaml` and `studio-own-data-<scenario>.json`. The
  retrieval server returns the same English titles and labels in `GET /v1/systems/{id}/scenario`. Scenario ids, twin
  names, plan parameters and run ids are unchanged. The page is rebuilt with `tools/build_studio.py`;
  `StudioPageTest` and `tools/test_studio_page.py` check it.
- `GET /v1/systems/{id}/decisions` no longer shows an analysis as `usable` when its decision card states a limit
  the retrieval server does not evaluate. An applying need with `maxQuestionable` adds the reason
  `<signal>: the share of questionable values is not evaluated by this server`, and an analysis with
  `uncertainty.blockAbove` adds `the width of the uncertainty is not evaluated by this server`. Either makes the
  analysis at best `restricted`. Both fields stay in `opentsx.decision.v1`. No status of the example card
  `h2-dispatch` changes; `price-following` lists the uncertainty reason last. The place "Models" of the web
  application names every cause of `restricted` in its legend, this one included. Sections 1.3, 1.4 and 2.3 of
  [`DECISION-CARD-SPEC.md`](docs/datamodel-2026/DECISION-CARD-SPEC.md) and the retrieval README describe the rule.
- `GET /v1/systems/{id}/runs/{run}/compare` ranks no KPI when an input of either run has the origin `SYNTHETIC`,
  as `DECISION-CARD-SPEC.md` section 6 requires. The KPIs keep `delta` and have no `verdict`; the new field `reasons`
  holds `generated, not measured: <ports>; no KPI is ranked better or worse` and is empty otherwise. A run on a demo
  demand was compared with its baseline as `better` or `worse`. The place "Simulate" shows the reason above the
  table and colours no difference without a verdict; a difference of zero without a verdict shows as empty instead
  of `-0`. A Python caller of `RetrievalClient.compare` that reads `verdict` must handle its absence. Notebook 4
  (`python-package/notebooks/04-den-zwilling-fragen.ipynb`) shows such a comparison with an empty `verdict` column
  and prints the reason above the table; it raised `KeyError` on the missing `verdict` and is now in English.

- The `statsmodels` 0.15.0 pin of `python-package` now matches `deploy/local-cp/requirements.in` and
  `requirements.lock`. With the old 0.14.6 constraint, the install in `standalone-numerics.md` failed with
  `ResolutionImpossible`, and `test_finite_service_http.py` expected 0.14.6. `statsmodels` 0.15.0 adds the pinned
  dependencies `formulaic`, `interface_meta`, `narwhals`, `typing_extensions` and `wrapt`.
- The frontend image answers 403 to `/retrieval/v1/systems/<id>/generate` and to every path below it
  (`opentsx-saas-frontend/nginx.conf`). The rule matched the exact path only, and the retrieval server runs the demo
  generator for `generate/` as well, so `generate/`, `generate//`, `generate%2F` and `generate/.` reached a generator
  past the backend; a retrieval server without a run token wrote the series. `tools/test_saas_frontend_nginx.py`
  checks the location rules for these spellings of the generator and DAG write routes.
  `opentsx-saas-backend/smoke-flows.sh` expects 403 for `POST /retrieval/v1/systems/x/generate/` through the frontend
  image. SYSTEM-DOCUMENT-SPEC section 7.3 states the closed generator route. The frontend README and the k3s README
  state both closed routes and that `INGRESS=true` sends `/v1` to the retrieval server past the frontend image, where
  the run token is the only gate.
- The retrieval server reports a generator source it cannot run as a problem of the system document when it loads
  the document, also with a working copy laid over it: a `processor` other than `gen.ou` and `gen.sine`, a missing or
  invalid parameter, a `select`, and a raw generator source on a signal without `expect.interval` or with one below
  one microsecond or above `PT2562047H47M16.854775807S`. The check uses the rules of `Generators`. These mistakes
  failed only at `POST /v1/systems/{id}/generate`; a `gen.sine` `period` or an `expect.interval` above that bound
  failed there with HTTP 500. A `select.metric` could give a generated series the metric of a measured channel. A
  generated series always has the metric `<system>.<signal id>`. The backend answers 422 to a generator binding with
  `select` (SYSTEM-DOCUMENT-SPEC.md, sections 2.4, 2.5, 4.2, 7.1 and 7.3).

- A signal opened in the workbench ("Prepare" on the page Signals) presets its operators in every mode. Signal
  Engineer and Data Worker started a new "Plausible range" at -10 and 10 and a new "Resample" at 0.05 seconds; only
  the Legacy operation panel took the presets. "Resample" now starts with `every` set to the larger of 60 seconds and
  the expected interval of the signal, 60 seconds when the signal states no interval, instead of 60 seconds for every
  signal. An interval that is no duration leaves `every` empty. `durationSeconds` of the workbench reads every
  duration of SYSTEM-DOCUMENT-SPEC.md section 1.2, including days and fractional seconds (`src/workbench/presets.ts`,
  SYSTEM-DOCUMENT-SPEC.md section 8.3).
- An operation button of the Legacy workbench mode checks its parameters as the inspector of the modern modes does.
  An empty or non-finite number, a number below its minimum or an unsupported choice is refused with a message and
  adds no step; before, "Resample" with an empty `every` added a step with an empty preview and wrote `every: PTS`
  into the DAG document (`src/pages/Workbench.tsx`, `src/workbench/parameters.ts`).
- `docs/datamodel-2026/measurements/rust-b4-mixed-20261120/REPORT.md` has the bytes its `manifest.json` pins again;
  the repository split had replaced its links to the raw files with plain text. `tools/check_links.py` leaves files
  that a measurement manifest pins out, and `tools/test_measurement_records.py` fails when a committed file differs
  from the digest its manifest pins.

- The web workbench takes the default clock of `pair.coverage`, `pair.xcorr` and `pair.es` per pair range: the larger
  sampling interval of the two paired episodes, on their sample times in epoch microseconds. Wayang and the Rust
  runner use the same rule. The note names the smallest and the largest clock. A pair method refuses a series whose
  times are out of order.
- The web workbench and the Wayang pair API (`TsxPairXcorr.pairSettings`) refuse a `fill` other than `none` or
  `as-of` with `pair fill must be none or as-of`, the message of the Rust runner.
- `docs/datamodel-2026/testvectors/pair-clock.v1.json` (`tools/pair_clock_vectors.sh`) holds pair cases with
  timestamps, a sampling interval that changes between episodes and jittered samples, expected values from the Wayang
  kernel and the `fill` refusal. The workbench results are checked against Wayang for `pair.xcorr` and `pair.es` and
  against the Rust runner for `pair.xcorr` only; `pair.coverage` has no Wayang or Rust counterpart. All three refuse
  the unknown `fill`. Sections 2, 3, 6, 14 and 16 of
  [`PAIR-WINDOWS-SPEC.md`](docs/datamodel-2026/PAIR-WINDOWS-SPEC.md) state these rules.
- `GET /v1/systems/{id}/signals` gives a signal that a flow computes the worst of its `expect.origin` and the
  origins of the signals the flow reads. `park.p_potential_kw` of `h2-chain`, a power curve over the measured wind
  of a station, is `ESTIMATED` and no longer `MEASURED`. The Signals page marks it as modelled, and the decision
  `h2-dispatch`, which accepts estimates and forecasts, no longer blocks it when its data has no `origin` label.
- The recommendation in `systems/decisions/h2-dispatch.records.example.yaml` no longer carries `shadow: true`,
  because an approval and an action follow it. `SystemDocTest` refuses an approval or an action that follows a
  recommendation in shadow operation. No component reads records at run time.
- The web workbench takes its catalog marking from catalog 1 (`systems/catalogs/tsx-catalog-1.yaml`). The DAG export
  writes `# not in the stream operator catalog`, and the publish check warns, only for operators that catalog 1 does
  not list. `align.vector`, `convert.unit`, `model.wind-shear`, `model.power-curve`, `feature.lag`, `feature.rolling`,
  `pair.xcorr` and `pair.es` are catalog operators. A test compares the list `CATALOG_1` of the workbench with the
  catalog file. An exported flow that uses one of these operators now differs in text from its earlier export and
  gets another `specHash`: deploying it under the name of a running DAG ends that DAG, deletes its checkpoints and
  starts it again from `source.start`.
- The workbench preview of `align.vector` refuses two series that give the same component of one vector, with the
  rule and message of the vector processor, instead of aggregating them into one value that every deployment refuses.
  "Create a vector of the loaded series" names components as the operator does when it suggests a key, so two
  channels with the same last metric segment, such as `wind.rotor.speed` and `wind.generator.speed`, keep one vector
  per series. The `tsx-runner` refusal names both series by their ids, as the Java processor does.

- Classify the end of a validation observer connection by side. Any end of the
  client stream, a clean close or a reset, between frames or inside a frame, and
  a socket error while writing a response to the client, are abandonment and do
  not fail the check. The observer records a response only after writing and
  flushing it to the client. It reads the client stream to its end, then closes
  the client side, also while a response write is blocked, half-closes the
  broker side and drops the pending requests. Broker responses that arrive
  after that end or after a failed client write are dropped without being
  recorded. Before that end, a complete client frame that fails validation, an
  unknown response correlation, and a close, reset or other I/O error on the
  broker side, with or without pending requests, fail the check. The B3
  offline signal link ends a connection without a failure when its runner side
  closes or resets, half-closes toward the observer on a clean runner end, and
  fails on errors while both sides are open.
- Concept 20 section 6.1 and the TASK-020 B1 notes list the signed `tsx-runner`
  modes that exist. With the B3 site configuration, `agent`, `conform` and `run`
  handle signed bounded statistics. With the B1 configuration, `run` executes
  isolated signed continuous pass-through.
- `GET /v1/dags` lists the status records of Track A and B jobs under `jobs`, the latest per key, also when no
  control record has that name. A record that carries `job` is a job record. It is not shown as a refusal of the
  processor and does not replace a refusal under the same key. Specification S5.4 requires `job` in every Track A
  and B record.
- Every runtime refuses an `align.vector` node in which two inputs have the same name, with one message:
  `node <id>: two inputs of the vector are both named "<name>"; give every input its own name`. The vector processor
  (`VectorJob`, `DagPlan`), Wayang when it compiles the DAG and the Rust runner use it as written. `VectorAligner.align`,
  `new VectorStream(inputNames, ...)`, `VectorStream::new` of the Rust runner and the workbench preview use the text
  after `node <id>: `. `VectorAligner.align` filled one component with the samples of both inputs, so `COUNT` gave
  `2.0` where `VectorStream` gave `1.0`, and the processor accepted `names: [a, a]`. Wayang refused only when it
  built the plan, and Rust gave a generic message. The workbench renamed a repeated typed name to `<name>_2`. It now
  writes a typed name in lower-case snake case (lower case, every run of characters other than a-z and 0-9 becomes
  `_`, and `_` at either end is dropped) and never renames it, so two typed names with the same snake-case name are
  refused. It gives a derived name `_2` when another input has it, fails the preview and, for a vector that feeds a
  published node, lists `<label>: two inputs of the vector are both named "<name>"; give every input its own name.`
  in the deploy checks. A vector that feeds no published node is left out of the DAG and does not block the flow;
  the deploy check for an unknown `fill` follows the same rule.
- The retrieval server with `--kafscale` follows `tsx.<domain>.features.v2` like the clean and synthetic topics.
  Feature series appear in `GET /v1/inventory`, and `GET /v1/systems/{id}/signals` shows their data under the
  features grade. The inventory names the topic under `source.topics.features`.
- `VectorAligner.align` refuses two series that give the same component of one vector instead of aggregating them
  into one value. The message is the one of the vector processor (`VectorStream` with one set of series):
  `the series <a> and <b> both give the component "<c>" of one vector; choose a key that tells them apart`. `<a>` and
  `<b>` are the series ids. `<a>` comes first: inputs in their order, the series of one input in id order.

- Retrieval POST routes `/v1/patterns/search`, `/v1/episodes/similar` and `/v1/segments` require a single JSON object
  and report invalid bodies as HTTP 400. Response exchanges close after success or failure while preserving the
  primary exception and any suppressed close failure.

- The legacy PFD Kafka decoder fails on malformed Avro records with topic, partition and offset context and the
  original cause. Null tombstones emit nothing, and downstream collector failures propagate unchanged.

- Native shuffling validates selections, pass counts, finite samples and a requested-work limit before copying or
  shuffling. Cancellation is quiet, failures are visible, and results preserve original coordinates, axis labels
  and Y multiplicities. The chart opens before recording one transformation; rejected input preserves history.

- Native maximum normalization validates finite matching samples, a positive maximum and finite quotients while
  preserving original coordinates and axis labels. Rejected selections or series produce a visible error without
  opening a chart or recording a transformation. Public legacy normalization and entropy calculations are retained.

- Failed bounded JVM federation tests retain disposable-broker logs for CI diagnostics. KafScale CI artifacts
  include Wayang test reports, retained fixture broker logs and the primary broker log.

- `ConfigManager` rejects unreadable or malformed configuration sources and missing selected files or profiles.
  Each source merges only after loading and closing succeed. Optional absent defaults remain allowed, source
  precedence and live JVM/environment overrides are preserved, and environment mapping is locale-independent.

- Legacy SequenceFile selection uses 1-based physical record positions for callbacks and in-memory results,
  preserving file order and scan limits independently of stored labels. Explicit null selections clear stored
  `BucketLoader` filters; empty selections process no records.

- Native standard normalization preserves original sample coordinates and axis labels and reports invalid series.
  Per-series histograms validate selections, integer bounds, positive bin counts and finite matching samples.
  Both desktop actions prepare all results before opening a chart or recording a transformation; rejected input
  leaves the recorder unchanged. Numerical APIs and native histogram binning are retained.

- ARIMA-family fits use L-BFGS with the Harvey likelihood score and complex-step derivatives.
  Small-amplitude Gaussian fits retain their analytic variance and forecast intervals; the requested
  iteration limit and strict nonconvergence rejection remain enforced.

- Native entropy windows validate lengths and finite matching coordinate/value vectors, advance by at least one
  sample and clip partial cuts to the available data. The `ENTROPY` dialog handles cancellation and invalid
  selections or input without opening a chart or recording a transformation. Native discretization is retained.

- Native table, chart and caption saving reports the failed destination and completed outputs in the dialog.
  Each file is prepared and replaced atomically; a failure preserves that destination and stops later outputs.
  Table and caption text use strict UTF-8, while table layouts and 800 by 600 PNG dimensions are retained.
  Configured folder paths are preserved, including spaces, hyphens and Unicode characters.

- Native `Histogram cross-cut` validates selections, positive integer window lengths, ordered integer bounds and
  positive bin counts. Cancelling or rejecting input leaves charts and the recorder unchanged. Cuts stop at each
  series' available samples while preserving nominal window labels, pooled raw counts and input series.

- Native time-series previews handle empty and short series and disabled status recording. Legacy file exports
  write every point, retain subtype formats and metadata, and report errors while preserving existing files
  through atomic replacement.

- Remove the orphaned InfluxDB/Grafana demo gitlink, which has no `.gitmodules` entry and blocks checkout
  credential cleanup. CI checks that every tracked gitlink has a configured path and URL.

- The PFD runtime reads `group.id` through the existing core configuration manager, retaining
  `opentsx-dynamic-job` when absent and rejecting empty or whitespace-only configured values.

- Quantile representatives use `StrictMath.pow` for identical bits across
  platforms, removing a one-ULP ARM/x86 difference in the shared statistics
  vectors. Sketch bytes are unchanged.
- Streaming deployment rejects unsupported sinks, duplicate node and sink identities, missing inputs, unsupported
  decoders and cycles before publishing control records. Supported sinks are accepted together.

- Continuous Wayang increments retain private preparations after a transient preparation failure, including a lost
  response after preparation was persisted. Identical retry keeps the admitted plan, clock and whole-topic placement;
  activation still requires every preparation and the cross-topic ownership checks. Permanent refusals remain failures.

- `align.vector` refuses a `fill` other than `none` or `as-of` in the web workbench and the vector processor, as the
  Rust runner and Wayang already did. A typo such as `fill: asof` aligned without fill in the workbench preview, was
  dropped from the DAG export and ran without fill on the processor. The workbench preview refuses it with
  `vector fill must be none or as-of`, the message of the Rust runner, and the processor with
  `node <id>: vector fill must be none or as-of`. The deploy checks of the workbench and of the Flow Composer list
  `<label>: vector fill must be none or as-of.`, so such a stored flow still opens but is neither downloaded nor
  deployed; the DAG export writes the fill as stored. A missing `fill` stays `none`.

- The disposable KafScale clusters of the Wayang integration tests no longer accept a port that another process
  answers. The fixture releases each reserved port before `kafscale-cluster` binds it and counted any answer on
  the port as ready. A cluster's broker could bind the port reserved for the next cluster; that cluster's Proxy
  then failed with `bind: address already in use` while its clients read the first cluster's records. A cluster
  now counts as ready only when its own log shows its Proxy listening on the reserved port and its broker
  listening, and its process still runs. A lost port restarts that cluster on a new port; after five attempts the
  fixture fails. Each retry writes `<cluster>.<n>.log` next to `<cluster>.log`.

### Added
- Kafka-native streaming acceptance against KafScale: REST deployment, continued vector output, inventory and status,
  stop, rejection before control publication, and a series checkpoint restart. The existing KafScale CI job runs
  retrieval acceptance and retains its reports. See [the operating guide](docs/devops/kafka-native-streaming.md).

- Iceberg-backed Retrieval opens existing episode and series tables without creating missing namespaces or
  tables. Its store rejects writes, including empty batches, and does not expose a mutable episodes table.
  The existing writer path retains provisioning behavior. The new properties-based reader factory closes its
  owned catalog if table loading fails; the catalog-taking overload leaves ownership with the caller.

- The Python topic reader closes consumers on failures, validates time filters before creating a consumer,
  disables automatic offset storage, and shares one finite timeout across metadata, watermarks and polling.
  Assigned reads tolerate at most 32 nonfatal unsupported FindCoordinator notices within that deadline;
  other broker errors propagate. Records outside the initial per-partition offset ranges are not decoded,
  including records arriving on a completed partition while another partition is still being read.

- The PFD runtime accepts `--out-of-orderness` in milliseconds with a ten-second default and permits zero delay.
  It validates both runtime options in either order and rejects invalid values and duplicates before graph creation.

- The PFD runtime accepts `--window-size` in milliseconds, matching `TimeSeriesAnalysisJob`, with a five-minute
  default. Invalid window values and unexpected trailing arguments fail before graph construction.

- CI verifies recorder-exported PFDs through Kafka and Flink, including completed event-time window values.
  The opt-in `pfd-acceptance` profile retains the descriptor, Flink log and verified result as artifacts.

- The exercise runner uses the Maven classpath, propagates failed assertions and rejects invalid modes.
  Seeded exercise checks recalculate means and test the actual scaling and daily-window behavior.
- Unavailable desktop analysis and modern Java/Scala export buttons are disabled with explanatory tooltips.
  Both trackers label their JSON display action `Show PFD`.
- Local SequenceFile loaders stop at EOF, handle empty buckets and close readers. The file loader reads
  at most the configured record limit. Failed processing stops loading and retains the original error cause.
- Classic bucket workflow entry points `loadViaContext` and `processBucket` throw `UnsupportedOperationException`
  instead of reporting success with empty results. `MacroRunner` propagates the unsupported-load error.
- Classic FFT conversion preserves the input coordinates and the frequency coordinates of FFT results.
  `TimeSeriesObjectFFT` headers, diagnostics and error messages use English; averaged series use the `Mean_` prefix.
- Desktop FFT derives sampling rates from uniformly spaced coordinates and requests an explicit rate for integer
  index axes. Invalid data and rates produce an error; cancelling the rate dialog leaves the flow unchanged.
- A Maven download that failed with HTTP 502 failed the build, because Maven retries only 429 and 503 by default.
  `.mvn/maven.config` now retries a download up to five times, 3 seconds apart, on 429, 500, 502, 503 and 504.
- The bucket analysis CLI honors its input arguments, accepts an optional filename filter and record limit,
  and rejects invalid input. `BucketLoader.setLimit` applies to all three load and process entry points.
- PFD file export, schema and runtime accept Kafka input, centering and log output. Unsupported operations,
  normalization methods and sinks fail explicitly. Topics and brokers require configuration; event-time
  watermarks advance from observation timestamps. The missing Flink connector-base dependency is included.
- The modern desktop tracker starts with an empty transformation tree instead of Swing sample items.
- The Flink null-field aggregation test runs with nullable getter fixtures and preserves its result assertions.
- Z-score normalization rejects malformed, non-finite and zero-variance inputs before producing invalid values.
- PFD log output writes JSON coordinates and values for every window, including fewer than five points.
- Hourly solar observations (`FG_LBERG`, `FD_LBERG`) sat up to almost an hour early (56 minutes at Arkona in
  October). `MESS_DATUM` of that product is the UTC moment at which the hour in true solar time ends (`hh:mm`), and
  the parser cut off the minutes. It now rounds to the nearest full hour.

### Added
- Tests for the weather collection: hourly wind, gusts, pressure, precipitation and solar on excerpts of real DWD
  files; every parameter of `market weather-backfill` against its CDC directory, column, unit and time
  convention; the default stations and the years of the daily jobs.
- CI renders and validates `deploy/k3s/history/` (kustomization and the one-off Jobs) with kubeconform.

## [3.1.0] - 2026-11-20

[Tools 3.1.0](https://github.com/kamir/OpenTSx/releases/tag/v3.1.0) publishes
an immutable Java Tools image with packaged Windpark startup and replay.
Native AMD64 and ARM64 acceptance verified 90 episodes and 900 values with
identical numerical reports. The release retains verification receipts,
checksums and CI identities as download assets. Its release notes include
upgrade instructions.

## [3.0.1] - 2026-10-16

### Fixed
- `bin/opentsx market load --series <path>` refused an archived series that is not in the catalog, such as
  `dwd-cdc/<station>/<parameter>`. It now takes a path from the archive when it is archived there.
- The `opentsx-tools` image staged with `--with-s3` lacked `dev.failsafe:failsafe`, a runtime dependency of
  `iceberg-aws`, so reading an `s3://` table failed with `NoClassDefFoundError: dev/failsafe/FailsafeException`.
  `stage.sh` adds it, and the image workflow checks for it.

## [3.0.0] - 2026-10-16

### Added
- `bin/opentsx market publish --from-day D --to-day D` publishes only the episodes that begin in that range of
  UTC days (`--to-day` exclusive). A daily job publishes the last complete days instead of the whole year again.
- `bin/opentsx market load` takes the same `--from-day` and `--to-day`.
- Workflow `.github/workflows/image.yml` builds `opentsx-tools` for `linux/amd64` and `linux/arm64` with SBOM and
  provenance. On a tag `v<version>` it pushes `ghcr.io/kamir/opentsx-tools:<version>`; the tag must match the
  project version and be a stable version. On a pull request that changes `deploy/docker/` it only builds.

### Fixed
- `bin/opentsx market load` wrote every episode again on each run, because each run gave it a new random id. It now
  uses the identity of `publish` (series, start, value count), so the Iceberg store skips what it already holds.
- Web workbench in `opentsx-saas-frontend` (route `/workbench`): the Swing bucket analyser in the browser. Load a
  bucket (sample, CSV/TSV, episode JSON, retrieval server), apply the time series operations, inspect every result
  on an oscilloscope view (time base, vertical scale, cursors, trigger, measurements), build the processing flow as
  a graph and export it as `opentsx.dag.v1` Smart Topic definition, Processing Flow Descriptor or Java code. See
  `EVOLUTION/TASK-013-web-workbench.md` for the editor context. The Java processor executes the supported vector and series subset.
- TS inventory: the retrieval server reads the episodes topic of a domain from KafScale (`--kafscale <host:port>
  --domain <d>`) and lists every series with extent, value range, episode labels and the ground truth of the
  scenario as time ranges (`GET /v1/inventory`, `opentsx.ts-inventory.v1`). The workbench has a "TS Inventory"
  dialog: filter by tag, channel, scenario event or text, choose window and resolution, load the selection as the
  bucket. `deploy/k3s`: `RETRIEVAL_SOURCE=kafscale`.
- Vector measuring points (draft): operator `align.vector` brings the results of several nodes onto one clock and
  gives one record per tick and key with one value per component (`opentsx.vector.v1`, JSON schema in
  `docs/datamodel-2026/schemas/`, rules in `docs/datamodel-2026/VECTOR-AND-DAG-SPEC.md`, section 2). The workbench has the operator as
  "Align to vector": nodes can have several inputs, the scope shows the components on one time base, and the DAG
  export writes the node with all inputs and a vector sink. The Java processor executes source-vector alignment.
- Vector topics are written and read back. The vector processor (`opentsx vectors`, `deploy/k3s`:
  `VECTOR_PROCESSOR=true`) keeps them up to date: it follows the episodes topic, writes a measuring point to
  `tsx.<domain>.smart.<name>.vectors.v1` when every series has passed its tick, checkpoints per sink and reports
  its status. DAGs are deployed and stopped through the control topic `tsx.<domain>.dags.v1`. The retrieval server
  reads the vector topics, so their components show in the TS inventory as series, and it lists the deployments
  (`GET /v1/dags`). The Java operator and the workbench pass the same test vectors
  (`docs/datamodel-2026/testvectors/`).
- Deploying needs an account: the workbench has "Deploy" and "Stop" in the tab "Smart Topic" with the state the
  processor reports, a list of what a deployment needs (ready or missing, step by step) and a button that turns
  the loaded series into a published vector. The SaaS backend checks the account (`POST /api/v1/dags/deploy`, `/stop`; administrators only
  unless `DAG_RUN_ROLE=user`) and forwards with the run token to the retrieval server (`POST /v1/dags/deploy`,
  `/stop`, only with `--kafscale`, `--dag-runs true` and the token `OPENTSX_DAG_RUN_TOKEN`). The frontend image
  does not proxy those write routes. `deploy/k3s`: `RETRIEVAL_DAG_RUNS`, `RETRIEVAL_DAG_RUN_TOKEN` (generated),
  `SAAS_DAG_RUN_ROLE`.
- Workbench: the ground truth of the scenario shows on the scope. Series loaded from the TS inventory bring their
  events (operations, sensor faults) along as bands on the time axis; operators that keep the time axis hand them
  on, and "Segment at threshold" says how many crossings lie inside an event.
- SaaS module, test operation: `TEST_LOGIN=true` (`deploy/k3s`: `SAAS_TEST_LOGIN=true`) lets `admin` with the
  password `admin` sign in as the first administrator; the login page shows it. Off by default.
- Workbench: the "OpenTSx Flow Composer" lists the flows stored in the account in a selection window like the TS
  inventory: filter by text, domain, status or kind, see what a flow reads, computes and publishes and what the
  processor does with it. From there a flow is opened in the editor (several: the first on the workbench, the
  others in tabs of their own), created, renamed, copied, deleted, activated and paused. Activating a flow the
  vector processor can run deploys it, pausing stops it; any other flow is only marked. An opened flow loads the
  series it was built on from the TS inventory, over their whole range.
- Workbench: a deployment belongs to its flow. It is named `<domain>-flow-<id>` (was `<domain>-<track>-smart`),
  so flows of one track no longer replace each other. "Deploy" saves the flow first and marks it active, "Stop"
  marks it paused. A deployment is refused while another running one writes the same topic. Deployments under
  the old name keep running and belong to no flow.
- Workbench: the left side has two tabs. "Input bucket" is the tree of the loaded bucket and the buckets made
  of it; "Smart Topic" (moved there from the inspector) holds publishing, the DAG download and the deployments.
- SaaS frontend: the page after sign-in (`/dashboard`) is the "OpenTSx Flow Composer". It replaces the cards of
  the dashboard by the composer as a whole page: select flows, open them in the editor, create, rename, copy and
  delete them. "Start" and "Stop" (in each row, in the details and for a selection; they replace "Activate" and
  "Pause") run a flow as a Smart Topic on the vector processor. A flow the processor cannot run shows what it
  needs and is no longer marked active.
- Concept and draft for the engineering workflow from system to model
  ([`docs/datamodel-2026/SYSTEM-DOCUMENT-SPEC.md`](docs/datamodel-2026/SYSTEM-DOCUMENT-SPEC.md)): the
  signal as the key between Studio, workbench and Flow Composer, and two draft schemas, `opentsx.system.v1` (a
  whole system: which signal comes from where) and `opentsx.processor.v1` (generators, transformers, models),
  with examples for the system `h2-chain`. Signed off on 2026-10-13 with three grades of a signal (raw, clean,
  features) and an optional guided mode; the implementation follows in delivery stages.
- Signals of a system (TASK-014, stage L1). System documents (`opentsx.system.v1`) live in `systems/`; the
  retrieval server reads them (`--systems`), checks every reference against the twin plan, the channel catalog and
  the inventory, and hands out the state of each signal computed from the TS inventory (`GET /v1/systems`,
  `/v1/systems/<id>/signals`). The web application has the page "Signals" (`/systems`): expectation, origin, state
  and next step per signal. "Prepare" opens the raw series of a signal in the workbench, with a context line and
  the expected range on the scope. `deploy/k3s`: the retrieval server on KafScale serves the documents of the image.
- Shell around a system (TASK-014, stage L2): `/systems/<id>/<place>` with a rail for the four places System,
  Signals, Flows and Models and the workbench as the tool. "System" shows the atoms of the plan with what feeds each
  input (`GET /v1/systems/<id>/plan`); "Flows" is the Flow Composer for the flows of the system; "Models" previews
  which signals are ready for a model. The optional guide shows the seven steps of the engineering method with the
  state of the system in each. A flow built from a signal remembers its system and signal.
- Clean signals (TASK-014, stage L3). The vector processor also runs series sinks (`opentsx.dag.v2`): a chain of
  plausible range, unit conversion and resampling from a raw series to the clean grade of a signal, written as v2
  episodes to `tsx.<domain>.clean.v2` with the tags `system` and `signal`. The workbench has "Publish as clean
  signal" (check, save and start in one step) when it was opened for a signal; the page "Signals" then shows the
  signal as clean. Shared test vectors for the cleaning operators in Java and TypeScript
  (`docs/datamodel-2026/testvectors/clean-ops.v1.json`).
- Plan revised after an external review ([`docs/datamodel-2026/DECISION-CARD-SPEC.md`](docs/datamodel-2026/DECISION-CARD-SPEC.md),
  decided on 2026-10-13: stages L4 and L5 are built first, then E1 to E3): the decision as the central unit, with draft schemas `opentsx.decision.v1` (decision
  card) and `opentsx.decision-record.v1` (recommendation, approval, action, outcome) and an example; a streaming
  contract with what holds today and what is the aim (`docs/datamodel-2026/VECTOR-AND-DAG-SPEC.md`, section 5); release of a model for a purpose (05, section
  5a). Signals carry a role, a meaning and an operating range next to the plausible range. Clean episodes carry an
  identity, so a restart is not counted twice. The user manual's chapter 16 is rewritten as eight steps from a
  decision to its effect.
- Binding and simulating signals (TASK-014, stage L4). On the page "Signals" a signal is bound to a series of the TS
  inventory after its meaning was confirmed, or to a demo generator preset from its expectation (`gen.ou`,
  `gen.sine`), which an administrator runs over a period. Generated series go to `tsx.<domain>.synthetic.v2` and
  carry `origin: SYNTHETIC` and `fidelity: demo`. What is set there is a working copy per account
  (`/api/v1/systems/<id>/bindings`) laid over the system document; the page gives the lines for the file.
- Models (TASK-014, stage L5). The series chain of the vector processor has a first model and features:
  `model.power-curve` (wind speed to power by a curve of points), `feature.lag` and `feature.rolling`. A sink may
  read the clean series of one signal and write another signal, with `origin` and `madeOf` in its labels, or
  features to `tsx.<domain>.features.v2`; the workbench has "Publish as another signal" for that. The retrieval
  server reads the decision cards a system document lists and says per analysis whether it is usable, restricted
  or blocked today, with the reasons (`GET /v1/systems/<id>/decisions`): grade, age against the newest data,
  accepted origin, the range the analysis was checked in, and its evidence. The place "Models" shows the cards; the
  place "System" shows the plan as a graph above the table. Comparing alternatives over a period is not built.
- System plan of the H2 chain in a second form (TASK-014, stage S1, after a second briefing; powers of the wind park in
  [`docs/datamodel-2026/DECISION-CARD-SPEC.md`](docs/datamodel-2026/DECISION-CARD-SPEC.md), section 5). The
  twin has six new atoms: `wind-park` (potential, available and generated power, with the energy not generated
  counted per cause), `h2-compressor`, `h2-buffer` with the regulator that feeds the pipeline, `h2-pipeline` with a
  pressure at each end, `h2-handover` (regulating valve, lowest delivery pressure, shortfall) and `h2-consumer`
  (the demand is information, the delivery is gas). The order compressor, buffer, pipeline is an assumption and
  says so in the plan; every simplification is named in its atom. The system document has a signal for every input
  from outside. The scenario now tells: the handover station closes, the buffer fills, the electrolyzer trips at
  200 bar. The first form of the plan is kept for the tests of the twin, and its atoms stay in the catalog.
- Demo of the H2 chain made showable (TASK-014, after the first walk-through in
  `docs/datamodel-2026/16-DEMO-UND-SIMULATIONSEXPERTEN.md`,
  section 7). The place "System" draws the plan in the phases of a time step, with power, hydrogen and information in
  three colours and late wires dashed, shows what the system document assumes (`assumptions`), follows the working
  copy (`POST /v1/systems/<id>/plan`) and links to the Smart Topics Studio, which the frontend image now serves
  under `/studio/`. The scenario has a rule window (04:00 to 05:00) and a dispatch (05:00 to 05:30), so potential,
  available and generated power differ and the energy not generated shows per cause.
- Runs of the twin on request (TASK-014, run service and run register). The retrieval server computes a run of the
  scenario of a system for the decisions a person asks for (`POST /v1/systems/<id>/runs`: controls set at a time, a
  policy, optionally a forecast that continues the reference), keeps the last hundred runs in memory and hands out
  a run, its series and a comparison of two runs by their identity. Every run names the origin of its inputs and
  its status, which is `restricted` as long as the inputs are those of the scenario. The web application has the
  place "Simulate": a question on the left, the run next to the reference on the right. Also: a signal bound in the
  working copy opens in the workbench, and a flow may read a generated series as the raw grade of its signal.
- `opentsx-market`, weather backfill: six more DWD quantities per station (relative humidity, wind direction,
  10-minute wind speed, the highest gust of the hour, pressure, precipitation) next to temperature, hourly wind
  speed and global radiation. `opentsx-dwd` knows the variable `weather.wind_gust`.
- The year 2025 in the system (TASK-014, stage J1). `bin/opentsx market publish` writes archived series as raw
  episodes into the episodes topic of a domain, in batches with a pause, and stops at the first refusal of the
  broker. The system document of the H2 chain (version 4) binds the day-ahead price to the published series
  (`REPORTED`) and has three signals for the weather of the site from a DWD station (10-minute wind, temperature,
  pressure); a series below an atom may state its own unit and kind without a channel of a catalog. The demand of
  the customer is declared as a demo generator. The night of the scenario is 2025-10-01. A decision measures the
  age of an input against the newest data among the signals it needs, not against every series of the system.
- Draft: notebooks as a further application
  (`docs/datamodel-2026/17-NOTEBOOK-ARBEITSPLATZ.md`, German):
  load the series directly, look at them, test a new series against what the system expects. Not built.
- Notebooks as an OpenTSx application, stage N1 (TASK-014). The Python package reads the inventory, systems,
  signals, decisions and runs of the twin from the retrieval server, and `TopicReader` reads the episodes of a
  topic directly from the broker, once, without a consumer group and with a limit it does not pass silently.
  Notebook 1 shows the time series inventory, a series with its coverage and gaps, and the price of 2025. The image
  `opentsx/notebook-content` carries package and notebooks into the notebook of a stack (`deploy/k3s/notebook/`:
  a patch for the notebook's Deployment and a network rule for the retrieval server).
- The operator `model.wind-shear` (TASK-014, J1): the wind of a measuring height carried to the hub height by the
  power law, in the processor and the workbench, checked by the shared test vectors. The potential of the park in
  the system document of the H2 chain is now made of the measured wind of the DWD station: cleaned, carried from
  10 m to 120 m, then the power curve of four turbines.
- A derived series carries the flow that writes it (tag `flow`, decision D84). Two flows that write the same signal
  one after the other write two series; the state of the signal counts the series of the flow that runs and names
  the others. Before, a stopped flow and its successor wrote into one series and mixed two periods.
- The year run on history (`bin/opentsx twin --history ... --year 2025`) computes the H2 chain in its second form
  (compressor, buffer, pipeline, handover station) at a 15-minute step, with the potential of the park as its wind
  input and the compressor in the schedule. It prints the pressures of buffer and pipeline, the energy of the
  compressor and the hydrogen not delivered.
- A generated series carries the run of its generator (tag `run`, decision D85): the same generator over the same
  period replaces itself, another period gives another series. The state of a signal counts the run generated
  last (label `generatedAt`) and names the others.
- Runs on the signals of a system (TASK-014, J1). A run of the twin may take its inputs from the series of the
  signals instead of the invented inputs of the scenario (`inputs: "signals"`): each input says where its values
  came from, its origin and how much of the run it covers, and the run is compared with the decisions of the
  scenario on the same inputs. The place "Simulate" lets a person choose.
- Notebooks 2 and 4 for the notebook of a stack (TASK-014, N2): "A signal" puts the raw and clean series of a
  signal next to its expectation and operating range, and shows what the decision says about its inputs; "Ask
  the twin" asks the twin a question on the signals of the system and then the same question over many
  times of day. The Python client asks for runs on the signals and gives the operating range of a signal.
- Notebook 3 "Validate" (TASK-014, N2): tests a CSV file of an operator against a signal (unit, step, time zone,
  meaning of the time stamp, duplicates, plausible and operating range, gaps), puts it next to the series of the
  signal, gives a verdict, writes a prepared copy in UTC and the unit of the signal, and names the commands and
  binding lines. An example file derived from DWD data ships with it.
- User manual, chapter 16: the engineering method from the system to the model in seven steps (define the system,
  list the expected signals, take stock, bind or simulate, prepare, run, model), with the rules that hold across
  them, a worked example, a checklist, and for each step what OpenTSx supports today and what is planned.
- CI: jobs "SaaS frontend" (types, lint, tests, build) and "SaaS backend" (pytest).
- SaaS backend: flows are stored per user in the database (`app/api/flows.py`: create, read, update, delete,
  executions), replacing the placeholder routes. The workbench saves a flow to the account and reopens it from the
  dashboard. `opentsx-saas-backend/smoke-flows.sh` checks accounts and flows against a running instance.
- `deploy/k3s`: optional component `saas` (`SAAS=true`): frontend on node port 30311, backend, PostgreSQL; images
  `saas-frontend` and `saas-backend` (`deploy/docker/`).
- `LICENSE` (Apache License 2.0, full text) and `NOTICE`.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1), `SECURITY.md` (reporting via GitHub private
  vulnerability reporting), this changelog.
- `config/opentsx-local.props.example`: localhost / KafScale-compatible Kafka client profile for the 2.x tools.
  Without a local `config/opentsx-local.props` (git-ignored), `OpenTSxClusterLink` falls back to this template.

### Fixed
- Example system `h2-chain`: the available power of the wind farm was bound to the sum of the measured turbine power.
  Under curtailment that is the actual generation, not what the wind offers. They are two signals now: an
  observation (`park.p_gen_kw`) and an estimate from the wind speed (`park.p_avail_kw`).
- Readers on KafScale could skip records when the broker refused a fetch: the Kafka client throws the refusal of one
  partition out of the middle of a poll and drops what it had already taken from the others. `Patience` now puts
  the consumer back to where it stood before the refused poll. Seen as a clean series that lacked its first episode.
- Vector processor: the first write to a new sink topic stopped the whole processor. The KafScale proxy answers a
  produce request that mixes a topic nobody has written to yet with another one in a way the Kafka client cannot
  parse, and the producer then sent nothing any more, not even status records. Every runner now has its own
  producer and the status records have another; waiting for the broker's confirmation no longer blocks the loop,
  and a producer that gets no answer is closed and replaced.
- Readers no longer end when KafScale refuses fetches for a minute (`Unexpected error code 7 while fetching`): they
  wait it out (`org.opentsx.kafka.Patience`, used by `LogReader`, the statistics processor and `SeriesStatsLog`).
  Producers retry with pauses for up to three minutes instead of five quick attempts
  (`KafScaleClients.producerProps`). The statistics processor used to restart on every such window.
- Retrieval server: a vector topic the broker does not hand out no longer keeps the feed from reading the other
  topics.
- SaaS frontend: the login page showed the default administrator password of a local backend on every
  installation, also where the deployment generates another one. The hint now appears in the dev server only.
  A wrong password reloaded the page instead of showing the error; the form now reports it.
- SaaS backend: registration failed against a real database (`MissingGreenlet`), every authenticated request
  answered 401 (numeric token subject), and a refresh token was accepted as access token.

### Changed
- Default 2.x client profile is now `./config/opentsx-local.props` (was `./config/cpl.props`); scripts, the
  `opentsx-lg` README and `opentsx-default.properties` updated.
- `opentsx.properties.example` lists only keys the code reads and documents how the v2 modules are configured
  (command-line options and environment variables).

### Removed
- Archived Maven modules (`archive/modules/`, `archive/opentsx-kstreams/`) removed from `master`: not built, but
  their outdated dependencies kept raising security alerts and Dependabot PRs. Last state: commit `315f01d`.
- Four dead submodule links in `archive/demos/` (no URL in `.gitmodules`).
- `config/cpl.props`, `config/cpl_iMac.props`, `config/cpl_local.props`, `config/mdc_c1.props` (client profiles with
  private LAN hosts).

## 2026-10-12

### Added
- Digital twin proof of concept `opentsx-twin` (P9): atom contract with model, views, dynamics and policy; wiring
  plan in YAML; layered bulk-synchronous runner; provenance ladder; shadow, what-if and forecast modes. Scenarios:
  energy system / H2 chain (`bin/opentsx twin`), family house with calibration against bills
  (`bin/opentsx house`, `--simulated`), sailing boat Etap 22 with calibration against logger data
  (`bin/opentsx boat`, `--simulated`).
- Smart Topics Studio prototype (`docs/prototypes/smart-topics-studio.html`) and the LabVIEW / command-loop concept.
- Studio guide (`StudioGuide`, `twin/haus-erzgebirge.guide.yaml`, `twin/h2-chain.guide.yaml`): prose for every atom,
  port, parameter, control and wire of the house twin and the H2 chain, where each value comes from and references to compare against; checked against the plan.
  The node graph explains wires and ports on hover, and each node takes own details (nameplate, serial number, own
  parameter values) with export as inventory (`opentsx.inventory.v1`) and as an own wiring plan.
- Smart Topics Studio redesigned as a product component after reviews from four viewpoints (UI design, UX and
  accessibility, electrical and energy engineering, commercial reader): app bar with scenario switch, scenario summary
  with headline figures and the question behind it, overview, comparison, system and time-series views, inspector
  beside the diagram, connections coloured by energy carrier and routed around the blocks, events in plain language,
  larger units from a threshold on, limit lines in charts, a switch for technical details. Engineering corrections
  in both guides.
- Smart Topics Studio as a tool shell: title bar with menus (File, View, Scenario, Help), icon rail on the left
  that expands and collapses, scenarios as document tabs, detail panel for blocks and connections sliding in from the
  right, status bar. Keyboard: Alt+1 to Alt+4 for the views, Ctrl+B for the rail, Esc closes the detail panel.
  The document tabs belong to the current scenario: the scenario itself, a link to its page in the asset explorer,
  and an event topic view.
- Event topic of a twin run (`opentsx-twin-live`): `EventPublisher` writes the events of a run to
  `twin.<id>.<run>.events` (key: atom, value: JSON `twin.event.v1`), at once or played over a given duration;
  `EventBridge` serves such a topic to browsers as server-sent events; `bin/opentsx twin-live publish|bridge|demo`.
  The Studio follows the topic live through the bridge and keeps a replay that needs no broker. The publisher creates
  the topic before the first event, so a reader can connect while the run has not reported anything yet.
- k3s component `event-bridge` (`EVENT_BRIDGE=true`): the event bridge as Deployment and Service on NodePort 30312;
  `twin-live` is part of the tools image and takes the broker from `KAFSCALE_BOOTSTRAP`.
- Retrieval (`opentsx-retrieval`, P5): segmentation, pattern engine (MASS, SAX, DTW), retrieval API, REST server,
  Python client, power-curve analysis.
- DevOps guide for k3s against an existing KafScale cluster (`docs/devops/`, `deploy/k3s/`, `deploy/docker/`).
- Design documents: Smart Topics (05), interplay & coordination potential (06), digital twin (07), house (08),
  Studio & LabVIEW (09), boat (10), Smart Topic processor & DevOps (11).
- New English user manual (`docs/user-manual/`), documentation inventory, launcher `bin/opentsx`, link check in CI.

### Changed
- 2026 refresh merged into `master` (#102); SaaS frontend/backend dependencies bundled (Vite 7, python-multipart,
  python-socketio).
- README repositioned ("from time series to decisions").

### Removed
- Outdated documentation and modules outside the build moved to `archive/`; `opentsx-app-tools` archived.

## 2026-10-11

### Added
- Streaming statistics and data quality `opentsx-stats` (quantile sketch, DQ, KafScale processor with checkpoints)
  and `opentsx-openmetadata` (metadata pool, validated against the OpenMetadata 2.0.5 schemas); Python
  `opentsx.stats` (P4).
- Wind-farm domain `opentsx-windpark`: IEC 61400-25-2 data-point catalog, normalizer, simulator with ground truth,
  CLI to KafScale / Iceberg.
- Store SPI with contract suite, Iceberg store (index, log sync), OpenTSDB adapter, PyIceberg reader with byte
  equality between Java and Python (P3).
- `opentsx-kafka-v2` (topic layout, bucket writer, episode index, replay, catalog) and `LegacyBucketImport` (P2);
  end-to-end tests against KafScale v1.6.0 and Apache Kafka 3.9.1.

### Changed
- Avro 1.12.1 managed centrally (precision bug in 1.12.0 covered by a test).

## 2026-10-09

### Added
- Data model v2: `opentsx-model` (Java) and `opentsx.model` (Python), byte-identical via shared test vectors;
  `timestamp-micros` (D2) and xxHash64 series identity (D3); legacy bridge; schema history with compatibility check
  (P1).
- KafScale conformance suite (P0): headers and CreateTime are preserved; `offsetsForTimes`, the idempotent producer,
  standalone commits and consumer-group rejoin do not work on KafScale v1.6.0.
- Analysis of the existing model, target model, phase plan and gap analysis (`docs/datamodel-2026/`).

## Before 2026

| Years | Phase |
|-------|-------|
| 2013–2018 | Hadoop.TS: Hadoop, HBase/OpenTSDB, Spark; research on Wikipedia and financial time series |
| 2018–2020 | renamed to OpenTSx; Kafka, Kafka Streams |
| 2020–2025 | Confluent Platform/Cloud, ksqlDB, multi-region demos, SaaS prototype |
