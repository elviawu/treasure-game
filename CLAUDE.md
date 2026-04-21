# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at localhost:3000 (auto-opens browser)
npm run build     # Production build → /build directory
```

There is no test runner or linter configured.

## Architecture

This is a single-page React + TypeScript game built with Vite. All game logic lives in [src/App.tsx](src/App.tsx).

**Game mechanics:** 3 treasure boxes, one randomly contains treasure (+$100), two contain skeletons (-$50). Game ends when treasure is found or all boxes are opened.

**Key directories:**
- [src/components/ui/](src/components/ui/) — 48 pre-built Radix UI component wrappers (shadcn-style). Use these instead of installing new UI libraries.
- [src/components/figma/](src/components/figma/) — `ImageWithFallback.tsx`, a custom image component with error handling.
- [src/assets/](src/assets/) — Game images (treasure_closed, treasure_opened, treasure_opened_skeleton, key).
- [src/audios/](src/audios/) — Sound effects (chest_open.mp3, chest_open_with_evil_laugh.mp3).
- [src/styles/globals.css](src/styles/globals.css) — CSS custom properties and theme tokens (oklch color space, dark mode support).

**State management:** React `useState` only, local to `App.tsx`. No external state library.

**Animations:** Uses `motion/react` (formerly Framer Motion) for 3D chest-opening transforms. Tailwind utility classes (`animate-bounce`, `animate-pulse`) for secondary effects.

**Styling:** Tailwind CSS 4 with custom theme variables. Path alias `@` maps to `./src`.

**Build config:** [vite.config.ts](vite.config.ts) includes library alias mappings for version resolution — do not remove these aliases.

## Guidelines

[src/guidelines/Guidelines.md](src/guidelines/Guidelines.md) is an empty template intended for project-specific AI/development rules. Add game design constraints or coding conventions there if needed.
