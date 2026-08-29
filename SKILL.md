---
name: lovable-skills-collection
description: >-
  Complete collection of 57 production-ready Lovable skills covering TanStack Query, Supabase, Stripe webhooks, SEO, pg_cron scheduling, accessibility, analytics, and more. Import once to access all skills.
---

# Lovable Skills Collection

**57 production-ready skills** for [Lovable.dev](https://lovable.dev) in a single importable package.

This is a curated collection of short markdown playbooks Lovable loads on demand to handle recurring work patterns consistently. Each skill solves a specific problem: TanStack Query patterns, Supabase RLS, Stripe webhooks, SEO optimization, background job scheduling, payment processing, accessibility compliance, and more.

---

## Quick Links

All skills are located in the `skills/` directory and can be imported individually from GitHub:

```
https://github.com/yougotsam/lovable-skills/tree/main/skills/<skill-name>
```

See full index below or the **[skills/README.md](skills/README.md)** for complete catalog with slash commands.

---

## All 57 Skills by Category

### Client Data Layer — TanStack Query (4 skills)

1. **tanstack-query-alternative** — Primary TanStack patterns — keys, defaults, fetchers, hooks
2. **tanstack-mutations-and-invalidation** — useMutation, invalidation strategies, optimistic + rollback
3. **tanstack-infinite-queries** — Cursor pagination, infinite scroll, virtualization
4. **tanstack-prefetch-and-hydration** — Hover prefetch, route loaders, SSR hydration

### TanStack Router and Start (2 skills)

5. **tanstack-start-server-routes** — File-based API routes + `createServerFn` for full-stack TanStack apps
6. **tanstack-router-data-loaders** — Typed routes, `ensureQueryData`, search-param schemas, suspense queries

### Backend — Supabase and Postgres (13 skills)

7. **supabase-database-design** — Tables, FKs, indexes, enums, money/time conventions
8. **supabase-auth-flows** — Sign up, sign in, OAuth, magic link, sessions
9. **supabase-rls-and-auth** — Row level security policies and patterns
10. **postgres-triggers-and-functions** — Triggers, `updated_at`, RPC, signup hook
11. **multi-tenant-backend** — Organizations, memberships, recursion-safe RLS
12. **edge-functions-and-webhooks** — Supabase edge functions, secrets, structure
13. **server-input-validation** — Zod on every server endpoint
14. **api-error-handling** — HTTP codes, JSON error shape, Supabase mapping
15. **rate-limiting-edge** — Fixed-window rate limits for login/signup/API
16. **background-jobs-and-cron** — Overview: `jobs` table, pg_cron, scheduled functions (decision guide)
17. **audit-logging-backend** — Append-only audit trail with proper actor tracking
18. **soft-delete-and-archiving** — `deleted_at`, partial unique indexes, restore
19. **postgres-full-text-search** — `tsvector`, GIN, search RPC, trigram fallback

### Postgres Scheduling — pg_cron (3 skills)

20. **pg-cron-scheduled-jobs** — Cron syntax, scheduling functions, monitoring, advisory locks, idempotency
21. **pg-cron-with-pg-net-edge** — Call Supabase Edge Functions from cron via `pg_net` + shared-secret auth
22. **pg-cron-recipes** — Cookbook: cleanups, retries, MV refresh, digests, anonymization

### Payments — Stripe (6 skills)

23. **pricing-and-billing** — Entry point: Checkout, portal, plan gating
24. **stripe-payment-webhooks** — Full handler with Deno-correct signature verification
25. **payment-webhook-idempotency** — Duplicate events, unique IDs, ordering
26. **payment-webhook-testing** — Stripe CLI, local Supabase, dashboard replay
27. **payment-failed-and-recovery** — `past_due`, grace period, dunning UX
28. **stripe-one-time-payment-webhooks** — Orders table, credits, refunds

### SEO — Technical (6 skills)

29. **seo-landing-page** — Entry point: metadata, headings, OG, SPA pitfalls
30. **seo-ssr-and-prerendering** — Populated HTML for crawlers via vite-ssg/prerender
31. **seo-meta-tags-spa** — Per-route title/meta with React 19 or helmet-async
32. **seo-structured-data** — Organization, Article, FAQ, BreadcrumbList JSON-LD
33. **seo-sitemap-generation** — Dynamic `sitemap.xml` from Supabase, robots.txt
34. **seo-core-web-vitals** — LCP, INP, CLS optimization for SPAs

### SEO — Programmatic (2 skills)

35. **programmatic-seo-pages** — Location, comparison, alternatives, integration templates
36. **programmatic-seo-content-quality** — Thin content gates, dedup, E-E-A-T, AI guardrails

### UI and UX (7 skills)

37. **shadcn-patterns** — Dialog, Sheet, DataTable, Sonner, navigation
38. **error-states-and-empty-ui** — Loading, empty, error on every list
39. **optimistic-updates** — Instant likes/toggles, delete-with-undo
40. **dashboard-charts-recharts** — KPI cards, theme-aware charts, server aggregation
41. **dark-mode-and-theming** — CSS variables, Tailwind, theme toggle, audit
42. **onboarding-copy** — First-run flows, tooltips, empty-state copy
43. **accessibility-pass** — Keyboard, focus, labels, contrast, ARIA

### Realtime, Migrations, Forms (3 skills)

44. **realtime-and-subscriptions** — Supabase Realtime with reconnect + cache merge
45. **migration-playbook** — Backward-compatible schema changes
46. **typed-api-hooks-forms** — SWR (alt) + Zod + react-hook-form patterns

### Files, Communications, i18n (3 skills)

47. **file-upload-storage** — Supabase Storage buckets, signed URLs, validation
48. **email-and-notifications** — Resend, react-email, deliverability, in-app bell
49. **i18n-multi-language** — i18next, Intl APIs, RTL, locale switching

### Ship, Quality, Performance (4 skills)

50. **lovable-ship-checklist** — Pre-launch gate with billing, a11y, secrets
51. **refactor-safe-diff** — Surgical changes, no behavior drift
52. **performance-budget** — LCP, INP, CLS, bundle, React profiling
53. **feature-flags-and-toggles** — DB-backed flags, rollouts, kill switches

### Growth and Operations (4 skills)

54. **analytics-events** — PostHog/GA4, naming, StrictMode guard
55. **release-notes** — Customer-facing changelog format
56. **support-reply** — Empathetic, structured customer responses
57. **lovable-prompting-playbook** — How to phrase work for Lovable so it ships

---

## Starter Packs

### Every Lovable + Supabase project
`tanstack-query-alternative` → `supabase-rls-and-auth` → `error-states-and-empty-ui` → `shadcn-patterns` → `typed-api-hooks-forms` → `lovable-ship-checklist`

### Backend / SaaS
`supabase-database-design` → `supabase-auth-flows` → `supabase-rls-and-auth` → `multi-tenant-backend` → `server-input-validation` → `api-error-handling` → `edge-functions-and-webhooks`

### Payments
`pricing-and-billing` → `stripe-payment-webhooks` → `payment-webhook-idempotency` → `payment-webhook-testing` → `payment-failed-and-recovery` → `stripe-one-time-payment-webhooks`

### Marketing Site / SEO
`seo-landing-page` → `seo-meta-tags-spa` → `seo-ssr-and-prerendering` → `seo-structured-data` → `seo-sitemap-generation` → `seo-core-web-vitals`

### Programmatic SEO
`programmatic-seo-pages` → `programmatic-seo-content-quality` → `seo-sitemap-generation` → `seo-ssr-and-prerendering`

### TanStack Query Mastery
`tanstack-query-alternative` → `tanstack-mutations-and-invalidation` → `tanstack-infinite-queries` → `tanstack-prefetch-and-hydration`

### TanStack Router / Start
`tanstack-router-data-loaders` → `tanstack-start-server-routes`

### Scheduled Jobs with pg_cron
`background-jobs-and-cron` → `pg-cron-scheduled-jobs` → `pg-cron-with-pg-net-edge` → `pg-cron-recipes`

---

## How to Use

### Import into Lovable

In **Lovable Settings → Skills → Add → Import from GitHub**, use:

```
https://github.com/yougotsam/lovable-skills/tree/lovable-import
```

This imports the entire collection. You can then enable/disable individual skills as needed.

### Reference Individual Skills

Each skill can also be imported separately:

```
https://github.com/yougotsam/lovable-skills/tree/main/skills/<skill-name>
```

### Use in Chat

Once imported, invoke skills with the slash command:

```
/tanstack-query-alternative Add useProjects with proper invalidation.

/stripe-payment-webhooks Implement webhook handler for subscription updates.

/seo-core-web-vitals Fix LCP and CLS on homepage.

/lovable-ship-checklist Review before Friday release.
```

Or describe the task naturally; Lovable auto-matches the right skill.

---

## Why This Collection

- **Production-tested** — Covers real-world traps: RLS recursion, Stripe Deno crypto, idempotent webhooks, SPA crawl issues, TanStack invalidation.
- **TanStack Query first** — Matches Lovable's default; SWR alternative included.
- **Six layers of SEO** — Meta tags, SSR, structured data, sitemap, Core Web Vitals, programmatic.
- **Concise** — Each skill small enough to load without bloating context.
- **Cross-referenced** — Skills point to companion skills for better composition.
- **Portable** — Same `SKILL.md` format as Claude, Cursor, and other Agent Skills implementations.
- **MIT-licensed** — Free to fork, adapt, and ship.

---

## Learn More

- **Full index with slash commands:** [skills/README.md](skills/README.md)
- **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md)
- **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- **License:** [MIT](LICENSE)

---

**Made with ❤️ for [Lovable.dev](https://lovable.dev) by [@VibeMastery](https://vibemastery.io/)**
