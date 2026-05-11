---
name: frontend-engineering
description: Frontend architecture and implementation: component design, state management, rendering performance, bundling, CSS strategies, and testing across React, Vue, Svelte, and vanilla JS/TS.
compatibility: opencode
metadata:
  audience: senior-frontend-engineers
  workflow: frontend-coding
---

## Component architecture
- **Single responsibility** — each component does one thing well
- **Composition over inheritance** — compose small components; avoid deep hierarchies
- **Container/Presentational** — separate data fetching from rendering
- **Custom hooks/composables** — extract reusable logic into hooks (React) or composables (Vue)
- **Props down, events up** — unidirectional data flow
- **Slot/children pattern** — let parent control layout, child control rendering

## State management
- **Local state** — `useState`/`ref()` for component-scoped state
- **Shared state** — lift to nearest common ancestor; avoid prop drilling > 3 levels
- **Global state** — Zustand, Pinia, Jotai for cross-cutting concerns; Redux only when needed
- **Server state** — TanStack Query, SWR for API caching; never duplicate server state locally
- **URL state** — route params, search params for shareable/bookmarkable state
- **Form state** — React Hook Form, Formik; validate early, show errors inline

## Performance
- **Memoize expensive computations** — `useMemo`, `computed()`, `derived`
- **Stable references** — `useCallback` for callbacks passed to memo'd children
- **Code splitting** — `React.lazy`, dynamic `import()` per route; measure bundle impact
- **Virtualization** — `@tanstack/virtual` for lists > 100 items
- **Image optimization** — lazy load, responsive srcset, WebP/AVIF, blur-up placeholders
- **Avoid premature optimization** — profile first with React DevTools Profiler / Lighthouse

## CSS strategy
- **Utility-first** (Tailwind) for rapid iteration; consistent design tokens
- **CSS Modules** for component-scoped styles without runtime cost
- **CSS-in-JS** (styled-components, Panda CSS) when dynamic theming needed
- **Avoid deep nesting** — max 3 levels; use BEM or component names for clarity
- **CSS custom properties** for theming, not preprocessor variables

## Accessibility (a11y) — minimum bar
- Semantic HTML: `<button>`, `<nav>`, `<main>`, `<header>`, `<article>`
- Keyboard navigation: all interactive elements reachable via Tab
- Focus management: visible focus ring, focus trapping in modals
- ARIA: use only when HTML semantics aren't enough; no aria is better than wrong aria
- Screen reader text: `sr-only` utilities for context; alt text for images
- Color contrast: 4.5:1 minimum for text; don't rely on color alone

## Testing
- **Component tests** — render, interact, assert; React Testing Library / Vue Test Utils
- **Visual regression** — Chromatic, Percy for UI snapshots
- **E2E** — Playwright or Cypress for critical flows
- **Accessibility** — axe-core, jest-axe in CI

## Bundling & tooling
- **Vite** for dev speed; Webpack/Turbopack for legacy or complex configs
- **Tree shaking** — use ES module imports; avoid barrel files
- **Bundle analysis** — `vite-bundle-visualizer`, `webpack-bundle-analyzer`
- **Environment config** — `.env` per environment; never expose secrets to client

## When to use me
Load when building UI components, optimizing rendering, setting up state management, or debugging frontend performance.
