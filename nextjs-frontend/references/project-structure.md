# Project Structure — Next.js Frontend

Standard folder layout for a production Next.js App Router project.

## Root layout

```
my-app/
├── src/
│   ├── app/                    # App Router: routes, layouts, pages
│   ├── components/             # Shared UI components
│   ├── lib/                    # Shared utilities, clients, config
│   ├── hooks/                  # Shared custom React hooks (client-side)
│   ├── types/                  # Global TypeScript types & interfaces
│   └── proxy.ts                # Next.js proxy (prev middleware) for auth gates, redirects
├── public/                     # Static assets
├── .env                        # secrets (never commit)
├── next.config.ts              # Next.js config
└── tsconfig.json               # TypeScript config (strict: true)
```


## `src/app/` — Route structure

This is example of how folder structure should be, but in real world make changes according to use case.

```
src/app/
├── layout.tsx                  # Root layout (html, body, providers)
├── globals.css                 # Global styles
├── not-found.tsx               # Global 404 page
├── error.tsx                   # Global error boundary
│
├── (auth)/                     # Route group for auth pages
│   ├── login/page.tsx
│   ├── register/page.tsx
│   └── layout.tsx
│
├── (private)/                  # Private area
│   ├── dashboard/   
│   │   └── page.tsx 
│   ├── settings/
│   │   └── page.tsx            
│   └── layout.tsx             
│
└── (public)/                   # Public area
    ├── page.tsx                # Home page
    ├── explore/page.tsx         
    └── layout.tsx  

```

## `src/lib/` — Shared utilities

```
src/lib/
├── env.ts                      # Zod-validated environment variables
├── auth-client.ts              # Better Auth client instance
└── utils.ts                    # Generic helpers, this file will be created by shadcn
```


## `src/components/` — Shared UI

```
src/components/
├── ui                          # Let it handle by shadcn (this is where all shadcn component will be located)
│   ├── button.tsx
│   ├──  card.tsx
│   └──  ...  
├── (module/custom name)        # Name it according to need
│   ├── example.tsx
│   └──  ...                     
└── shared/                    
    ├── shared-component.tsx
    └── ...
```


## File naming conventions

| File | Convention | Example |
|------|-----------|---------|
| Pages & layouts | `lowercase` | `page.tsx`, `layout.tsx` |
| Components | `kebab-case` | `user-card.tsx` |
| Hooks | `kebab-case` prefixed `use` | `use-auth.ts` |
| Utilities / lib | `kebab-case` | `format-date.ts` |