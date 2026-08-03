# Pulse v0.1 Product Specification

## 1. Product definition

Pulse by Obsceris is a multi-channel content-production workspace that transforms an initial idea into a structured, editable content project.

The long-term pipeline is:

> Idea → Research → Script → Scene Plan → Media → Voiceover → Captions → Music → Render → Review → Publish → Analyze

Pulse must prioritize user control, brand consistency, and transparent usage over one-click generation.

## 2. Primary goals

### Internal goal

Replace expensive and restrictive faceless-video services with an Obsceris-owned production system for:

- Obsceris After Dark
- Obsceris Mindset
- Obsceris Studios
- Future Obsceris channels and client brands

### Commercial goal

Convert the proven internal platform into a subscription SaaS product for creators, agencies, and small businesses.

## 3. Target users

### Initial user

The Obsceris owner and internal production team.

### Future users

- Solo creators
- Faceless channel operators
- Social-media managers
- Small businesses
- Marketing agencies
- Game developers and FiveM creators

## 4. Product principles

1. Every generated output remains editable.
2. Brand rules persist across projects.
3. Regenerating one scene must not require regenerating the entire project.
4. Provider integrations must be replaceable.
5. Generation cost and credit usage must be visible before execution.
6. User data must be isolated by workspace.
7. Long-running jobs must be queued and recoverable.
8. The internal version and SaaS version must share the same core architecture.

## 5. Pulse v0.1 scope

Pulse v0.1 is the application foundation. It does not yet produce finished videos.

### Included

- Public landing page
- Email/password authentication
- Optional Google authentication when configured
- User profile creation
- Workspace creation and membership
- Initial onboarding flow
- Brand profile creation and editing
- Content project creation and editing
- Project status workflow
- Dashboard navigation
- Secure file-upload foundation
- Database migrations
- Row-level data security
- Responsive dark-mode interface
- Error, loading, empty, and not-found states
- Automated linting, type checking, testing, and production build validation

### Excluded from v0.1

- AI script generation
- Research automation
- Image generation
- Text-to-speech
- Stock-media search
- Timeline editing
- Video rendering
- Direct social publishing
- Stripe billing
- Credit enforcement
- Analytics integrations
- Mobile application

These features receive placeholders only when needed to preserve navigation or schema extensibility.

## 6. Initial user journey

1. User visits the Pulse landing page.
2. User creates an account.
3. User verifies or completes authentication.
4. User enters a display name.
5. User creates a workspace.
6. User creates the first brand profile.
7. The default internal brand is Obsceris After Dark.
8. User creates a content project.
9. User selects platform, format, duration, and project status.
10. User reaches the project workspace prepared for later AI generation features.

## 7. Core entities

### Profile

Represents application-level user information linked to the authentication account.

Fields:

- id
- display_name
- avatar_url
- onboarding_completed_at
- created_at
- updated_at

### Workspace

Tenant boundary for brands, projects, assets, usage, and billing.

Fields:

- id
- name
- slug
- owner_user_id
- created_at
- updated_at

### Workspace membership

Fields:

- workspace_id
- user_id
- role: owner, admin, editor, viewer
- created_at

### Brand

Fields:

- id
- workspace_id
- name
- slug
- description
- primary_color
- secondary_color
- accent_color
- logo_url
- default_tone
- default_language
- audience_description
- content_rules
- prohibited_topics
- default_call_to_action
- status
- created_at
- updated_at

### Project

Fields:

- id
- workspace_id
- brand_id
- title
- working_topic
- target_platform
- aspect_ratio
- target_duration_seconds
- content_type
- status: idea, drafting, review, approved, rendering, completed, archived
- created_by
- created_at
- updated_at

### Project version

Reserved for future generated and manually edited content states.

Fields:

- id
- project_id
- version_number
- source_type
- content_json
- created_by
- created_at

### Asset

Reserved for uploads and generated media.

Fields:

- id
- workspace_id
- brand_id
- project_id
- asset_type
- storage_path
- original_filename
- mime_type
- byte_size
- source
- metadata_json
- created_by
- created_at

### Generation job

Reserved for asynchronous AI and rendering work.

Fields:

- id
- workspace_id
- project_id
- job_type
- provider
- status
- request_json
- result_json
- estimated_cost
- actual_cost
- error_message
- started_at
- completed_at
- created_at

## 8. Security requirements

- Enable Row Level Security for every tenant-owned table.
- A user may access workspace data only through an active membership.
- Owner-only operations must be enforced in the database and server code.
- Never expose service-role credentials to the browser.
- Validate all server inputs.
- Restrict uploads by type and size.
- Use signed or authenticated asset access where appropriate.
- Log sensitive administrative actions in later milestones.
- Store secrets only in environment variables.
- Provide `.env.example` with placeholders only.

## 9. Technical architecture

### Application

- Next.js App Router
- TypeScript with strict mode
- React Server Components by default
- Client Components only for interactivity that requires browser state
- Tailwind CSS
- Reusable component primitives

### Backend and data

- Supabase Auth
- Supabase Postgres
- Supabase Storage
- SQL migrations committed to the repository
- Row Level Security policies committed and reviewed with migrations

### Future media system

- Remotion compositions for programmable video templates
- Server-side or worker-based rendering
- FFmpeg for encoding and audio operations
- Queue-backed long-running generation jobs
- Provider adapter interfaces for text, images, voice, music, stock media, and video

### Deployment

- Web application deployable to Vercel
- Rendering worker deployable independently when introduced
- Preview deployments supported
- Environment validation performed during startup or build

## 10. Repository blueprint

```text
obsceris-pulse/
├── AGENTS.md
├── README.md
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── .env.example
├── .gitignore
├── apps/
│   └── web/
│       ├── src/
│       │   ├── app/
│       │   │   ├── (marketing)/
│       │   │   ├── (auth)/
│       │   │   ├── onboarding/
│       │   │   └── dashboard/
│       │   ├── components/
│       │   ├── features/
│       │   │   ├── auth/
│       │   │   ├── workspaces/
│       │   │   ├── brands/
│       │   │   └── projects/
│       │   ├── lib/
│       │   └── styles/
│       ├── public/
│       └── package.json
├── packages/
│   ├── database/
│   ├── shared/
│   ├── ui/
│   └── validation/
├── supabase/
│   ├── migrations/
│   └── seed.sql
├── docs/
└── tasks/
```

A future `apps/render-worker` and `packages/video` will be introduced during the rendering milestone rather than created prematurely.

## 11. Initial routes

### Public

- `/`
- `/privacy`
- `/terms`

### Authentication

- `/login`
- `/signup`
- `/forgot-password`
- `/auth/callback`

### Application

- `/onboarding`
- `/dashboard`
- `/dashboard/brands`
- `/dashboard/brands/new`
- `/dashboard/brands/[brandId]`
- `/dashboard/projects`
- `/dashboard/projects/new`
- `/dashboard/projects/[projectId]`
- `/dashboard/settings`

## 12. Brand and visual direction

### Product identity

- Name: Pulse by Obsceris
- Product title: Obsceris Pulse
- Tagline: One idea. Every channel.

### Interface direction

- Dark cinematic foundation
- Clean professional SaaS layout
- High contrast without excessive neon
- Compact navigation
- Spacious project work areas
- Clear job and project status indicators
- Accessible keyboard focus and color contrast

### Initial palette

- Background: `#080A0F`
- Surface: `#111522`
- Raised surface: `#181D2B`
- Primary: `#7C5CFF`
- Accent: `#22D3EE`
- Text: `#F5F7FA`
- Muted text: `#9AA4B2`
- Danger: `#EF4444`
- Success: `#22C55E`

Brand workspaces may later override preview colors without changing the main application shell.

## 13. Obsceris After Dark starter profile

- Name: Obsceris After Dark
- Description: Dark storytelling channel covering horror, mysteries, paranormal cases, urban legends, and unsettling historical events.
- Default tone: Suspenseful, cinematic, unsettling, and credible
- Default platform: TikTok and YouTube Shorts
- Default aspect ratio: 9:16
- Default duration: 45 seconds
- Audience: Viewers who enjoy concise horror, mystery, and dark-history storytelling
- Default CTA: Follow for another story after dark.
- Prohibited behavior: Fabricated real-world accusations presented as fact, graphic gore for shock value, copied scripts, and unlicensed media

## 14. Milestones

### Milestone 1 — Foundation

- Repository initialization
- Application shell
- Authentication
- Onboarding
- Workspaces and memberships
- Brand CRUD
- Project CRUD
- RLS policies
- Testing and deployment readiness

### Milestone 2 — Pulse Create

- Idea generation
- Hook generation
- Script generation
- Scene planning
- Titles, descriptions, captions, hashtags
- Provider abstraction
- Prompt and output versioning

### Milestone 3 — Pulse Studio

- Asset library
- Scene editor
- Voiceover generation
- Caption timing
- Music and effects
- Remotion preview
- Render-job queue
- MP4 export

### Milestone 4 — Internal production

- Obsceris After Dark templates
- Obsceris Mindset profile
- Obsceris Studios profile
- Generation-cost measurement
- Quality scoring
- Workflow refinements

### Milestone 5 — Commercial beta

- Stripe subscriptions
- Credit ledger
- Plan limits
- Team invitations
- Admin dashboard
- Terms and privacy controls
- Customer onboarding

## 15. v0.1 release criteria

Pulse v0.1 is complete when:

- A new user can sign up and authenticate.
- A new user can complete onboarding.
- Onboarding creates a workspace and membership.
- A user can create, edit, view, and archive a brand.
- A user can create, edit, view, and archive a project.
- A user cannot access another workspace’s records.
- Protected routes redirect unauthenticated users.
- Loading, empty, error, and not-found states exist.
- Linting passes.
- Type checking passes.
- Automated tests pass.
- The production build succeeds.
- Setup instructions allow a fresh installation without undocumented steps.
