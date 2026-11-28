# AGENTS.md — Guia-de-Salud-PR

Bilingual (ES/EN) Puerto Rico health guide. Vite + React 19 + TypeScript + Tailwind CSS + shadcn/ui. Navigation is in-app section state in `src/App.tsx`, not URL routes. `src/main.tsx` wraps the tree in `BrowserRouter` from `react-router`, and no routes are defined. GitHub homepage: https://guia-de-salud-pr.vercel.app

The live Mi Farmacéutico site, including `/guia`, lives in `imdkpac/mi-farmaceutico-pr`. This repo is the standalone guide app. Do not assume the two are automatically in sync.

## Run, build, and test

Scripts in `package.json`. The dev server port is set in `vite.config.ts`:

```bash
npm install
npm run dev       # Vite dev server, port 3000
npm run build     # tsc -b && vite build
npm run lint      # eslint .
npm run preview   # vite preview
```

There is no `test` script in `package.json`. `vite.config.ts` sets `base: './'` and the `@` alias to `./src`. `info.md` notes Node 20, Tailwind 3.4.19, and Vite 7.2.4. The lockfile resolves Tailwind 3.4.19 and Vite 7.3.0 (`vite` is `^7.2.4`). There is no `engines` field or `.nvmrc`.

## Folder map

- `src/main.tsx` — entry
- `src/App.tsx` — shell, language toggle, and section switcher
- `src/pages/Home.tsx` — present; the running app renders sections from `App.tsx`
- `src/sections/` — Inicio, Sequía, Top 100, Guías, Hospitales, Hogares, Medicamentos, Costos, Tu cita (Checklist), Servicios
- `src/data/` — bilingual guide content (`content.ts`), top-100 cards, nursing homes, drought (`sequia.ts`), services
- `src/components/ui/` — shadcn components (import from `@/components/ui/...`)
- `src/lib/i18n.tsx` — `LangProvider`, `useLang`, `useT`, `bi()`
- `src/lib/utils.ts`, `src/hooks/`, `src/types/`
- `src/index.css`, `src/App.css`
- `public/` — static assets, including `public/images/` (logo)
- `components.json` — shadcn config
- `info.md` — original scaffold notes
- Root `README.md` is still the default Vite + TypeScript template, not a product README

Sections in `App.tsx`: `inicio`, `sequia`, `top100`, `guias`, `hospitales`, `hogares`, `medicamentos`, `costos`, `preparacion`, `servicios`.

## Deploy

The GitHub homepage is `https://guia-de-salud-pr.vercel.app`. There is no `vercel.json` in the repo. `.gitignore` ignores `.vercel`. There are no API routes, Stripe keys, or server env vars in this repository.

Do not merge PRs; open a PR and wait for Christian.

## Content rules (Natalie Ramos / standing)

These rules apply to any public page or copy in this guide, including the Servicios section.

- Do not change wording waiting on Natalie: HIPAA badge, privacy claims, refund or agreement text. Keep the HIPAA badge until she decides. Never write "HIPAA safe."
- If you must quote the site's Spanish privacy line: "Su información nunca sale de este dispositivo." Do not use "nosotros nunca la vemos" or "nunca la vemos" until she confirms.
- Never write "healthcare proxy" (it does not exist in Puerto Rico). Signing authority, if mentioned: the Patient signs if they have capacity; otherwise only a PR court-appointed *tutor*, an *apoderado* under a *poder general* or *poder duradero* that expressly covers health care or health information, or a *mandatario* under Law 160-2001. Documentation is required before the start date; no provisional option.
- Never show the $165 price on public pages or in this guide's Servicios copy. It belongs only in the private agreement.
- Phone number is (787) 667-6560. 457-0388 and 677-6560 are errors.
- No readmission-reduction claims. No legal advice. Cite a source for every statistic. Do not present national figures as Puerto Rico-specific.
- Educational disclaimer already in the footer: this resource does not replace professional medical advice; public-source plan and hospital data can change.
- No patient information anywhere (including this repo, chats, and the shared bot computer). Medication-list data in the guide is reference content, not a patient's list.
- Nothing is posted or published without Christian's review.
