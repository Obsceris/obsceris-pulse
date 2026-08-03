# AGENTS.md — Pulse by Obsceris

This file defines mandatory repository rules for Codex and human contributors.

## Product context

Pulse by Obsceris is a secure, multi-tenant content-production SaaS. The initial internal deployment serves Obsceris channels, but all foundational data structures must support future customer workspaces.

## Development priorities

1. Correctness
2. Tenant isolation and security
3. Maintainability
4. Clear user experience
5. Performance
6. Delivery speed

Never trade tenant security or data integrity for speed.

## Scope discipline

- Implement only the requested task.
- Do not silently add billing, AI generation, rendering, analytics, or social publishing.
- Do not refactor unrelated areas unless required to complete the task safely.
- Document assumptions in the task summary.
- Preserve established architecture and naming conventions.

## Next.js rules

- Use the App Router.
- Use Server Components by default.
- Add `use client` only when browser APIs, local interactive state, or client hooks require it.
- Use Server Actions for application mutations when appropriate.
- Use Route Handlers for external APIs, callbacks, webhooks, downloads, or non-React responses.
- Follow the installed Next.js version’s current conventions.
- Treat `params`, `searchParams`, `cookies()`, and `headers()` according to the installed version’s async APIs.
- Use framework error, loading, and not-found conventions.
- Use `next/image` for application images.
- Avoid data waterfalls; parallelize independent reads.
- Default to the Node.js runtime unless a documented requirement favors Edge.

## TypeScript rules

- Strict mode is mandatory.
- Do not use `any` unless accompanied by a comment explaining why no safer type is possible.
- Validate untrusted input at runtime.
- Prefer shared domain types over repeated inline object shapes.
- Exhaustively handle enums and discriminated unions.

## Database and Supabase rules

- Every schema change requires a committed migration.
- Every tenant-owned table must have Row Level Security enabled.
- Policies must be explicit and testable.
- Browser code may use only public Supabase credentials.
- Service-role credentials are server-only.
- Never trust a workspace ID supplied by the browser without membership validation.
- Prefer database constraints for invariants.
- Use transactions for multi-table operations that must succeed together.
- Avoid destructive migrations unless the task explicitly requires them.

## Authentication rules

- Unauthenticated users must not access dashboard routes.
- Authenticated users who have not completed onboarding must be directed to onboarding.
- Users who completed onboarding should not be forced through it again.
- Authorization must be enforced server-side and in RLS, not only in the UI.

## UI rules

- Follow the Pulse design tokens.
- Build accessible forms with labels, descriptions, validation messages, and keyboard support.
- Include loading, empty, success, and error states.
- Do not use placeholder buttons that appear functional.
- Keep destructive actions visually distinct and require deliberate confirmation.
- Ensure desktop and mobile layouts remain usable.

## Testing requirements

For every task:

- Add or update tests for business logic.
- Add integration or end-to-end coverage for critical user flows.
- Add regression coverage for fixed bugs.
- Run linting, type checking, tests, and a production build.
- Report commands executed and results.

## Security requirements

- Never commit secrets.
- Never log access tokens, passwords, service-role keys, or sensitive user content.
- Sanitize filenames and validate MIME types.
- Use secure defaults for cookies and redirects.
- Protect against open redirects.
- Validate OAuth callback destinations.
- Avoid rendering untrusted HTML.

## Completion report

Every completed Codex task must include:

1. Summary of changes
2. Files added or changed
3. Database migrations and policies
4. Tests added
5. Commands executed
6. Known limitations
7. Manual setup steps
8. Screenshots or preview notes when UI changed

Do not report success when linting, tests, type checking, or build validation failed.
