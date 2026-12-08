# AI engineering project opportunities

Research date: 2026-11-16. Scope: official OpenAI and Anthropic engineering/research articles published on or before that date. This is research for a PRD, not an implementation plan or evidence of customer demand.

Selection and final scope: [QueryProof and ReleaseGuard PRD](../PROJECTS-PRD.md). The PRD takes precedence over candidate scopes and estimates in these research notes.

## Recommendation

Build **QueryProof**, a visual review workbench for analytical SQL. Its central job is to help an analyst explain why a plausible metric is wrong, inspect the underlying evidence, and verify a proposed correction before sharing the result. A working query that duplicates revenue through a join is a stronger portfolio demonstration than another natural-language database chatbot.

The second candidate is **DocTrace**, a code-to-documentation drift review tool. QueryProof offers the clearest nontechnical demonstration and the strongest separation from the existing Relay Desk support/retrieval project and IFC-GPT work. These names are provisional; availability was not checked.

The articles establish that the problems occur inside the authors' organizations. The product concepts, target customers, scopes, demos, and acceptance criteria below are proposals inferred from those problems. They are not products recommended or validated by OpenAI or Anthropic.

## Primary-source evidence

| Source | Publication date | Directly supported observation | Product implication, inferred |
| --- | --- | --- | --- |
| OpenAI, [Inside OpenAI's in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/) | 2026-01-29 | Similar-looking tables can have different populations. Many-to-many joins, filtering mistakes, and null handling can silently invalidate analytical results. Schema information alone is insufficient; expert annotations and transformation code provide meaning. | A review workflow should inspect table grain and metric assumptions, not just SQL syntax. |
| Same OpenAI article, sections “Moving fast without breaking trust” and “Agent security” | 2026-01-29 | OpenAI evaluates generated queries against manually authored reference SQL and resulting data. Its tool preserves existing user permissions and lets users inspect results and analysis assumptions. | Judge query behavior on known datasets, preserve evidence, and distinguish an observed check result from a claim of overall correctness. |
| Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | 2026-01-09 | A transcript claiming success differs from the actual resulting environment state. The article reports an evaluation incorrectly penalizing a rounded numeric answer and failures caused by ambiguous task definitions. Shared state between trials can also distort results. | QueryProof needs explicit metric contracts and result comparison with declared numeric tolerances. A judge's confident explanation or exact SQL-text match is insufficient. |
| OpenAI, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) | 2026-02-11 | Its large instruction document accumulated stale guidance. The team adopted structured repository documentation, mechanical checks, and a recurring agent that finds documentation inconsistent with code and proposes corrections. | There is a concrete review workflow around finding and proving documentation drift. A small product should support one kind of verifiable claim well. |
| Anthropic, [Writing effective tools for agents — with agents](https://www.anthropic.com/research/writing-tools-for-agents) | 2025-09-11 | Anthropic reports that replacing cryptic identifiers with interpretable labels reduced retrieval hallucinations. It also describes overly large tool responses and unclear validation errors as problems, recommending bounded responses and actionable error information. | Give the model bounded evidence records with stable references and readable table/column/grain labels. Preserve truncation and tool-error states explicitly so incomplete evidence cannot become a clean review. |

The date and content of each article were inspected on its primary page. Anthropic's engineering URLs currently redirect to the research URLs cited here. None of the sources demonstrates willingness to pay for these proposed products, broad market prevalence, or that existing products leave these needs unmet.

## Candidate 1: QueryProof — review a metric before it leaves the analyst's desk

### User and problem

Proposed initial user: an analytics engineer or product analyst at a small SaaS company. Proposed buyer: the data lead responsible for consistent weekly reporting. The concrete trigger is a reviewer receiving a SQL query and an unexpectedly strong result, such as a jump in revenue, retention, or paid accounts.

The user needs to answer: “Which assumptions does this result depend on, and what evidence makes me trust it?” A syntactically valid query or attractive chart does not answer that question. This is a product hypothesis grounded in the analytical errors reported by [OpenAI](https://openai.com/index/inside-our-in-house-data-agent/).

### Proposed workflow

1. Open a seeded analytics workspace or import a small local dataset with explicit table descriptions. Paste a query and a short metric definition.
2. Review a compact metric contract: entity grain, time window, allowed population, join keys, and null policy. An LLM can propose this contract, but inferred assumptions remain visibly unconfirmed until the analyst resolves them.
3. Run inspection. The tool renders the join graph and compares row counts, unique-key counts, unmatched rows, and aggregates before and after supported joins.
4. Select a finding to inspect concrete rows and the SQL that produced the evidence. Findings distinguish demonstrated contract violations, suspicious behavior, and checks the tool could not complete.
5. Compare the original query with a manually edited or AI-suggested correction. Re-run the checks against the same dataset snapshot.
6. Export a review artifact containing query versions, confirmed assumptions, findings, observed result changes, data fingerprint, and unresolved checks.

The workbench remains useful without a model. The AI contribution is translating metric intent into reviewable assumptions and explaining evidence with references. The hard engineering is the query analysis, controlled execution, evidence provenance, and trustworthy comparison.

### Solo-buildable boundary

Start with one SQL dialect, a bundled local analytics dataset, and one query family: SELECT-based aggregate reports with explicit joins. Use a maintained parser rather than attempting SQL parsing with regular expressions.

Proposed fixed v1 SQL subset for the PRD:

- One SELECT statement in the selected local engine's dialect; the proposed initial choice is DuckDB SQL, subject to engine-containment verification.
- One base table and at most two explicit INNER or LEFT joins. Join predicates contain equality comparisons between qualified columns; aliases and compound keys are allowed.
- WHERE clauses use AND-conjoined comparisons, IN with literals, and IS NULL / IS NOT NULL. Time scope uses explicit literal bounds against declared date or timestamp columns.
- Projections support grouping columns, COUNT, COUNT DISTINCT, SUM, AVG, MIN, MAX, and simple arithmetic for ratios. Permit only specifically implemented NULLIF, COALESCE, and numeric casts needed for the supported metric examples.
- GROUP BY, ORDER BY, and a bounded LIMIT are supported. The inspection must count the complete bounded fixture data before output-display truncation.
- CTEs, nested/correlated subqueries, window functions, UNION and other set operations, recursive queries, HAVING, non-equality joins, user-defined functions, external reads, writes, DDL, and multiple statements are unsupported in v1. The parser's accepted AST-node allowlist is authoritative; unsupported input produces a precise unverified state before execution.

This is a proposed product boundary, not a claim that the selected engine inherently enforces it.

The first useful version covers three failure families:

- **Join multiplication:** an aggregate at order grain is duplicated by joining to multiple related records.
- **Population/scope errors:** omitted required filters admit excluded records, or unmatched joins and extra filters reduce the intended population, relative to the confirmed contract.
- **Null and denominator errors:** missing values or the choice of denominator changes a rate relative to the contract.

The curated dataset should include orders, line items, refunds, and customer cohorts. It supplies enough structure for a convincing demonstration without production credentials. Exclude arbitrary warehouse connectors, general text-to-SQL, automated metric discovery, cross-dialect support, and autonomous fixes from the initial release.

### Standout demonstration

An analyst opens a convincing “revenue increased 38%” report. QueryProof marks a join as multiplying order-level revenue, highlights the exact duplicated orders, and shows how the aggregate changes when each order is counted once. The reviewer then tries a tempting DISTINCT-based fix that fails on equal-valued legitimate orders, and the reconciliation checks expose that error too.

Finally, the reviewer switches the metric to net revenue; the tool asks for the refund policy because the earlier contract does not establish it. This demonstrates a meaningful limit instead of inventing a definition.

The 38% value is an illustrative demo specification, not a measured result. Choose final numbers only after generating the fixture and independently calculating both outputs.

### Meaningful evaluation

- Build a versioned fixture suite with independently authored expected results, including correct queries, faulty queries, and legitimate joins that increase row counts. Keep a held-out set separate from demo examples.
- Report detection precision and recall separately for each supported failure family, plus the false-alarm rate on valid queries. Do not combine unsupported cases into a reassuring pass rate.
- Include counterexamples: equal-valued orders, empty groups, duplicate source records, null join keys, and a deliberately many-to-many metric. These distinguish semantic reasoning from simplistic row-count alarms.
- Test proposed fixes by comparing actual result tables to reference results. Equivalent SQL text should not be required.
- Declare units, decimal behavior, row ordering rules, and per-metric numeric tolerances before comparison. Include a numerically equivalent rounded result and a materially wrong result that differs only slightly, so an overly permissive tolerance cannot hide the latter. This directly addresses the numeric-grading failure reported in Anthropic's [evaluation article](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).
- Repeat model-assisted contract extraction and explanation on the same held-out cases; count invented assumptions and evidence references that do not resolve to a recorded check.
- Demonstrate cancellation, query timeout, result truncation, schema changes, and unavailable model service. An incomplete inspection must remain incomplete in the exported review.

The evidence-tool interface is part of evaluation too: simulate a truncated witness page and an invalid tool argument, then verify the assistant preserves incomplete status or requests the correct bounded follow-up. It must not summarize those responses as absence of a problem. This is the proposed QueryProof-specific application of the tool-response problems documented by [Anthropic](https://www.anthropic.com/research/writing-tools-for-agents).

Proposed release conditions: every bundled demonstration has independently verified expected data; all stated deterministic checks pass their fixture suite; every visible finding links to reproducible evidence; unsupported SQL and interrupted checks cannot produce a “verified” result. Report empirical model quality after measurement rather than inventing an accuracy target.

### Risks and design decisions

SQL semantics are broad, and business correctness cannot be inferred from data alone. A successful check means the stated invariant held on the inspected snapshot; it is not proof that the business question was answered correctly. Keep that distinction explicit in the status model.

Sampling can hide rare duplicates. The demo should use complete bounded datasets; future sampled inspections must disclose their coverage. Data can change between comparisons, so both query versions need the same immutable snapshot or equivalent consistency boundary.

SQL execution requires real containment. Restrict the supported statement and function surface, use resource limits, and exclude network/filesystem access and external extensions in the execution environment. Do not equate an initial SELECT token with read-only behavior. These are implementation requirements to validate when choosing the engine, not claims about a selected library.

The largest product risk is whether analysts will maintain the metric contracts. Validate that with three short workflow interviews and one observed query review before expanding beyond the seeded workspace. Existing SQL linters, semantic layers, and data-observability products need a separate competitor review.

## Candidate 2: DocTrace — find a documented API claim that a code change invalidates

### User and problem

Proposed initial user: the engineer maintaining an SDK or a small public API. Proposed buyer: an engineering or developer-experience lead. The trigger is a pull request that changes API behavior while the handwritten setup guide or endpoint explanation still describes the old behavior.

The user needs a small, justified review queue: “These three documented claims are affected by this change; here is the evidence and a proposed patch.” OpenAI explicitly describes documentation freshness as an engineering problem and reports maintaining a recurring correction workflow in its [harness engineering article](https://openai.com/index/harness-engineering/).

### Proposed workflow and narrow scope

Import two repository revisions into a seeded local demonstration. Extract one supported contract surface, such as checked-in OpenAPI documents, and compare route existence, required parameters, parameter types, and response fields. Link relevant Markdown passages to contract elements, then present code/spec changes beside the affected prose.

An optional model proposes passage-to-contract mappings and replacement wording. A deterministic check validates explicit references and schema facts. The reviewer accepts, edits, dismisses, or defers each finding, then downloads a patch and a report. Previously dismissed findings remain tied to the exact claim and revisions, so a later change can reopen them appropriately.

Initial exclusions: arbitrary behavioral proof, automatic repository execution, every programming language, documentation rewriting across an entire codebase, and automatically posting or merging pull requests. Using checked-in specifications lowers solo implementation risk, but the product must explicitly say it verifies consistency with that specification rather than runtime behavior.

### Standout demonstration

A pull request renames a pagination field, changes an optional parameter to required, and removes one endpoint. DocTrace navigates from each semantic change to the exact guide sentence or example affected, proposes a minimal patch, and reruns the checks on the patched documentation. It also shows an unrelated refactor that produces no warning and a genuinely ambiguous passage it leaves for review.

### Meaningful evaluation

Create independently labeled revision pairs containing stale and correct documentation. Measure finding precision, recall over the supported contract changes, and false positives on harmless edits. Hold out repositories or change patterns from prompt development. Measure accepted patch correctness separately from finding correctness; a correctly located issue can still receive an incorrect rewrite.

Use a few manually annotated real open-source revision pairs if their licenses and history permit this, alongside synthetic fixtures for rare edge cases. Every accepted finding must identify both the changed contract element and the affected passage. Generated patch validation should catch dangling references and contradictory examples.

### Risks and portfolio value

Many documentation tools already detect broken links or generate API references. This project's proposed distinction is reviewing specific handwritten claims against semantic contract changes, with evidence and minimal patches. Whether that distinction is commercially useful remains unvalidated.

The technical risk is overclaiming language understanding: free prose may be ambiguous, implied, or intentionally high-level. Keep uncertainty visible and require evidence for definite claims. The project demonstrates parsing, dependency tracking, version comparison, review UX, patch generation, and evaluation, but its visual payoff is less immediate than QueryProof's incorrect-metric demonstration.

## Decision comparison

| Criterion | QueryProof | DocTrace |
| --- | --- | --- |
| Concrete job | Review and reconcile an analytical result | Review documentation affected by an API change |
| Strongest source | OpenAI's actual data-agent failure modes | OpenAI's actual documentation-maintenance workflow |
| Standout visual | Join graph, duplicated rows, metric comparison | Contract diff, affected passage, validated patch |
| Hard engineering core | SQL analysis, bounded execution, data provenance | Semantic diffs, claim mapping, patch validation |
| Critical limit | Requires explicit business meaning; cannot prove all SQL correct | Specification consistency is narrower than runtime truth |
| Separation from Relay Desk | High: data correctness and analyst review | High: repository change review |
| Suggested choice | Flagship candidate | Optional alternative, not a simultaneous second build |

## Findings not promoted into projects

Anthropic's [Introducing Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval), published 2024-09-19, explains that splitting documents into chunks can remove information needed for retrieval. That is a useful real problem, but another retrieval inspector or support assistant would overlap too closely with Relay Desk. A generic agent-evaluation dashboard was also rejected because it provides a weaker distinct user workflow than either shortlisted project.

The next PRD should select one candidate, define its supported domain and failure states, specify the complete two-minute demo, and reserve the acceptance criteria above before feature expansion. No application code was changed for this research.
