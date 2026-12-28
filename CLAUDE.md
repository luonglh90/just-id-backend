# just-id-backend

The API of copy.baby: anyone can paste text, get a 4-character code and open it on another device for 2 minutes, without login. Used by `just-id-frontend`.

## Commands

Node 20 (as in CI; older versions may fail) and pnpm.
- Install: `pnpm install --frozen-lockfile`
- Build: `pnpm build` (healthy: exit 0, output in `dist/`)
- Type check: `pnpm exec tsc --noEmit --incremental false -p tsconfig.build.json` (healthy: no output)
- Run: `pnpm dev` (port 3000, routes under `/api`; variables in `.env`, names in `.env.example`)
- Test, lint: none set up yet

## Conventions

- NestJS 11, TypeScript, class-validator DTOs; the global ValidationPipe rejects unknown fields
- Errors are `HttpException({ error: '...' }, status)`; the frontend reads `error` and `retryAfter`
- Limits and TTLs live in `src/common/constants.ts`, never inline
- Every public route has `@RateLimit(type)` with `RateLimitGuard`; `POST /api/create` also has `TurnstileGuard`
- Read configuration through `ConfigService` in modules and services

## Architecture

- `src/paste/`: controller, service and DTO for `POST /api/create`, `GET /api/status`, `GET /api/:id`
- `src/guards/`: rate limit (Upstash) and Turnstile guards
- `src/redis/`, `src/turnstile/`: clients of the external services
- Data flow: request -> guards -> `PasteController` -> `PasteService` -> Upstash Redis
- Redis keys: `paste:ID` (120 s) holds the content; `seen:ID` (300 s) separates expired (410) from never existed (404)

## Mistakes to avoid

- `GET :id` matches any single segment: declare new fixed `GET` routes above it in the controller
- The `delta` field is Lexical state (it needs a `root` object), not Quill Delta as older product notes say
- `/api/status` is an estimate (`dbsize / 2`); adding other Redis keys changes the number
- Without `TURNSTILE_SECRET_KEY`, bot verification is skipped: fine locally, never in production
- A changed response shape also needs `src/lib/api.ts` in `just-id-frontend`

## Verify before you say done

1. Run the type check and build; show the output.
2. Check each acceptance criterion in `spec.md` (or `intent.md`) against the diff.
3. Report what you ran, what passed, what you did not check.

## Never without a human

- Merging, deploying to production, deleting data or branches, sending anything to the customer
- Pushing a `v*` tag or running the deploy workflow: both deploy to production on Vercel
- Reading or printing secrets (`.env`, keys, tokens); use their names only
- Putting real user content in prompts, tests or intents (data class B): use synthetic data

## AI-KIT

<!-- Read by the gdv-ai-kit skills. Team keys are shared with just-id-docs/CLAUDE.md; change them with /ship-init. -->
- mode: semi-auto
- hub: repo
- intent-home: ../just-id-docs/intent (https://github.com/luonglh90/just-id-docs.git)
- adapter: none
- data-class: B
- qc-signal: merge
- tracker-comments: off
- review-gate: ask
- qc-automate: on
- worklog: remind
- model-easy: sonnet/medium
- model-medium: sonnet/high
- model-hard: opus/high
- model-verify: sonnet/medium
- model-review: opus/high
