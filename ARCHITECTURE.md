# CloseEdge Systems – Architecture (Phase 1 MVP)

CloseEdge Systems is a tailored fork of Twenty (AGPLv3) optimized for info-product sellers, coaches, and influencers.

- Frontend: React 18 + Vite (package: `packages/twenty-front`), augmented with Tailwind CSS for a dark-purple glassmorphism theme.
- Backend: NestJS + TypeORM (package: `packages/twenty-server`), GraphQL-first with REST surface for integrations.
- Shared: `packages/twenty-ui`, `packages/twenty-shared`.
- Monorepo: Nx + Yarn workspaces.

## High-level Components
- Kanban Pipeline: Opportunity board with drag/drop, customizable columns, webhooks on stage change.
- Unified Conversations: Inbox scaffold with provider abstraction (email/SMS/social DMs – stubs for Phase 1).
- Dashboard: Show rate, close rate, revenue by product/source (pie + bar charts), sample queries.
- Tasks & Notes: Per contact/opportunity with quick add, reminders, snooze.
- Integrations: Webhook endpoints for Zapier, Calendly hooks, Zoom meeting creation, Twilio click-to-call & logging (Phase 1 stubs with docs and working hooks).
- Automation: Visual workflow builder scaffold; hooks for triggers/actions.
- White-label: Configurable logo, brand color, and custom domains per instance.
- Security: TLS in deployments, password hashing (inherited), audit logs (inherited), RBAC basics (inherited + hardened).

## Data Model Extensions (Phase 1)
Tables to add via workspace migrations in `packages/twenty-server`:
- `campaigns` (id, title, type, start_date, end_date, budget, owner_id)
- `brand_partnerships` (id, brand_name, contact_id, deal_value, start_date, end_date, status)
- `content_schedule` (id, creator_id, platform, post_time, content_type, status, campaign_id)
- `revenue_line_items` (id, opportunity_id, amount, source, date, note)
- `audience_segments` (id, name, rules_json)
- `workflow_triggers` (id, name, trigger_json, actions_json)
- `call_logs` (id, contact_id, user_id, duration, recording_url, disposition)
- `notifications` (id, contact_id, type, status, sent_at)

These will be implemented as workspace-aware entities following the Twenty ORM conventions.

## APIs (Phase 1 Surface)
- GET `/api/opportunities` – list opportunities (filters, pagination)
- POST `/api/opportunities/:id/move-stage` – update stage, emit webhook, update conversion metrics
- POST `/api/calls` – log call (Twilio stub)
- POST `/api/webhooks/zapier` – Zapier generic inbound hook
- POST `/api/integrations/calendly/webhook` – Calendly webhook handler
- POST `/api/integrations/zoom/create-meeting` – Zoom meeting creation (stub)
- POST `/api/integrations/twilio/call` – click-to-call initiation (stub)

Implementation notes:
- Prefer GraphQL resolvers internally; expose targeted REST controllers under `/api/*` for external tools.
- Emit domain events for stage changes and log to audit timeline.

## Frontend Architecture
- Tailwind theme layer (dark-purple glassmorphism) added to `twenty-front` alongside existing Emotion styles.
- Utility classes: `.glass-card`, `.glass-panel`, `.glass-button`, ensuring accessible contrast.
- New routes/pages (Phase 1):
  - `/pipeline` – Kanban board (opportunities)
  - `/conversations` – Inbox scaffold
  - `/dashboard` – Metrics widgets
  - `/admin/branding` – White-label settings

## Deployment
- Local: Docker Compose (frontend + backend + Postgres + Redis). TLS is terminated by reverse proxy in production; local dev can run HTTP.
- Production: Vercel (frontend), Railway (backend + Postgres + Redis). Provide Railway template and minimal Vercel config.
- Domains: `crm.closeedge.co.uk` (app) and `www.closeedge.co.uk` (marketing). Document DNS and environment variables.

## Licensing
This repository is derived from Twenty (AGPLv3). If you operate CloseEdge as a networked service (SaaS), AGPL requires that the complete corresponding source code, including modifications, be made available to users. The README provides self-host instructions and a note about commercial licensing options.

## Testing & QA
- Unit tests for new components and endpoints.
- E2E smoke script `scripts/smoke_test.sh` to boot containers, hit health, create contact/opportunity, move stages, invoke Calendly/Zoom stubs, and verify metrics.

## Roadmap (Phase 2)
- Full provider integrations for email, SMS, social DMs.
- Admin panel to spin up branded client instances and manage white-label tenants.
- Deeper workflow engine with visual automation builder.
