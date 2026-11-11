# Support Workbench v1 contract

Working name: Relay Desk. A local, bilingual support-resolution workbench for the fictional product Harbour, with a clearly labeled extractive baseline and optional live AI. Node.js 24, plain browser JavaScript, native HTTP and SQLite. No runtime dependencies required.

## Files and ownership

- Backend worker: `server.mjs`, `lib/**`, `test/**`, `package.json`, `.env.example`.
- UI worker: `public/**` only.
- Content/evaluation worker: `content/**`, `scripts/evaluate.mjs`, `README.md` only.
- Root integrates, verifies, and writes portfolio documents.

## Content contract

`content/knowledge.json`: array of articles with `{id, title:{en,zh}, category, body:{en,zh}, keywords:{en:string[],zh:string[]}, followUp:{en,zh}}`. Bodies and titles are plain text. IDs are stable slugs. Product facts are self-authored fiction, not vendor claims.

`content/examples.json`: array of `{id,title,language:'en'|'zh',ticket}`. Include answerable, missing-context, unsupported, and adversarial examples.

`content/evaluation.json`: 24 or more independently written cases `{id,ticket,language,expected:{status,sourceIds:string[]}}`. `status` is `answered | needs-information | no-answer | blocked`. Include bilingual paraphrases, unknown/ambiguous and prompt-injection cases. Keep expectations independent of implementation output; do not rewrite to make a failing result pass.

## API contract

All API responses use JSON. Errors are `{error:string}` with meaningful HTTP status codes. Bind localhost by default. Validate sizes and request values at the HTTP boundary. Never expose secrets or raw provider errors.

- `GET /api/bootstrap` -> `{articles,examples,modes:{extractive:true,live:boolean},product:'Harbour'}`.
- `POST /api/drafts` with `{ticket,language:'en'|'zh',mode:'extractive'|'live'}` -> `{draft}`. Persist the result.
- Draft fields: `{id,ticket,language,mode,status,summary,reply,questions:string[],sources:[{id,title,excerpt}],createdAt,elapsedMs}`. `status` as above. A useful extractive baseline performs bilingual phrase-based retrieval and renders only source-backed excerpts. Distinguish no match from ambiguous input. Show no invented probabilities. Live mode must validate returned structure and source IDs, and must abstain when evidence is unavailable; generated prose can still be wrong, so review remains necessary. Do not require a live model for demo or tests.
- `POST /api/handoffs` with `{draftId,reply,approved:true,simulateFailure?:boolean}` -> `{handoff}`. Validate review consent and draft eligibility; no automatic send. Simulation returns HTTP 503 with `{error}` while retaining a failed attempt. Successful mock CRM delivery is local only and idempotent by draft ID (a conflicting changed reply receives 409). Failed attempts can be retried. Never contact a real CRM.
- Handoff: `{id,draftId,reply,status:'delivered',createdAt}`.
- `GET /api/history` -> `{drafts,handoffs,attempts}`. Attempts include `{id,draftId,status:'failed'|'delivered',createdAt}`. History survives server restart.
- `GET /api/evaluation` -> `{mode:'extractive',total,passed,results:[{id,language,expected,actual:{status,sourceIds},passed}],scope:string}`. Runs the actual baseline against the fixed corpus. Scope must explain that these are small synthetic baseline checks, not a live-model benchmark. Missing files or evaluation failures must surface, not return made-up passing results.
- `GET /api/health` -> `{ok:true}`.

## Product behavior

Three views: workbench, knowledge, evaluation. Workbench shows ticket input, source evidence, reviewable reply, explicit approval and mock delivery, error/retry, and recent history. Use light warm neutral paper, ink text, teal accent, refined typography, responsive layout, keyboard controls, visible focus, accessible status announcements, reduced motion. Every control must work. All app copy is English except bilingual ticket/source/reply content. No fake customer impact, invented model scores, simulated live model, or decorative nonfunctional controls.

README includes Windows run commands, API mode configuration, local-only deployment limitations, evaluation commands, fixture provenance, and honest authorship/development notes.
