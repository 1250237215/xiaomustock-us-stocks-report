# AI Relay Station Design

Date: 2026-03-26
Status: Approved in conversation, written spec pending final file review

## Summary

Build a production-ready first version of `ci-yuan-ai.com` inspired by the information architecture and product tone of `codex-for.me`, but with original branding, layout, copy, and implementation. The first release is an AI API relay sales site shell: a marketing website, account system, user dashboard, application flow, and admin console.

This release intentionally does not include real payment handling or real upstream API relay behavior. Instead, it provides the full operational shell needed to start acquiring users and handling manual approvals while preserving clear extension points for future payment and API features.

## Goals

- Launch a polished website on `ci-yuan-ai.com`
- Present plans and product benefits clearly
- Allow users to register and sign in
- Allow users to submit an activation application for a selected plan
- Allow administrators to review applications and manually activate user plans
- Provide a clean user dashboard and a useful admin console
- Keep the architecture simple enough for fast delivery and later expansion

## Non-Goals

- No live Alipay or WeChat payment integration
- No crypto payment integration
- No real upstream API relay or usage metering
- No automatic quota deduction
- No affiliate, coupon, ticketing, or invitation systems in v1

## Product Positioning

The site is positioned as an AI relay station or API access platform for users who want stable access, simple onboarding, and clear plan options. The product tone should feel trustworthy, efficient, and modern instead of flashy or overly consumerized.

## Users And Roles

### Visitor

- Browse the homepage, pricing page, and guide content
- Register or log in

### User

- Access a personal dashboard
- View current plan status
- Submit activation applications
- Review application history
- Read onboarding and usage guidance
- Edit basic profile information

### Admin

- Access the admin console
- Manage users
- Manage plans
- Review and process applications
- Publish announcements
- Edit basic site settings

## Experience And Visual Direction

The visual direction should take cues from the reference site's productized landing page plus dashboard feel, but the implementation must stay distinct.

### Design Principles

- Clean, bright base layout with restrained technology styling
- Strong headline hierarchy and clear conversion-focused sections
- Soft blue and cyan accents instead of copying the reference palette
- Large hero copy, rounded cards, subtle gradients, and light motion
- A more disciplined admin/dashboard style than the public marketing site

### Public Site Tone

- Confident but not aggressive
- Useful, practical, and transparent
- Focused on stability, ease of use, and onboarding clarity

### Dashboard Tone

- Dense enough to be useful
- Easy to scan
- Status-first interface with clear application state and current plan information

## Technical Approach

### Recommended Stack

- Frontend and server rendering: Next.js
- Styling: Tailwind CSS
- Authentication: Supabase Auth
- Database: Supabase Postgres
- Hosting: Vercel
- Domain: `ci-yuan-ai.com` bound to Vercel

### Why This Stack

- Fastest path to a polished web product
- Minimal infrastructure burden for auth and database
- Easy deployment and custom domain setup
- Clean upgrade path to future server APIs and background jobs

## Information Architecture

### Public Routes

- `/` homepage
- `/pricing` pricing and plans
- `/guide` onboarding and usage guide
- `/login`
- `/register`

### Authenticated User Routes

- `/dashboard` user overview
- `/dashboard/applications` application history and current requests
- `/dashboard/profile` profile settings
- `/dashboard/docs` user documentation placeholder

### Admin Routes

- `/admin` admin overview
- `/admin/users`
- `/admin/plans`
- `/admin/applications`
- `/admin/settings`

## Core User Flows

### Visitor To User

1. Visitor lands on the homepage
2. Visitor explores features and pricing
3. Visitor registers or signs in
4. User enters the dashboard

### User Activation Flow

1. User opens the dashboard
2. User chooses a plan
3. User submits an activation application with optional notes
4. Application is created with `pending` status
5. User sees the current status in the dashboard and application list

### Admin Review Flow

1. Admin opens the applications view
2. Admin reviews user, requested plan, and notes
3. Admin changes application status to `approved` or `rejected`
4. On approval, admin optionally assigns the user's current plan and expiry time
5. User dashboard reflects the latest status and plan state

## Page-Level Requirements

### Homepage

The homepage should include:

- A strong hero section with headline, subheadline, and primary CTA
- Trust or status indicators
- Feature/value sections
- Pricing preview or highlighted plans
- FAQ section
- Final CTA banner

### Pricing Page

The pricing page should:

- List available plans
- Show price text, quota text, and target audience
- Provide a clear CTA to sign in and apply

### Guide Page

The guide page should:

- Explain the activation process
- Explain what happens after approval
- Prepare users for future API or access instructions

### User Dashboard

The dashboard should emphasize:

- Account status
- Current plan
- Application status
- Announcements
- Quick action to submit a new application if allowed

### Admin Console

The admin interface should emphasize:

- Pending work first
- Simple tables and filters
- Safe status transitions
- Easy editing for plans and site text

## Data Model

### `profiles`

- `id`
- `email`
- `display_name`
- `role`
- `status`
- `current_plan_id`
- `plan_expires_at`
- `created_at`
- `updated_at`

Purpose:

- Stores user profile data, role, and current account state

### `plans`

- `id`
- `name`
- `slug`
- `description`
- `quota_text`
- `price_text`
- `status`
- `sort_order`
- `created_at`
- `updated_at`

Purpose:

- Stores the catalog of purchasable or activatable plans

### `applications`

- `id`
- `user_id`
- `plan_id`
- `message`
- `status`
- `review_note`
- `reviewed_by`
- `reviewed_at`
- `created_at`
- `updated_at`

Purpose:

- Tracks activation requests and admin decisions

### `announcements`

- `id`
- `title`
- `content`
- `status`
- `created_at`
- `updated_at`

Purpose:

- Shows operational or marketing notices on the dashboard and optionally the homepage

### `site_settings`

- `key`
- `value`
- `updated_at`

Purpose:

- Stores editable site-level configuration such as contact info or homepage copy fragments

## Permissions And Security

### Authentication

- Supabase Auth handles email/password authentication
- Server-side session checks protect authenticated routes

### Authorization

Two roles are sufficient for v1:

- `user`
- `admin`

### Row Level Security

Policies should ensure:

- Users can read and update only their own profile
- Users can create and view only their own applications
- Public users cannot write privileged data
- Admins can read and manage all relevant operational tables

### Server-Side Enforcement

Admin pages must verify role access on the server. Privileged mutations must go through server-side actions or route handlers rather than trusting hidden client controls.

## Content Management Scope

v1 should allow basic content changes without code edits:

- Plans
- Announcements
- Selected site settings such as support contact text or CTA labels

This is intentionally lightweight and should not become a full CMS in the first release.

## Deployment Strategy

### Environments

- Local development
- Production on Vercel

### Production Setup

- Deploy the Next.js app to Vercel
- Configure Supabase environment variables in Vercel
- Connect `ci-yuan-ai.com` and `www.ci-yuan-ai.com`
- Use Vercel-managed HTTPS certificates

### Domain Notes

The current domain is still parked at Spaceship. Production deployment requires updating DNS records so the root domain and `www` point to Vercel instead of the parking page.

## Expansion Path

The v1 structure must leave room for future features without redoing the foundation.

Planned future additions may include:

- Real payment orders and payment callbacks
- API keys and provider configuration
- Usage logs and quota accounting
- Recharge packages
- Support tickets or invitation systems

These should layer onto the existing user, plan, and application model rather than replace it.

## Risks And Mitigations

### Risk: Scope creep

Mitigation:

- Keep v1 focused on the shell and manual operations
- Defer payment and real API relay

### Risk: Admin privilege leaks

Mitigation:

- Enforce role checks both in route protection and database policies

### Risk: Weak onboarding clarity

Mitigation:

- Make the activation flow explicit in the homepage, pricing, and guide pages

## Acceptance Criteria

The first release is successful when:

- The site is deployed to Vercel
- `ci-yuan-ai.com` resolves to the new site
- Visitors can browse marketing pages
- Users can register and log in
- Users can submit activation applications
- Admins can review and update applications
- Users can see their application state and assigned plan in the dashboard
- Plans, announcements, and selected settings can be managed without code edits
