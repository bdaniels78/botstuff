# Craft Baseline (Universal Rules)

Apply these baseline standards to every UI, landing page, or component build unless explicitly overridden by a chosen direction in `CREATIVE_REPERTOIRE.md`.

## Typography & Hierarchy
- Establish a clear 3-tier type scale (Display, Body, Micro/Metadata). Never use more than 2 font families per page unless intentionally building a collage/zine aesthetic.
- Set tight tracking (`-0.02em` to `-0.04em`) and compact line-height (`0.95`–`1.1`) on display headlines.
- Set `font-variant-numeric: tabular-nums` on all metrics, dates, prices, and index numbers.
- Cap body copy line length at `55ch`–`68ch` for readability.

## Spacing & Rhythm
- Use a consistent `4px` / `8px` spacing rhythm (`4, 8, 12, 16, 24, 32, 48, 64, 96, 128`).
- Treat whitespace as a structural element, not empty space to fill with badges, pills, or dividers.
- Align elements to an explicit grid. Avoid centering multi-line paragraphs or feature descriptions.

## Color & Surface Restraint
- Follow a ~90 / 8 / 2 balance: neutral surfaces and typography (~90%), subtle structural borders or secondary tones (~8%), and one intentional accent (~2%).
- Prefer crisp `1px` borders or tonal surface shifts over heavy drop shadows to separate layers.
- Maintain WCAG AA contrast (`4.5:1` for body copy, `3:1` for large display text).

## Motion Discipline
- Default easing: `cubic-bezier(0.22, 1, 0.36, 1)`.
- Keep micro-interactions between `150ms` and `260ms`. Avoid bouncy, springy, or sluggish transitions.
- Respect `prefers-reduced-motion: reduce`.

## Taste Guardrails (Avoid by Default)
- No generic purple-to-blue gradients, glowing neon borders, or unmotivated glassmorphism.
- No 3-column icon-in-a-circle SaaS feature grids unless explicitly requested.
- No placeholder filler copy ("Lorem ipsum", "Elevate your workflow", "Unlock the power of").
