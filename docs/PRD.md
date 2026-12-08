# Harold Ng — Portfolio and supporting projects

Status: Implementation brief. Product direction confirmed through the requirements interview on 11 November 2026. Harold delegated the remaining introduction and editorial choices. Implementation status is recorded separately in `docs/DELIVERY.md`; requirements below are not claims of completed work.

Target portfolio launch: Monday, 16 November 2026 (Asia/Hong_Kong).

Deployment planning update, 16 November 2026: the [website deployment PRD](DEPLOYMENT-PRD.md) specifies free Workers Static Assets hosting and Harold's confirmed HK$200 annual custom-domain budget including renewal. It supersedes the earlier Pages-first hosting recommendation below. Domain selection, purchase, account setup, and live launch remain implementation work.

Follow-on project planning, 16 November 2026: see the [QueryProof and ReleaseGuard PRD](PROJECTS-PRD.md) for the researched next projects, their acceptance gates, and portfolio integration. That document replaces the unstarted Webhook Delivery Lab proposal below; it does not claim either new project has been built.

GitHub delivery requirement, added 16 November 2026: every assistant-built project, including the existing portfolio and Relay Desk, must have its own documented GitHub repository. Commit and push verified changes during subsequent authorized work, verify the remote result, and keep portfolio links/evidence synchronized. Separate standalone repositories supersede the embedded-project development arrangement below once published. Preserve private planning history locally and publish clean project exports. See the [GitHub delivery record](GITHUB-PROJECTS.md) and the follow-on PRD’s GitHub requirements for ownership, authentication, documentation, and completion criteria.

Visibility selected by Harold on 16 November 2026: **public** for `ngyathin16/relay-desk` and `ngyathin16/harold-ng-portfolio`.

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

- Name: Harold Ng.
- Current role: A.I. Engineer, Yau Lee Holdings Limited, Hong Kong; January 2026–present.
- Earlier experience: Data Analytics Intern, CooperVision, San Ramon; June–November 2024.
- Education: MS Data Science, UC Irvine (2024); BS Applied Mathematics, specialization in Computing, UCLA (2023).
- Primary contact: [haroldng2001@gmail.com](mailto:haroldng2001@gmail.com).
- Secondary contact: [LinkedIn](https://www.linkedin.com/in/harold-ng-986a5b252/).
- Code: [GitHub](https://github.com/ngyathin16).
- Preferred domain candidate: `harold.work`; alternatives if unavailable: `haroldng.dev` or `haroldng.work`. Availability, registration price, renewal price, and final selection need checking at purchase time.

## Visitor experience

A visitor should quickly understand who Harold is, what he has built, his personal contribution, and how to contact him.

1. A concise introduction states his name, current professional identity, and location.
2. Selected work provides two or three strong, evidence-backed examples.
3. Project detail pages explain the problem, intended user, Harold's role, implementation decisions, observed results, and limitations.
4. A brief experience/about section supplies professional context and a small amount of personal detail.
5. Email remains easy to find; LinkedIn, GitHub, and an appropriate public résumé support further review.

Information architecture: one main page plus individual case-study pages. Initial routes: `/`, `/work/ifc-gpt/`, `/work/relay-desk/`, `/resume.pdf`, and a useful 404 page. The first release excludes a blog, CMS, login, booking flow, and contact-form service.

The homepage opens with **Harold Ng** and **AI engineer based in Hong Kong**. Supporting copy: “I work on AI tools and desktop software at Yau Lee. Before that, I studied data science at UC Irvine and worked in analytics at CooperVision.” Use two short sentences if space requires; keep the voice direct. The primary action is “Email me”; LinkedIn, GitHub, and “Download résumé” are supporting links.

The initial selected-work pair is IFC-GPT v2 and Relay Desk. Add a third only when it offers distinct, verified evidence. Professional experience is a short separate section, preserving collaborative attribution. Use the Hong Kong/California professional and education connection for the personal section. Omit a portrait and hobbies from version one because neither asset nor personal detail was supplied; do not invent personality.

Each case study begins with a concise problem, a visible artifact, Harold's contribution, and the result's scope. Follow with decisions and tradeoffs, a small architecture diagram where useful, evidence, limitations, and links. Keep implementation jargon out of summaries; put technical detail where an interested engineer can find it. Use real screenshots rather than invented product imagery.

## Content evidence and attribution

Career facts come from primary career materials and the current interview. Public repository descriptions must be checked against actual code and the author's contribution. A README alone does not prove a result.

Candidate evidence:

| Work | Supported description | Limit on the claim |
| --- | --- | --- |
| Construction speech recognition | Whisper Large V3 fine-tuning with LoRA, synthetic text, and Azure TTS augmentation; character error rate fell from 9.00% to 4.00% | Always include the scope: 48 held-out domain utterances and 162 construction terms. Public assets and employer disclosure permission are not established. |
| BIM-AI desktop editor | LangGraph plan-to-apply workflow, FastAPI, Azure OpenAI, Blender/Bonsai, and guarded IFC mutations | Use CV-supported descriptions. Do not publish internal code or material on the strength of access to career documents. |
| Desktop BIM authoring platform | Co-developed software spanning Electron, React, TypeScript, WebGPU, and Rust/WASM | Preserve the co-developed attribution and identify Harold's contribution. |
| Microsoft support-transition analysis | Project involving a six-person analytical team and analysis of support cases | This was a project, not Microsoft employment. Do not imply an external client relationship or establish causality beyond the analysis. |
| [IFC-GPT v2](https://github.com/ngyathin16/ifc-gpt2.0) | Public code includes an agent graph, IFC generation, validation/repair, FastAPI endpoints, a frontend, and tests. Harold confirmed ownership of its code and visual material on 11 November. | Separate the repository prototype from employer deployments. Do not repeat building-code compliance, always-valid output, or unverified test/performance claims. |
| [QR Code Stylist](https://github.com/ngyathin16/qr-code-stylist) | Existing deployed interface provides a possible small product example | Generation and scanning have not been exercised in this review. Do not repeat the README's absolute scannability claim. |
| [TFT Q&A Bot](https://github.com/ngyathin16/TFT-QA-Bot) | Retrieval code and a deployed frontend provide an earlier AI project example | End-to-end functionality is unverified; backend health timed out during review. |

Use professional work at CV-level detail by default. Any public technical case study needs a clear contribution statement and appropriately shareable material. Do not include career-search records, private interview notes, compensation data, or internal employer assets.

New projects must be presented as new personal projects with honest dates and scope. Do not claim real customers, production use, business impact, test results, or evaluation scores before they exist. Harold should be able to run the project and explain its decisions; document the development process and assistance accurately.

## New flagship — Relay Desk

Selected project: bilingual support-resolution workbench, working name Relay Desk.

Intended user: a support or solutions engineer turning a customer issue into an accurate response and a clear handoff.

Required journey:

1. Select an English or Traditional Chinese sample support ticket.
2. Inspect a small self-authored product knowledge base.
3. Produce a structured issue summary, an answer draft with supporting document references, and questions for missing information.
4. Review the proposal before writing a mock CRM update.
5. Inspect evaluation outcomes and the reasons the tool answers or declines to answer.

Required evidence: a fixed evaluation set covering answerable, unanswerable, ambiguous, and adversarial cases; request and response validation; integration failure handling; and an explanation suitable for a non-specialist stakeholder.

Use self-authored or appropriately licensed data. A default demo must run without payment and clearly identify any prerecorded outputs. Deterministic retrieval, rules, and recorded output must not be described as a live model call. Optional live model integration is a separate choice with explicit configuration and costs.

Implementation choices: Node.js 24, native HTTP and SQLite, plain browser HTML/CSS/JavaScript. Keep the default runtime dependency-free. Persist drafts, delivery attempts, and successful mock handoffs. Bind the demo to localhost. The interface includes workbench, knowledge, and evaluation views. Use the fictional product Harbour and self-authored English/Traditional Chinese documentation; no employer data is involved.

The free baseline uses bilingual phrase retrieval and source excerpts. It is useful for inspecting the workflow and testing integrations; it is not an LLM and does not demonstrate live-model answer quality. Optional live mode uses a configured OpenAI-compatible endpoint, including the existing local Ollama service. Keys stay server-side. Never silently replace a failed model call with a result labeled as live AI.

Flagship acceptance:

1. A fresh checkout runs locally with documented commands and no API credential.
2. English and Traditional Chinese examples produce a structured summary, reply, source references, and follow-up questions where appropriate.
3. Unknown or ambiguous queries produce a visible no-answer or needs-information outcome. Document the limits of keyword retrieval and instruction-attack handling.
4. The user can inspect sources, edit the reply, explicitly approve it, and deliver to the local mock CRM. Delivery requires approval and an eligible draft.
5. A simulated failure is visible, retry works, and repeating a successful handoff does not duplicate it. History survives process restart.
6. At least 24 fixed cases exercise both languages and the failure states. Report exact case/status/citation checks, denominator, and failed cases. Do not present fixture accuracy as real-world or live-model accuracy.
7. Invalid requests, unsupported provider output, and upstream errors fail visibly and safely. A provider timeout is bounded.
8. Keyboard and mobile flows work; no console errors or nonfunctional controls on the main path.
9. README, architecture, evaluation command, known limitations, and portfolio-ready screenshots accompany the code.

Deployment boundary: this first version is a local single-user demonstration with a mock CRM. The portfolio may link source and a recorded walkthrough. Hosting the app publicly requires a separate decision about access, data retention, abuse controls, and backend hosting; static portfolio hosting does not run this Node/SQLite service.

## Optional second project — Webhook Delivery Lab

Working description: webhook delivery lab.

Intended user: an engineer explaining or debugging event delivery to another service.

Proposed journey: send a sample event, inspect delivery attempts, demonstrate duplicate handling and a downstream failure, then replay the event against a bundled mock endpoint.

Proposed evidence: real event handling, retry behavior, deduplication, searchable delivery history, and tests of observable outcomes. Clearly bound any durability or delivery guarantees to what the implementation actually supports.

Start only after the flagship and portfolio meet their launch criteria, and only if this adds evidence beyond Relay Desk's handoff flow. A second project is optional, not an acceptance condition for the first release. Until built and verified, it must not appear among completed work.

## Development isolation

The user requested separate Git worktrees for the new projects. Relay Desk is developed on `project/support-workbench` in `.worktrees/support-workbench`, with its standalone application under `projects/support-workbench`. Merge verified project code into `main`; retain the dedicated worktree for further development. Any second project receives its own branch/worktree. Each project needs its own runnable entry point, README, relevant tests, and case-study evidence. Avoid concurrent writes to shared files.

Keep project implementation and portfolio planning distinguishable. Do not describe merely creating a worktree, scaffolding an application, or writing a README as completing a project.

## Portfolio implementation

Use Astro with static output and Markdown content collections for case studies. Use regular CSS and minimal browser JavaScript. Keep portfolio content independent of the project application's server. Astro supports schema-backed Markdown collections; Cloudflare documents static Astro deployment. See [Astro content collections](https://docs.astro.build/en/guides/content-collections/) and [Cloudflare's Astro guide](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/).

Case-study metadata: title, slug, short summary, dates, work type, contribution, status, technologies, repository/demo links, cover image, and image alternative text. Body sections: problem, approach, decisions, evidence, limitations. Validate required metadata during the build. Every date and result must be traceable to an artifact or confirmed source.

Visual specification: warm off-white canvas, near-black body text, a muted teal accent; a restrained serif display face paired with a readable sans-serif body face. Use licensed, self-hosted fonts if custom fonts are chosen. Avoid animated backgrounds, autoplay video, skill-percentage charts, technology-logo walls, and decorative dashboards. Preserve generous whitespace and readable line lengths. Scale from 360px mobile to large desktop layouts.

Hosting preference: static Cloudflare Pages, subject to checking current plan terms when deploying. A custom domain is the only planned recurring purchase. Additional services must solve a concrete need. The initial website requires no paid AI endpoint, database, CMS, analytics subscription, or custom email service.

## Portfolio launch acceptance criteria

- No placeholder biography, fabricated outcome, unsupported authorship, or broken contact link.
- Email action opens a compose window for the exact supplied address; LinkedIn opens the verified profile.
- Selected work clearly distinguishes professional contributions, collaborative work, and personal projects.
- Every published project offers usable evidence: source, a functioning demo, or an appropriately labeled walkthrough.
- Pages work at 360px, 768px, and 1440px widths without horizontal overflow, with keyboard access, visible focus, readable contrast, semantic structure, and reduced-motion support. Use WCAG 2.2 AA contrast and interaction requirements as the accessibility target, not a claim of certification.
- Project content can be updated in Markdown using documented instructions.
- Page titles, descriptions, social previews, canonical URLs, sitemap, robots file, and a working error page are provided. Final canonical URLs depend on domain selection.
- Public résumé downloads as an actual readable PDF, with selectable text and current email/LinkedIn links. Source content is kept alongside the project for maintenance.
- Optimize images and fonts, avoid unnecessary browser JavaScript, and reserve media dimensions to prevent layout shifts. Run a mobile Lighthouse check on the production build; target performance and accessibility scores of at least 90, record the actual results and conditions, and resolve actionable regressions. These are targets, not measurements already obtained.
- The launch build and relevant tests pass; the main visitor journeys are checked in a browser.
- New project outcomes are verified against the running implementation before portfolio claims are written.
- A chosen domain, if purchased, is connected and checked over HTTPS before its URL is shared.

Hiring success is assessed by whether a reviewer can identify Harold's role, find evidence of his contribution, and locate contact information without assistance. Qualified recruiter conversations are a longer-term outcome, not a launch guarantee. Do not invent conversion targets without traffic data. Analytics are optional after launch.

## Delivery plan

| Date (Hong Kong) | Required outcome |
| --- | --- |
| Wed 11 Nov | Final requirements; build the selected flagship in its worktree. |
| Thu 12 Nov | Complete project verification, capture evidence, prepare case-study and résumé content. |
| Fri 13 Nov | Implement the portfolio and its Markdown content workflow. |
| Sat 14 Nov | Check mobile, keyboard, links, PDF, copy, and production build; resolve defects. |
| Sun 15 Nov | Prepare deployment, check domain availability/renewal pricing, connect the chosen domain once purchased, verify preview. |
| Mon 16 Nov | Verify public HTTPS, contact links, downloadable résumé, case studies, and social preview; launch. |

The site implementation and deployment are still deliverables to execute against this PRD. A working flagship does not imply the portfolio is launched. If time gets tight, omit the optional second project and extra effects first; keep verified work, contact, résumé, accessibility, and accurate copy.

## Remaining launch inputs

- Domain availability, current registration/renewal quote, and final domain selection. No domain has been purchased.
- Hosting account and final deployment destination. Prepare local artifacts before any required account action.
- A real screenshot/walkthrough of IFC-GPT v2 and verified current behavior before publishing detailed result claims.
- Optional portrait and personal interests can be added later; they do not block launch.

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
