# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HookHub is a Next.js 16 application built with TypeScript, React 19, and Tailwind CSS v4. The project uses the App Router architecture.

## Development Commands

```bash
# Start development server (http://localhost:3000)
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linter
npm run lint
```

## Architecture

### Framework & Routing
- **Next.js 16 App Router**: Uses the `src/app` directory structure with file-based routing
- Server components by default; use `'use client'` directive for client components when needed
- Pages are defined in `src/app/*/page.tsx` files
- Layouts are defined in `src/app/*/layout.tsx` files

### Styling
- **Tailwind CSS v4**: Uses the new `@import "tailwindcss"` syntax in `globals.css`
- Theme configuration uses `@theme inline` directive with CSS custom properties
- Geist Sans and Geist Mono fonts loaded via `next/font/google` in root layout
- Dark mode handled via `prefers-color-scheme` media query

### TypeScript Configuration
- Path alias configured: `@/*` maps to `./src/*`
- Strict mode enabled
- Target: ES2017
- Module resolution: bundler

### Key Files
- `src/app/layout.tsx`: Root layout with font loading and metadata
- `src/app/page.tsx`: Homepage component
- `src/app/globals.css`: Global styles with Tailwind v4 configuration
- `next.config.ts`: Next.js configuration (currently minimal)
- `eslint.config.mjs`: ESLint with Next.js core-web-vitals and TypeScript rules

## Tailwind CSS v4 Notes

This project uses Tailwind CSS v4, which has a different syntax from v3:
- Import via `@import "tailwindcss"` (not separate base/components/utilities)
- Theme configuration uses `@theme inline` directive in `globals.css`
- Custom CSS properties defined in `:root` for light/dark themes
- Theme tokens accessible via `--color-background`, `--color-foreground`, `--font-sans`, `--font-mono`
- PostCSS plugin: `@tailwindcss/postcss` configured in `postcss.config.mjs`
- Dark mode: automatic via `prefers-color-scheme` media query (no class-based toggle)

### Font System
- Fonts loaded via `next/font/google` in root layout
- Geist Sans and Geist Mono exposed as CSS variables: `--font-geist-sans`, `--font-geist-mono`
- Variables applied to body via className and referenced in Tailwind theme

## ESLint Configuration
- Uses ESLint v9+ flat config format (`eslint.config.mjs`)
- Extends `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`
- Custom global ignores for `.next/`, `out/`, `build/`, and `next-env.d.ts`

## Image Optimization
- Use Next.js `Image` component from `next/image` for automatic optimization
- Images in `/public` directory are served from root path (e.g., `/next.svg`)
- `priority` prop for above-the-fold images to prevent LCP issues

## Testing
No testing framework is currently configured. To add tests, consider:
- Jest + React Testing Library for unit/integration tests
- Playwright or Cypress for E2E tests
