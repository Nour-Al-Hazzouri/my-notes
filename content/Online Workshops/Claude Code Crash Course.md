---
title: Claude Code Crash Course
type: workshop
instructor: Khaled Frayji
date: 2026-11-28
tags:
  - workshop
  - claude-code
  - agentic-engineering
  - ai
  - nextjs
  - next
  - full-stack
  - e-commerce
source: Techtalks
status: complete
---

## Overview

> [!info] Session Info
> **Instructor:** Khaled Frayji
> **Prerequisite:** Basic web development knowledge
> **Recording / Slides:** [[TechTalks-Claude-Code-Field-Guide.pdf]] — Claude Code guide with useful commands, prompts, and tips

A crash course on agentic engineering with Claude Code. The workshop walks through building a full-stack e-commerce store ("Bijou") from scratch using AI agents — covering project setup, design systems, permissions, skills, testing, database migration, parallel subagents, monitoring, and deployment.

> [!important]
> This note focuses on the **steps and concepts** behind building a full-stack project with an AI agent, not on replicating the exact same prompts. The prompts are included as a reference to understand the idea and approach behind each step.

## Table of Contents

- [[#Where We Are in 2026 — Agentic Engineering]]
- [[#Agent vs Chatbot vs LLM]]
- [[#Planning Before Building — PRD and MVP]]
- [[#Tech Stack Rationale]]
- [[#Step 1 — Project Setup (Prompt 1)]]
- [[#How Claude Code Works]]
- [[#Step 2 — Design System and First Visual Version (Prompt 2)]]
- [[#Step 3 — Permissions (Prompt 3)]]
- [[#Context Window and CLAUDE.md]]
- [[#Step 4 — Product Page (Prompt 4)]]
- [[#Worktrees — Parallel Sessions]]
- [[#Step 5 — Skills (Prompt 5)]]
- [[#Step 6 — Playwright Setup (Prompt 6)]]
- [[#Step 7 — Hooks (Prompt 7)]]
- [[#Step 8 — Database Layer Plan (Prompt 8)]]
- [[#Step 9 — Database + Checkout with Parallel Subagents (Prompt 9)]]
- [[#Step 10 — Sentry Monitoring and Deployment (Prompt 10)]]
- [[#Step 10b — Fix the Latest Sentry Error (Prompt 10b)]]
- [[#Final Project Structure]]
- [[#Q&A]]

---

## Where We Are in 2026 — Agentic Engineering

In 2026 we are no longer software engineers in the traditional sense — we are **agentic engineers**. Our job is evolving: we are not writing every line of code; AI is better than any of us at writing code. We are responsible for **guiding AI to build correct systems**.

Writing prompts to build software without engineering discipline is **vibe coding**. Agentic engineers, on the other hand, give AI tools and instructions, review generated code, validate results, and take responsibility for performance, security, and outcomes.

Engineering today is about **knowing what to build and how to build it**. In big companies, teams sometimes spend weeks just planning before writing any code — that is the real skill.

The future belongs to those who can engineer with AI and ship **production-ready software**. Making code run is not the same as making it production-ready.

> [!tip] Side Note — Skills and Interviews
> In companies before, an interview was about having you code to demonstrate your skills. Nowadays you get a codebase with access to AI, and they evaluate whether you can navigate through it and add new features. Assignments now give very limited time and expect you to use AI.
>
> You are no longer required to write code from scratch, but you must be an engineer who understands the problem and can orchestrate agents to solve it. Having fundamentals is still important to understand what you are doing.

---

## Agent vs Chatbot vs LLM

- The **LLM** is the model itself (GPT, Claude).
- The **chatbot** is the conversational interface (ChatGPT, Claude AI).
- The **agent tool** is the agentic coding environment (Codex, Claude Code).

---

## Planning Before Building — PRD and MVP

When joining a company, you don't immediately start working on all requirements. You start with a **PRD (Product Requirements Document)** to define an MVP and know how to proceed.

This doesn't have to be from scratch — you can research an already-existing project to use as context and build something similar. The more context you provide, the better the result: SEO, caching, color palette, performance, etc. All of this is considered before sending prompts.

---

## Tech Stack Rationale

Based on the project, the data is relational, so SQL is needed — **PostgreSQL** is chosen.

React is UI only, so for a full-stack app, **Next.js** is used instead.

| Tool / Library  | Purpose                                                       |
| --------------- | ------------------------------------------------------------- |
| **Drizzle ORM** | Write SQL queries (select, insert, etc.) in JS/TS             |
| **Better Auth** | JS/TS authentication library with built-in providers (Google, GitHub, email/password) |
| **Vercel Blob** | Store data (like images) that can't go in the database        |
| **Zod**         | TS library for client- and server-side validation             |
| **shadcn/ui**   | UI component library (with Tailwind)                          |

---

## Step 1 — Project Setup (Prompt 1)

Initialize the Next.js project with the full stack wiring.

```text
Set up a Next.js project called "bijou" (an online luxury fashion store) in the current (empty) folder, using pnpm only.

Stack: Next.js (App Router, TypeScript, no src folder), Neon Postgres + Drizzle ORM, Better Auth (email/password), Tailwind + shadcn/ui, Vercel Blob.

Scope: project structure, dependencies, configuration, .env.example and minimal wiring ONLY.

1. pnpm create next-app@latest . --typescript --tailwind --eslint --app --no-src-dir --import-alias "@/*" --use-pnpm --yes
2. pnpm add drizzle-orm @neondatabase/serverless better-auth @vercel/blob zod, and pnpm add -D drizzle-kit. If pnpm ignores build scripts, allow them via onlyBuiltDependencies (not the interactive approve-builds).
3. pnpm dlx shadcn@latest init (no components yet). Keep the default theme; we design the brand in the next prompt.
4. Minimal wiring:
   - lib/env.ts: zod validation for DATABASE_URL, BETTER_AUTH_SECRET, BETTER_AUTH_URL, BLOB_READ_WRITE_TOKEN, NEXT_PUBLIC_APP_URL
   - db/index.ts (Drizzle + Neon http client), db/schema.ts (empty), drizzle.config.ts
   - lib/auth.ts (betterAuth + drizzle adapter, emailAndPassword on), app/api/auth/[...all]/route.ts, lib/auth-client.ts
   - lib/blob.ts (small wrapper around put())
5. .env.example with a one-line comment per variable on where to get it. Keep .env* files (except .env.example) in .gitignore.
6. Scripts: db:generate, db:migrate, db:push, db:studio, typecheck. Short README.

Do NOT build features, auth pages, database tables, UI, payments or deployment.

Finish: run pnpm lint, pnpm typecheck and pnpm build (must pass without a real .env), then summarise the folder tree and my next steps.
```

The prompt tells AI the scripts to set up the app, the configs to create, and the exact scope boundary.

---

## How Claude Code Works

> [!note] Side Note — Agentic Loop
> Claude AI (the chatbot) is used for vibe coding. Claude Code is an **agent** that keeps working and trying until results are as intended.
>
> The **agentic loop** is the core workflow for most requests: Claude Code reads, writes, runs tools, checks results, and loops back if something fails. If a test is failing, it uses the error as new context to fix the issue. Every new piece of information becomes context for the next iteration.
>
> Claude Code may use tools such as file read/write, bash commands, web search, and web fetch. Its default capabilities before further configuration include these built-in tools.

---

## Step 2 — Design System and First Visual Version (Prompt 2)

Having a **design system document** is very important — in one session the agent might use one style, but in another session it might apply different styling. Consistency in design is more professional and saves time later.

```text
Study <https://www.mytheresa.com> as a VISUAL and UX REFERENCE ONLY, then build the first visual version of Bijou, our online luxury fashion store, so we can see it in the browser.

Rules:
- Learn its layout, typography, spacing, navigation and shopping flow. Never copy its text, product photos, brand names, logo, colours or fonts.
- Our brand is Bijou: create an original, classy, minimal luxury look inspired by the reference: a black, white and warm-neutral palette, an elegant serif wordmark "Bijou" and serif headings (a free Google Font such as Cormorant Garamond), a clean sans-serif for body text, and generous white space. Tailwind + shadcn/ui. Prices in USD.

1. Research: look at the home page, a category (product listing) page and a product page at 375px, 768px and 1280px. If a page won't load, tell me, then use web search and common luxury e-commerce patterns instead.
2. Write a short docs/design-system.md: colour tokens (light/dark, mapped to shadcn variables), a free Google Font and type scale, spacing, radius, breakpoints, grid columns per breakpoint, and specs for header, mega menu, product card, filters and buttons.
3. Apply it: set the theme tokens in app/globals.css and load the font with next/font.
4. Show me a short plan, WAIT for my approval, then build with typed mock data in lib/mock-data.ts (6 categories such as Women, Men, Kids, Shoes, Bags, Accessories; 24 products with made-up brand names, sizes, colours, USD prices, some on sale; use Unsplash for the mock product and hero images via stable images.unsplash.com image URLs, not local placeholder images):
   - Header: "Bijou" serif wordmark, category navigation, search, wishlist and cart icons with a count; mobile menu in a Sheet
   - Home (/): hero banner, shop-by-category tiles, "New arrivals" product grid, footer with newsletter field (visual only)
   - Catalog (/shop and /shop/[category]): filters (category, brand, size, price range) as a sidebar on desktop and a sheet on mobile, sort dropdown, product count, product grid, empty state
   - Product card: image (second image on hover), brand, name, price with sale price, wishlist heart (visual only)
   - Loading skeletons for both pages
5. Accessible and mobile first (375 / 768 / 1280px, no horizontal scroll). No database, API, auth, payments, camera or uploads. Cards link to /products/[slug], which we build later.

Finish: pnpm lint, typecheck and build pass. Run pnpm dev and tell me which URLs to open.
```

When this prompt runs, the main session works and **multi-threading** takes place — multiple processes run in the background (fetching data, building the site, etc.).

After Prompt 2 finishes and the design system is in place, the `start` command is given to begin building the pages.

---

## Step 3 — Permissions (Prompt 3)

Claude Code sometimes asks if it can perform specific actions. All actions fall into three categories: **allowed**, **denied**, and **ask** (requires your approval to proceed).

**Permissions are not instructions.** Permissions define what the agent *can* or *cannot* do. Instructions define what you *tell* it to do. For example, telling it not to read `.env` is an instruction, but denying access to `.env` is a permission.

Permissions are configured in `.claude/settings.json`.

```text
Create .claude/settings.json with exactly this content, then show it to me:

{
  
  "permissions": {
    "allow": [
      "Bash(pnpm install:*)", "Bash(pnpm add:*)", "Bash(pnpm dlx shadcn@latest:*)",
      "Bash(pnpm dev:*)", "Bash(pnpm build:*)", "Bash(pnpm lint:*)", "Bash(pnpm typecheck:*)",
      "Bash(pnpm db:generate:*)", "Bash(pnpm db:studio:*)",
      "Bash(git status:*)", "Bash(git diff:*)", "Bash(git log:*)", "Bash(git add:*)",
      "Bash(ls:*)", "Bash(mkdir:*)", "WebSearch",
      "WebFetch(domain:www.mytheresa.com)", "WebFetch(domain:nextjs.org)", "WebFetch(domain:orm.drizzle.team)",
      "WebFetch(domain:www.better-auth.com)", "WebFetch(domain:ui.shadcn.com)", "WebFetch(domain:tailwindcss.com)"
    ],
    "ask": [
      "Bash(git commit:*)", "Bash(git push:*)", "Bash(git reset:*)",
      "Bash(pnpm remove:*)", "Bash(pnpm db:push:*)", "Bash(pnpm db:migrate:*)", "Bash(vercel:*)"
    ],
    "deny": [
      "Read(./.env)", "Read(./.env.local)", "Read(./.env.*.local)", "Bash(cat .env*)",
      "Bash(rm -rf:*)", "Bash(sudo:*)", "Bash(curl:*)", "Bash(wget:*)", "Bash(git push --force:*)"
    ]
  }
}
```

---

## Context Window and CLAUDE.md

> [!note] Side Note — Managing Context
> The **context window** is the information AI is working with during the current session, and it is limited.
>
> You can use `/compact` in Claude Code (or equivalent commands in other agents) to compress the context and prevent hallucinations. You can also **nest rules** — use multiple files where each file contains rules for a specific section of the project.
>
> The best way to preserve context is by using instructions, a.k.a. **CLAUDE.md**, which contains the project details so the AI doesn't hallucinate and follows instructions consistently.

---

## Step 4 — Product Page (Prompt 4)

Build the product detail page and shopping cart (UI only, with mock data).

```text
Build the product page at /products/[slug] and a shopping cart. UI only, with mock data.

First read docs/design-system.md and the existing components and mock data, and reuse them. Show me a plan and WAIT for my approval.

Build:
- Mock data: extend the Product type with description, details (material, care, fit), images (4 local placeholders), sizes with stock, and colours. Add getProductBySlug and getRelatedProducts in lib/products.ts.
- Product page: breadcrumbs; desktop has the gallery on the left and a sticky info panel on the right; mobile stacks them with a sticky "Add to bag" bar. Add generateMetadata.
- Gallery: main image, thumbnails, arrow keys, full-screen zoom dialog.
- Info panel: brand, name, price (and sale price), colour and size selector (sold-out sizes disabled), quantity, "Add to bag" (needs a size), wishlist button, accordions for details, delivery and returns.
- Cart: a client cart in React context saved to localStorage (no extra packages). Header count updates. A cart drawer (Sheet) with items, quantity +/-, remove, subtotal, and a "Checkout" button that goes to /checkout (we build checkout later).
- "You may also like" row, loading skeleton, not-found page.

Rules: accessible (one h1, labels, focus rings, keyboard), server components by default, shadcn/ui + lucide-react only. No database, API, auth or payments. Don't redesign existing pages. Don't copy mytheresa content.

Finish: pnpm lint, typecheck and build pass. Check 375 / 768 / 1280px and summarise.
```

---

## Worktrees — Parallel Sessions

> [!note] Side Note
> To open multiple Claude Code sessions in parallel, use **worktrees**. These are not related to multi-threading or the main thread — they are simply two separate sessions working at the same time, each with its own main thread.

---

## Step 5 — Skills (Prompt 5)

When something you prompt repeatedly is a process, it is better to turn it into a **skill**. Instead of writing the same instructions in every prompt, the skill can be run when needed.

In Claude Code, skills live in `.claude/skills/<specific-action>/` where an `.md` file is created and reused whenever needed.

```text
Create .claude/skills/build-ui/SKILL.md with exactly the content between START and END, then show it to me. Usage: /build-ui <feature>

START
---
name: build-ui
description: Build a UI-only feature or page for the Bijou store with mock data, following docs/design-system.md and existing components. Use when asked to build or design a page, section or UI component.
argument-hint: <describe the UI feature>
---

Build this UI feature for the Bijou store: $ARGUMENTS
(If nothing was given, ask what to build.)

1. Read docs/design-system.md and the existing app/, components/ and lib/. Reuse, don't duplicate (product card, cart context, layout).
2. Show a short plan (files, components, mobile/desktop layout, states) and WAIT for approval.
3. Build rules:
   - UI only: typed mock data in lib/. No database, API, server actions, auth, payments, camera or uploads.
   - Server components by default. shadcn/ui + lucide-react only. Design tokens, no hard-coded colours.
   - Mobile first: 375 / 768 / 1280px, no horizontal scroll.
   - Accessible: one h1, labels, aria-labels, focus rings, keyboard, WCAG AA.
   - Loading, empty and not-found/error states. Page metadata. Original copy only.
4. Write or update e2e/<feature>.spec.ts with @playwright/test (role-based locators): the page loads, main interactions, keyboard, empty/not-found, no horizontal scroll. If the Playwright MCP is available, use it to click through the feature first.
5. Run pnpm lint, typecheck, build and test:e2e, fix everything, then summarise files and URLs.
END
```

---

## Step 6 — Playwright Setup (Prompt 6)

**Playwright** is used as the end-to-end testing framework.

```text
Set up Playwright for Bijou: the MCP server to explore the app in a browser, and @playwright/test for repeatable tests.

1. Create .mcp.json:
   { "mcpServers": { "playwright": { "command": "npx", "args": ["@playwright/mcp@latest"] } } }
2. pnpm add -D @playwright/test, then pnpm exec playwright install chromium.
3. playwright.config.ts: testDir ./e2e, baseURL http://localhost:3000, webServer "pnpm dev" (reuse an existing server), projects mobile 375x812, tablet 768x1024, desktop 1280x800.
4. Scripts "test:e2e": "playwright test" and "test:e2e:ui": "playwright test --ui". Gitignore test-results/ and playwright-report/.
5. Write e2e/product.spec.ts for /products/[slug] (loads, gallery, pick a size, add to cart updates the cart count, not-found, no horizontal scroll) and make it pass.
6. Add to the "allow" list in .claude/settings.json: "mcp__playwright", "Bash(pnpm test:e2e:*)", "Bash(pnpm exec playwright:*)".

Finish: tell me to restart Claude Code, approve the MCP server, and check /mcp shows "playwright".
```

---

## Step 7 — Hooks (Prompt 7)

**Hooks** are automated commands that run after each prompt (or at specific lifecycle points), and are configurable in settings for when and how to run.

- **Instructions** tell the AI *how* to use tools or work in a specific way.
- **Hooks** are for when a command needs to run *automatically and constantly*.

```text
Add hooks to .claude/settings.json (keep the permissions) so checks run automatically. Write the hook scripts in Node (.mjs) in .claude/hooks/ so they work on any OS without jq.

1. PostToolUse, matcher "Edit|Write|MultiEdit" → node "$CLAUDE_PROJECT_DIR/.claude/hooks/lint-file.mjs" (timeout 60)
   - Read the hook JSON from stdin and take tool_input.file_path.
   - Only for .ts/.tsx/.js/.jsx files inside the project (skip node_modules and .next).
   - Run pnpm exec eslint --max-warnings=0 on that file. On failure, print the errors to stderr and exit 2 so Claude fixes them.

2. Stop → node "$CLAUDE_PROJECT_DIR/.claude/hooks/run-e2e.mjs" (timeout 600)
   - Read stdin JSON. If stop_hook_active is true, exit 0 (prevents an endless loop).
   - Skip if e2e/ has no spec files, or if app/, components/, lib/, e2e/ haven't changed since the last passing run (store a hash of git status + git diff in .claude/hooks/.last-e2e-pass, which is gitignored).
   - Run pnpm typecheck, then pnpm test:e2e --reporter=line. On failure, print the output tail to stderr and exit 2 so Claude keeps working and fixes it. On success, save the hash.

Don't change app code or add packages.

Finish: show the settings and scripts. Tell me to restart Claude Code and run /hooks to see both hooks.
```

---

## Step 8 — Database Layer Plan (Prompt 8)

**Plan Mode** is used to replace mock data with actual data (migration). This should be done deliberately with a plan-first approach.

Once tables and schemas are provided through the prompt, the AI carries on with the work, and if anything needs to be edited, the AI updates you accordingly.

```text
Inspect the current project and plan how to replace the mock product data with a real PostgreSQL database (Neon) using Drizzle ORM.

For now we only need these 4 tables:
- categories (id, name, slug, image)
- products (id, category_id, slug, brand, name, description, details as jsonb, price, sale_price, currency, colours, featured, created_at, updated_at)
- product_variants (id, product_id, size, stock, sku)
- product_images (id, product_id, url, alt, position)
Relationships: category → many products; product → many variants and images.

Keep this first version focused on the product catalog. Do NOT include orders, checkout, user accounts, auth, online payments, coupons, reviews or an admin panel.

Show me:
1. The database structure: every table, column, type, default, constraint and index.
2. The relationships (foreign keys, on-delete behaviour) and the Drizzle relations.
3. The files that need to change or be created (db/schema.ts, query functions, pages that import mock data, a seed script, package.json scripts). Do not include checkout or order-processing files.
4. The migration approach: drizzle-kit generate, review the SQL, drizzle-kit migrate on Neon, and a seed script that loads the current mock products.
5. How the existing project will start using the database: server-side queries replacing the mock imports.
6. Risks and anything you need from me (for example DATABASE_URL in .env.local).

This is a PLAN ONLY. Do not change any file, install anything or touch the database until I approve.
```

---

## Step 9 — Database + Checkout with Parallel Subagents (Prompt 9)

You should tell each subagent what its capabilities are, what it should touch, and what it should not. If you don't, this could lead to duplicates and conflicts.

```text
The database plan is approved. Build it in 3 steps.

STEP 1 (you, the main session; finish before step 2):
- Write db/schema.ts with all the tables and relations, exactly as in the approved plan.
- pnpm db:generate, show me the SQL, then pnpm db:migrate on Neon.

STEP 2: create 3 subagents in .claude/agents/, then launch all three IN PARALLEL in one message.
Each agent file has frontmatter (name, description, tools) and a short system prompt that says which files it OWNS and that it must NOT edit any other files. All three read db/schema.ts but never change it.

1. db-seeder.md
   - tools: Read, Grep, Glob, Write, Edit, Bash
   - owns: db/seed.ts and the "db:seed" script in package.json (use tsx; pnpm add -D tsx)
   - job: load the mock categories, products, variants and images into Neon. Idempotent (safe to run twice).

2. catalog-wiring.md
   - tools: Read, Grep, Glob, Write, Edit, Bash
   - owns: lib/queries/* and the data-loading code in app/page.tsx, app/shop/* and app/products/*
   - job: replace mock data imports with server-side Drizzle queries (getCategories, getProducts with filters and sort, getProductBySlug, getRelatedProducts). Keep the same types and the loading, empty and not-found states. Don't touch the UI design.

3. checkout-builder.md
   - tools: Read, Grep, Glob, Write, Edit, Bash, plus the Playwright MCP tools (full names: mcp__playwright__browser_navigate, mcp__playwright__browser_click, mcp__playwright__browser_type, mcp__playwright__browser_snapshot, mcp__playwright__browser_resize)
   - owns: app/checkout/*, app/orders/*, lib/actions/orders.ts and e2e/checkout.spec.ts
   - job: build /checkout (cart summary + delivery form with zod validation, cash on delivery), a placeOrder server action that checks stock and saves the order and items in one transaction, and an /orders/[orderNumber] confirmation page. Clear the cart after success. Write the e2e test for add to bag → checkout → confirmation.

If the new agents aren't available in this session, tell me to restart Claude Code and then say "continue with step 2".

STEP 3 (you, after all agents finish):
- Review their changes, fix any conflicts, and delete the old mock data file if nothing uses it.
- Run pnpm db:seed, then pnpm lint, typecheck, build and test:e2e, and fix everything.
- Summarise what each agent did and what I should check in the browser.

Do NOT add user accounts, auth, online payments, coupons, reviews or an admin panel.
```

---

## Step 10 — Sentry Monitoring and Deployment (Prompt 10)

Consider a scenario where all tests pass and code is perfect, but an error happens for a real user who might not even report it.

**Sentry** is a tool that monitors the app at the client level and provides rich information for debugging. It is integrated using the Sentry SDK. All details about errors appear in the Issues section.

```text
Add Sentry error monitoring to the Bijou store and get it live on Vercel. Guide me step by step and wait for me where I have to act.

1. Sentry account (me): create a free Sentry account (Developer plan) and a Next.js project called "bijou".
2. Wizard (me, in a separate terminal, because it is interactive):
   pnpm dlx @sentry/wizard@latest -i nextjs
   Accept the example page. Then you review what it changed (instrumentation files, sentry config files, next.config wrapper, the example page and API route) and explain it briefly.
3. Secrets:
   - The auth token lives in .env.sentry-build-plugin. Make sure it and all .env files are gitignored. Never read, print or commit them.
   - Add "Read(./.env.sentry-build-plugin)" to the "deny" list and "mcp__sentry" to the "allow" list in .claude/settings.json.
4. Checks: pnpm lint, typecheck, build and test:e2e pass.
5. Deploy (me): push to GitHub, import the repo in Vercel, and add the env vars in Vercel → Settings → Environment Variables: DATABASE_URL, BETTER_AUTH_SECRET, BETTER_AUTH_URL, NEXT_PUBLIC_APP_URL, BLOB_READ_WRITE_TOKEN, SENTRY_AUTH_TOKEN (plus NEXT_PUBLIC_SENTRY_DSN if the config reads it from env). Give me the exact list from the code.
6. Test: open https://<my-app>.vercel.app/sentry-example-page, click the button, and check the error appears in Sentry → Issues.
7. Sentry MCP (me, in the terminal):
   claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
   Then restart Claude Code, run /mcp and sign in to Sentry.

Do NOT add paid Sentry features, change the app's design, or commit any secrets.

Finish: summarise what was added and confirm Sentry shows the test error.
```

> [!note] Side Note — Security Scanning Tools
> For security checking with AI agents:
> - **CodeRabbit** — can run deep scans for a repo (paid).
> - **Semgrep** — does penetration testing on your repo to find vulnerabilities an attacker could exploit. It uses SAST (Static Application Security Testing) to find vulnerabilities and is trained on over 2 million vulnerability patterns.
>
> Playwright does client-side testing; Semgrep does security testing.

---

## Step 10b — Fix the Latest Sentry Error (Prompt 10b)

```text
Use the Sentry MCP to find the latest unresolved issue in the bijou project. Show me the error, the stack trace and the affected file, explain the root cause, then fix it. Run pnpm lint, typecheck, build and test:e2e, and tell me what to deploy.
```

---

## Final Project Structure

Source: <https://github.com/khaledfrayji/bijou-app>

```txt
.claude/
├── CLAUDE.md
├── agents/
│   ├── catalog-wiring.md
│   ├── checkout-builder.md
│   └── db-seeder.md
├── settings.json
└── skills/
    └── build-ui/
        └── SKILL.md
app/
├── (store)/
│   ├── products/
│   │   └── [slug]/
│   │       ├── loading.tsx
│   │       ├── not-found.tsx
│   │       └── page.tsx
│   ├── shop/
│   │   ├── [category]/
│   │   │   └── page.tsx
│   │   ├── loading.tsx
│   │   └── page.tsx
│   ├── layout.tsx
│   ├── loading.tsx
│   └── page.tsx
├── api/
│   └── auth/
│       └── [...all]/
│           └── route.ts
├── favicon.ico
├── globals.css
├── layout.tsx
└── not-found.tsx
components/
├── cart/
│   ├── cart-button.tsx
│   ├── cart-drawer.tsx
│   ├── cart-provider.tsx
│   └── cart-store.ts
├── catalog/
│   ├── active-filters.tsx
│   ├── catalog-view.tsx
│   ├── empty-state.tsx
│   ├── filter-panel.tsx
│   ├── mobile-filters.tsx
│   ├── sort-select.tsx
│   └── use-catalog-navigation.ts
├── home/
│   ├── category-tiles.tsx
│   └── hero.tsx
├── product/
│   ├── price.tsx
│   ├── product-card.tsx
│   ├── product-gallery.tsx
│   ├── product-grid.tsx
│   ├── product-info-accordion.tsx
│   ├── product-purchase.tsx
│   ├── quantity-stepper.tsx
│   └── wishlist-button.tsx
├── site/
│   ├── desktop-nav.tsx
│   ├── footer.tsx
│   ├── header.tsx
│   ├── mobile-menu.tsx
│   ├── newsletter-form.tsx
│   ├── search-sheet.tsx
│   └── wordmark.tsx
├── ui/
│   ├── accordion.tsx
│   ├── badge.tsx
│   ├── breadcrumb.tsx
│   ├── button.tsx
│   ├── checkbox.tsx
│   ├── dialog.tsx
│   ├── input.tsx
│   ├── navigation-menu.tsx
│   ├── select.tsx
│   ├── separator.tsx
│   ├── sheet.tsx
│   ├── skeleton.tsx
│   └── slider.tsx
└── skeletons.tsx
db/
├── migrations/
│   ├── meta/
│   │   ├── 0000_snapshot.json
│   │   └── _journal.json
│   └── 0000_superb_ultimatum.sql
├── index.ts
├── schema.ts
├── seed-data.ts
└── seed.ts
docs/
└── design-system.md
e2e/
└── product.spec.ts
lib/
├── catalog/
│   ├── actions.ts
│   ├── helpers.ts
│   └── types.ts
├── queries/
│   ├── catalog.ts
│   └── mappers.ts
├── auth-client.ts
├── auth.ts
├── blob.ts
├── catalog-url.ts
├── env.ts
├── site-content.ts
└── utils.ts
public/
├── products/
│   ├── placeholder-1.svg
│   ├── placeholder-2.svg
│   ├── placeholder-3.svg
│   └── placeholder-4.svg
├── file.svg
├── globe.svg
├── next.svg
├── vercel.svg
└── window.svg
.env.example
.gitignore
.mcp.json
AGENTS.md
README.md
components.json
drizzle.config.ts
eslint.config.mjs
next.config.ts
package.json
playwright.config.ts
pnpm-lock.yaml
tsconfig.json
```

---

## Q&A

**Q:** How to grow and keep your skills when AI is doing everything?

**A:** Even companies now use AI agents mainly for security and coding. The focus has shifted to **soft skills** — since technical work is increasingly covered by AI, you need to be able to discuss, negotiate, and be sociable. This is now very important for jobs. That said, technical skills are still important to be able to manage the job.

---

**Q:** Is it okay to use Claude AI or ChatGPT to build context and then use it with Claude Code or another AI agent?

**A:** It works, but it isn't the best approach. The more context AI is given, the better results it provides. It's better to have the agent build its own context directly within the codebase.

---

**Q:** How to know what tools and libraries to use when writing the prompt and choosing trade-offs?

**A:** It's all about research. The prompt is basically plain English, so the tools and options in it are what you tell AI to use. The planning is the most important part — it might take weeks before starting implementation. The tech stack is chosen based on what the project is and what you want to do with it.

---

**Q:** What about terms I'm completely unfamiliar with?

**A:** That's where learning fundamentals and going step by step comes in. This crash course is about agentic engineering — it teaches the steps for building a project using AI. The planning is done through research over what is being built and with which trade-offs. As for knowing the concepts themselves, that comes through learning fundamentals.
