# AI Relay Station Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and deploy a polished first version of `ci-yuan-ai.com` as an AI relay station shell with marketing pages, auth, user dashboard, application workflow, and admin console.

**Architecture:** Keep the repository root for docs and supporting files, and build the web product inside `site/`. The app will use Next.js App Router with route groups for public, auth, dashboard, and admin experiences. Supabase provides auth and Postgres storage, while server-side actions and route guards enforce role-aware behavior.

**Tech Stack:** Next.js, React, TypeScript, Tailwind CSS, Supabase Auth, Supabase Postgres, Zod, Vitest, React Testing Library, Vercel

---

## Assumptions

- The product code will live in `site/`
- Vercel will deploy with `site` as the project root directory
- The current untracked `sub2api-deploy/` directory remains untouched
- v1 uses manual approval instead of real payment or API relay

## File Structure

### Repository Root

- `docs/superpowers/specs/2026-03-26-ai-relay-station-design.md` - approved product spec
- `docs/superpowers/plans/2026-03-26-ai-relay-station.md` - this implementation plan
- `site/` - deployable Next.js application

### `site/`

- `package.json` - app scripts and dependencies
- `.gitignore` - ignores build output and local env files
- `.env.example` - required environment variables
- `README.md` - local setup, Supabase setup, deploy and DNS notes
- `middleware.ts` - session refresh and route guards
- `src/app/` - route groups and shared layouts
- `src/components/` - reusable UI primitives
- `src/features/marketing/` - homepage, pricing, and guide sections
- `src/features/auth/` - login and registration forms
- `src/features/dashboard/` - user dashboard features
- `src/features/admin/` - admin console features
- `src/lib/` - env parsing, auth helpers, Supabase clients, validation, utilities
- `src/test/` - shared test helpers
- `supabase/config.toml` - local Supabase CLI config
- `supabase/migrations/20260326190000_initial_schema.sql` - schema and RLS policies
- `supabase/seed.sql` - starter plans, admin account notes, and site content seeds

### Route Map

- `src/app/(marketing)/page.tsx`
- `src/app/(marketing)/pricing/page.tsx`
- `src/app/(marketing)/guide/page.tsx`
- `src/app/(auth)/login/page.tsx`
- `src/app/(auth)/register/page.tsx`
- `src/app/dashboard/page.tsx`
- `src/app/dashboard/applications/page.tsx`
- `src/app/dashboard/profile/page.tsx`
- `src/app/dashboard/docs/page.tsx`
- `src/app/admin/page.tsx`
- `src/app/admin/users/page.tsx`
- `src/app/admin/plans/page.tsx`
- `src/app/admin/applications/page.tsx`
- `src/app/admin/settings/page.tsx`

## Task 1: Scaffold The `site/` App And Test Harness

**Files:**
- Create: `site/package.json`
- Create: `site/next.config.ts`
- Create: `site/tsconfig.json`
- Create: `site/postcss.config.mjs`
- Create: `site/eslint.config.mjs`
- Create: `site/vitest.config.ts`
- Create: `site/vitest.setup.ts`
- Create: `site/.gitignore`
- Create: `site/src/app/layout.tsx`
- Create: `site/src/app/globals.css`
- Test: `site/src/test/smoke/root-layout.test.tsx`

- [ ] **Step 1: Scaffold the Next.js app in `site/`**

Run: `npm create next-app@latest site -- --ts --eslint --tailwind --src-dir --app --import-alias '@/*' --use-npm`
Expected: `site/` is created with a working App Router project.

- [ ] **Step 2: Install the test dependencies**

Run: `cd site && npm install -D vitest @vitest/coverage-v8 @testing-library/react @testing-library/jest-dom jsdom`
Expected: install completes without peer dependency errors.

- [ ] **Step 3: Write the failing smoke test for the root layout**

```tsx
import { render, screen } from "@testing-library/react";
import RootLayout from "@/app/layout";

test("root layout renders children and app metadata shell", () => {
  render(
    <RootLayout>
      <div>Shell Ready</div>
    </RootLayout>,
  );

  expect(screen.getByText("Shell Ready")).toBeInTheDocument();
});
```

- [ ] **Step 4: Run the smoke test to verify it fails for the right reason**

Run: `cd site && npx vitest run src/test/smoke/root-layout.test.tsx`
Expected: FAIL because the Vitest setup is not wired yet or the root layout does not match the test harness.

- [ ] **Step 5: Configure Vitest and make the root layout test pass**

```ts
// site/vitest.config.ts
import { defineConfig } from "vitest/config";
import path from "node:path";

export default defineConfig({
  test: {
    environment: "jsdom",
    setupFiles: ["./vitest.setup.ts"],
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

- [ ] **Step 6: Run the smoke test again**

Run: `cd site && npx vitest run src/test/smoke/root-layout.test.tsx`
Expected: PASS.

- [ ] **Step 7: Commit the scaffolding task**

```bash
git add site
git commit -m "feat: scaffold site app"
```

## Task 2: Establish The Shared Design System And Route Shells

**Files:**
- Create: `site/src/lib/site-config.ts`
- Create: `site/src/components/ui/container.tsx`
- Create: `site/src/components/ui/section-heading.tsx`
- Create: `site/src/components/ui/status-badge.tsx`
- Create: `site/src/components/layout/public-header.tsx`
- Create: `site/src/components/layout/public-footer.tsx`
- Create: `site/src/components/layout/dashboard-shell.tsx`
- Modify: `site/src/app/layout.tsx`
- Create: `site/src/app/(marketing)/layout.tsx`
- Create: `site/src/app/dashboard/layout.tsx`
- Create: `site/src/app/admin/layout.tsx`
- Test: `site/src/components/layout/public-header.test.tsx`

- [ ] **Step 1: Write the failing test for the public header navigation**

```tsx
import { render, screen } from "@testing-library/react";
import { PublicHeader } from "@/components/layout/public-header";

test("public header shows brand and main navigation", () => {
  render(<PublicHeader />);

  expect(screen.getByText("CiYuan AI")).toBeInTheDocument();
  expect(screen.getByRole("link", { name: "套餐" })).toHaveAttribute("href", "/pricing");
  expect(screen.getByRole("link", { name: "登录" })).toHaveAttribute("href", "/login");
});
```

- [ ] **Step 2: Run the header test to verify it fails**

Run: `cd site && npx vitest run src/components/layout/public-header.test.tsx`
Expected: FAIL because the layout components and site config do not exist yet.

- [ ] **Step 3: Implement shared branding tokens and route shells**

```ts
// site/src/lib/site-config.ts
export const siteConfig = {
  name: "CiYuan AI",
  description: "稳定清晰的 AI relay station",
  supportEmail: "support@ci-yuan-ai.com",
};
```

- [ ] **Step 4: Add global design tokens and shell layouts**

Implementation notes:
- define CSS variables in `site/src/app/globals.css`
- build a bright marketing shell with blue/cyan gradients
- create clean dashboard/admin shells with a left nav and top status area

- [ ] **Step 5: Run the header test and the original smoke test**

Run: `cd site && npx vitest run src/components/layout/public-header.test.tsx src/test/smoke/root-layout.test.tsx`
Expected: PASS.

- [ ] **Step 6: Commit the shared shell task**

```bash
git add site/src site/src/app site/src/components site/src/lib
git commit -m "feat: add shared site shells"
```

## Task 3: Add Environment Parsing, Supabase Clients, And Route Guards

**Files:**
- Create: `site/.env.example`
- Create: `site/src/lib/env.ts`
- Create: `site/src/lib/supabase/browser.ts`
- Create: `site/src/lib/supabase/server.ts`
- Create: `site/src/lib/auth/session.ts`
- Create: `site/src/lib/auth/guards.ts`
- Modify: `site/middleware.ts`
- Test: `site/src/lib/auth/guards.test.ts`
- Test: `site/src/lib/env.test.ts`

- [ ] **Step 1: Write the failing tests for env parsing and role checks**

```ts
import { describe, expect, test } from "vitest";
import { canAccessAdmin } from "@/lib/auth/guards";

describe("canAccessAdmin", () => {
  test("returns true only for admins", () => {
    expect(canAccessAdmin({ role: "admin" })).toBe(true);
    expect(canAccessAdmin({ role: "user" })).toBe(false);
  });
});
```

- [ ] **Step 2: Run the auth helper tests to verify they fail**

Run: `cd site && npx vitest run src/lib/auth/guards.test.ts src/lib/env.test.ts`
Expected: FAIL because auth guard helpers and env parsing are not implemented.

- [ ] **Step 3: Implement env parsing and Supabase client helpers**

```ts
// site/src/lib/env.ts
import { z } from "zod";

export const envSchema = z.object({
  NEXT_PUBLIC_SUPABASE_URL: z.string().url(),
  NEXT_PUBLIC_SUPABASE_ANON_KEY: z.string().min(1),
  SUPABASE_SERVICE_ROLE_KEY: z.string().min(1),
});
```

- [ ] **Step 4: Implement route/session guards**

Implementation notes:
- `middleware.ts` refreshes sessions and redirects anonymous users away from `/dashboard` and `/admin`
- `guards.ts` exposes `canAccessAdmin` and `canAccessDashboard`
- `session.ts` centralizes the current user/profile fetch logic

- [ ] **Step 5: Run the auth/env tests**

Run: `cd site && npx vitest run src/lib/auth/guards.test.ts src/lib/env.test.ts`
Expected: PASS.

- [ ] **Step 6: Commit the auth infrastructure task**

```bash
git add site/.env.example site/middleware.ts site/src/lib
git commit -m "feat: add supabase auth infrastructure"
```

## Task 4: Create The Database Schema, RLS Policies, And Seed Content

**Files:**
- Create: `site/supabase/config.toml`
- Create: `site/supabase/migrations/20260326190000_initial_schema.sql`
- Create: `site/supabase/seed.sql`
- Create: `site/src/lib/types/database.ts`
- Create: `site/src/lib/validations/application.ts`
- Create: `site/src/features/plans/server/plan-service.ts`
- Create: `site/src/features/applications/server/application-service.ts`
- Test: `site/src/features/applications/server/application-service.test.ts`

- [ ] **Step 1: Write the failing test for activation request validation**

```ts
import { describe, expect, test } from "vitest";
import { applicationInputSchema } from "@/lib/validations/application";

describe("applicationInputSchema", () => {
  test("requires a plan id", () => {
    const result = applicationInputSchema.safeParse({ planId: "" });
    expect(result.success).toBe(false);
  });
});
```

- [ ] **Step 2: Run the application service test to verify it fails**

Run: `cd site && npx vitest run src/features/applications/server/application-service.test.ts`
Expected: FAIL because the validation and service layer do not exist yet.

- [ ] **Step 3: Implement the initial SQL schema and RLS**

Implementation notes for `20260326190000_initial_schema.sql`:
- create `profiles`, `plans`, `applications`, `announcements`, `site_settings`
- add `user` and `admin` role handling
- add foreign keys from `applications.plan_id` and `applications.user_id`
- enable RLS on all mutable tables
- create policies so users see only their own records and admins can manage all records

- [ ] **Step 4: Implement the TypeScript validation and service layer**

```ts
// site/src/lib/validations/application.ts
import { z } from "zod";

export const applicationInputSchema = z.object({
  planId: z.string().uuid(),
  message: z.string().trim().max(600).optional().default(""),
});
```

- [ ] **Step 5: Seed starter content**

Seed data should include:
- three starter plans
- one published announcement
- basic site settings such as support email and homepage CTA copy

- [ ] **Step 6: Run the validation/service tests**

Run: `cd site && npx vitest run src/features/applications/server/application-service.test.ts`
Expected: PASS.

- [ ] **Step 7: Lint the Supabase project files**

Run: `cd site && npx supabase db lint`
Expected: no SQL lint errors.

- [ ] **Step 8: Commit the schema task**

```bash
git add site/supabase site/src/lib/types site/src/lib/validations site/src/features
git commit -m "feat: add relay station schema"
```

## Task 5: Build The Marketing Pages

**Files:**
- Create: `site/src/features/marketing/components/hero.tsx`
- Create: `site/src/features/marketing/components/feature-grid.tsx`
- Create: `site/src/features/marketing/components/pricing-preview.tsx`
- Create: `site/src/features/marketing/components/faq-list.tsx`
- Create: `site/src/features/marketing/components/final-cta.tsx`
- Create: `site/src/app/(marketing)/page.tsx`
- Create: `site/src/app/(marketing)/pricing/page.tsx`
- Create: `site/src/app/(marketing)/guide/page.tsx`
- Test: `site/src/features/marketing/components/pricing-preview.test.tsx`

- [ ] **Step 1: Write the failing test for the pricing preview section**

```tsx
import { render, screen } from "@testing-library/react";
import { PricingPreview } from "@/features/marketing/components/pricing-preview";

test("pricing preview renders supplied plans", () => {
  render(
    <PricingPreview
      plans={[
        { id: "1", name: "Starter", priceText: "¥29 / 月", quotaText: "轻量体验" },
      ]}
    />,
  );

  expect(screen.getByText("Starter")).toBeInTheDocument();
  expect(screen.getByText("¥29 / 月")).toBeInTheDocument();
});
```

- [ ] **Step 2: Run the marketing component test to verify it fails**

Run: `cd site && npx vitest run src/features/marketing/components/pricing-preview.test.tsx`
Expected: FAIL because the pricing components do not exist yet.

- [ ] **Step 3: Implement the marketing components**

Implementation notes:
- hero with bold headline and dual CTA
- feature grid focused on stability, onboarding, and transparent plans
- pricing cards populated from plan data
- FAQ with common approval-flow questions

- [ ] **Step 4: Implement the homepage, pricing page, and guide page**

Implementation notes:
- homepage uses the full storytelling stack
- pricing page expands each plan and links to registration
- guide page explains manual application and approval flow

- [ ] **Step 5: Run the marketing test suite**

Run: `cd site && npx vitest run src/features/marketing/components/pricing-preview.test.tsx`
Expected: PASS.

- [ ] **Step 6: Validate the pages render in the browser build**

Run: `cd site && npm run build`
Expected: Next.js production build completes successfully.

- [ ] **Step 7: Commit the marketing pages**

```bash
git add site/src/app/(marketing) site/src/features/marketing
git commit -m "feat: add marketing pages"
```

## Task 6: Build Login, Registration, And Profile Bootstrapping

**Files:**
- Create: `site/src/features/auth/components/login-form.tsx`
- Create: `site/src/features/auth/components/register-form.tsx`
- Create: `site/src/features/auth/server/register-user.ts`
- Create: `site/src/features/auth/server/login-user.ts`
- Create: `site/src/lib/validations/auth.ts`
- Create: `site/src/app/(auth)/login/page.tsx`
- Create: `site/src/app/(auth)/register/page.tsx`
- Test: `site/src/features/auth/server/register-user.test.ts`

- [ ] **Step 1: Write the failing test for registration payload validation**

```ts
import { describe, expect, test } from "vitest";
import { registerInputSchema } from "@/lib/validations/auth";

describe("registerInputSchema", () => {
  test("requires email and password", () => {
    const result = registerInputSchema.safeParse({ email: "", password: "" });
    expect(result.success).toBe(false);
  });
});
```

- [ ] **Step 2: Run the auth registration tests to verify they fail**

Run: `cd site && npx vitest run src/features/auth/server/register-user.test.ts`
Expected: FAIL because the validation and server actions do not exist yet.

- [ ] **Step 3: Implement the auth validation and server actions**

Implementation notes:
- validate email/password and optional display name
- sign up through Supabase Auth
- ensure a matching `profiles` row exists after registration
- normalize friendly errors for duplicate emails and invalid credentials

- [ ] **Step 4: Implement the login and registration pages**

Implementation notes:
- keep forms simple and conversion focused
- include links between login and register
- redirect successful auth to `/dashboard`

- [ ] **Step 5: Run the auth tests**

Run: `cd site && npx vitest run src/features/auth/server/register-user.test.ts`
Expected: PASS.

- [ ] **Step 6: Commit the auth pages**

```bash
git add site/src/features/auth site/src/app/(auth) site/src/lib/validations/auth.ts
git commit -m "feat: add auth flows"
```

## Task 7: Build The User Dashboard And Application Workflow

**Files:**
- Create: `site/src/features/dashboard/components/account-status-card.tsx`
- Create: `site/src/features/dashboard/components/application-form.tsx`
- Create: `site/src/features/dashboard/components/application-history-table.tsx`
- Create: `site/src/features/dashboard/components/announcement-list.tsx`
- Create: `site/src/features/dashboard/server/submit-application.ts`
- Create: `site/src/features/dashboard/server/get-dashboard-data.ts`
- Create: `site/src/app/dashboard/page.tsx`
- Create: `site/src/app/dashboard/applications/page.tsx`
- Create: `site/src/app/dashboard/profile/page.tsx`
- Create: `site/src/app/dashboard/docs/page.tsx`
- Test: `site/src/features/dashboard/server/submit-application.test.ts`

- [ ] **Step 1: Write the failing test for duplicate pending applications**

```ts
import { describe, expect, test } from "vitest";
import { canCreateApplication } from "@/features/dashboard/server/submit-application";

describe("canCreateApplication", () => {
  test("blocks a second pending request", () => {
    expect(
      canCreateApplication([
        { id: "1", status: "pending" },
      ]),
    ).toBe(false);
  });
});
```

- [ ] **Step 2: Run the dashboard server tests to verify they fail**

Run: `cd site && npx vitest run src/features/dashboard/server/submit-application.test.ts`
Expected: FAIL because the dashboard server logic does not exist yet.

- [ ] **Step 3: Implement dashboard data loading and mutation logic**

Implementation notes:
- fetch profile, plan, applications, announcements
- enforce one open pending application at a time
- write new application records as `pending`

- [ ] **Step 4: Implement the dashboard pages and components**

Implementation notes:
- overview page shows current plan and account status
- applications page combines the form and history table
- profile page exposes editable display name and contact fields
- docs page explains the current manual approval workflow

- [ ] **Step 5: Run the dashboard tests**

Run: `cd site && npx vitest run src/features/dashboard/server/submit-application.test.ts`
Expected: PASS.

- [ ] **Step 6: Verify production build after dashboard integration**

Run: `cd site && npm run build`
Expected: PASS.

- [ ] **Step 7: Commit the dashboard task**

```bash
git add site/src/features/dashboard site/src/app/dashboard
git commit -m "feat: add user dashboard"
```

## Task 8: Build The Admin Console And Manual Approval Tools

**Files:**
- Create: `site/src/features/admin/components/admin-summary-cards.tsx`
- Create: `site/src/features/admin/components/users-table.tsx`
- Create: `site/src/features/admin/components/plans-table.tsx`
- Create: `site/src/features/admin/components/applications-table.tsx`
- Create: `site/src/features/admin/components/settings-form.tsx`
- Create: `site/src/features/admin/server/review-application.ts`
- Create: `site/src/features/admin/server/update-plan.ts`
- Create: `site/src/features/admin/server/update-settings.ts`
- Create: `site/src/features/admin/server/get-admin-data.ts`
- Create: `site/src/app/admin/page.tsx`
- Create: `site/src/app/admin/users/page.tsx`
- Create: `site/src/app/admin/plans/page.tsx`
- Create: `site/src/app/admin/applications/page.tsx`
- Create: `site/src/app/admin/settings/page.tsx`
- Test: `site/src/features/admin/server/review-application.test.ts`

- [ ] **Step 1: Write the failing test for application review transitions**

```ts
import { describe, expect, test } from "vitest";
import { nextApplicationStatus } from "@/features/admin/server/review-application";

describe("nextApplicationStatus", () => {
  test("allows admins to approve a pending application", () => {
    expect(nextApplicationStatus("pending", "approve")).toBe("approved");
  });
});
```

- [ ] **Step 2: Run the admin review tests to verify they fail**

Run: `cd site && npx vitest run src/features/admin/server/review-application.test.ts`
Expected: FAIL because the admin server logic does not exist yet.

- [ ] **Step 3: Implement the admin server logic and role enforcement**

Implementation notes:
- require admin role before every mutation
- allow application approve/reject actions with review notes
- on approval, update the user's current plan and optional expiry date
- allow plan and setting edits through validated server actions

- [ ] **Step 4: Implement the admin pages**

Implementation notes:
- admin overview shows pending counts and recent requests
- users page shows role, status, current plan, and expiry
- plans page supports create/update/archive
- applications page supports review actions
- settings page edits site copy and support contact info

- [ ] **Step 5: Run the admin tests**

Run: `cd site && npx vitest run src/features/admin/server/review-application.test.ts`
Expected: PASS.

- [ ] **Step 6: Run a full unit test pass**

Run: `cd site && npx vitest run`
Expected: PASS with all tests green.

- [ ] **Step 7: Commit the admin console**

```bash
git add site/src/features/admin site/src/app/admin
git commit -m "feat: add admin console"
```

## Task 9: Finish Production Readiness, Deployment, And Domain Binding

**Files:**
- Create: `site/README.md`
- Modify: `site/.env.example`
- Create: `site/src/app/not-found.tsx`
- Create: `site/src/app/error.tsx`
- Create: `site/src/app/loading.tsx`
- Create: `site/src/lib/metadata.ts`
- Test: `site/src/lib/metadata.test.ts`

- [ ] **Step 1: Write the failing test for site metadata generation**

```ts
import { describe, expect, test } from "vitest";
import { buildMetadata } from "@/lib/metadata";

describe("buildMetadata", () => {
  test("uses the production domain", () => {
    expect(buildMetadata().metadataBase?.toString()).toContain("ci-yuan-ai.com");
  });
});
```

- [ ] **Step 2: Run the metadata test to verify it fails**

Run: `cd site && npx vitest run src/lib/metadata.test.ts`
Expected: FAIL because the metadata helper is not implemented yet.

- [ ] **Step 3: Implement metadata, loading, error, and not-found states**

Implementation notes:
- centralize title/description/Open Graph defaults in `metadata.ts`
- add polished fallback states that match the product style

- [ ] **Step 4: Document local setup and production deployment**

`site/README.md` should cover:
- install dependencies
- create Supabase project
- apply schema and seeds
- set Vercel environment variables
- choose `site` as the Vercel root directory
- bind `ci-yuan-ai.com` and `www.ci-yuan-ai.com`
- update Spaceship DNS to point at Vercel

- [ ] **Step 5: Run the metadata test and a final production build**

Run: `cd site && npx vitest run src/lib/metadata.test.ts && npm run build`
Expected: PASS.

- [ ] **Step 6: Deploy to Vercel**

Run: `cd site && npx vercel --prod`
Expected: a production deployment URL is returned.

- [ ] **Step 7: Bind the custom domain**

Run: `cd site && npx vercel domains add ci-yuan-ai.com`
Expected: Vercel accepts the domain or reports the exact DNS records needed.

- [ ] **Step 8: Update Spaceship DNS**

Expected records after deployment:
- root `@` A record points to the Vercel value shown in the Vercel dashboard
- `www` CNAME points to the Vercel target shown in the Vercel dashboard

- [ ] **Step 9: Commit the production readiness work**

```bash
git add site/README.md site/src/app site/src/lib/metadata.ts site/src/lib/metadata.test.ts site/.env.example
git commit -m "feat: prepare relay station for production"
```

## Verification Checklist

- `cd site && npx vitest run`
- `cd site && npm run lint`
- `cd site && npm run build`
- verify anonymous users are redirected away from `/dashboard`
- verify non-admin users are redirected away from `/admin`
- verify a user can create one pending application
- verify an admin can approve or reject an application
- verify the approved user's dashboard reflects the assigned plan
- verify production deploy succeeds on Vercel
- verify `ci-yuan-ai.com` and `www.ci-yuan-ai.com` resolve to the Vercel deployment

## Notes For Execution

- Keep the design original even though the structure is inspired by the reference site
- Prefer server-side data loading for dashboard and admin pages
- Keep role checks centralized in helpers so policy drift stays low
- Do not add payment or real API relay code during v1 execution
