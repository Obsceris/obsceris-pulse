# Codex Task 001 — Pulse Foundation

## Objective

Create the initial production-quality foundation for **Pulse by Obsceris**, starting from an empty repository or the current blank project directory.

The result must be a secure Next.js application with authentication, onboarding, workspace isolation, brand management, and project management. Do not implement AI generation, video rendering, billing, analytics, or social publishing in this task.

## Required stack

- Current stable Next.js with App Router
- React and TypeScript in strict mode
- pnpm workspace
- Tailwind CSS
- Accessible reusable UI components
- Supabase Auth
- Supabase Postgres
- Supabase Storage foundation
- SQL migrations
- Vitest or an equivalent current unit-testing framework
- Playwright or an equivalent current end-to-end framework

Use current mutually compatible package versions. Do not choose versions from memory without validating package compatibility through installation and build execution.

## Repository structure

Create:

```text
apps/web
packages/database
packages/shared
packages/ui
packages/validation
supabase/migrations
docs
tasks
```

Do not create the render worker yet.

## Application routes

Implement:

### Public

- `/`
- `/privacy`
- `/terms`

### Authentication

- `/login`
- `/signup`
- `/forgot-password`
- `/auth/callback`

### Authenticated

- `/onboarding`
- `/dashboard`
- `/dashboard/brands`
- `/dashboard/brands/new`
- `/dashboard/brands/[brandId]`
- `/dashboard/projects`
- `/dashboard/projects/new`
- `/dashboard/projects/[projectId]`
- `/dashboard/settings`

## Authentication behavior

- Support email/password signup and login.
- Add Google OAuth support behind environment configuration.
- Add password-reset flow.
- Protect dashboard routes on the server.
- Redirect unauthenticated users to login while preserving a safe intended destination.
- Prevent open redirects.
- Route authenticated users without completed onboarding to `/onboarding`.
- Route completed users away from onboarding to `/dashboard`.
- Create a profile record linked to the authenticated user.

## Onboarding behavior

The onboarding flow must collect:

- Display name
- Workspace name
- First brand name

On successful completion, atomically create:

- User profile update
- Workspace
- Owner membership
- Initial brand

Pre-fill the initial brand with **Obsceris After Dark** starter values when the user chooses the default suggestion, while allowing edits.

## Brand management

Implement brand list, create, view, edit, and archive behavior.

Brand fields:

- name
- slug
- description
- primary color
- secondary color
- accent color
- default tone
- default language
- audience description
- content rules
- prohibited topics
- default call to action
- status

Requirements:

- Slugs must be unique within a workspace.
- Archive instead of hard-delete in the user interface.
- Validate color values.
- Show useful empty and error states.

## Project management

Implement project list, create, view, edit, and archive behavior.

Project fields:

- brand
- title
- working topic
- target platform
- aspect ratio
- target duration in seconds
- content type
- status

Supported initial values:

- Platforms: TikTok, YouTube Shorts, Instagram Reels, YouTube
- Aspect ratios: 9:16, 16:9, 1:1
- Statuses: idea, drafting, review, approved, archived

Project pages should visibly reserve future sections for script, scenes, assets, and render history, but those sections must be clearly labeled as unavailable rather than presenting nonfunctional controls.

## Database schema

Create migrations for:

- profiles
- workspaces
- workspace_memberships
- brands
- projects
- project_versions
- assets
- generation_jobs

Use UUID primary keys and timestamps. Add appropriate foreign keys, unique constraints, indexes, and status constraints.

Implement `updated_at` behavior consistently.

## Row Level Security

Enable RLS on every application table.

Required policy behavior:

- Users can read and update their own profile.
- Workspace data is accessible only to active workspace members.
- Owners and admins may create and update brands and projects.
- Editors may create and update brands and projects unless a simpler initial policy is clearly documented.
- Viewers are read-only.
- Only owners may manage workspace membership or archive a workspace.
- Project versions, assets, and generation jobs inherit access through the parent workspace.

Do not rely solely on application checks. RLS must enforce tenant isolation.

## Storage foundation

Create and document a private `workspace-assets` bucket strategy.

Do not build a full upload interface in this task, but provide:

- Bucket migration or setup documentation
- Path convention: `{workspace_id}/{brand_id|unassigned}/{project_id|unassigned}/{uuid}-{safe_filename}`
- Server-side helper for validating future uploads
- Allowed initial media categories and configurable size limits

## User interface

Use the Pulse visual direction:

- Background `#080A0F`
- Surface `#111522`
- Raised surface `#181D2B`
- Primary `#7C5CFF`
- Accent `#22D3EE`
- Text `#F5F7FA`
- Muted text `#9AA4B2`

Requirements:

- Responsive sidebar/dashboard shell
- Accessible forms
- Keyboard-visible focus states
- Toast or inline mutation feedback
- Loading states
- Empty states
- Error states
- Global not-found state
- Avoid excessive motion
- Avoid generic AI-generated gradients and visual clutter

Landing-page copy:

- Product: Pulse by Obsceris
- Headline: One idea. Every channel.
- Supporting message: Create, organize, and eventually produce branded content from one intelligent workflow.
- Primary action: Start Building
- Secondary action: View the Pipeline

## Validation and architecture

- Use a shared validation package.
- Validate all mutations server-side.
- Keep database access in a clear server-only layer.
- Do not import server-only modules into Client Components.
- Use Server Components by default.
- Avoid unnecessary global client state.
- Keep workspace authorization reusable and centralized.
- Include environment validation.
- Add `.env.example` without real credentials.

## Documentation

Create or update:

- Root `README.md`
- Local setup instructions
- Supabase setup instructions
- Migration commands
- Test commands
- Build commands
- Environment-variable documentation
- Architecture overview
- RLS policy explanation
- Deployment notes for Vercel

Copy the provided `AGENTS.md`, product specification, and this task into the repository when they are not already present.

## Testing

At minimum, test:

- Validation schemas
- Workspace slug generation or validation
- Safe redirect handling
- Authorization helper behavior
- Onboarding completion logic
- Brand creation and editing
- Project creation and editing
- Unauthenticated dashboard redirect
- Onboarding redirect behavior
- Core happy-path flow with Playwright

Where practical, include tests or documented verification for tenant isolation and RLS policies.

## Required commands

The final repository must provide scripts equivalent to:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm test:e2e
pnpm build
```

Run all commands before reporting completion. If an external Supabase instance is required for an end-to-end step, provide a local or mocked alternative where reasonable and clearly identify what remains to be verified against the configured project.

## Acceptance criteria

The task is complete only when:

1. Dependencies install successfully.
2. The application runs locally.
3. Signup, login, logout, reset, and callback routes exist.
4. Protected routes enforce authentication.
5. Onboarding creates the workspace, owner membership, and first brand.
6. Brand CRUD works within authorized workspaces.
7. Project CRUD works within authorized workspaces.
8. Cross-workspace access is denied by RLS.
9. The interface follows the Pulse visual direction.
10. Linting passes.
11. Type checking passes.
12. Unit and integration tests pass.
13. End-to-end tests pass or any environment-blocked case is precisely documented.
14. The production build succeeds.
15. Setup documentation is complete.

## Explicit non-goals

Do not implement:

- OpenAI or other model calls
- Prompt generation
- Research tools
- Voice generation
- Image generation
- Stock media search
- Remotion compositions
- FFmpeg
- Render workers
- Social-media APIs
- Stripe
- Credit accounting
- Subscription plans
- Analytics dashboards
- Team invitation emails

## Completion response

Return:

- Implementation summary
- Architecture decisions
- Full list of changed files
- Migration summary
- RLS summary
- Test results with exact commands
- Build result
- Manual configuration steps
- Known limitations
- Recommended Task 002 scope
