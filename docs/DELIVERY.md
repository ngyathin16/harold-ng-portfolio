# Delivery status

Updated: 11 November 2026 (Hong Kong).

GitHub delivery update, 16 November 2026: published the completed [Relay Desk](https://github.com/ngyathin16/relay-desk) and [Astro portfolio](https://github.com/ngyathin16/harold-ng-portfolio) as separate public repositories with standalone documentation and verified source, following Harold's visibility choice. Remote commits, rendered READMEs, and unauthenticated public access were checked. Continue development in their standalone checkouts; the older embedded-worktree instructions describe the original build. See [GitHub delivery](GITHUB-PROJECTS.md) for source locations, commit IDs, verification, and ongoing-update requirements. Public website deployment remains outstanding.

## Complete

- Requirements interview and implementation-ready [PRD](PRD.md).
- Confirmed IFC-GPT v2 ownership from Harold's direct statement.
- Public résumé content in [Markdown](../content/resume.md), based on the primary career CV.
- [Public résumé PDF](../public/resume.pdf): generated as a single-page PDF with email and LinkedIn links.
- Git repository initialized; dedicated `project/support-workbench` branch and `.worktrees/support-workbench` worktree created.
- [Relay Desk](../projects/support-workbench/README.md): working bilingual support workbench with source evidence, explicit approval, persistent mock CRM history, failure/retry, evaluation, and optional live AI.
- Verification: 9 automated behavior tests and 36 fixed development cases passed; desktop/mobile browser workflows passed without page exceptions. Two real local Ollama requests successfully produced source-linked replies, including one through the browser. See the [verification record](../projects/support-workbench/docs/VERIFICATION.md) for scope and limits.
- Portfolio case-study content in [Relay Desk](../content/work/relay-desk.md) and [IFC-GPT](../content/work/ifc-gpt.md). IFC outcome claims remain limited to the reviewed evidence.
- Astro static portfolio: homepage, two Markdown case studies, responsive layouts, contact links, downloadable résumé, useful 404, sitemap, robots, canonical/social metadata, and self-hosted licensed fonts. The site ships no browser JavaScript.
- IFC evidence: actual production-viewer screenshots of a synthetic fixture and 99 passing selected Python tests. The fixture fails one included property specification; the case study explicitly records this and the untested live-model paths. See [IFC verification](IFC-VERIFICATION.md).
- Public Relay Desk source archive, produced from an explicit allowlist. A fresh extraction starts without credentials and passes 9 behavior tests and 36 exact status/citation checks.
- Production build/type checking: zero errors, warnings, or hints. Browser checks pass on all four pages at 360, 768, and 1440 pixels, with 29 local links/anchors, working downloads, visible keyboard focus, no overflow, no page/console errors, and zero automated WCAG findings.
- Five local mobile Lighthouse runs: performance 99–100 (median 100), accessibility 100 each. These use simulated mobile throttling on a local production preview, not the future public host. Details and limits are in [portfolio verification](VERIFICATION.md).
- A separate release configuration check confirmed that `SITE_URL` updates canonical/social URLs, the three-route sitemap, and robots; local builds remain unindexed. Cloudflare Pages build/upload steps are documented in [deployment](DEPLOYMENT.md).

## Remaining for portfolio launch

- Domain selection/purchase, hosting setup, and public deployment.
- Final HTTPS, DNS, redirects, public-host performance, and deployed contact/download checks after a hosting destination is available. No domain or hosting account has been selected in this repository; no purchase or deployment has occurred.

Webhook Delivery Lab remains optional and has not been built. Relay Desk is the selected first project.

## Run the portfolio

From the repository root, run `npm ci`, then `npm run dev`; open `http://localhost:4321`. Build with `npm run build`, serve the artifact with `npm run preview`, then run `npm test` and `npm run audit`. See [README](../README.md) for Markdown editing and generated-asset instructions.

## Run Relay Desk

From the repository root, run `cd projects/support-workbench`, then `npm.cmd start`. Open `http://127.0.0.1:3210`. No package installation or credential is required for the default mode. The project README documents optional local AI configuration.

This machine's ignored project `.env` is configured for its existing local Ollama `qwen3.5:9b` model. The default selected UI mode remains extractive; live AI is available when selected. No global model settings were changed.

The 36-case result is a development regression check, not a real-world AI accuracy measurement. Public deployment and domain purchasing have not happened.
