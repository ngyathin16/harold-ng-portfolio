# PRD: QueryProof and ReleaseGuard

Date: 16 November 2026 (Asia/Hong_Kong)\
Status: QueryProof and ReleaseGuard implemented within their documented local scope; see [implementation evidence](PROJECTS-IMPLEMENTATION.md) for verification and publication status.\
Owner: Harold Ng. Working product names may change before publication.

## 1. Decision and purpose

Build **QueryProof**, a SQL analysis review workbench that catches misleading results and makes the evidence inspectable. Then build **ReleaseGuard**, a release safety workbench that measures a candidate service against a baseline and demonstrates when to stop a rollout. Ship one excellent project if the second cannot meet the same quality bar.

These projects address two consequential engineering decisions: “Can I trust this number?” and “Can I safely release this change?” They demonstrate different capabilities: data semantics and evaluated AI assistance in QueryProof; experimentation, telemetry, and failure recovery in ReleaseGuard.

The intended outcome is useful, independently runnable software with convincing portfolio evidence. A dashboard mockup, API wrapper, generated README, or successful sample response does not meet the requirement.

This document specifies the subsequent build and portfolio integration. The deliverable for this planning task is this PRD and its linked research. It supplements the [existing portfolio PRD](PRD.md); the existing portfolio, IFC-GPT, and Relay Desk remain valid work. This initiative replaces the unstarted Webhook Delivery Lab as the next systems-project candidate and has its own schedule, separate from the earlier portfolio launch target.

Website hosting and the custom-domain launch are specified separately in the [deployment PRD](DEPLOYMENT-PRD.md), with a confirmed HK$200 annual domain budget and free hosting. That launch does not depend on building these proposed projects.

## 2. Problems found in the engineering blogs

The following are source observations. The proposed products and acceptance targets elsewhere in this document are our design decisions, not features or performance claims attributed to these companies.

| Source, publication date | Problem or lesson documented | Application here |
| --- | --- | --- |
| OpenAI, [Inside OpenAI’s in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/), 29 Jan 2026 | Similar-looking datasets have different meanings. Many-to-many joins, filter mistakes, and unhandled nulls can produce plausible but invalid analysis. Business context matters alongside SQL. | QueryProof pairs an explicit metric definition with executable checks and row-level evidence. |
| Anthropic, [Writing effective tools for agents—with agents](https://www.anthropic.com/research/writing-tools-for-agents), 11 Sep 2025 | Agents can misunderstand tools; excessive or unhelpful tool output wastes context. Realistic tasks and verifiable outcomes are needed to evaluate improvements. | QueryProof exposes a few bounded analysis tools with concise evidence, then measures whether they improve actual repairs. |
| Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), 9 Jan 2026 | Multi-step agents can compound errors. Evaluation must inspect the resulting environment and repeated trials, rather than trusting an agent’s report of success. | Execute proposed SQL, compare its results with independent expectations, and retain failed trials. |
| Netflix, [Automated Canary Analysis at Netflix with Kayenta](https://netflixtechblog.com/automated-canary-analysis-at-netflix-with-kayenta-3260bc7acc69), 10 Apr 2018 | Manual graph inspection is unreliable and slow. Baseline/candidate comparisons need comparable conditions and validation of missing data. | ReleaseGuard makes rollout judgments inspectable and treats missing evidence as a reason to hold. |
| Netflix, [Sequential A/B Testing Keeps the World Streaming Netflix, Part 1: Continuous Data](https://netflixtechblog.com/sequential-a-b-testing-keeps-the-world-streaming-netflix-part-1-continuous-data-cba6c7ed49df), 12 Feb 2024 | Repeatedly checking fixed-horizon tests inflates false alarms. Tail degradation can matter even when averages look stable. | Freeze the analysis policy before each run, distinguish monitoring from decision checkpoints, and include tail/cohort checks. |
| Meta, [Trust But Canary: Configuration Safety at Scale](https://engineering.fb.com/2026/04/08/security/trust-but-canary-configuration-safety-at-scale-meta-tech-podcast/), 8 Apr 2026 | The engineering-blog episode summary describes configuration canaries, progressive rollouts, and health signals for catching regressions. | ReleaseGuard includes a configuration-only failure and shows planned versus observed rollout state. The summary does not establish Meta’s precise implementation. |

Read on 16 November 2026. Supporting investigation: [AI engineering opportunities](research/ai-engineering-project-opportunities.md) and [systems engineering opportunities](research/systems-engineering-project-opportunities.md). Older posts are used for durable engineering problems, not as current dependency or pricing documentation.

These sources establish that the underlying problems exist. They do not establish demand for these particular products among small teams. User fit remains a hypothesis to test.

## 3. Audience, selection, and boundaries

Primary product users are analysts reviewing a business metric and engineers evaluating a service release. Secondary users are teammates who need an understandable evidence report. Recruiters and engineering hiring managers are the portfolio audience, not the product persona.

| Candidate | Decision | Reason |
| --- | --- | --- |
| QueryProof | Required flagship | A concrete analytical failure has a visible, verifiable correction; combines Harold’s data background with substantive AI engineering. |
| ReleaseGuard | Second project after flagship acceptance | Adds runtime behavior, statistical judgment, and recovery evidence absent from current projects. |
| Another support/RAG assistant | Exclude | Overlaps Relay Desk’s retrieval, citations, and review workflow. |
| Basic webhook retry lab | Replace | Retry and duplicate handling already appear in Relay Desk. |
| Full observability platform, autonomous incident responder, or enterprise data agent | Exclude | Requires integrations, operational history, or broad capabilities beyond a credible individual build. |

Both products must be useful without an API key. QueryProof additionally requires one genuinely working, evaluated model integration; live AI is an explicitly selected enhancement. ReleaseGuard does not need an LLM. No requirement to imitate these companies’ scale, products, branding, or internal architecture.

Before implementation, establish shared understanding of the project domain, intended user, available time, desired technical emphasis, and whether the second project is worth building. The recommendations and effort ranges here remain proposals until those choices are settled. Use a focused requirements interview or the grilling skill when the user asks to stress-test these choices; research alone does not establish agreement.

## 4. QueryProof

### User problem and promise

An analyst joins orders to line items and campaign touches, sees a revenue increase, and prepares a report. The query runs successfully, but duplicated order totals inflate revenue. A reviewer must discover the mistake, explain which rows caused it, and check the correction without reconstructing the entire analysis manually.

QueryProof helps answer: **“Does this query satisfy the metric definition on this dataset, and what evidence supports that answer?”** It cannot infer every business definition or prove arbitrary SQL universally correct.

### Required demonstration

1. Open a bundled, fictional commerce analysis with a readable metric definition and an incorrect query.
2. Run the review. See the reported total, the independently computed reference total, and the discrepancy.
3. Select a join warning to inspect duplicated order IDs, multiplicities, and their contribution to the discrepancy.
4. Inspect a proposed repair, either a supported deterministic suggestion or an explicitly labeled live-model proposal.
5. Compare original and proposed SQL and rerun the checks. Accept a revision only after seeing the new result and remaining limitations.
6. Export a review packet that another person can reproduce against the same snapshot.

The headline discrepancy is calculated from the fixture at runtime. Do not invent a percentage for the case study. The demonstration must also include a correct query and a case that needs a missing business definition.

### P0 functional requirements

| ID | Requirement and observable acceptance |
| --- | --- |
| Q1 | Load the bundled dataset or import a local CSV bundle with a JSON manifest. Show column types, row counts, import errors, and snapshot identity. Limit v1 to 5 tables, 100 MB total input, and 1 million total rows; reject larger input clearly. |
| Q2 | Let the user define or confirm a metric contract: base table, entity grain, stable key, measure-source columns and aggregation, grouping dimensions, relationship paths and cardinalities, included statuses/cohort, time column and half-open date interval, timezone, units, and null policy. Ratios additionally require numerator and denominator definitions. Missing required meaning produces `needs definition`, not an inferred success. |
| Q3 | Analyze the bounded DuckDB SQL grammar below through an explicit AST allowlist. Reject unsupported syntax before execution; never silently skip part of the query. Show the unsupported expression and an actionable explanation. |
| Q4 | Detect grain-breaking join multiplication, contract filter/date mismatches, and null-related row loss or denominator changes. Report each check separately as `issue found`, `passed on this snapshot`, `needs definition`, or `unsupported`. Execution failures remain failures. An overall success requires every required check to complete. |
| Q5 | Every issue includes a plain-language explanation, relevant SQL location, the contract clause, diagnostic query, counts, and at most 20 example rows. Show the full count and truncation explicitly. Intentional many-to-many analysis is valid when consistent with its declared grain. |
| Q6 | Compare original and candidate queries against an independent reference calculation derived from the contract. Show changed totals, affected groups, and whether the proposed repair changed the intended population. Keep original SQL, revisions, and contract versions; never overwrite the evidence for an earlier review. |
| Q7 | Export JSON evidence plus a readable HTML report containing dataset hash, SQL, contract, check results, tool versions, and reproduction instructions. Raw input rows are excluded by default; an explicitly chosen example-row export is labeled. The report remains understandable without the application. |
| Q8 | Provide one live model adapter that can explain findings and propose a supported SQL revision through bounded tools. Show mode, model identifier, tool activity, elapsed time, and token usage where reported. Validate and execute proposed SQL through the same restrictions as user SQL. Provider failures leave the completed deterministic analysis usable and visibly mark AI assistance as failed. |
| Q9 | Support cancel, reset, and history. Interrupting or restarting analysis cannot produce a completed result; partial runs reopen as interrupted and can be rerun. Editing SQL, data, or contract invalidates the previous current-result indicator. |

The business contract is the source of intent. A model may propose a contract edit, but the user must review it separately; the system must not change the definition to make a query pass. A proposal that runs without error is not necessarily a correct repair.

The P0 grammar permits one SELECT with at most two optional, nonrecursive, single-base-table aggregate CTEs and two INNER/LEFT equijoins in the outer query. CTEs cannot reference each other or nest queries. Qualified column equality, including compound keys, defines joins. Filters are AND-conjoined comparisons against literals, literal IN lists, and IS NULL/IS NOT NULL; timestamp filters use explicit bounds. Projections allow grouping columns, SUM/COUNT/COUNT DISTINCT/AVG, simple arithmetic, and an allowlist of COALESCE, NULLIF, and numeric casts. GROUP BY and ORDER BY are supported. Windows, HAVING, recursion, set operations, subqueries, general DISTINCT, SQL LIMIT, arbitrary table functions, and user-defined functions are unsupported. Branch preaggregation must be sufficient to repair the flagship join example. Every evaluation case labeled repairable must have an independently checked solution inside this grammar.

Compare complete grouped results before UI truncation; top-N analysis is outside P0. Contracts declare decimal scale/rounding and, where relevant, absolute and relative floating-point tolerances. Match rows by declared group keys without depending on display order; detect duplicate groups, and distinguish NULL, zero, and absent groups. Include near-boundary incorrect results and harmless rounding differences in evaluation. The independent reference evaluator uses a separate row-based calculation from the contract, not the detector’s query-rewrite logic.

### Architecture and execution limits

Proposed implementation: Python service using DuckDB for local data, SQLGlot for SQL parsing, SQLite for review history, and a React/TypeScript interface. Keep project dependencies isolated from the Astro site. Pin and verify dependency versions during implementation; this PRD is not a current API compatibility claim.

```mermaid
flowchart LR
  A[CSV bundle and metric contract] --> B[Validated snapshot]
  C[Original or proposed SQL] --> D[Parser and supported-query checks]
  B --> E[Isolated query worker]
  D --> E
  E --> F[Diagnostics and independent reference]
  F --> G[Review UI and export]
  F --> H[Optional live model]
  H -->|Proposed revision| D
```

Expose a small tool surface for the model: inspect contract/schema, inspect an existing finding, and evaluate a proposed revision. Return bounded structured evidence instead of entire tables. Cap an assistance run at 8 tool calls and 60 seconds; make termination visible.

Execute only against imported application-owned snapshots in a separate worker. Disable extension installation/loading and external access; deny file/network SQL functions, ATTACH, COPY, PRAGMA, and all writes. AST checks alone are not a sandbox. Include runtime restrictions, a 10-second query timeout, a memory limit, and worker termination/recovery in the first execution slice. Local binding is the default. Use synthetic data for model demos; user imports stay local unless a user explicitly chooses to send specified evidence to the configured provider.

Core records: dataset snapshot, metric contract version, query revision, analysis run, finding, evidence reference, and optional model trial. Findings refer to immutable snapshot/contract/query versions. Numeric measurements come from executed tools; reject model-supplied numbers or evidence IDs that do not match them.

### Evaluation and acceptance

Create 120 independently specified cases: 60 development cases and 60 frozen evaluation cases. Split by schema/relationship pattern and query structure, not merely renamed tables or new random seeds. Freeze the manifest and expected results before tuning on evaluation outcomes. After inspecting failures, those cases become regression evidence; create a fresh version for any subsequent claim about unseen cases.

The 60 evaluation cases contain 24 incorrect analyses (6 each for join multiplication, population filtering, date boundaries, and null semantics), 12 valid analyses, 12 underspecified contracts, and 12 unsupported/invalid inputs. Include legitimate repeated keys and queries that return the expected total by coincidence despite wrong intermediate behavior. Ground truth is a hand-reviewed relational calculation or independent row-based oracle, not the detector calling itself.

Release gates, all targets until measured:

- Detect at least 22 of the 24 incorrect analyses, at least 5 of 6 in each family; report the actual confusion matrix and missed cases.
- Mark no more than 1 of the 12 valid analyses as incorrect. Never classify any underspecified or unsupported case as verified.
- Every emitted witness query reproduces the stated count on its pinned snapshot; supported repairs preserve the declared population and expected grouped results.
- Compare a model without diagnostic tools with the same model using QueryProof tools on all 24 repairable cases, 3 trials per case per mode, regardless of detector success. Both modes receive the same task, original SQL, schema, confirmed contract, supported grammar, model settings, and declared time/token budget; only diagnostic-tool access differs. Report successful executed repairs out of 72 trials per mode, retaining timeouts and failed proposals in the denominator. Grade hidden expected populations and grouped results, not just totals. Report time/token use and review explanations for misleading claims against a published rubric.
- At least one real model/provider completes the comparison. A local model is acceptable. Positive uplift is a hypothesis, not a guaranteed release result; report a neutral or negative result honestly and do not market the model mode as improving correctness without evidence.
- Test imports, cancellation, stale-result invalidation, malicious SQL, worker timeout, malformed provider output, and interrupted history through real boundaries.
- On a declared laptop and the standard 100,000-row fixture, target p95 deterministic review time of at most 3 seconds over 30 warm runs. Record cold-start time separately, data shape, memory, failed runs, and measurement conditions. This is an interaction budget, not a scale claim.

P1 after P0: a local CLI for checking a saved query/contract bundle in CI, a second SQL dialect, and a read-only warehouse connector. Non-goals: general business intelligence, natural-language querying of arbitrary databases, automatic production query changes, enterprise access control, and universal semantic correctness.

## 5. ReleaseGuard

### User problem and promise

An engineer changes a timeout or cache setting. Overall average latency looks normal, but one endpoint or customer cohort experiences failures. A manual graph review can miss the change, and missing telemetry can look like an improvement.

ReleaseGuard helps answer: **“Does the measured candidate remain within the configured tolerances, and what happened when we stopped it?”** The first release controls a local demonstration service. It is not a production deployment controller.

### Required demonstration

1. Launch a bundled read-only catalogue service in stable, fresh baseline, and candidate processes, a local router, and a seeded traffic generator.
2. Select a healthy configuration or one that harms a named cohort. Inspect the analysis policy before starting.
3. Start a canary. Observe real request counts, error rates, p95 latency, cohort distribution, and candidate exposure.
4. See a healthy candidate become eligible to advance, a clear regression trigger a stop, or incomplete evidence produce a hold.
5. Inspect the decision packet, then verify from router/request records that new traffic stopped reaching the candidate.
6. Repeat with lost telemetry or a controller restart and inspect recovery.

Live measurements must come from executed HTTP requests. Recorded runs may provide a fast visitor walkthrough, but must identify their capture time and replay mode throughout.

### P0 functional requirements

| ID | Requirement and observable acceptance |
| --- | --- |
| R1 | Start and reset the complete local stack from documented commands. Use fresh baseline/candidate instances with matching resources, warm-up, offered load, and randomized cohort-balanced request mix; a separate stable instance handles remaining traffic. Record achieved request rate/concurrency per arm, build/config fingerprints, and workload seed. Do not compare a cold candidate with a warmed long-lived baseline. |
| R2 | Before a run, freeze the metric definitions, required cohorts, practical regression tolerances, planned checkpoints, sample minimums, and statistical method. Editing policy creates a new run. Display the policy with every result. |
| R3 | Capture request outcomes, timeouts, elapsed duration, version, route, cohort, and monotonic timing. Reconcile attempted, completed, failed, and missing requests. Empty/missing telemetry is never treated as zero latency or zero errors. |
| R4 | Show overall and cohort-specific error and slow-request rates, with sample counts and uncertainty; show p95 latency as descriptive context. A missing or underpowered required cohort prevents promotion even when the aggregate looks healthy. Separate warm-up from measurement, check workload comparability, and require the baseline to satisfy its absolute health policy. Both versions failing together must block advancement. |
| R5 | Return `eligible to advance`, `regression detected`, or `inconclusive`, with the checks that determined it. A statistically inconclusive run does not pass. Show an operational emergency stop separately from a statistical regression conclusion. |
| R6 | Demonstrate staged exposure with equal baseline/candidate allocation: 5%/5% with 90% stable traffic, then 25%/25% with 50% stable, then 50%/50%. Advancing requires an eligible result and an explicit user action; the local system automatically withdraws candidate traffic on a stop condition. A stage that lacks samples at its time limit remains inconclusive. Completion means the 50% stage passed; v1 does not perform full production promotion. |
| R7 | Persist planned and observed router generations. A stop request is not a successful rollback until router acknowledgement and subsequent request observations confirm it. Fence stale commands using generation comparisons; a delayed advance cannot revive a stopped run. On controller restart, reconcile observed state before allowing advancement. Router lease expiry returns new traffic to the baseline. |
| R8 | Export the run manifest, policy, decision evidence, request/metric summaries, control events, and workload/environment details. Re-analyzing the recorded input with the same version produces the same judgment; a new live run need not reproduce identical timing. |

Statistical design is a first implementation milestone. For P0, judge two binary outcomes: failed requests and requests exceeding a fixed duration threshold. Start with a finite, predeclared set of decision checkpoints and simultaneous intervals accounting for outcomes, cohorts, checkpoints, both arms, and interval tails. Use conservative binomial bounds and a run-wide nominal 5% interval error budget, checked against reference calculations under stated independence assumptions. The bounds support both advancement and regression judgments; correlated workloads require separate stress reporting. Live charts do not authorize extra tests. Do not repeatedly apply an unadjusted fixed-horizon test or claim to implement Netflix’s sequential method without doing so.

Passing requires the upper degradation bound to lie within a practical tolerance; regression requires the lower bound to exceed it. Otherwise the result is inconclusive. Initial fixture policy: an error-rate increase tolerance of 1 percentage point and a slow-request-rate increase tolerance of 2 percentage points, where slow means over 300 ms. Require baseline error rate at most 1% and slow-request rate at most 5%. These are proposed demonstration settings, not universal SLOs. Pilot runs must establish sample requirements and achievable precision before freezing the evaluation policy. User-chosen tolerances and statistical uncertainty remain visible. P95 is descriptive and does not create another significance test.

Hard-stop policy, such as sustained gross error rate or an expired control lease, can act between statistical checkpoints. Its purpose is limiting local exposure; report it as a policy stop, not a confidence statement. Missing/stale telemetry immediately prevents advancement; after a predeclared grace period of at most 5 seconds, withdraw candidate traffic and finish as inconclusive. Timeouts count as failures and as slow when their deadline exceeds the slow threshold. Keep censored durations visible and label p95 over completed requests as such; never imply it includes unknown completion times.

### Architecture and state

Proposed implementation: Node.js/TypeScript controller, router, sample HTTP services and load generator; SQLite run/event storage; React/TypeScript UI. The stable instance and fresh baseline run the same known-good version; only baseline/candidate measurements enter the comparison. On withdrawal, the router sends new traffic to the known-good pool. Use a separate, testable analysis module. Decide the statistical implementation after a short numerical-method spike with reference calculations. Avoid Kubernetes, Kafka, and a custom telemetry warehouse in v1.

```mermaid
flowchart LR
  A[Seeded traffic] --> B[Local router]
  B --> C[Baseline service]
  B --> D[Candidate service]
  B --> S[Stable service]
  C --> E[Request evidence]
  D --> E
  B --> E
  E --> F[Frozen-policy analysis]
  F --> G[Decision and audit UI]
  G -->|Explicit advancement| H[Controller]
  F -->|Stop condition| H
  H -->|Versioned desired state| B
```

Core records: immutable run manifest, stage, policy version, request observation, metric window, judgment, and control event. Keep analysis outcomes separate from rollout states. Rollout states include `prepared`, `running`, `held`, `stopping`, `rolled back`, `completed`, and `interrupted`. Duplicate control requests must not advance a stage twice. Read actual router state when recovering; never infer success solely from a database status.

Route only to the bundled local services in v1. Bind the control interface to localhost; the project must not become an arbitrary traffic generator or outbound proxy. State the limit of rollback: new requests move to baseline; already in-flight requests may complete or time out. Synthetic workload generation uses no customer data.

### Evaluation and acceptance

Required scenario families: healthy candidate; broad latency regression; tail-only regression; cohort-only regression; configuration-induced errors; insufficient traffic; missing metrics; unbalanced workload; unhealthy baseline/shared dependency; candidate crash; controller restart during stop; repeated or stale stop/advance requests; and router lease expiry.

- Run end-to-end tests against real local processes and HTTP traffic for every family, retaining the raw observations. A short prerecorded chart cannot satisfy this gate.
- Before evaluation, freeze 200 no-regression simulations and 100 above-tolerance regression simulations across several latency distributions and cohort mixtures, plus a separately reported boundary suite just below/at/above each tolerance. Separate these from tuning data; document assumptions, seeds, effect sizes, and sample sizes. Large-effect detection targets do not apply to barely distinguishable boundary cases, which may correctly remain inconclusive.
- Target no more than 5% statistical false regression flags in the no-regression simulations and at least 90% detection for the prespecified above-tolerance effects within the planned sample budget. Report counts and uncertainty intervals; 200 simulations cannot prove a universal error bound.
- Also report false advancement, correct advancement, and inconclusive rates. Target no more than 5% false advancement across the above-tolerance simulations. Require zero advancement in missing-data, unhealthy-baseline, underpowered-cohort, invalid-comparison, and unresolved-control-state scenarios. Never hide inconclusive runs by removing them from denominators.
- Repeat each live fault scenario at least 3 times. Target confirmed withdrawal of new candidate traffic within 2 seconds of a stop decision on the declared local environment; measure from the decision timestamp to observed router change, excluding already in-flight requests. Report any violation.
- Kill and restart the controller during a stop. Confirm baseline routing and recovery before advancement becomes available. Prove this through requests carrying version IDs, not only an audit message.
- Baseline comparisons: simple overall-threshold judgment and the predeclared cohort-aware method use the same captured inputs. Show where added complexity changes a useful decision and where it adds delay or inconclusive outcomes.

P1 after P0: importing a documented telemetry format, one read-only metrics integration, or an additional canary policy. Non-goals: real cluster deployment, destructive chaos against external services, automatic incident root-cause claims, multi-region availability, or Netflix/Meta-scale guarantees.

## 6. Shared product quality bar

“Ultra-high-quality” means the following are required deliverables, not adjectives in the project description:

- **Complete workflow:** sensible first-use examples, useful empty/loading/error states, cancel/retry/reset, persistent context, and no decorative or nonfunctional controls.
- **Clear evidence:** plain-language findings first, with SQL/request/statistical detail available when needed. Avoid raw infrastructure terminology in the primary user journey.
- **Visual craft:** purposeful layouts, consistent spacing/type/color, readable charts/tables, restrained motion, and real product screenshots. Reuse the portfolio’s warm neutral visual direction where appropriate without forcing the applications into its static layout.
- **Accessibility:** keyboard completion, visible focus, semantic labels, announced asynchronous status, non-color-only results, and checks at 360, 768, and 1440 px. Dense SQL/tables may scroll within labeled regions; the page must not overflow. Target WCAG 2.2 AA behavior without claiming certification.
- **Reproducibility:** locked dependencies, documented fresh-checkout startup, deterministic seed generation, fixture provenance/license, verification commands, and a clean reset. Verify on Windows and one Linux environment; record actual tested versions.
- **Operational honesty:** live, deterministic, and replay modes are distinguishable. Failed model calls, incomplete measurements, and interrupted execution never appear as completed success.
- **Evidence package:** README, architecture/tradeoffs, evaluation dataset and manifest, raw results, failure analysis, screenshots, and a 60–90 second captioned walkthrough. Every claimed result links to a reproduction artifact.

Validate usability with three representative reviewers if available: an analyst, a service engineer, and a technically literate person unfamiliar with the project. Target unaided completion of each product’s core story within five minutes after launch. Record task completion, confusing steps, and revisions; do not describe agent/browser testing as human validation. Lack of access to participants is disclosed rather than replaced with invented feedback.

## 7. Portfolio integration and delivery artifacts

Each application must have its own Git repository and GitHub repository under Harold’s authenticated account. Use independent working directories and feature branches/worktrees within each repository. The portfolio has its own repository and links to application repositories. Existing embedded source can remain temporarily for compatibility, but the published standalone checkout becomes the source of truth; avoid concurrent edits to two copies. Integrate verified units without overwriting unrelated workspace changes. No separate shared framework is required.

### GitHub ownership, documentation, and updates

User requirement added 16 November 2026: create, document, and maintain separate GitHub repositories for projects built with the assistant, including previously completed projects. “GitHub project” means an independently cloneable repository here; a GitHub Projects board is optional. Harold authorizes the assistant to create repositories and commit/push relevant verified work on his behalf once account access is available. This authorization carries into later work on these projects; routine authorized updates do not need repeated permission. Confirm the authenticated account, respect the selected visibility, and preserve unrelated repository history.

- New projects: separate `queryproof` and `releaseguard` repositories when implementation begins, clearly labeled work in progress until acceptance. Planning does not count as implementation, and an unselected second project does not require an empty repository.
- Existing work: publish Relay Desk as `relay-desk` and this Astro portfolio as `harold-ng-portfolio`. Preserve the pre-existing `harold-ng-portfolio-showcase` project; it is a different implementation. IFC-GPT already has its own repository and must not be duplicated. The [GitHub delivery record](GITHUB-PROJECTS.md) records actual URLs and status.
- Visibility selected by Harold on 16 November 2026: **public** for `ngyathin16/relay-desk` and `ngyathin16/harold-ng-portfolio`.
- Every repository needs a useful README: problem, intended user, real screenshots, startup commands from a fresh clone, architecture, verification/evaluation commands, known limits, data provenance, and contribution/AI-assistance attribution. Include a concise change record and actual verification evidence. Preserve third-party license notices; choose any new source-code license explicitly rather than assuming public visibility grants one.
- During each authorized development session, commit meaningful verified changes, push to the correct remote branch, and update the README, verification record, and change record when behavior changes. For feature branches, document the branch/PR state; never imply unmerged work is on the default branch. Do not force-push, overwrite unrelated work, or invent past commit dates.
- At each delivery, verify the remote commit, inspect rendered repository files and links, and run the documented setup/checks from a clean checkout where practical. Record the repository URL, branch, commit, checks, and remaining limitations. A local commit alone does not satisfy “updated on GitHub.”
- Keep portfolio repository links, case-study claims, screenshots, and source downloads synchronized with the published application version. Publish public-facing documentation and project-specific requirements; exclude private career-planning records, credentials, local databases, and internal coordination notes from exports and their Git history.
- Use an existing local credential manager or GitHub browser/device authentication. Do not request passwords, tokens, or recovery codes in chat, write them into the PRD, or commit them. Verify the signed-in identity before writes. Authentication permits the requested repository work; it does not authorize billing or unrelated account changes.
- If a repository is private, state that portfolio visitors cannot browse it anonymously; retain the reviewed source download or walkthrough until public visibility is selected. Reuse repositories that already belong to the same project. Ongoing updates occur when work is performed; this requirement does not claim an unattended background schedule.

For each completed project, create a Markdown case study at `/work/queryproof/` or `/work/releaseguard/` with an actual screenshot, explicit personal contribution and assistance attribution, honest dates/status, source/download link, runnable instructions, measured evidence, and limitations. Link the originating blog articles and explain which ideas were adapted. Do not imply affiliation or endorsement.

Keep planning out of `content/work/`, because entries there publish automatically. Add the case studies only after acceptance. Preserve existing project URLs. Lead selected work with QueryProof once ready; ReleaseGuard earns the next slot after its gate. Retain access to IFC-GPT and Relay Desk through the work section or an additional-work list.

Integration must update the homepage’s hardcoded “Two personal projects” wording, project ordering/layout, next-project navigation, and browser verification’s hardcoded route list. Include every new route in responsive, link, accessibility, and image checks. Confirm sitemap and social metadata from the production build.

The Astro portfolio remains static. Provide a publicly viewable captioned walkthrough and downloadable/source evidence without requiring an API key or account. A fixture-only interactive replay is desirable after the live application is verified, and must identify itself as replay. Hosting an executable backend is a separate operational scope; do not upload a local query executor or traffic controller to static hosting and imply it works.

## 8. Phases, dependencies, and completion gates

Indicative effort for one developer: QueryProof 4–6 focused weeks; ReleaseGuard an additional 6–10 for the stated statistical, recovery, and interface requirements. These are uncertain planning estimates, not delivery commitments. Re-estimate after the two technical spikes below. Quality gates determine completion; do not stretch the project count by publishing unfinished work.

| Phase | Deliverable | Exit gate |
| --- | --- | --- |
| 0: QueryProof feasibility | Metric contracts, example datasets, independent oracles, query-isolation spike | Supported scope can generate truthful evidence and execution restrictions work. ReleaseGuard does not block the flagship. |
| 1: QueryProof vertical slice | Import → contract → bad join → witness rows → corrected result → export | A reviewer can reproduce one complete diagnosis without AI or manual database setup. |
| 2: QueryProof depth | Remaining check families, real model tools, evaluation, recovery, polished UI | Q1–Q9, declared evaluation gates, fresh-checkout run, and browser checks pass; raw outcomes recorded. |
| 3: First project publication package | Documented GitHub repository with pushed source, screenshots, walkthrough, case study, portfolio integration | Remote commit verified; clean checkout works; evidence matches running behavior; all affected portfolio checks pass. QueryProof is independently complete. |
| 4a: ReleaseGuard feasibility | Statistical/reference-calculation spike, power study, and matched-load HTTP prototype | Healthy runs can pass at every stage within the local sample budget; degraded and incomplete evidence produce the appropriate outcome. Stop or reduce scope if this fails. |
| 4b: ReleaseGuard implementation | Real traffic stack, policy analysis, control recovery, scenarios, polished UI | R1–R8 and statistical/runtime acceptance pass. If not feasible, retain the one-project delivery and explain the outstanding work. |
| 5: Second publication package | Separate documented GitHub repository with pushed source, results, walkthrough, case study, portfolio integration | Same publication standard as the flagship, including remote verification; both projects independently runnable. |

No paid service is required for default execution. Run live-model evaluation locally where practical; if hosted inference is used, propose a USD 20 total evaluation budget and enforce a run/token cap before starting. This is a proposed ceiling, not a current price quote or authorization to purchase. Track actual usage. No ongoing backend-hosting budget is assumed.

Dependencies: a supported local Python/Node environment, sufficient memory for bounded fixture workloads, a working local or configured model for the QueryProof comparison, and time for statistical validation. Provider/model choice and deployment destination are implementation-time choices; keep them configurable and record what was actually tested.

## 9. Main risks and responses

| Risk | Response and shipping consequence |
| --- | --- |
| SQL semantics become an unbounded research project | Keep the explicit subset and contract vocabulary small. Unsupported cases remain visible; add coverage after reliable evidence exists. |
| Contracts simply encode a preferred answer | Show contracts to users, test legitimate alternative query shapes, and use independent oracles and negative controls. Claims remain conditional on the contract. |
| AI proposals sound convincing but alter intent | Prevent silent contract edits; validate citations/numbers and execute proposals; grade population and grouped results as well as totals. |
| Synthetic cases reward fixture memorization | Split structural patterns, freeze evaluation manifests, include counterexamples, disclose synthetic scope, and retain failures. No claim of customer impact. |
| Statistical noise produces false release decisions | Predeclare comparisons/checkpoints, require practical-tolerance evidence to pass, validate the method, and expose inconclusive outcomes. |
| A recorded stop is mistaken for a real rollback | Observe router generation and subsequent version-tagged requests; exercise controller crashes and lease expiry. |
| Too much scope delays a polished result | Complete QueryProof first; cut connectors, extra dialects, public backends, and the second project before cutting correctness or evidence. |

The build is complete when the required project has a reproducible useful workflow, has passed its stated acceptance gates, has its documented source pushed and verified in its own GitHub repository, and has an accurate portfolio case study with accessible evidence. Two projects are complete only when both independently meet that standard. Blog research, scaffolding, and simulated success screens alone do not count.
