# CLAUDE.md - VibeTravel Wanderlust

## Project Overview

VibeTravel is a React single-page application for a travel planning platform that connects travelers with authentic local experiences. Built with Vite, TypeScript, React 18, Tailwind CSS, and shadcn/ui.

## Quick Reference

```bash
npm run dev        # Start dev server on http://localhost:8080
npm run build      # Production build to dist/
npm run build:dev  # Development build
npm run lint       # ESLint (flat config, TS/TSX files)
npm run preview    # Preview production build
```

No test framework is configured. There are no test files in the project.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18.3 with TypeScript 5.5 |
| Build | Vite 5.4 with SWC (via @vitejs/plugin-react-swc) |
| Styling | Tailwind CSS 3.4 + shadcn/ui (Radix UI primitives) |
| Routing | React Router v6 (BrowserRouter) |
| State/Data | React Query (@tanstack/react-query) for server state, useState for local |
| Forms | React Hook Form + Zod validation |
| Icons | Lucide React |
| Backend | Supabase (client SDK, not yet fully integrated) |
| Date utils | date-fns |

## Project Structure

```
src/
├── components/
│   ├── ui/                  # ~48 shadcn/ui components (DO NOT edit manually)
│   ├── Header.tsx           # Navigation bar
│   ├── Hero.tsx             # Homepage hero with onboarding CTA
│   ├── Footer.tsx           # Site footer with newsletter
│   ├── TravelOnboarding.tsx # 3-step travel preference wizard
│   ├── FeaturedItineraries.tsx  # Itinerary cards with filtering
│   ├── ValueProps.tsx       # Value propositions section
│   └── CreatorSpotlight.tsx # Featured creators showcase
├── pages/
│   ├── Index.tsx            # Homepage (composes Header, Hero, Footer)
│   ├── Login.tsx            # Login/registration page
│   └── NotFound.tsx         # 404 catch-all
├── hooks/
│   ├── use-toast.ts         # Toast notification state (reducer-based)
│   └── use-mobile.tsx       # Mobile breakpoint detection (768px)
├── integrations/
│   └── supabase/
│       ├── client.ts        # Supabase client initialization
│       └── types.ts         # Generated Supabase types
├── lib/
│   └── utils.ts             # cn() utility (clsx + tailwind-merge)
├── App.tsx                  # Root: providers + route definitions
├── main.tsx                 # ReactDOM entry point
└── index.css                # Tailwind directives + CSS variables + design tokens
```

## Architecture & Conventions

### Path Aliases

All imports use `@/` which maps to `./src/`:
```tsx
import { Button } from "@/components/ui/button";
import { cn } from "@/lib/utils";
```

### Component Patterns

- **Pages** are in `src/pages/` and are route-level components
- **Feature components** are in `src/components/` (flat, no nested folders except `ui/`)
- **UI primitives** live in `src/components/ui/` - these are shadcn/ui components managed via the shadcn CLI. Do not hand-edit these unless necessary
- Components are exported as default exports (pages) or named exports (components)
- Components use arrow function syntax: `const MyComponent = () => { ... }`

### Adding New Routes

Routes are defined in `src/App.tsx`. Add new routes **above** the catch-all `*` route:
```tsx
<Route path="/my-new-page" element={<MyNewPage />} />
{/* ADD ALL CUSTOM ROUTES ABOVE THE CATCH-ALL "*" ROUTE */}
<Route path="*" element={<NotFound />} />
```

### Styling

- Use Tailwind utility classes for all styling
- Use `cn()` from `@/lib/utils` when conditionally merging classes
- Travel-themed color palette: `sunset`, `ocean`, `sky`, `sand`, `cream`, `forest` (each with 50-900 shades)
- Custom fonts: `font-display` (Montserrat) for headings, `font-body` (Inter) for text
- Custom gradients: `bg-gradient-sunset`, `bg-gradient-ocean`, `bg-gradient-travel`
- Custom animations: `animate-fade-in`, `animate-slide-in-right`, `animate-float`
- Dark mode supported via `class` strategy on the `<html>` element
- CSS variables for theme colors are defined in `src/index.css`

### Data Fetching

- React Query (`QueryClientProvider`) is set up in `App.tsx`
- Supabase client is available at `@/integrations/supabase/client`
- Currently most data is hardcoded mock data in components - real API integration is pending

### Adding shadcn/ui Components

Use the shadcn CLI to add new components:
```bash
npx shadcn-ui@latest add <component-name>
```
Configuration is in `components.json`. Components install to `src/components/ui/`.

## TypeScript Configuration

- Strict mode is **not** enabled (`noImplicitAny: false`, `strictNullChecks: false`)
- `skipLibCheck: true` is set
- Target: ES2020
- Unused variables/parameters are allowed (ESLint `@typescript-eslint/no-unused-vars` is off)

## Linting

- ESLint 9 flat config in `eslint.config.js`
- Plugins: `react-hooks` (recommended rules), `react-refresh`
- No Prettier configured
- No pre-commit hooks

## Key Decisions & Notes

- The dev server binds to `::` (all interfaces) on port **8080**, not the default 5173
- Both `npm` and `bun` lockfiles exist; prefer `npm` for consistency
- The project was scaffolded with the Lovable platform (`lovable-tagger` dev dependency)
- Supabase credentials are hardcoded in source (they are public/anon keys, not secrets)
- No CI/CD pipeline exists yet; deployment is via the Lovable platform
- No testing framework is set up - consider adding Vitest if tests are needed
