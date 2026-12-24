# Cosmic Shrestha: portfolio

Personal portfolio of Cosmic Shrestha, a web developer, designer and content creator.

Live site: https://cosmic-shrestha.vercel.app/

> Status: this repo has the config files (`package.json`, `tsconfig.json`, `next.config.ts` and others), `lib/utils.ts`, the homepage component and the portrait. Still missing: `lib/site.ts`, `lib/resume.ts`, `app/` (all pages and styles), `components/ui/cosmic-hero`, the other components, and the images, resume PDF and video in `public/`. The site will not build until they are added.

## What's on it

- **Nova AI Assistant**: a Python terminal assistant that uses the Gemini API and remembers facts with a `/remember` command
- **NPR Budget App**: an expense tracker in Nepali rupees
- **MLBB Gameplay Edits**: short Mobile Legends edits for TikTok
- **CineStream Database**: coursework for the module Working with Data

## Built with

- Next.js and React
- The Elias author-hero template, customised with my own content
- `motion` and `lucide-react`
- Deployed on Vercel

## Run it locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Where to edit content

- Hero text, projects and the note to myself: `components/cosmic-home.tsx`
- Name, roles and social links: `lib/site.ts`
- Portrait: `public/portrait.webp`

## Contact

shineinouzen613@gmail.com
