# Project Guidelines

## Product Goal
This repository powers Abhi Patel's public portfolio website and is a recruiter-facing asset. Prioritize accurate, current, professional content and polished UX over experimental features.

## Architecture
- The site is assembled in `src/app/page.tsx` and renders the main sections in order: navbar, hero, education, experience, projects, and contact.
- Most content is static. Repeated experience and project entries live in `src/data/experienceData.js` and `src/data/projectData.js`; prefer updating those structured files instead of duplicating content in components.
- Presentation is split across JSX components in `src/components/`. Keep presentational changes local and avoid spreading the same profile facts across multiple files unless the design requires it.

## Build And Test
- Install dependencies with `npm ci`.
- Run local development with `npm run dev`.
- Run checks with `npm run lint`.
- Create the production export with `npm run build`.

## Deployment Constraints
- This project is deployed to GitHub Pages via `.github/workflows/nextjs.yml` and relies on `output: 'export'` in `next.config.js`.
- Keep the app compatible with static export. Avoid changes that require a server runtime, API routes, server actions, or dynamic image optimization unless the deployment strategy is intentionally changed.

## Content Conventions
- Treat the latest resume or CV as the source of truth for personal facts. In this repo, use `abhi_patel_resume.pdf` unless the user provides a newer version during the task.
- When refreshing portfolio copy, remove outdated claims instead of preserving them for history.
- Verify titles, dates, locations, contact details, and core skills against the resume before changing recruiter-facing sections.
- The codebase currently mixes `.tsx`, `.jsx`, and `.js`; keep that style unless the task explicitly includes a migration.

## Editing Preferences
- Use the `@/` alias for imports from `src`.
- Keep components thin and move reusable portfolio content into data files when practical.
- For portfolio refresh tasks, prefer concise, evidence-backed copy over buzzwords.