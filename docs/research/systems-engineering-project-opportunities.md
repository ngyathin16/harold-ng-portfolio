# Systems engineering portfolio opportunities

Research date: 2026-11-16. This is a research and scope proposal, not an implementation report. All product names, effort ranges, architecture choices, budgets, demo scenarios, and acceptance targets below are proposals. Company practices are attributed separately to dated primary sources. No Netflix or Meta performance result is a target or an achieved result for this portfolio.

Selection and final scope: [QueryProof and ReleaseGuard PRD](../PROJECTS-PRD.md). The PRD takes precedence over candidate scopes and estimates in these research notes.

## Recommendation

Build **ReleaseGuard**, a release and configuration safety workbench, as the systems project alongside a SQL analysis project. Its central user question is: **“Can this change reach more users, and what evidence supports that decision?”** The portfolio artifact should contain real HTTP execution, a durable rollout controller, conservative evidence rules, and independently observed recovery. This complements analysis and AI tooling with distributed runtime behavior.

Two alternatives are included for comparison. Data Repair Workbench is strong but overlaps a SQL-focused flagship. SQL Contract Review is a good smaller developer tool, but should be incorporated into or compared with the proposed SQL project rather than becoming a third competing flagship.

| Candidate | User outcome | Distinctive proof | Main difficulty | Relative fit |
| --- | --- | --- | --- | --- |
| ReleaseGuard | Decide whether to advance, stop, or investigate a release | Actual candidate traffic stops; raw observations reproduce the decision | Statistical honesty and control-plane recovery | Preferred systems companion |
| Data Repair Workbench | Restore a trustworthy metric after late data or a bad transform | Repaired result equals an independent full recomputation | Change tracking, affected partitions, consistent publication | Strong data engineering alternative |
| SQL Contract Review | Catch semantic mistakes before running an otherwise valid query | Finds unit and identifier mistakes with precise lineage | Defining a useful, explicitly bounded SQL subset | Smaller alternative; likely overlaps SQL flagship |

## Primary evidence

| ID | Source and publication date | Verified observation | Scope implication proposed here |
| --- | --- | --- | --- |
| N1 | Netflix, [Automated Canary Analysis at Netflix with Kayenta](https://netflixtechblog.com/automated-canary-analysis-at-netflix-with-kayenta-3260bc7acc69), 2018-04-10 | Netflix compares a proposed version with a fresh baseline, separates data retrieval from judgment, and describes absent metric data as a distinct condition. Its delivery system can continue, roll back, or request intervention. | Use comparable baseline/candidate processes, explicit evidence-quality states, and a decision report. |
| N2 | Netflix, [Sequential A/B Testing Keeps the World Streaming Netflix, Part 1: Continuous Data](https://netflixtechblog.com/sequential-a-b-testing-keeps-the-world-streaming-netflix-part-1-continuous-data-cba6c7ed49df), 2024-02-12 | Netflix explains why regressions in latency tails matter even if the mean is unchanged, and why repeatedly applying fixed-horizon tests breaks their nominal false-alarm guarantee. | Include a tail-sensitive outcome; preregister decision points or use a justified sequential method. |
| M1 | Engineering at Meta, [Trust But Canary: Configuration Safety at Scale](https://engineering.fb.com/2026/04/08/security/trust-but-canary-configuration-safety-at-scale-meta-tech-podcast/), 2026-04-08 | This official podcast synopsis identifies progressive config rollout, health signals, alert noise, and incident investigation as active engineering concerns. | Configuration changes deserve the same reviewable release workflow as code changes. The synopsis is not evidence for a particular detection algorithm. |
| M2 | Meta engineers Zach Zundel and Joe Romano, [Limiting the Blast Radius: Preventing Site Outages with Data Center-Scale Health Checks](https://atscaleconference.com/limiting-the-blast-radius-preventing-site-outages-with-data-center-scale-health-checks/), 2024-10-09, Meta's @Scale | Regional validation limits a bad configuration's reach; Venn narrows incident suspects using region/time rollout sequences. The article describes a timeout change that broke logins and also notes that some urgent configuration changes cannot wait for a long canary. | Demo a plausible timeout regression and preserve observed rollout history. Treat correlations as investigation clues. Exclude urgent infrastructure configuration from the initial product. |
| N3 | Netflix, [Incremental Processing using Netflix Maestro and Apache Iceberg](https://netflixtechblog.com/incremental-processing-using-netflix-maestro-and-apache-iceberg-b8ba072ddeeb), 2023-11-20 | Late arrivals can invalidate earlier aggregates, while broad lookback windows and historical backfills create cost and operational complexity. Netflix describes tracking changes through Iceberg metadata. | A small data-repair product can demonstrate targeted recomputation and correctness without reproducing Netflix's infrastructure. |
| N4 | Netflix, [Data Movement in Netflix Studio via Data Mesh](https://netflixtechblog.com/data-movement-in-netflix-studio-via-data-mesh-3fddcceb1059), 2021-07-26 | Netflix describes source-to-target audits and synthetic change events to check data movement even when normal traffic is quiet. | Verify destination contents and freshness independently of “job succeeded.” |
| M3 | Engineering at Meta, [Enabling static analysis of SQL queries at Meta](https://engineering.fb.com/2022/11/30/data-infrastructure/static-analysis-sql-queries/), 2022-11-30 | Meta's UPM represents queries semantically, supports column lineage, and detects errors such as mixing timestamp units or joining identifiers with different meanings. | A useful SQL reviewer should understand data meaning and show affected outputs. |
| M4 | Engineering at Meta, [How Meta discovers data flows via lineage at scale](https://engineering.fb.com/2025/01/22/security/how-meta-discovers-data-flows-via-lineage-at-scale/), 2025-01-22 | Meta combines several lineage signals and states that inventory, schema, and annotation work preceded its broad lineage system. | Limit a solo project to one catalog and a supported query subset; expose unknown lineage rather than claiming universal coverage. |

## Candidate 1: ReleaseGuard

### User and job

Primary user: an engineer at a small SaaS team responsible for releasing a service or changing its runtime configuration. The user has working tests but needs evidence that a change behaves acceptably under realistic traffic. This is a target-user hypothesis, not demonstrated customer demand.

Use a fictional booking-search API with a downstream inventory service. Its candidate can contain a reduced dependency timeout, an extra lookup, or a cohort-specific bug. A search result count and response-validity check connect infrastructure health to a recognizable user outcome. The local topology represents service instances; do not call these real geographic regions.

### The reviewer's live path

1. Open a saved change and inspect its config or code-version diff, baseline version, immutable policy, workload description, and expected coverage.
2. Start a local canary. A seeded request generator sends real traffic through a router to stable, fresh-baseline, and candidate service processes.
3. Watch observed traffic share, actual HTTP outcomes, response validity, slow-request rate, and cohort coverage update. The screen distinguishes descriptive live charts from decision checkpoints.
4. See a candidate timeout change damage one required request cohort. The report identifies the failing outcome, sample count, effect interval, allowed degradation, and relevant requests.
5. The controller orders candidate traffic to zero. The UI remains “rollback pending” until the router acknowledges the new generation and subsequent dispatch observations confirm no new requests reach the candidate. In-flight requests are counted separately.
6. Inspect an export containing the policy, application/config digests, raw observation references, decisions, route changes, and run timestamps. Rerun evaluation offline and reproduce the verdict.
7. Try a second run with missing telemetry: it becomes inconclusive and cannot advance. A healthy run demonstrates successful promotion after sufficient evidence.

Recorded results may provide an immediate public tour, but must be labeled “recorded run,” with date and run ID. The local live execution is the primary engineering proof.

### Bounded first release

Required capabilities:

- One registered application with stable/baseline/candidate instances and a fixed three-stage rollout plan. No arbitrary public target URLs or uploaded executable code.
- Immutable change digest, policy version, workload seed, and run ID. Changing a policy starts a new run.
- Two decision outcomes measured at the gateway: request failure and request duration beyond a configured SLO threshold. Show median/p95/p99 as descriptive diagnostics, not additional uncorrected significance tests.
- Overall traffic plus two preregistered critical cohorts. Required cohorts with insufficient data block promotion; do not silently drop them.
- A response contract/business check, such as a syntactically valid search response containing expected inventory, to catch an HTTP 200 returning unusable results.
- Durable controller state; one active rollout per registered service; compare-and-set state transitions; router generation fencing.
- A run timeline, evidence inspector, promotion/stop reasons, telemetry-health state, and exportable report.
- Fault scenarios for global regression, cohort regression, missing observations, baseline failure, controller restart, and failed route acknowledgment.

Excluded initially: Kubernetes operator, multicloud deployment, real production credentials, autoscaling, arbitrary shell execution, real payment side effects, fleetwide autonomous remediation, AI root-cause claims, and a universal observability product. An LLM explanation would be optional presentation later; it must never determine the rollout state.

### Proposed decision model

Keep the initial statistical method understandable. Use a finite, preregistered set of stage-end evaluations. Allocate one run-wide error budget across every declared stage, outcome, cohort, arm, and interval tail. Exact binomial bounds can form conservative intervals for the difference between candidate and baseline rates. This is a proposed implementation approach; the cited companies' algorithms need not be replicated.

For each required outcome, calculate a degradation interval and compare it with the policy's maximum acceptable increase:

- **Pass:** the upper bound lies within the allowed increase, data-quality requirements pass, and the baseline meets its absolute health requirements.
- **Regress:** the lower bound exceeds the allowed increase.
- **Inconclusive:** the interval overlaps the decision boundary, the observation deadline expires, or evidence is missing or invalid.

The planned implementation must justify its interval construction and check it against a trusted numerical reference before displaying statistical guarantees. Proposed family-wide error budget: 0.05. Use the union bound across the fixed comparison family; do not treat individual 95% intervals as a run-wide 95% guarantee. Sample independence and stable outcome probabilities are assumptions, not properties automatically provided by HTTP traffic. The seeded evaluation workload should create independent request units; bursty/correlated workloads belong in separate stress cases with no unsupported confidence claim.

Minimum sample sizes and effect tolerances are policy values. Select them with a power study before locking the demo, then keep them frozen in evaluation. Do not increase traffic, extend checkpoints, or rerun unchanged failures until a desired answer appears. A lack of significant harm alone is not sufficient to pass.

A separate hard safety policy can stop a catastrophic run before a checkpoint, for example a response-contract breach or repeated total failure. Label this an operational stop, not a statistical discovery. Report hard-stop false alarms separately in evaluations. Missing or stale telemetry pauses progression immediately; the conservative demo policy removes candidate traffic after a bounded grace period and terminates the run as inconclusive. Do not convert missing observations to successful requests or zero errors.

### Runtime and state

Suggested components: React/TypeScript control UI; a small API/controller; PostgreSQL for definitions, checkpoints and events; an independently running gateway; baseline/candidate fixture services; a workload runner; and an evidence collector. Container Compose is sufficient. Using fewer processes is acceptable if router enforcement and controller recovery can still be tested independently. Tool/library versions require verification when implementation begins.

Conceptual run states: `draft -> preparing -> observing -> evaluating -> advancing -> completed`. Any nonterminal phase can reach `stopping -> rolled_back`, or `inconclusive`. A failed route update enters `intervention_required`; it must not be mislabeled as a completed rollback. Persist desired and observed routing states separately.

Suggested records: `Change`, `Policy`, `Run`, `Stage`, `RouteGeneration`, `RequestObservation`, `EvidenceSnapshot`, and `Decision`. Every observation includes run/stage/arm/cohort, dispatch sequence, start and completion times, outcome, duration, and actual application/config digest. Metric time ranges and collection completeness belong in each evidence snapshot.

Use an expiring candidate route lease: if control cannot renew it, the gateway returns candidate allocation to zero while preserving stable routing. A controller restart reconciles durable state with the gateway's observed generation before making another decision. Old controller commands cannot overwrite a newer route generation. Already dispatched requests may finish, so recovery evidence must distinguish dispatch time from completion time.

### Acceptance and evidence gates

These are proposed gates, not measured results:

| Gate | Required artifact |
| --- | --- |
| Real execution | Network observations tied to executable/config digests; changing a candidate actually changes outcomes |
| Regression detection | Frozen fixtures for global failure, cohort-only harm, and tail degradation reach the intended stop/regress state |
| Missing evidence | Drop, delay, or mislabel required observations; no stage may promote and the reason must name the failed evidence requirement |
| Recovery truth | After a zero-candidate generation is acknowledged, no newly dispatched request is routed to the candidate; in-flight completions remain visible |
| Restart safety | Kill the controller between route command and acknowledgment; restart produces one consistent terminal outcome without increasing exposure |
| Baseline/common cause | Break a dependency used by both arms; report unhealthy baseline/common environment and block promotion |
| Numerical validity | Reference calculations, edge cases at zero/all failures, and seeded A/A simulations validate the declared interval method |
| Evaluation honesty | At least 1,000 seeded A/A experiments and a predefined regression matrix; publish false-stop rate, missed-regression rate, inconclusive rate, decision time, and uncertainty intervals |
| Replay | Re-evaluating the exported immutable evidence yields the same verdict and reason identifiers |
| Product quality | Keyboard-accessible flow, semantic status text, legible chart alternatives, useful empty/error states, and a reproducible start/reset command |

Use cheap deterministic simulations for the large statistical evaluation and a smaller declared suite of real HTTP scenarios for integration. Publish their results separately. A simulator validates decision logic; it does not establish network throughput or production reliability.

Measure recovery latency from decision, command, acknowledgment, and observed last dispatch separately. Any performance claim must disclose machine, versions, concurrency, offered load, completed requests, errors, duration, and repeat count. Do not call the fault-injected fixture a production benchmark.

### Feasibility and risk

Planning estimate: roughly 6–10 focused weeks for one experienced solo builder, followed by polish and external review; this depends heavily on existing skills. Local execution avoids a recurring cloud dependency. An optional hosted demonstration can have a proposed US$25/month spending ceiling with limited concurrent runs and retention; this is a budget constraint, not a vendor price quote. A static recorded evidence viewer is viable if live compute cannot meet the ceiling.

The hardest risks are a judge that produces attractive but invalid confidence, a dashboard disconnected from actual routing, and a controller that resumes unsafe actions after a crash. Build the evidence evaluator and router recovery path before adding broad integrations. The scope is a reviewable reference tool for registered services, not a claim of production safety certification.

## Candidate 2: Data Repair Workbench

User job: an analyst notices yesterday's net booking revenue changed unexpectedly and needs to identify affected outputs, repair the data, and establish that the correction is complete. N3, N4, and M3 above establish the underlying engineering problem.

Proposal: a small local warehouse with immutable source batches, five SQL models, an explicit model DAG, event-time/arrival-time tracking, and versioned output snapshots. Seed delayed refunds and a correction to a dimension table. Show the affected dates and dependent models, preview a targeted recomputation, compare its output with an independent full rebuild, then publish the validated snapshot atomically. A failure before publication leaves the last validated result available.

The demonstration should answer “why was this dashboard wrong?” with input records, model versions, changed partitions, and output differences. Its value is diagnosis plus demonstrated restoration, not an attractive lineage graph alone. Column lineage may initially be declared in model metadata; automatic parser-derived lineage must expose unsupported constructs.

Acceptance: late events outside a naive lookback window are repaired; mixed updates/deletes produce parity with a full rebuild; a crash cannot expose partially rebuilt results; an unchanged rerun does no additional source work; every repaired output has traceable source/model versions. Measure bytes/rows scanned and wall time separately. Include cases where broad dependencies require full recomputation rather than claiming all repairs can be incremental.

Feasible stack: DuckDB or PostgreSQL, Parquet fixtures, a simple job runner, and a React UI. Iceberg is optional only if snapshot/change metadata materially helps the demonstration; Spark and a cluster are unnecessary for the first release. Planning estimate: 6–10 focused weeks. Local recurring cost: no cloud required. Main risks: incorrect change semantics and hiding invalid results behind green job statuses. This is an alternative to a SQL-centric flagship, not another mandatory project.

## Candidate 3: SQL Contract Review

User job: review a query that executes successfully but combines incompatible data meanings. M3 directly documents this problem; M4 explains why broad lineage requires a reliable catalog first.

Proposal: import a small synthetic schema catalog with semantic annotations such as `TimestampMilliseconds`, `TimestampSeconds`, `CustomerId`, `AccountId`, `Money(currency)`, and declared table grain. Submit a SQL diff and receive precise source locations, derivation paths, and affected outputs. Support one SQL dialect and a documented subset covering aliases, CTEs, joins, aggregates, and unions. Unsupported functions or dynamic SQL return “analysis incomplete.”

Demo: a syntactically valid union mixes seconds and milliseconds; a join compares two identifier domains; a one-to-many join inflates a revenue aggregate. Show static findings and a separately executed witness dataset that makes the numerical error visible. Do not claim a generic cardinality proof from an arbitrary sample. Unknown or stale catalog annotations limit conclusions explicitly.

Acceptance: a held-out suite of valid and invalid queries with labeled findings; semantic unit mistakes caught without false findings on explicit conversions; source spans and lineage trace to actual AST nodes; unsupported syntax cannot receive a clean bill of health. Planning estimate: 4–8 focused weeks with an existing SQL parser. Local-only use needs no paid model or cloud dependency. The main risk is a broad parser promise and a weak rule set; depth in a small subset is the better scope.

## Evidence limits and next decisions

The cited posts show that these engineering problems exist; they do not validate demand for a new commercial product, establish a solo delivery date, or show that a proposed implementation works. Meta's 2026 source is a podcast summary, so detailed mechanisms are grounded in the separate 2024 first-party @Scale article. No inference here depends on articles dated after the research date.

Before implementation, freeze ReleaseGuard's registered fixture, outcomes/cohorts, checkpoint policy, statistical assumptions, and acceptance matrix. If the portfolio already includes QueryProof or another serious SQL tool, choose ReleaseGuard as the second flagship and keep the two data-oriented alternatives out of the initial build plan.
