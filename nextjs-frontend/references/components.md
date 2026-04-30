# Components — Full-Stack Next.js

Patterns for building React components in the App Router.

## The #1 decision: Server or Client?

```
Does this component need:
  ├── onClick, onChange, or any event handler?     → Client
  ├── useState or useReducer?                      → Client
  ├── useEffect or useLayoutEffect?                → Client
  ├── Browser APIs (window, localStorage, etc.)?   → Client
  ├── useSession() or other client hooks?          → Client
  └── None of the above?                           → Server ✅ (default)
```

**Default to Server Components.** Add `'use client'` only when you hit one of the above.

---

## Accessibility checklist (apply to every component)

- [ ] Interactive elements are `<button>` or `<a>`, not `<div onClick>`
- [ ] All images have meaningful `alt` text (or `alt=""` if decorative)
- [ ] Form inputs have associated `<label>` elements (or `aria-label`)
- [ ] Modal/Dialog traps focus and restores on close
- [ ] Loading states set `aria-busy` and `aria-live` where appropriate
- [ ] Color is not the only way to convey information
- [ ] Keyboard navigable (Tab, Enter, Escape work as expected)

---

## `next/image` — always use for images

```typescript
import Image from 'next/image';

// Known dimensions (local or remote with config)
<Image
  src="/hero.jpg"
  alt="Hero banner"
  width={1200}
  height={630}
  priority                     // Use for above-the-fold images
  className={styles.hero}
/>
```

---

## `next/link` — always use for internal navigation

```typescript
import Link from 'next/link';

<Link href="/dashboard" prefetch={false}>Dashboard</Link>

// With typed routes (next.config.ts: typedRoutes: true)
<Link href="/settings">Settings</Link>
```

Never use `<a href>` for internal routes — it causes a full page reload.
