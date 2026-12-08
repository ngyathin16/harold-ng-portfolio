# Harold Ng — GitHub profile refresh

Status: **README, headers, and repository metadata published on 20 November 2026; account settings and pins remain incomplete.** Published profile commit: [4c7aa89](https://github.com/ngyathin16/ngyathin16/commit/4c7aa89ec72bdc244df37525dcf3a914a57ae6d1). The interactive session recovered publication after the scheduled process could not access Windows Credential Manager. All six repository descriptions and homepage fields are updated and verified. The available GitHub credential has repository scopes but lacks profile-write access; account-field and LinkedIn API updates were rejected. See [implementation and verification results](GITHUB-PROFILE-IMPLEMENTATION.md) for current delivery status and remaining actions. No further publication approval is required.

Run history: Harold requested an immediate start on 20 November. The one-time Windows task `Codex GitHub profile implementation 2026-11-20 0930` started at **09:24:52 Asia/Hong_Kong**; its original 09:30 trigger was disabled to prevent a duplicate run. The background process completed with exit code 0 but reported incomplete publication. The interactive session then published the prepared commit and repository metadata. [Run instructions](<C:/Users/Harold NG/.codex/scheduled-tasks/github-profile-20261120-0930/prompt.txt>) and [runner](<C:/Users/Harold NG/.codex/scheduled-tasks/github-profile-20261120-0930/run.ps1>) remain available. The background `result.md` describes that earlier run; the implementation report records the subsequent work.

Prepared: 19 November 2026, Asia/Hong_Kong.

Target: [github.com/ngyathin16](https://github.com/ngyathin16), including the existing [profile repository](https://github.com/ngyathin16/ngyathin16).

## 1. Purpose and audience

Make Harold's GitHub profile a coherent extension of [haroldng.dev](https://haroldng.dev): a clear introduction to an AI Solutions Engineer in Hong Kong, followed by public work that a hiring manager can inspect.

Primary audiences are engineering hiring managers, recruiters, and prospective teammates. A visitor should quickly identify Harold's role, open a relevant repository or case study, and find a direct contact route. The portfolio carries the full narrative; GitHub provides a concise introduction and immediate access to source.

Success is a useful review journey: identify the role and location within roughly ten seconds, reach any featured project's source in one click, and find email without opening another page. These are design and usability targets, not measured hiring outcomes.

## 2. Current state and source of truth

Checked on 19 November using the live website, public GitHub profile, unauthenticated GitHub API, profile README, and current portfolio source at commit `f4f326cfa6d78ba3fd52b603eba72bb4544b6977`.

| Surface | Observed state | Required change |
| --- | --- | --- |
| Sidebar biography | Education and technology list | Current role and concrete work focus |
| Location and time zone | Walnut Creek; displayed Pacific time | Hong Kong; Asia/Hong_Kong if local time remains displayed |
| Website and company | Empty API fields | Portfolio URL and Yau Lee Holdings Limited |
| Profile README | Older banner, generic machine-learning introduction, social badges, technology wall, stats widgets, random quote | Compact branded introduction, selected projects, short background, contact links |
| LinkedIn in README | Older `/in/ngyathin16` address | Current portfolio's verified LinkedIn URL |
| Pins | TFT-QA-Bot and Recipe-Review-Scoring-Algorithm-Regression | Five repositories reflecting current work |
| QueryProof description | Still begins “Work in progress” | Current local-workbench description |
| IFC-GPT v2 description | Empty | Accurate prototype description |
| Four project homepage fields | Empty | Corresponding portfolio case studies |

The portfolio's 18 November redesign is the visual and editorial source of truth. Earlier documents in this planning workspace predate the updated title, photos, and four-project lineup. Use the current [design record](https://github.com/ngyathin16/harold-ng-portfolio/blob/f4f326cfa6d78ba3fd52b603eba72bb4544b6977/docs/DESIGN-UPGRADE.md), [component adoption record](https://github.com/ngyathin16/harold-ng-portfolio/blob/f4f326cfa6d78ba3fd52b603eba72bb4544b6977/docs/COMPONENT-ADOPTION.md), and [case-study content](https://github.com/ngyathin16/harold-ng-portfolio/tree/f4f326cfa6d78ba3fd52b603eba72bb4544b6977/content/work).

## 3. Scope

The release includes:

- Rewrite `README.md` in the existing public `ngyathin16/ngyathin16` repository.
- Produce a small static header using the portfolio's typography, colors, and wordmark treatment, with light and dark variants.
- Update the profile's bio, company, location, website, LinkedIn link, and displayed time zone.
- Replace the current pins with five selected repositories in the order below.
- Align those five repositories' descriptions and homepage links with their current evidence.
- Record asset provenance, rendering checks, final publication state, and rollback information.

The first release excludes a website redesign, application changes, a full repository-documentation rewrite, new projects, paid services, tracking pixels, scheduled profile generators, and automated activity widgets. Keep the existing avatar; a new avatar is not needed for this refresh. Account identity, visibility of other repositories, contribution history, and unrelated account settings are outside scope.

## 4. Design direction and source reuse

Direction: a compact editorial introduction with restrained branding and visible project evidence. Reuse the site's `design-taste-frontend` and `design-component-integration` workflows: real content first, one coherent visual system, exact source attribution, and adaptation to the host platform.

Skill references used for this PRD:

- [design-taste-frontend](<C:/Users/Harold NG/.agents/skills/harold-ai-skills/collections/taste/skills/taste-skill/SKILL.md>): typography, restraint, concrete copy, and real evidence.
- [design-component-integration](<C:/Users/Harold NG/.agents/skills/harold-ai-skills/custom-skills/design-component-integration/SKILL.md>): trace the site's selected sources and translate their useful patterns into GitHub's format.

Website-specific rules about viewport heights, animation, and custom components do not become profile requirements. GitHub controls the surrounding interface and Markdown typography. Its rendering pipeline sanitizes scripts, inline styles, and CSS classes, so the deliverable uses Markdown and supported image markup. [GitHub rendering pipeline](https://github.com/github/markup#github-markup).

### Actual site sources and their profile adaptation

| Source used by the site | Purpose in the profile | Implementation decision |
| --- | --- | --- |
| [Serenity Tubelight Navbar, Ayushmaan Singh](https://21st.dev/@ayushmxxn/components/tubelight-navbar); [pinned author source](https://github.com/ayushmxxn/serenity-ui/blob/c19872c281f29809eccee60cf9c73daa41828818/app/components/serenity/tubelight-navbar.tsx) | A small, easy-to-scan group of actions | Native text links for portfolio, email, LinkedIn, and résumé; no animated navigation |
| [Tailark Features 8, Méschac Irung](https://21st.dev/@meschacirung/components/features-8); [pinned author source](https://github.com/tailark/blocks/blob/8139698115c1341bfd2e3e286c04bb4d8146f472/registry/bases/base/mist/blocks/features/eight.tsx) | Lead with the strongest work and give each project a clear purpose | QueryProof and ReleaseGuard first; four stacked project entries with source and case-study links |
| [Arc Timeline, Elia Kuratli](https://21st.dev/@kuratlielia/components/timeline); [pinned author source](https://github.com/kuratlielia/arc-library/blob/8302b52ed9dc79ae7ca699b158a98dfdf09656f7/registry/components/timeline/timeline.tsx) | Clear chronological background | Short text summary of current work, earlier analytics experience, and education |

These are visual and information-design references for this profile. No React, Astro, Motion, Tailwind, or upstream component code is required. The source record must distinguish visual inspiration from copied code. Preserve any applicable notices if implementation later copies an asset or source fragment.

React Bits SpotlightCard was evaluated for the website but was not incorporated. It is not a dependency for this task. Aceternity Timeline was also considered but replaced by Arc in the shipped site. Do not describe either as part of the delivered design. The site's adoption record documents these distinctions.

### Visual specification

| Element | Requirement |
| --- | --- |
| Header colors | Site tokens: ivory `#f6f5f1`, ink `#202724`, teal `#24594f`, sage `#e9ede5`, rule `#d9ded6` |
| Dark header | Deep green `#172320`, ivory text, restrained sage accent; verify contrast on the actual asset |
| Header typography | Newsreader for Harold's name/wordmark; DM Sans only if secondary text is necessary; use the site's licensed font files |
| Body typography | Native GitHub headings, paragraphs, and links |
| Composition | Left-aligned, generous internal spacing, one thin rule or small wordmark; no decorative dashboard or technology logos |
| Header size | Start with a 1200 × 280 canvas; export crisp optimized PNGs, target at most 150 KB per variant |
| Header content | Harold's name and restrained brand mark; keep role, location, contact actions, and project information in selectable Markdown |
| Mobile | Single column; avoid multi-column HTML tables, fixed-width cards, tiny embedded captions, and spacer images |
| Motion | Static assets; no animated typing, GIF header, or hover-dependent information |

Use theme-aware image markup with a light-image fallback, subject to verification in GitHub's actual renderer. If theme selection does not behave correctly, use one static banner that remains legible in both themes. Keep the editable header source and export instructions in the profile repository. Preserve font notices for any redistributed font files. Essential information must remain available when images are blocked.

The banner is decoration around an accessible introduction, not a screenshot of the whole README. If its wording duplicates the text heading, use empty alternative text to avoid repeated screen-reader content. No new portrait, stock photograph, or generated imagery is needed.

## 5. Profile content and structure

### Account fields

| Field | Proposed value |
| --- | --- |
| Name | Harold Ng |
| Bio | AI Solutions Engineer in Hong Kong. I build AI tools and software that makes their decisions inspectable. |
| Company | Yau Lee Holdings Limited |
| Location | Hong Kong |
| Website | `https://haroldng.dev` |
| LinkedIn | `https://www.linkedin.com/in/harold-ng-986a5b252/` |
| Time zone | Asia/Hong_Kong, if local time is displayed |
| Profile-repository description | GitHub profile for Harold Ng, AI Solutions Engineer in Hong Kong. |
| Profile-repository homepage | `https://haroldng.dev` |

The proposed bio is 105 characters, within GitHub's 160-character limit. Use the already-public contact address in the README; changing account email visibility is unnecessary. [GitHub profile settings](https://docs.github.com/en/account-and-profile/tutorials/personalize-your-profile).

### Reading order

1. Compact branded header.
2. Native name heading, role, location, and two-sentence introduction.
3. Portfolio, email, LinkedIn, and résumé links.
4. Four selected projects, ordered as on the portfolio. Each has a plain description, accurate status, source, and case study.
5. Brief background and a direct invitation to contact Harold.

Target 250–350 visible words. Use normal paragraphs and project subheadings. Keep each project understandable without opening its case study. A dedicated technology section is unnecessary; technologies can be discovered through the linked repositories.

### Draft README copy

The final header precedes this text. This is proposed copy, not a claim that it is already live.

```markdown
# Harold Ng

**AI Solutions Engineer · Hong Kong**

I build AI tools and the software that makes their decisions inspectable.
Currently working on AI and desktop software at Yau Lee.

[Portfolio](https://haroldng.dev) · [Email me](mailto:haroldng2001@gmail.com) · [LinkedIn](https://www.linkedin.com/in/harold-ng-986a5b252/) · [Résumé](https://haroldng.dev/resume.pdf)

## Selected work

### QueryProof

A local SQL review workbench that checks a metric against its definition
and shows the rows behind a discrepancy. Model advice stays separate
from executed evidence. Completed; runs locally.

[Source](https://github.com/ngyathin16/queryproof) · [Case study](https://haroldng.dev/work/queryproof/)

### ReleaseGuard

A local canary-release workbench that compares real HTTP traffic across
cohorts and makes advance, hold, and stop decisions inspectable.
Completed; runs against bundled local services.

[Source](https://github.com/ngyathin16/releaseguard) · [Case study](https://haroldng.dev/work/releaseguard/)

### Relay Desk

A bilingual support workbench with source-linked drafts, human approval,
and retryable mock CRM handoffs. A local working prototype with a
source-excerpt baseline and optional live-model mode.

[Source](https://github.com/ngyathin16/relay-desk) · [Case study](https://haroldng.dev/work/relay-desk/)

### IFC-GPT v2

A public prototype for building and inspecting IFC models through
structured planning, generation, and validation. The case study records
what was verified and which checks remain unresolved.

[Source](https://github.com/ngyathin16/ifc-gpt2.0) · [Case study](https://haroldng.dev/work/ifc-gpt/)

These are personal projects. QueryProof, ReleaseGuard, and Relay Desk
were developed with AI assistance; the case studies describe my contribution.

## A little context

I studied applied mathematics at UCLA and data science at UC Irvine,
and worked in analytics at CooperVision. Today, I work on AI and
software for the built environment in Hong Kong.

I care about making decisions visible, measuring what happens, and
keeping people in control of the result.

Have an engineering role or a project in mind?
[I'd be glad to hear about it.](mailto:haroldng2001@gmail.com)
```

### Pinned repositories and metadata

Use five pins in this order. The sixth slot can remain unused; GitHub supports up to six pinned repositories and gists combined. [GitHub pinning documentation](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/pinning-items-to-your-profile).

| Order | Repository | Proposed repository description | Homepage |
| --- | --- | --- | --- |
| 1 | [queryproof](https://github.com/ngyathin16/queryproof) | Local SQL review workbench that checks metrics against explicit definitions and shows the rows behind discrepancies. | [QueryProof case study](https://haroldng.dev/work/queryproof/) |
| 2 | [releaseguard](https://github.com/ngyathin16/releaseguard) | Local canary workbench with real HTTP traffic, cohort comparisons, and verified traffic withdrawal. | [ReleaseGuard case study](https://haroldng.dev/work/releaseguard/) |
| 3 | [relay-desk](https://github.com/ngyathin16/relay-desk) | Bilingual support workbench with source-linked drafts, human approval, and retryable mock CRM handoffs. | [Relay Desk case study](https://haroldng.dev/work/relay-desk/) |
| 4 | [ifc-gpt2.0](https://github.com/ngyathin16/ifc-gpt2.0) | Public prototype for building and inspecting IFC models through structured planning, generation, and validation. | [IFC-GPT case study](https://haroldng.dev/work/ifc-gpt/) |
| 5 | [harold-ng-portfolio](https://github.com/ngyathin16/harold-ng-portfolio) | Personal portfolio with engineering case studies, project evidence, and a résumé. | [Portfolio](https://haroldng.dev) |

Unpinning earlier work does not delete or archive it. Topic cleanup is optional polish, limited to technologies and subjects supported by the selected repository's code.

## 6. Content evidence and limits

Use current case-study metadata for project status and contribution. Link to deeper evidence rather than crowding the profile with test totals or benchmark scores.

| Project | Evidence to retain | Limit on claims |
| --- | --- | --- |
| QueryProof | [Acceptance](https://github.com/ngyathin16/queryproof/blob/main/docs/ACCEPTANCE.md), [verification](https://github.com/ngyathin16/queryproof/blob/main/docs/VERIFICATION.md) | Completed local workflow; deterministic checks and optional model advice are distinct. No universal SQL-correctness claim. |
| ReleaseGuard | [Statistics](https://github.com/ngyathin16/releaseguard/blob/main/docs/STATISTICS.md), [verification](https://github.com/ngyathin16/releaseguard/blob/main/docs/VERIFICATION.md) | Local synthetic scenarios with real HTTP traffic. No production rollout or general rollback guarantee. |
| Relay Desk | [Verification](https://github.com/ngyathin16/relay-desk/blob/main/docs/VERIFICATION.md) | Mock CRM; default retrieval and source excerpts are not live LLM generation. |
| IFC-GPT v2 | [Verified results and limits](https://haroldng.dev/work/ifc-gpt/#what-i-verified) | Verified fixture/viewer path, unresolved property check, and unverified live-model paths. No building-code compliance or always-valid-output claim. |

Keep these personal projects distinct from employer work. Preserve AI-assistance and collaborative attribution in the profile and linked case studies. Use “public source” rather than implying that every repository has an open-source license. Do not add invented customers, employer code, new performance claims, availability commitments, or private career-planning material.

## 7. Delivery plan

| Stage | Deliverable | Completion evidence |
| --- | --- | --- |
| 1. Capture baseline | Current README commit, assets, profile fields, pin order, and selected repository metadata | Local record sufficient to restore each changed surface |
| 2. Prepare profile | Updated README, two header exports, editable source, source notes | Reviewable diff and rendered draft |
| 3. Verify | GitHub-rendered branch README, both themes, mobile/desktop, image fallback, all destinations | Screenshots and a concise check record |
| 4. Publish | Commit/push profile changes; update account fields, pins, and scoped metadata | Remote commit plus observed profile state |
| 5. Confirm | Public profile and all selected repositories checked after publication | Final links and any explicitly unfinished account actions |

Use a dedicated checkout of `ngyathin16/ngyathin16`. Keep this planning workspace and the deployed portfolio source separate. The existing profile repository is already public and has a root README; reuse it. GitHub displays a profile README from a public repository matching the username when its root `README.md` is nonempty. [Profile README requirements](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme).

Implementation artifacts should be limited to `README.md`, header assets and their editable source, relevant license notices, and a short maintenance/provenance record. Avoid adding a runtime application or a scheduled Action for static content. Keep private baseline data and working screenshots outside the public README.

Use available authenticated GitHub access for implementation. Pin ordering and some profile settings may require the signed-in UI; do not assume repository-write access covers them. If a setting cannot be changed with available access, finish the accessible work and report the exact remaining field and value. A README push alone is not completion of the whole profile refresh.

Rollback uses a normal revert for repository changes and restoration of captured account fields, repository metadata, and pins. It must not rewrite unrelated history.

## 8. Acceptance criteria

Implementation note, 20 November: the README/assets are published, repository metadata is verified, and actual hosted profile/repository checks passed in light/dark themes at 360/768/1440 pixels. Account updates and pins are still pending. Native 200% zoom and the LinkedIn destination remain unverified. Unchecked combined criteria are not claims that every subpart is unfinished; see the implementation report for precise evidence.

- [ ] The public profile names Harold as an AI Solutions Engineer in Hong Kong, with the correct portfolio and LinkedIn URLs.
- [ ] The bio fits the platform limit; the selected company and displayed time zone match the current public identity.
- [x] The header visibly belongs to the portfolio's ivory/teal/Newsreader design, with readable light and dark presentations.
- [x] Native text preserves the complete introduction, links, project descriptions, statuses, and contact route when images are unavailable.
- [x] Four projects appear in the specified order, each with working source and case-study links; local/prototype scope is clear.
- [ ] Five pins appear in the specified order, with accurate descriptions and working homepage links.
- [x] The older badge wall, third-party stats cards, and random quote are absent from the new README.
- [ ] GitHub's actual profile and repository README render without clipped content or added horizontal overflow at 360, 768, and 1440 pixels. At 200% zoom, links and text remain usable.
- [x] Light and dark themes, keyboard access, image fallback, and heading order are checked. Header text meets WCAG AA contrast targets; no important information depends on color.
- [ ] Portfolio, all four case studies, source repositories, résumé PDF, and LinkedIn resolve to the intended destinations. Email uses the exact public address; verification does not send a message.
- [x] Asset/provenance notes identify what was reused and how to edit the header; no unsupported component-installation or authorship claim appears.
- [ ] The published commit is verified remotely, and account fields, pins, and metadata are verified separately. Any incomplete action is reported explicitly.

No application test suite or website redeployment is required for this profile-only change. Relevant verification is content accuracy, asset checks, link checks, and GitHub rendering.

## 9. Maintenance and remaining dependencies

Harold's current portfolio content is the reference for future title, project, and contact updates. Update the profile in the same work session when one of those facts changes. Review pins when a project provides stronger or more relevant evidence; do not rotate them based only on commit counts.

No additional biography or design-direction input is required to begin implementation. Remaining dependencies are authenticated access to the relevant GitHub settings and verification of the generated header in GitHub's renderer. Publication has no required new service or recurring cost.
