# GitHub project delivery

Verified: 16 November 2026 (Asia/Hong_Kong).

The assistant is authorized to create, document, and update separate repositories for the projects built with Harold. An existing Windows Git Credential Manager session authenticated as `ngyathin16`; no new credentials were requested or stored in project files.

## Published repositories

| Project | GitHub repository | Visibility | Verified `main` commit |
| --- | --- | --- | --- |
| Relay Desk | [ngyathin16/relay-desk](https://github.com/ngyathin16/relay-desk) | Public | `312c7affeba35729301c6419787dc1b6b176ec91` |
| Astro portfolio | [ngyathin16/harold-ng-portfolio](https://github.com/ngyathin16/harold-ng-portfolio) | Public | `847672544893d3612b24bce76b6108f9ca182f53` |

Harold selected public visibility for both repositories on 16 November 2026. Both were changed from their initial private setting, and unauthenticated GitHub API requests confirmed public access. The Relay Desk case study now links to its public source; its reviewed source download remains available. This selection did not change the visibility of any other repository.

Both repositories have descriptions, topics, READMEs, change records, and verification evidence. The initial remote commit IDs were compared with local HEAD, GitHub rendered both READMEs, and the initial remote trees contained the expected 24 Relay files and 39 portfolio files. Standalone working trees were clean after the initial publication.

Subsequent documentation update: the [deployment PRD](DEPLOYMENT-PRD.md) and two supporting research notes were pushed to public portfolio `main` at the commit shown above. It records the confirmed HK$200 annual domain cap and proposed free Workers Static Assets deployment. That documentation commit was published through an isolated checkout to preserve concurrent feature work. No domain purchase or website deployment occurred.

## Local source of truth

- Relay Desk: `C:/Users/Harold NG/Documents/GitHub/relay-desk`.
- Astro portfolio: `C:/Users/Harold NG/Documents/GitHub/harold-ng-portfolio`.

Continue application and site work in those standalone checkouts, using feature branches/worktrees within the relevant repository. This older planning workspace and its embedded Relay copy remain intact for compatibility and private planning. They are not automatically synchronized with GitHub. Avoid editing both versions independently.

The standalone repositories start with clean publication commits. The original workspace's Git history, career-planning source paths, private PRDs, internal worker contract, credentials, local databases, dependencies, and generated build directories were excluded. Explicit export manifests are retained locally under `artifacts/github-export-manifest.json`.

## Verification performed

- Relay Desk from the standalone export: 9/9 behavior tests and 36/36 fixed status/source-ID evaluation cases passed. These are synthetic development checks, not held-out or live-model accuracy.
- Portfolio from the standalone export: `npm ci` and `npm run build` passed; Astro reported no errors, warnings, or hints.
- Browser verification against the standalone production preview: 12 page/viewport combinations, 29 local links, keyboard navigation, and downloads passed.
- Archive generation works with both the existing embedded project and an explicit standalone `--source` path. The final ZIP contains 25 allowlisted entries, including the generated startup guide, and passes its integrity check.
- Earlier screenshot, live-model, and Lighthouse measurements keep their original 11 November dates. No new cloud deployment or performance claim was made.

## Existing and future projects

- [IFC-GPT v2](https://github.com/ngyathin16/ifc-gpt2.0) already has a separate public repository. No duplicate repository or application-code update was needed; this portfolio's existing case study and verification fixtures remain the delivered work.
- `harold-ng-portfolio-showcase` is the pre-existing private Lovable/Vite site, last updated in 2025. It was inspected to prevent duplication or accidental replacement and left unchanged.
- [QueryProof](https://github.com/ngyathin16/queryproof) is now under implementation in `C:/Users/Harold NG/Documents/GitHub/queryproof`. Harold selected public visibility during the implementation session. It remains work in progress until its acceptance gates pass; see the [implementation record](PROJECTS-IMPLEMENTATION.md) and application verification documents. ReleaseGuard remains gated on QueryProof acceptance.

## Subsequent updates

17 November 2026: QueryProof acceptance work is published on `main` at `fa5760fa6358805f9817fdc37994f752dea2390a`. ReleaseGuard is now implemented in its own public repository, https://github.com/ngyathin16/releaseguard, with public visibility explicitly selected by Harold. Its final source/evidence `main` commit is `74b7a6f8204b70b7f9be99e8c17dc63f0d4b067e`; all 29 tests pass on clean Windows and Ubuntu environments. The canonical ReleaseGuard path is `C:/Users/Harold NG/Documents/GitHub/releaseguard` (junction to `D:/codex-projects/releaseguard`). See the current implementation record for measured live scenarios, statistical results and remaining scope limits.

Portfolio PR #6 merged at `2c720c621c04eccc6bed38339534a5085b81bbbd` after required release checks passed. The two new case studies are live at https://haroldng.dev/work/queryproof/ and https://haroldng.dev/work/releaseguard/, with actual screenshots, runnable repositories and captioned evidence. Both application remotes and the portfolio deployment were verified; unrelated changes in this planning workspace were preserved.

QueryProof implementation delivery: public `main` and `feat/queryproof-workbench` both verified at `6bacdbde4979bdc6913768a096e64f411a018e9e` on 16 November 2026. README, screenshots, captioned MP4, locked runnable source, model setup, raw evaluation results and acceptance gaps are published. This is a working preview, not completed flagship acceptance. See [implementation record](PROJECTS-IMPLEMENTATION.md). The portfolio readiness commit `e1f0df7` is included in remote portfolio `main` at `4388470`; concurrent deployment updates were preserved.

Commit relevant verified changes and push them during each authorized work session. Update README, change history, and verification evidence when their claims change. Verify the remote commit after pushing and record meaningful delivery status. Do not force-push or overwrite unrelated work.

After publishing Relay changes, regenerate the portfolio download from the canonical application checkout with `python scripts/package-relay.py --source ../relay-desk`, update its case study when needed, verify the site, and push the portfolio update. Keep public-facing evidence synchronized with the application revision. A GitHub push publishes source; domain setup and website deployment remain separate tasks.
