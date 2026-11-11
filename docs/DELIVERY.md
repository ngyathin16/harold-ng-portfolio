# Delivery status

Updated: 11 November 2026 (Hong Kong).

## Complete

- Requirements interview and implementation-ready [PRD](PRD.md).
- Confirmed IFC-GPT v2 ownership from Harold's direct statement.
- Public résumé content in [Markdown](../content/resume.md), based on the primary career CV.
- [Public résumé PDF](../public/resume.pdf): generated as a single-page PDF with email and LinkedIn links.
- Git repository initialized; dedicated `project/support-workbench` branch and `.worktrees/support-workbench` worktree created.
- [Relay Desk](../projects/support-workbench/README.md): working bilingual support workbench with source evidence, explicit approval, persistent mock CRM history, failure/retry, evaluation, and optional live AI.
- Verification: 9 automated behavior tests and 36 fixed development cases passed; desktop/mobile browser workflows passed without page exceptions. Two real local Ollama requests successfully produced source-linked replies, including one through the browser. See the [verification record](../projects/support-workbench/docs/VERIFICATION.md) for scope and limits.
- Portfolio case-study content in [Relay Desk](../content/work/relay-desk.md) and [IFC-GPT](../content/work/ifc-gpt.md). IFC outcome claims remain limited to the reviewed evidence.

## Remaining for portfolio launch

- Portfolio website implementation, case-study integration, and production-build checks.
- Final IFC project screenshot/walkthrough and verification of published outcome claims.
- Domain selection/purchase, hosting setup, and public deployment.

Webhook Delivery Lab remains optional and has not been built. Relay Desk is the selected first project.

## Run Relay Desk

From the repository root, run `cd projects/support-workbench`, then `npm.cmd start`. Open `http://127.0.0.1:3210`. No package installation or credential is required for the default mode. The project README documents optional local AI configuration.

This machine's ignored project `.env` is configured for its existing local Ollama `qwen3.5:9b` model. The default selected UI mode remains extractive; live AI is available when selected. No global model settings were changed.

The 36-case result is a development regression check, not a real-world AI accuracy measurement. Public deployment and domain purchasing have not happened.
