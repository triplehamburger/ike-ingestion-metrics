# Prompt: Explore metrics for the IKE document-ingestion pipeline

## Mission

Explore how metrics can be tracked for the IKE ingestion pipeline so we can improve the pipeline as a whole. Deliverable: a **metrics design document** (research + recommendations). No production code changes in this pass.

## Context (verified 2026-12-22; re-verify before relying on it)

The "ingestion pipeline" is not one system — it is a set of stages across several repos:

- **Build/render plumbing** — `triplehamburger/ike-docs` (and its org mirror `IKE-Network/ike-docs`): `ike-doc-maven-plugin` (`idoc:*` render/packaging goals), koncept-asciidoc-extension, docbook-xsl, semantic-linebreak. Java 25, Maven 4.
- **Workspace & build reporting** — `IKE-Network/ike-tooling` (`ike-workspace-maven-plugin` `ws:*` goals, the build-report extension) and the workspace aggregators `IKE-Network/ike-ws`, `ike-komet-wsr`.
- **Document→corpus ingestion** — `triplehamburger/ike-deterministic-ingestion-pipeline` ("fhir-ig-fragments": Maven-goal-driven pipeline that ingests FHIR IG conformance resources into IKE-ASCIIDOC topic fragments, with an LLM prose step), `IKE-Network/hl7-ig-corpus-example` (multi-module ingestion of HL7 IGs into the topic library), `triplehamburger/DeX-Ingestion-Test`.
- **Quality/knowledge layer** — `triplehamburger/beacon` (PIQI data-quality framework), `triplehamburger/data-quality`, `IKE-Network/ike-knowledge-provider`.
- **Cross-project backlog** — `IKE-Network/ike-issues`.

Existing metrics work already in flight (do not reinvent; integrate):

- `IKE-Network/ike-issues` **#1207** — ike-build-report **Measures**: warnings by kind, tests, coverage, durations, sizes, with ratchets and TeamCity statistics; ledger `.mvn/build-report.yaml`, observations at `target/build-report-observations.yaml`, `ConsoleTap` on every console line.
- **#1206** — coverage recorded at all.
- **#1208** — TeamCity nightly for tagged test suites + charts/failure conditions on measures.
- **#1279** — metrics as a **working-set capability**: member attribution (per-repo rollup from the ws model), one goal to turn metrics on, measures carried in the checkpoint, CI shape derived from the cascade model.
- The ingestion CLIs (`ike-deterministic-ingestion-pipeline`) already emit structured artifacts that are natural metric sources: exit codes, `facts.json`, lint validator results (L1–L6), `corpus-check`, seeded-defect `mutate` runs, and `batch status` prose progress.

## What to explore

Investigate the code and issues above and answer:

1. **Map the pipeline end to end.** Where does a document enter, what stages does it pass through (extract → facts → prose → render → lint → corpus-check → ingest into the topic library), and what observable artifacts does each stage already produce? A stage-by-stage table with the repo/module and the artifact (file, exit code, log line) is the backbone of the design doc.
2. **What is worth measuring?** Propose a metric taxonomy per stage, e.g.:
   - *Throughput/velocity*: docs or resources ingested per run, per day; batch progress (prose batches completed vs. pending).
   - *Quality*: lint pass rates per validator (L1–L6), mutation-test detection rate, corpus-check findings, downstream data-quality scores (beacon/PIQI).
   - *Reliability*: run failure rate by stage, exit-code-2 (unsupported resource type) frequency, hang/retry behavior.
   - *Cost/effort*: build and pipeline durations, LLM token spend per ingested resource, manual interventions.
   - *Drift*: coverage of source vs. ingested (L2), staleness of ingested topics vs. upstream IG versions.
   For each metric: definition, source artifact, how it is collected, and what decision it should drive.
3. **How should metrics be collected and stored?** Compare options and recommend: extend the existing build-report ledger/observations convention vs. emit structured run manifests per ingestion stage vs. push to TeamCity statistics (#1208) vs. both. Account for the working-set shape (#1279): per-member attribution, measures in the checkpoint, and the "one goal turns metrics on" idea.
4. **What ratchets and gates make sense?** The pipeline already has ratchets for build warnings; identify which ingestion metrics deserve ratchets (may not regress) vs. dashboards-only.
5. **Gaps and prior art.** Read #1207/#1208/#1279 fully, plus any related issues in `ike-issues` (search: ingestion, corpus, beacon, metrics). Note what is already decided so the design doc extends rather than contradicts it.

## Constraints

- Java 25 / Maven 4 conventions; Maven-plugin goals are the natural instrumentation points for the build-side stages.
- Prefer conventions the network already has (`.mvn/build-report.yaml`, `target/` observation files, checkpoint YAML, TeamCity) over new infrastructure.
- The LLM prose step is part of the pipeline — treat its output quality and token cost as first-class metrics, not afterthoughts.
- Read-only exploration; do not modify any repo in this pass.

## Deliverable

Write `docs/metrics-design.md` (or a single design doc in this workspace) containing:

1. Pipeline map (stage table).
2. Metric taxonomy with per-metric definition, source, collection method, and the decision it drives.
3. Collection/storage recommendation with rationale and rejected alternatives.
4. Ratchet/gate proposals.
5. Integration plan: which existing issues (#1207, #1208, #1279, others) this builds on, and what new issues it would file.
6. Open questions for the IKE maintainers.

Keep the doc under ~500 lines; tables over prose. Cite `repo/path` and issue numbers as evidence for every claim.
