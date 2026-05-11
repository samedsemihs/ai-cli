---
name: ui-ux-design
description: UI/UX design principles for engineers: visual hierarchy, layout, spacing, typography, color theory, interaction design, responsive patterns, and design system implementation.
compatibility: opencode
metadata:
  audience: fullstack-engineers
  workflow: ui-ux-coding
---

## Visual hierarchy
- **Size matters most** — larger = more important; use a clear type scale (12/14/16/20/24/32/48)
- **Position** — top-left first (F-pattern for text, Z-pattern for landing pages)
- **Color** — use accent colors sparingly to draw attention to CTAs
- **Whitespace** — group related items with proximity; separate unrelated with space
- **Contrast** — high contrast for primary actions; low contrast for secondary/decorative

## Layout & spacing
- **Grid systems** — 12-column for flexibility; CSS Grid for 2D layouts, Flexbox for 1D
- **Consistent spacing scale** — use 4px base unit: 4, 8, 12, 16, 24, 32, 48, 64, 96
- **Max-width for readability** — 65-75ch for body text (~600-700px)
- **Sticky elements** — headers/footers at viewport edges; avoid >2 sticky surfaces
- **Safe areas** — account for notches, dynamic island, browser chrome

## Typography
- **No more than 2 typefaces** — one for headings, one for body; use weights for variety
- **Line height** — 1.5 for body (1.2 for headings)
- **Font size** — min 16px for body text (prevents iOS zoom on focus)
- **Responsive type** — `clamp(1rem, 2.5vw, 2rem)` for fluid scaling
- **Readable line length** — 50-75 characters per line

## Color
- **60-30-10 rule** — 60% neutral, 30% primary, 10% accent
- **Semantic colors** — error (red), success (green), warning (amber), info (blue)
- **Dark mode** — don't just invert; reduce contrast, desaturate, warm tones
- **Accessibility** — 4.5:1 AA, 7:1 AAA for text; 3:1 for large text/icons
- **Don't rely on color alone** — add icons, labels, or patterns

## Interaction & motion
- **Feedback** — every action needs a response: hover, active, loading, success, error
- **Transitions** — 150-300ms; ease-out for entering, ease-in for exiting
- **Reduced motion** — respect `prefers-reduced-motion`; disable non-essential animations
- **Touch targets** — min 44x44px (WCAG); min 48x48px (Material)
- **Loading states** — skeleton screens > spinners; show progress for > 500ms waits

## Responsive design
- **Mobile-first** — design the constrained version first, then enhance
- **Breakpoints** — use content-based, not device-based; common: 640, 768, 1024, 1280
- **Container queries** — prefer over media queries when component width matters
- **Responsive images** — `<picture>` with multiple sources; `sizes` attribute for art direction
- **Touch vs mouse** — different hover idioms; use `@media (hover: hover)`

## Design systems
- **Design tokens** — colors, spacing, typography, shadows as CSS custom properties
- **Component library** — start with primitives (Button, Input, Card), compose into patterns
- **Documentation** — Storybook for component catalog; Chromatic for visual review
- **Versioning** — semantic versioning; breaking changes require migration guides

## Anti-patterns
- Too many font sizes — stick to 3-5 per page
- Pure black (#000) on white — harsh; use #111 on #fafafa
- Long lines of text — cap at 75ch
- Tiny click targets — mobile users have thumbs
- Autoplaying video with sound — never
- Disabling zoom — always allow; accessibility requirement

## When to use me
Load when designing new screens, building UI components, reviewing UI PRs, or setting up a design system.
