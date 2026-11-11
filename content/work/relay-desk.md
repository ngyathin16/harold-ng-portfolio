---
title: Relay Desk
slug: relay-desk
summary: A bilingual support workbench that keeps the source, the reply, and the human decision together.
status: Local working prototype
period: November 2026
role: Personal project, developed with AI assistance
technologies: [JavaScript, Node.js, SQLite, Ollama]
---

## The problem

A plausible support reply can still be wrong. Before sending one, a support engineer needs to see its evidence, spot missing context, and decide whether it is ready for a customer. The handoff also needs to survive a failed integration without creating duplicate updates.

## The project

Relay Desk is a local workbench for Harbour, a fictional product with eight self-authored English and Traditional Chinese knowledge articles. A ticket becomes a draft with supporting sources or a visible request for more information. The operator can inspect the article, edit the response, and explicitly approve a local mock CRM handoff.

![Relay Desk showing a ticket, supporting article, and reviewable reply](../../projects/support-workbench/docs/screenshots/desktop.png)

## Decisions

- **A free, inspectable baseline.** Phrase retrieval returns source excerpts without calling a model. The interface says so. A real configured model can draft a response from those sources, but it does not replace the review step.
- **Clear state changes.** Editing the response revokes approval. Unsupported and blocked drafts cannot be delivered. A successful handoff is unique per draft; a failed attempt can be retried.
- **Simple persistence.** SQLite stores generated drafts, delivery attempts, and successful replies. Edits remain in the active editor until successful delivery; reopening an undelivered draft restores its original text.
- **One evaluator.** The browser report and command-line report use the same analyzer and fixed expectations. Failures are visible, and the CLI returns a failing exit status.

## Evidence and its scope

The fixed development set contains 36 synthetic cases across both languages. It checks the selected outcome and exact source IDs. After a punctuation-handling fix, all 36 expectations matched without changing the fixtures. This is a regression result, not held-out accuracy or an assessment of generated answer quality.

A local Qwen 3.5 9B request produced a structured, source-linked invitation reply. That establishes that the optional provider path ran successfully; one example is not a model-quality benchmark.

Browser checks exercised approval, editing, source navigation, a failed delivery and retry, history, English/Traditional Chinese content, and the evaluation view. Layouts were checked at 360, 768, and 1440 pixels wide. The project's delivery record contains the final automated-test results.

![The running application showing its fixed evaluation results](../../projects/support-workbench/docs/screenshots/evaluation.png)

## Limits

This is a single-user local demonstration. Its CRM is a real local persistence workflow, not an external customer integration. The keyword baseline can miss paraphrases or select incomplete evidence. Source-ID validation does not prove that every generated sentence is correct, and attack detection is intentionally limited. There are no claimed customer deployments or business savings.

## Run and inspect

See the [project README](../../projects/support-workbench/README.md) for startup, evaluation, optional model configuration, and deployment limits. The implementation and fictional fixtures were developed with AI assistance.
