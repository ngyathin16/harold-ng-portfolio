# Harold Ng — Portfolio and supporting projects

Status: Interview draft. Agreed requirements are recorded below; project selection and the remaining content decisions are open. Proposed projects are not completed work.

Target portfolio launch: Monday, 16 November 2026 (Asia/Hong_Kong).

## Purpose

Build a professional, personal portfolio that helps Harold get hired. Building a professional reputation is the secondary goal.

Primary audience: recruiters, engineering hiring managers, and prospective teammates hiring AI engineers, software engineers, and developers. Also support opportunities that combine technical knowledge and communication, including solutions engineering. Solutions architecture is an interest, not a claim about Harold's current title or seniority.

Primary hiring market: Hong Kong, including suitable remote opportunities. Secondary market: Northern California, particularly Silicon Valley and nearby areas. Do not infer US work authorization or relocation commitments.

## Agreed direction

- Position Harold around AI engineering and the software that makes AI useful. Demonstrate communication through the work and its explanation.
- Avoid a long list of target job titles in the hero.
- Write in English, using plain, specific language. Avoid stiff, generic, obviously AI-written headlines.
- Use a light, warm-neutral background, dark text, one restrained accent, generous spacing, and strong typography.
- Keep motion subtle. Let work, writing, and personal details establish character.
- Make email the primary contact action and LinkedIn secondary.
- Author project content in Markdown where practical.
- Deliver a focused first release. Prioritize one complete new flagship project; add a second only if it contributes different evidence and fits the launch.
- Allow a paid domain. Prefer free hosting where suitable and usable demos without paid API access by default.

## Public identity and links

- Name: Harold Ng (supported by career materials; preferred public presentation remains to be confirmed).
- Current role: A.I. Engineer, Yau Lee Holdings Limited, Hong Kong; January 2026–present.
- Earlier experience: Data Analytics Intern, CooperVision, San Ramon; June–November 2024.
- Education: MS Data Science, UC Irvine (2024); BS Applied Mathematics, specialization in Computing, UCLA (2023).
- Primary contact: [haroldng2001@gmail.com](mailto:haroldng2001@gmail.com).
- Secondary contact: [LinkedIn](https://www.linkedin.com/in/harold-ng-986a5b252/).
- Code: [GitHub](https://github.com/ngyathin16).
- Preferred domain candidate: `harold.work`. Availability, registration price, renewal price, and final selection are not yet verified. No purchase is authorized by this document.

## Visitor experience — proposal

A visitor should quickly understand who Harold is, what he has built, his personal contribution, and how to contact him.

1. A concise introduction states his name, current professional identity, and location.
2. Selected work provides two or three strong, evidence-backed examples.
3. Project detail pages explain the problem, intended user, Harold's role, implementation decisions, observed results, and limitations.
4. A brief experience/about section supplies professional context and a small amount of personal detail.
5. Email remains easy to find; LinkedIn, GitHub, and an appropriate public résumé support further review.

Proposed information architecture: one main page plus individual case-study pages. No blog, CMS, login, booking flow, or contact-form service is required for the initial release. This architecture remains a user decision.

## Content evidence and attribution

Career facts come from primary career materials and the current interview. Public repository descriptions must be checked against actual code and the author's contribution. A README alone does not prove a result.

Candidate evidence:

| Work | Supported description | Limit on the claim |
| --- | --- | --- |
| Construction speech recognition | Whisper Large V3 fine-tuning with LoRA, synthetic text, and Azure TTS augmentation; character error rate fell from 9.00% to 4.00% | Always include the scope: 48 held-out domain utterances and 162 construction terms. Public assets and employer disclosure permission are not established. |
| BIM-AI desktop editor | LangGraph plan-to-apply workflow, FastAPI, Azure OpenAI, Blender/Bonsai, and guarded IFC mutations | Use CV-supported descriptions. Do not publish internal code or material on the strength of access to career documents. |
| Desktop BIM authoring platform | Co-developed software spanning Electron, React, TypeScript, WebGPU, and Rust/WASM | Preserve the co-developed attribution and identify Harold's contribution. |
| Microsoft support-transition analysis | Project involving a six-person analytical team and analysis of support cases | This was a project, not Microsoft employment. Do not imply an external client relationship or establish causality beyond the analysis. |
| [IFC-GPT v2](https://github.com/ngyathin16/ifc-gpt2.0) | Public code includes an agent graph, IFC generation, validation/repair, FastAPI endpoints, a frontend, and tests | Confirm contribution and shareable scope. Separate prototypes from employer deployments. Do not repeat building-code compliance, always-valid output, or unverified test/performance claims. |
| [QR Code Stylist](https://github.com/ngyathin16/qr-code-stylist) | Existing deployed interface provides a possible small product example | Generation and scanning have not been exercised in this review. Do not repeat the README's absolute scannability claim. |
| [TFT Q&A Bot](https://github.com/ngyathin16/TFT-QA-Bot) | Retrieval code and a deployed frontend provide an earlier AI project example | End-to-end functionality is unverified; backend health timed out during review. |

Use professional work at CV-level detail by default. Any public technical case study needs a clear contribution statement and appropriately shareable material. Do not include career-search records, private interview notes, compensation data, or internal employer assets.

New projects must be presented as new personal projects with honest dates and scope. Do not claim real customers, production use, business impact, test results, or evaluation scores before they exist. Harold should be able to run the project and explain its decisions; document the development process and assistance accurately.

## New flagship — candidate, not selected

Working description: bilingual support-resolution workbench.

Intended user: a support or solutions engineer turning a customer issue into an accurate response and a clear handoff.

Proposed journey:

1. Select an English or Traditional Chinese sample support ticket.
2. Inspect a small self-authored product knowledge base.
3. Produce a structured issue summary, an answer draft with supporting document references, and questions for missing information.
4. Review the proposal before writing a mock CRM update.
5. Inspect evaluation outcomes and the reasons the tool answers or declines to answer.

Proposed evidence: a defined evaluation set covering answerable, unanswerable, ambiguous, and adversarial cases; schema validation; integration failure handling; and an explanation suitable for a non-specialist stakeholder.

Use self-authored or appropriately licensed data. A default demo must run without payment and clearly identify any prerecorded outputs. Deterministic retrieval, rules, and recorded output must not be described as a live model call. Optional live model integration is a separate choice with explicit configuration and costs.

Exact scope, interface, stack, evaluation measures, and acceptance criteria depend on selecting this project. Do not start implementation on the basis of this candidate description.

## Optional second project — candidate, not selected

Working description: webhook delivery lab.

Intended user: an engineer explaining or debugging event delivery to another service.

Proposed journey: send a sample event, inspect delivery attempts, demonstrate duplicate handling and a downstream failure, then replay the event against a bundled mock endpoint.

Proposed evidence: real event handling, retry behavior, deduplication, searchable delivery history, and tests of observable outcomes. Clearly bound any durability or delivery guarantees to what the implementation actually supports.

Start only if the flagship is complete and the work will not jeopardize the portfolio launch. A second project is optional, not an acceptance condition for the first release.

## Development isolation

The user requested separate Git worktrees for the new projects. Once project choices are settled, initialize appropriate repository history and create a dedicated branch and worktree per active project. Each project needs its own runnable entry point, README, relevant tests, and case-study evidence. Avoid concurrent writes to shared files.

Keep project implementation and portfolio planning distinguishable. Do not describe merely creating a worktree, scaffolding an application, or writing a README as completing a project.

## Proposed launch acceptance criteria

- No placeholder biography, fabricated outcome, unsupported authorship, or broken contact link.
- Email action opens a compose window for the exact supplied address; LinkedIn opens the verified profile.
- Selected work clearly distinguishes professional contributions, collaborative work, and personal projects.
- Every published project offers usable evidence: source, a functioning demo, or an appropriately labeled walkthrough.
- Pages work on mobile and desktop, with keyboard access, visible focus, readable contrast, semantic structure, and reduced-motion support.
- Project content can be updated in Markdown using documented instructions.
- Page titles, descriptions, social previews, and a working error page are provided.
- The launch build and relevant tests pass; the main visitor journeys are checked in a browser.
- New project outcomes are verified against the running implementation before portfolio claims are written.
- A chosen domain, if purchased, is connected and checked over HTTPS before its URL is shared.

These criteria are proposed for confirmation in the remaining interview.

## Open decisions

1. Select the flagship concept and decide whether the optional second concept is useful.
2. Choose which existing work deserves a detailed public case study and establish shareable evidence.
3. Settle information architecture and the initial project mix.
4. Settle the name/role introduction, personal details, and portrait preference.
5. Confirm public résumé inclusion and prepare a public-safe document if needed.
6. Set concrete project acceptance criteria and a realistic delivery sequence ending 16 November.
7. Select domain/hosting after checking current availability and recurring costs; keep purchasing and publishing separate from local preparation.
8. Confirm shared understanding and finalize the PRD before implementing dependent decisions.

## Private planning sources

These paths are for local provenance, not public site content. Do not copy the career-ops directory or this source list into the deployed site.

- `C:/Users/Harold NG/Documents/Admin/career ops/career-ops/cv.md`
- `C:/Users/Harold NG/Documents/Admin/career ops/career-ops/modes/_profile.md`
- `C:/Users/Harold NG/Documents/Admin/career ops/career-ops/config/profile.yml`
- `C:/Users/Harold NG/Documents/Admin/career ops/career-ops/modes/_custom.md`
- `C:/Users/Harold NG/Documents/Admin/career ops/career-ops/voice-dna.md`
- [GitHub profile](https://github.com/ngyathin16).
- [IFC-GPT v2](https://github.com/ngyathin16/ifc-gpt2.0), including [graph](https://github.com/ngyathin16/ifc-gpt2.0/blob/main/agent/graph.py), [export behavior](https://github.com/ngyathin16/ifc-gpt2.0/blob/main/agent/nodes/export.py), and [IDS specification](https://github.com/ngyathin16/ifc-gpt2.0/blob/main/validation/ids/hk_code.ids).
- [Earlier IFC-GPT](https://github.com/ngyathin16/IFC-GPT), [TFT Q&A Bot](https://github.com/ngyathin16/TFT-QA-Bot), and [QR Code Stylist](https://github.com/ngyathin16/qr-code-stylist).
- Portfolio requirements interview, 11 November 2026.
