# Review rules

Read by `/ship-review`. The tech lead owns this file; keep it under one page.

## Passes

1. **Spec and plan:** each acceptance criterion in `spec.md` (or `intent.md`) is met by the diff; the diff follows `plan.md` (files, order); every departure from the plan is written in the plan.
2. **Bugs:** wrong conditions, unhandled empty or error cases, off-by-one, wrong units, races.
3. **Security:** secrets or tokens in code or logs, injection, missing auth or permission checks, unsafe input, personal data in logs.
4. **Tests and scope:** tests check the criterion, not the implementation; no test was weakened to pass; nothing changed outside the change.
5. **Project checks:** the list below.

## Important vs nit

- **Important:** would change a decision or break something. A criterion not met, a bug a user can hit, a security hole, a test changed only to pass, a change outside scope.
- An Important bug names the input or situation that triggers it; cannot name one → it is a nit.
- **Nit:** wording, naming, style, small simplification, anything a linter catches.
- Unsure: it is a nit. Every finding has `file:line` and one sentence on why it matters. No location, no finding.
- At most 5 nits; the rest are counted in one line.

## Project checks

- Every public route has a rate limit; `POST /api/create` keeps Turnstile verification (Important)
- Paste content, full tokens and secrets are never logged (Important)
- Every `paste:*` and `seen:*` key is written with a TTL (Important)
- Size and character limits are enforced on the server, from `src/common/constants.ts` (Important)
- CORS origins come from `FRONTEND_URL`, never `*` (Important)
- A changed response shape has its matching change in `just-id-frontend` (Important)

## Skip

- `pnpm-lock.yaml`, `dist/`
