# Project Guidelines

## Code Style
Use TypeScript with strict settings as defined in `tsconfig.json`. Follow Astro's component and page conventions.

## Architecture
This is an Astro-based website for a GitHub contribution battle arena. It uses server-side rendering with the Node adapter. Key components include the main index page and an API endpoint for fetching GitHub contribution data.

## Build and Test
- Install dependencies: `npm install`
- Start development server: `npm run dev`
- Build for production: `npm run build`
- Preview production build: `npm run preview`

## Conventions
- Use `.astro` files for pages and components
- Use `.ts` files for API routes under `src/pages/api/`
- Set `prerender = false` for dynamic API endpoints
- Ignore the `workshop/` folder as it contains workshop materials, not core code