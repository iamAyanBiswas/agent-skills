# Error Handling — Full-Stack Next.js

Comprehensive error handling for UI and data-fetching on the frontend.

## The three layers
This is the example of how we can handle it but in project we have to do it according to folder structure and requirement.

```
Layer                 File                        Scope
─────────────────────────────────────────────────────────────
UI error boundary     app/error.tsx               Entire app
Route error boundary  app/dashboard/error.tsx     /dashboard subtree
Not found             app/not-found.tsx           Global 404
Segment not found     app/dashboard/not-found.tsx /dashboard 404
Global (layout err)   app/global-error.tsx        Root layout failures
```
