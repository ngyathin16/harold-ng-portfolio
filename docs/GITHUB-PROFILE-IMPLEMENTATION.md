# GitHub profile implementation — 20 November 2026

**Current status: README, header assets, and six repository About panels are published. Account profile fields, LinkedIn, time zone, and five ordered pins are still incomplete.**

## Interactive-session publication follow-up

After Harold asked to be notified here, the parent session inspected the completed background run and continued the already-authorized work. It runs as Harold's Windows user and can use the existing Git Credential Manager credential. No new login or credential copy was needed.

- Fetched remote `main`, confirmed no intervening changes, and published [4c7aa89ec72bdc244df37525dcf3a914a57ae6d1](https://github.com/ngyathin16/ngyathin16/commit/4c7aa89ec72bdc244df37525dcf3a914a57ae6d1). `git ls-remote` matches the intended commit; the dedicated checkout is clean and synchronized.
- Updated the descriptions and homepage fields of `ngyathin16`, `queryproof`, `releaseguard`, `relay-desk`, `ifc-gpt2.0`, and `harold-ng-portfolio` to the PRD values. Every update returned HTTP 200 and a separate GET confirmed both fields. Evidence: `evidence/publication-api-results.json` in the task directory.
- Confirmed the authenticated identity is `ngyathin16`. The existing OAuth credential carries `gist`, `repo`, and `workflow` scopes. It lacks the `user` scope required for profile editing. `PATCH /user` and `POST /user/social_accounts` both returned HTTP 404; no account values changed.
- The public API does not expose profile-pin ordering or the displayed time zone. These require the signed-in GitHub interface. Repository-write credentials alone cannot complete those actions.
- Independent review of the prepared commit found no material PRD or content discrepancies. The header was also visually inspected in this session.

Hosted verification passed against the actual published profile and repository: **12 rendered views** across light/dark themes and 360/768/1440-pixel widths, without replacing the DOM or substituting local images. Both published 1200 × 280 PNGs returned HTTP 200 and the correct theme image was selected. All 20 rendered README links, including GitHub-generated heading/image links, were traversed with visible keyboard focus in each surface/theme combination. No horizontal overflow or page errors were found. Blocking the header preserved the text and links in all four combinations. Representative desktop/mobile screenshots were visually inspected. Evidence: `evidence/hosted-verification.json`, `verify-hosted-profile.mjs`, and `hosted-*.png` in the task directory.

Native browser zoom at 200% remains unverified; responsive-width testing is not claimed as a substitute. The LinkedIn URL matches the verified portfolio source, but LinkedIn blocked automated destination checks with HTTP 999.

### Remaining account changes

These require profile-write authorization or a usable signed-in GitHub interface. The existing browser's accessibility interface exposes only its window frame, so account changes were not attempted through blind keyboard input. No browser cookies or credentials were extracted.

| Setting | Intended value |
| --- | --- |
| Bio | AI Solutions Engineer in Hong Kong. I build AI tools and software that makes their decisions inspectable. |
| Company | Yau Lee Holdings Limited |
| Location | Hong Kong |
| Website | `https://haroldng.dev` |
| LinkedIn | `https://www.linkedin.com/in/harold-ng-986a5b252/` |
| Displayed time zone | Asia/Hong_Kong |
| Pins, in order | queryproof → releaseguard → relay-desk → ifc-gpt2.0 → harold-ng-portfolio; leave the sixth slot empty |

The profile settings are at [GitHub Public profile](https://github.com/settings/profile); pin controls are on [the profile](https://github.com/ngyathin16). Profile and social-account API editing requires the documented `user` OAuth scope or equivalent Profile write permission; pin ordering and time zone use the signed-in interface. This is an access limitation, not a request for publication approval.

The initial-run repository-push and metadata steps below are now complete. Its account-settings and pin items remain open. No further background worker is running, and the original timed trigger remains disabled.

The original timed trigger was disabled and the task started manually at 09:24:52 Asia/Hong_Kong at Harold's request. The background process later exited with code 0 and explicitly reported incomplete work. No duplicate run is scheduled.

## Initial scheduled-run record

The sections below preserve the background worker's findings before the interactive-session recovery above. References to nothing being published and the failed push describe that initial run only.

Harold authorized this scheduled run to implement and publish the PRD. No further publication approval is required. The run could read public GitHub content, but its Windows process ran as `CodexSandboxOnline`, not Harold's signed-in account. Git Credential Manager returned `Unable to persist credentials with the 'wincredman' credential store` and `unable to get password from user`. The noninteractive push failed with the same errors. No credential was printed, saved, copied from a browser, or embedded in a remote URL. No available GitHub connector, GitHub CLI session, browser debugging connection, or SSH agent supplied authenticated access.

## Delivered locally

Dedicated checkout: `C:/Users/Harold NG/Documents/GitHub/ngyathin16`.

Local commit: **`4c7aa89ec72bdc244df37525dcf3a914a57ae6d1`**, “Refresh profile with portfolio identity and selected project evidence”. The checkout is clean and `main` is one commit ahead of `origin/main`.

- [README](<C:/Users/Harold NG/Documents/GitHub/ngyathin16/README.md>): 257 visible words, native identity/contact text, four projects in portfolio order, background, personal-project distinction, and AI-assistance attribution. Preserves completed-local and prototype limits. Removes the badges, external statistics widgets, random quote, and obsolete banner.
- [Light header](<C:/Users/Harold NG/Documents/GitHub/ngyathin16/assets/header-light.png>) and [dark header](<C:/Users/Harold NG/Documents/GitHub/ngyathin16/assets/header-dark.png>): static 1200 × 280 PNGs, 14,524 and 14,544 bytes. Empty alternative text accompanies the duplicated native name heading.
- [Editable source](<C:/Users/Harold NG/Documents/GitHub/ngyathin16/assets/header.html>), [export script](<C:/Users/Harold NG/Documents/GitHub/ngyathin16/assets/export-headers.mjs>), unchanged Newsreader 400 font, and SIL OFL notice. Export uses an existing Node/Playwright installation and installed Edge; GitHub needs no runtime or generator.
- [Maintenance and provenance](<C:/Users/Harold NG/Documents/GitHub/ngyathin16/MAINTENANCE.md>): exact portfolio/reference revisions, font source/hash/license, editing instructions, and rollback guidance. Serenity, Tailark, and Arc are information-design inspiration; no component code was copied into the profile.

The `design-taste-frontend` and `design-component-integration` skills were reused for content, typography, restraint, attribution, and browser inspection. The PRD's GitHub-specific rules take precedence over website animation, viewport-height, and application-installation instructions. No website build, deployment, new paid service, generated image, or scheduled generator was introduced.

## Source and scope checks

Read the complete PRD before editing. No applicable `AGENTS.md` was found in the workspace ancestors, planning `docs`, current portfolio, or dedicated profile checkout.

The current portfolio checkout was clean at `f4f326cfa6d78ba3fd52b603eba72bb4544b6977`. Public portfolio main had advanced to [1382b2d](https://github.com/ngyathin16/harold-ng-portfolio/commit/1382b2df47ff4c620a4a8955821a909c155bcbe5), a navigation-highlight fix. Its comparison changed no identity, project content, fonts, or design tokens. Current case studies support the PRD copy without material changes.

QueryProof and ReleaseGuard remain completed local work; Relay Desk retains mock CRM, source-excerpt baseline, and optional model mode; IFC-GPT remains a public prototype with unresolved checks. No production, universal SQL correctness, building-code compliance, customer, or employer-code claim was added.

Only this report and the PRD status were edited in the planning workspace. Its unrelated changes were preserved. The current portfolio and other project checkouts were not edited. The schedule, task configuration, `result.md`, and `run.log` were not manually changed.

## Verification performed

Verification evidence is outside the public repository at `C:/Users/Harold NG/.codex/scheduled-tasks/github-profile-20261120-0930/evidence/`.

| Check | Result and limit |
| --- | --- |
| GitHub Markdown renderer | Public `POST /markdown` returned 200 and preserved `picture`, both theme sources, decorative alt, headings, and links. Saved as `rendered-readme.html`. |
| Profile and repository previews | GitHub's rendered HTML was inserted into the real public profile and repository DOM, with local PNG interception. Both light/dark themes passed at 360, 768, and 1440 CSS pixels. These are browser previews, **not hosted branch or published-profile verification**. |
| Overflow and banner geometry | No document/README overflow at those widths; correct 1200:280 aspect ratio. Initial testing found that an explicit image height distorted the banner on mobile; removing `height` fixed it. |
| Keyboard and headings | All 13 README links traversed in order with visible 2px focus outlines in both themes/surfaces. Heading order is H1, H2, four H3s, H2. |
| Images unavailable | Blocking the header preserved all README text and links. Removing picture sources loaded the light fallback in either theme. |
| Enlarged layout | A 720 CSS-pixel viewport checked the layout equivalent of a 1440-pixel window at 200%. Actual native browser zoom remains unverified. CSS zoom was rejected as a substitute because GitHub's surrounding layout does not reflow media queries that way. |
| Asset contrast and size | Name/background contrast: 13.98:1 light, 14.83:1 dark. Accent: 7.36:1 light, 13.65:1 dark. Both exports are below 150 KB and were visually inspected. |
| Content and attribution | Independently reviewed against the PRD and current case studies. No must-fix findings. Font archive integrity matches the portfolio lockfile; license retained. |
| Links | Portfolio, all four case studies, all five selected repositories, profile/repository, and résumé returned HTTP 200. Résumé has a valid PDF signature; IFC verification anchor exists. LinkedIn returned HTTP 999, so only its exact agreement with portfolio source is verified. Email is exactly `haroldng2001@gmail.com`; no message sent. |
| Repository diff | Only README, header assets/source/export/font/license, maintenance record, and old-banner removal. `git diff --check` passed; commit created; clean working tree. |

Detailed browser records: `preview-verification.json` and `preview-repository-verification.json`. Screenshots: `preview-{light,dark}-{360,768,1440}.png` and corresponding `preview-repository-*`, image-blocked and 720-pixel layout captures. `verify-preview.mjs` records the preview method explicitly. Public baseline and links are in `baseline.json` and `links.json`.

## Publication and independently observed account state

**Published by this run: nothing.** The push was attempted after 09:30 Asia/Hong_Kong and failed at the credential helper. `git ls-remote origin refs/heads/main` confirmed the public profile repository still at [7a31d9790592ad55b897debfde14e7a92f027783](https://github.com/ngyathin16/ngyathin16/commit/7a31d9790592ad55b897debfde14e7a92f027783). There is no public URL for the new local commit yet.

At 09:34 Asia/Hong_Kong, a separate public browser check confirmed that the [profile](https://github.com/ngyathin16) still showed the old README, education/skills bio, Walnut Creek, UTC−08, and the two old pins. Company, website, and LinkedIn were absent. All six repository About panels still matched the captured original metadata. The portfolio repository already had `https://haroldng.dev` as its homepage; that pre-existing correct value was not changed by this run. See `final-public-state.json` and `final-public-profile.png`. A repeated API snapshot encountered HTTP 403 on a commit read; the independent public HTML checks completed instead.

### Exact unfinished actions

1. Publish local commit `4c7aa89ec72bdc244df37525dcf3a914a57ae6d1` from the dedicated checkout using existing authenticated access. Fetch and inspect any intervening history before pushing; do not force-push. Verify the remote commit and actual repository/profile rendering afterwards, including GitHub-controlled light/dark theme switching, 360/768/1440 pixels, native 200% zoom, keyboard access, image fallback, and hosted image URLs.
2. Set these account fields using authenticated profile access. The existing name already matches and should remain `Harold Ng`.

| Field | Required value |
| --- | --- |
| Bio | AI Solutions Engineer in Hong Kong. I build AI tools and software that makes their decisions inspectable. |
| Company | Yau Lee Holdings Limited |
| Location | Hong Kong |
| Website | `https://haroldng.dev` |
| LinkedIn social account | `https://www.linkedin.com/in/harold-ng-986a5b252/` |
| Displayed time zone | `Asia/Hong_Kong` (currently displayed as UTC−08; requires signed-in UI if unavailable through authenticated APIs) |

The bio is 105 characters. Keep avatar, account email visibility, and unrelated settings unchanged.

3. In signed-in profile pin controls, replace `TFT-QA-Bot` and `Recipe-Review-Scoring-Algorithm-Regression` with exactly this order: **queryproof → releaseguard → relay-desk → ifc-gpt2.0 → harold-ng-portfolio**. Leave the sixth slot empty. Save and verify the observed order; do not delete or archive old projects.
4. Apply and independently verify these repository About values:

| Repository | Description | Homepage |
| --- | --- | --- |
| ngyathin16 | GitHub profile for Harold Ng, AI Solutions Engineer in Hong Kong. | `https://haroldng.dev` |
| queryproof | Local SQL review workbench that checks metrics against explicit definitions and shows the rows behind discrepancies. | `https://haroldng.dev/work/queryproof/` |
| releaseguard | Local canary workbench with real HTTP traffic, cohort comparisons, and verified traffic withdrawal. | `https://haroldng.dev/work/releaseguard/` |
| relay-desk | Bilingual support workbench with source-linked drafts, human approval, and retryable mock CRM handoffs. | `https://haroldng.dev/work/relay-desk/` |
| ifc-gpt2.0 | Public prototype for building and inspecting IFC models through structured planning, generation, and validation. | `https://haroldng.dev/work/ifc-gpt/` |
| harold-ng-portfolio | Personal portfolio with engineering case studies, project evidence, and a résumé. | `https://haroldng.dev` (already correct) |

5. Check the LinkedIn destination in a browser that can access it; update this report and the PRD acceptance status only after the public work and remaining checks are complete.

## Rollback

No public rollback is necessary because no public changes succeeded. The complete original README/banner are preserved in parent commit `7a31d9790592ad55b897debfde14e7a92f027783`. If the prepared commit is published and later needs reverting, use a normal `git revert 4c7aa89ec72bdc244df37525dcf3a914a57ae6d1` and push the revert. Do not rewrite history.

Account fields, repository descriptions/homepages, and original pin order are captured separately in `evidence/baseline.json`; restore those settings separately if they are subsequently changed. The baseline has no credentials. The original visible time-zone offset is UTC−08; the exact named zone was not exposed by the public profile.
