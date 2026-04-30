# Performance — Full-Stack Next.js

Core Web Vitals, bundle optimization, and rendering strategies.

## Rendering strategy decision tree

```
Page content changes...
  ├── Never (docs, marketing)    → Static (default, no config needed)
  ├── Periodically (blog, shop)  → ISR: export const revalidate = 3600
  ├── Per user (dashboard)       → Dynamic: export const dynamic = 'force-dynamic'
  └── Real-time (live feed)      → Streaming with Suspense
```


## Images — `next/image`

`next/image` gives you lazy loading, WebP conversion, and responsive sizing for free.

```typescript
import Image from 'next/image';

// Above the fold — always use priority
<Image
  src="/hero.jpg"
  alt="Product showcase"
  width={1200}
  height={630}
  priority
  sizes="100vw"
/>

// Below the fold — lazy loaded by default
<Image
  src={product.imageUrl}
  alt={product.name}
  width={400}
  height={400}
  sizes="(max-width: 768px) 100vw, 400px"  // ← always specify sizes
/>
```

### `sizes` attribute — always set it

```typescript
// Full width on mobile, 50% on tablet, 400px on desktop
sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 400px"
```

Without `sizes`, Next.js generates overly large images for small viewports.
 
### Remote images — allowlist in `next.config.ts`

```typescript
images: {
  remotePatterns: [
    { protocol: 'https', hostname: '*.r2.cloudflarestorage.com' },
    { protocol: 'https', hostname: 'avatars.githubusercontent.com' },
  ],
},
```



## Code splitting & lazy loading

### Lazy-load heavy Client Components

```typescript
import dynamic from 'next/dynamic';

// Heavy chart library — only loaded when component renders
const Chart = dynamic(() => import('@/components/Chart'), {
  loading: () => <div className="skeleton h-64" />,
  ssr: false,        // Disable SSR for browser-only libraries
});
```


## React `cache()` — deduplicate across a request

```typescript
import { cache } from 'react';

export const getPosts = cache(async () => {
  const res = await fetch('https://api.com/posts', {
    next: { revalidate: 60 } //using ISR
  });
  return res.json();
});
```


## Streaming large pages with Suspense

```typescript
// app/dashboard/page.tsx
import { Suspense } from 'react';

export default function DashboardPage() {
  return (
    <main>
      {/* Renders immediately — no async work */}
      <DashboardHeader />

      {/* Streams in as data becomes available */}
      <Suspense fallback={<StatsSkeleton />}>
        <Stats />        {/* async component */}
      </Suspense>

      <Suspense fallback={<RecentPostsSkeleton />}>
        <RecentPosts />  {/* async component */}
      </Suspense>
    </main>
  );
}
```

This sends the shell HTML immediately and streams each section as it resolves — LCP improves.


## Quick performance checklist

- [ ] `priority` on above-the-fold `<Image>` components
- [ ] `sizes` attribute set on all `<Image>` components
- [ ] Fonts loaded via `next/font`, not `@import` in CSS
- [ ] `generateMetadata` on every page
- [ ] Heavy components lazy-loaded with `dynamic()`
- [ ] `cache()` to protect duplicate api call from RSC
- [ ] Long pages use `<Suspense>` to stream sections
- [ ] `revalidate` or `dynamic` export set on data-heavy pages
- [ ] No `console.log` in production (remove or use a logger)
