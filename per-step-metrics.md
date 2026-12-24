# IKE ingestion pipeline — valuable metrics per step

Companion to `metrics-design.md`. One catalog per pipeline step: what to collect, from which existing artifact, and what decision it drives. Patterns borrowed from comparable products are marked **[borrowed: source]** (see §Research at the end; verification status noted there).

Priority key: **P1** = collect first (drives a decision now), **P2** = collect once P1 is stable, **P3** = aspirational / future wiring.

---

## Step 1 — Source acquisition

`TarballDownloader` (ike-doc-ingest) fetches upstream packages (FHIR NPM `.tgz` from packages.fhir.org); today it throws `IOException` and records nothing (`TarballDownloader.java:60-125`).

| Metric | Priority | Definition | Source | Decision it drives |
|---|---|---|---|---|
| `ingest.download.failures` | P1 | Fetch/extraction failures per run, by upstream host | Downloader exception → run manifest | Is an upstream flaky/unavailable; retry policy |
| `ingest.download.seconds` | P2 | Wall time per tarball fetch+extract | Downloader timing | Is acquisition the bottleneck; cache candidates |
| `ingest.resources.discovered` | P1 | Resources found in each package | Package contents at extract time | Volume baseline; growth trend per IG |
| `ingest.download.retries` | P3 | Retried fetches before success | Downloader | Transient-failure rate; whether to add retry logic |

**[borrowed: Kafka Connect]** error-rate-per-stage with exception counts (`record-poll-exception-rate`, `record-write-error-rate`) is the same shape as `ingest.download.failures` — confirms it as the golden signal for this step; batch-size avg/max (`batch-size-avg`) suggests also recording tarball size distribution if download time ever matters.

## Step 2 — Extract → facts

`FactsExtractor` / `FhirPackageIngester`; `plan.json` already carries per-IG status (`planned` / `skipped` / `blocked: unsupported resource types` / `blocked: extract exit N`) (`IgBatch.java:250-316`).

| Metric | Priority | Definition | Source | Decision it drives |
|---|---|---|---|---|
| `ingest.resources.extracted` | P1 | Resources turned into facts per run | `plan.json` + facts count | Throughput; corpus growth |
| `ingest.blocked.unsupported` | P1 | IGs/resources blocked on unsupported resource types | `plan.json` `blocked:` statuses | **Most actionable backlog signal** — which resource types to support next; ratchet at-most |
| `ingest.extract.exit` | P1 | Exit code per run (0 ok / 1 check failed / 2 unsupported) | CLI process | Failure rate per stage; note: exit 2 is a backlog signal, not a failure (open question #6 in design doc) |
| `ingest.extract.seconds` | P2 | Wall time per extract | Stage timing | Bottleneck identification |
| `ingest.resources.dropped` | P2 | Resources discovered but never reaching facts (input-vs-output parity) | Extract counts vs plan | Silently dropped documents — **[borrowed: Spark]** |
| `ingest.resources.skipped` | P2 | Resources skipped by config/overrides | `plan.json` | Whether skips are intentional or masking gaps |

**[borrowed: Airflow]** per-stage outcome counters (`ti_successes`/`ti_failures` keyed by task) map to `ingest.extract.exit` + a per-stage success/failure counter — keep both: the counter feeds dashboards, the exit code feeds the gate. **[borrowed: Spark]** input-vs-processed volume parity (`numInputRows` vs `processedRowsPerSecond`) suggests adding `ingest.resources.dropped` — resources discovered but never reaching facts — to catch silently dropped documents.

## Step 3 — Prose (LLM step)

One agent per batch manifest writes `keywords` + one `summary` sentence; `.prose.json` files and `batch status` progress table exist (`IgBatch.java:338-344`). This is the pipeline's only non-deterministic stage — its metrics are the trust metrics.

| Metric | Priority | Definition | Source | Decision it drives |
|---|---|---|---|---|
| `ingest.prose.fabrication.count` | P1 | L3 findings: prose claiming what facts don't support | `Linter` L3 | **The LLM-step trust metric**; ratchet at-most toward 0 |
| `ingest.prose.batches.completed` / `.pending` | P1 | Prose batches done vs. pending per IG | `batch status` computation — persist it | When the next prose pass is needed; staffing/sequencing |
| `ingest.prose.token_spend` | P1 | Tokens per batch and per fragment | Agent session logs → sidecar (open question #2: where does the skill report this?) | Cost per ingested resource; prompt-iteration payoff |
| `ingest.prose.retry_count` | P2 | Batches re-run after failure | `plan.json` / work-root state | Prose-step reliability; prompt or model change needed? |
| `ingest.prose.seconds` | P2 | Wall time per prose batch | Batch timing | Cycle time; where LLM latency dominates |
| `ingest.prose.l4_findings` | P2 | L4 prose-style findings per batch | `Linter` L4 | Prompt quality trend |

**[borrowed: dbt]** data-tests-as-assertions (each test = a SELECT returning failing rows; pass = 0 rows; `error_if`/`warn_if` thresholds) is the right frame for the LLM step's quality checks: model fabrication/L4 checks as pass/fail assertions with failing-item counts rather than free-form logs. **[borrowed: FHIR IG Publisher QA]** issues rolled up per work group and per resource type, each `SEVERITY:package:Path Message` — suggests `ingest.prose` findings should carry the same per-resource-type rollup so a bad IG or resource type is visible at a glance.

## Step 4 — Render → fragments

`TopicFragmentWriter` / `IncludesFileWriter` emit `.adoc` fragments, `_includes.adoc`, registry shards; `slb:reformat` normalizes prose. Zero logging in the library by design (#550).

| Metric | Priority | Definition | Source | Decision it drives |
|---|---|---|---|---|
| `ingest.fragments.written` | P1 | Fragments + registry entries per run, per IG | Fragment dir count; `topic-registry.yaml` | Corpus size trend; per-IG completeness |
| `ingest.render.seconds` | P2 | Wall time per render pass | Stage timing | Bottleneck identification |
| `ingest.registry.drift` | P2 | Registry entries whose fragment file is missing or changed | `idoc:topic-registry` output vs. fragment dir | Silent deletions; hand-edits to generated files |
| `ingest.slb.reformats` | P3 | Fragments changed by `slb:reformat` | slb goal output | Whether prose source needs normalization upstream |

**[borrowed: FHIR IG Publisher QA]** the Build Stats block — counts of resources/types/packs/valuesets plus errors/warnings/information per run — is the closest analogue to this step and argues for a per-run summary block in the emitter: `fragments.written`, `includes.written`, `registry.entries`, with severity-tiered issue counts.

## Step 5 — Validate → corpus

`Linter` (L1 structure, L1b render equality, L2 coverage, L3 fabrication, L4 prose, L6 syntax), `CorpusChecker` (L5), `Mutator` (seeded defects), `idoc:scan-logs`.

| Metric | Priority | Definition | Source | Decision it drives |
|---|---|---|---|---|
| `ingest.lint.pass` / `.fail` per validator | P1 | Pass/fail counts for each of L1, L1b, L2, L3, L4, L6 | `Linter` results → run manifest | Which validator class is regressing; where to invest |
| `ingest.lint.coverage.percent` | P1 | L2: fraction of source resources with a fragment | `Linter` L2 | Is ingestion keeping up with upstream; ratchet at-least |
| `ingest.mutation.detection` | P2 | Fraction of seeded defects the validators catch | `Mutator` | Validator regression testing — are the checks still checks? |
| `ingest.staleness.days` | P2 | Age of ingested topic vs. upstream IG version | Shard `:topic-provenance:` vs. packages.fhir.org current | When a re-ingest is overdue (granularity question #4 in design doc) |
| `ingest.lint.stderr_lines` | P3 | Renderer/log warnings during validation | `idoc:scan-logs` summary | Noise trend feeding the build-side `warnings.*` measures |
| `beacon.quality.score` | P3 | Downstream PIQI data-quality score of ingested topics | `beacon` (not yet wired; ownership question #3) | Whether ingested content clears the quality bar at all |

**[borrowed: dbt source freshness]** `warn_after`/`error_after` thresholds on `max_loaded_at` vs now, persisted to `target/freshness.json`, is exactly the shape `ingest.staleness.days` needs — adopt the two-threshold pattern (warn vs error) instead of a single age number. **[borrowed: Soda/Monte Carlo/GX]** the five observability pillars (freshness, quality, volume, schema, lineage) map onto the existing taxonomy: staleness→freshness, lint/mutation→quality, resources.discovered/extracted→volume, registry.drift→schema, provenance→lineage — confirms no pillar is missing from the catalog. **[borrowed: Vale]** machine-readable results keyed by file with rule/message/severity/span, diffable across runs — the lint emitter should output the same JSON shape so regressions are diffable per rule.

---

## Cross-cutting (every step)

| Metric | Priority | Definition | Source | Decision it drives |
|---|---|---|---|---|
| `ingest.run.exit` | P1 | Exit code per run | CLI process | Overall failure rate |
| `ingest.run.seconds` | P1 | Wall time per run | Stage wrapper timing | Cycle-time trend |
| `ingest.run.member` | P1 | Which working-set member the run belongs to | ws model member map (#1279 item 1) | Per-repo rollup instead of one series per module |

**[borrowed: Airflow]** `dag_processing.last_run.seconds_ago` (per-source last-run age gauge) and `dagrun.schedule_delay` suggest two more cross-cutting gauges: `ingest.run.last_seconds_ago` per source (is any IG going un-ingested?) and, if runs become scheduled, a schedule-delay gauge. **[borrowed: Antora/MkDocs/Vale]** severity-tiered exit codes (`runtime.log.failure_level` gates exit 2 on errors while warnings still report; MkDocs `--strict` aborts on any warning; Vale exit 0 = no error-severity alerts) — the ingestion CLI already has 0/1/2; keep 2 reserved for errors and let warnings report without failing, matching Vale/Antora rather than MkDocs-strict. **[borrowed: Flink]** `checkpointStartDelayNanos`-style phase-delay timing (`durationMs.triggerExecution` vs `getOffset` in Spark) supports splitting `ingest.run.seconds` into phase durations in the emitter, not just one total.

---

## Collection note

All of the above emit into the existing observations-sidecar shape (`target/build-report-observations.yaml`: `failures:`, `observed:`, `measures:`, `modules:`) via one thin emitter at the CLI/caller boundary — `ike-doc-ingest` itself stays stateless per #550. Ratchets: `ingest.prose.fabrication.count` (at-most), `ingest.blocked.unsupported` (at-most), `ingest.lint.coverage.percent` (at-least). Everything else is dashboard-only until baselined.

---

## Research: what comparable products measure

Sources verified 2026-12-24 unless noted. Full URLs in the design-doc appendix style below.

| Family | Product | Metric patterns worth borrowing | Verification |
|---|---|---|---|
| Orchestrators | Airflow | `ti_successes`/`ti_failures` per task; `task.duration`; `dag_processing.last_run.seconds_ago` (staleness gauge); `dagrun.schedule_delay`; custom `stats` API | [verified](https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/logging-monitoring/metrics.html) |
| Streaming | Kafka Connect | `record-poll-exception-rate`, `record-write-error-rate` (golden: error-rate + lag); `batch-size-avg/max`; `failed-task-restarts-total` | names canonical; page not directly retrievable — **low confidence** |
| Streaming | Flink | `numberOfFailedCheckpoints`, `lastCheckpointDuration`, `checkpointStartDelayNanos` (backpressure), `backPressuredTimeMsPerSecond`, `currentInputWatermark`, `numLateRecordsDropped` | [verified](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/ops/metrics/) |
| Streaming | Spark Structured Streaming | `numInputRows`, `inputRowsPerSecond` vs `processedRowsPerSecond` (parity), `durationMs.{triggerExecution,getOffset}`, `eventTime.watermark` | [verified](https://spark.apache.org/docs/3.5.10/structured-streaming-programming-guide.html) |
| ELT | dbt | Source freshness: `warn_after`/`error_after` on `max_loaded_at` → `target/freshness.json`; data tests as failing-row SELECTs with `error_if`/`warn_if`; built-ins unique/not_null/accepted_values/relationships | [verified](https://docs.getdbt.com/docs/build/sources.md) |
| Docs-as-code | Antora / MkDocs / Vale | Antora `runtime.log.failure_level` gates exit code on severity; MkDocs `--strict` aborts on any warning; Vale exit 0 = no error alerts, JSON output keyed by file with rule/severity/span | [Antora](https://docs.antora.org/antora/latest/playbook/runtime-log-failure-level/), [MkDocs](https://www.mkdocs.org/user-guide/cli/), [Vale](https://docs.vale.sh/topics/cli.md) — all verified |
| Data quality | Soda / Monte Carlo / GX | Soda: schema changes, row counts, most-recent-timestamps, missing values, averages + anomaly detection. Monte Carlo: five pillars freshness/quality/volume/schema/lineage + data downtime. GX: expectations → per-expectation pass/fail Validation Result | [Soda](https://docs.soda.io/soda-documentation/find/data-observability.md), [Monte Carlo](https://montecarlo.ai/blog-what-is-data-observability), GX verified; Deequ **unverified** (docs unreachable, taxonomy same set) |
| Standards bodies | HL7 FHIR IG Publisher QA | Build Stats block: resources/types/packs/paths/valuesets counts + errors/warnings/information; issues rolled up per work group and per resource type, `SEVERITY:package:Path Message` | [verified](https://build.fhir.org/qa.html) — closest analogue to IKE |
| Orchestrators | Dagster | Materialization events + freshness policies | docs redirect-looped; **low confidence** |

### Top-10 patterns ranked for this pipeline

1. **Severity-tiered exit code** (error→fail, warning→report) — Vale + Antora. CI gate without blocking exploration; IKE already has 0/1/2, keep 2 = errors.
2. **Build Stats aggregate block per run** (sources ingested, fragments, errors/warnings/info counts) — FHIR QA. The emitter's summary output.
3. **Per-stage outcome counters** (success/failure per stage) — Airflow. Feeds dashboards alongside exit codes.
4. **Per-stage duration timer** — Airflow `task.duration`, Spark `durationMs`. Phase split, not just totals.
5. **Source freshness with warn/error thresholds** persisted to JSON — dbt freshness → `target/freshness.json`. Shape for `ingest.staleness.days`.
6. **Data tests as pass/fail assertions with failing-item counts** — dbt tests. Frame for LLM-step quality checks.
7. **Error-rate per stage with exception counts** — Kafka Connect. `ingest.download.failures`, extract parse failures, LLM call failures.
8. **Volume/coverage delta per stage** (rows-in vs rows-out) — Spark parity, Soda row counts. Catches silently dropped documents → `ingest.resources.dropped`.
9. **Staleness gauge** (`last_run.seconds_ago` per source) — Airflow. Is any IG going un-ingested?
10. **Machine-readable results artifact** (JSON keyed by file: rule/message/severity/span) — Vale. Diffable lint output for regression tracking.

### What the research changed in the catalog

- Added `ingest.resources.dropped` candidate (pattern 8) — worth a P2 line in step 2.
- Staleness gets the dbt two-threshold shape (warn_after/error_after) instead of a single age.
- Lint emitter should output Vale-style JSON keyed by file for diffability.
- Emitter summary should include a FHIR-QA-style Build Stats block (pattern 2).
- Confirmed the five observability pillars (Soda/Monte Carlo) are all covered by the existing taxonomy — nothing missing.
