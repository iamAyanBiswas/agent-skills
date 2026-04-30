---
name: nextjs-frontend
description: Guides production-ready high performance frontend development with Next.js using the App Router, TypeScript, Zod, Tailwind CSS (via ShadCN). This skill covers frontend only. Backend can be Next.js API routes or a custom backend (e.g. Fastify, Express, etc.) — but backend implementation is not covered here. If backend is needed, ask the user what they would like to use and proceed accordingly.
license: MIT
metadata:
  author: Ayan Biswas
  version: "1.1"
  stack: "Next.js App Router(latest), TypeScript, Better Auth (if auth require), Cloudflare R2 (for object-storage), Zod, ShadCN (component lib)"
---

# Full-Stack Next.js (Production)

A comprehensive guide for writing production-grade Next.js frontend applications.

## Tech stack (always use these)

| Layer | Library |
|-------|---------|
| Framework | Next.js (App Router, latest) |
| Language | TypeScript — strict mode |
| Component library | Shadcn |
| Auth | Better Auth (if required) |
| Validation | Zod |
| Storage | Cloudflare R2 (if required) |
| Animation | Motion, Lenis (if required) |
| Runtime env | Validated via Zod at startup |

---

## How to use this skill

Based on the task, read the relevant reference file first, then act.

| If the user asks about... | Read this reference first |
|---------------------------|---------------------------|
| Folder layout, file naming, project setup | [Project Structure](references/project-structure.md) |
| Login, session, protected routes, proxy, Auth | [Auth](references/auth.md) |
| React components, server vs client, UI patterns | [Components](references/components.md) |
| Images, fonts, metadata, bundle size, Core Web Vitals | [Performance](references/performance.md) |
| `error.tsx`, `not-found.tsx`, try/catch, API errors | [Error Handling](references/error-handling.md) |

For tasks that span multiple areas, read all relevant reference files.

---

## Non-negotiable production rules (apply to every task)

These apply regardless of which reference you read:

1. **TypeScript strict** — No `any`. No untyped function returns on exported functions. Use Zod for runtime validation of external data.

2. **Server-first** — Default to React Server Components. Only add `'use client'` when the component genuinely needs browser APIs, event handlers, or `useState`/`useEffect`.

3. **No Server Actions** — Never use Server Actions (`"use server"`). All mutations and data writes go through backend API endpoints. Always validate responses with Zod on the frontend.

4. **No DB from RSC** — React Server Components must never call the database directly. RSC fetches data through backend API endpoints, never by importing DB clients.

5. **Environment at startup** — All `process.env` access goes through a validated `src/lib/env.ts` Zod schema. Never access `process.env.SOME_VAR` raw in business logic.

6. **No secrets on the client** — Only `NEXT_PUBLIC_` prefixed vars reach the browser. Use `NEXT_PUBLIC_` for any env var the frontend needs. Private keys (DB, R2, auth secret) are server-only and must never appear in client code.

7. **Errors are explicit** — Every async operation is wrapped in try/catch. UI uses `error.tsx` boundaries. Expect backend responses in structured `{ success, data?, error? }` JSON format.

8. **Co-location** — Feature code lives next to where it's used. Shared code goes in `src/lib/` or `src/components/`. One concern per file.
