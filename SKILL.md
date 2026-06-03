---
name: neo-brutalist-portfolio
description: Build, redesign, QA, and deploy distinctive neo-brutalist personal portfolio websites. Use when the user asks for a stylized personal website, portfolio page, creative resume site, Vite/React portfolio, bilingual portfolio, high-fidelity neo-brutalist UI, no-gradient brutalist design system, production preview QA, or deployment-ready personal site.
---

# Neo-Brutalist Portfolio

## Core Direction

Create a working portfolio as an art-facing product, not a generic landing page. Favor a restrained neo-brutalist system: solid color blocks, thick black borders, hard offset shadows, compressed display typography, handmade SVG/bitmap assets, and physical button feedback.

Default to implementation after design intent is clear. Preserve privacy: expose a public code name or initials in source/UI when requested, while allowing resume PDFs to keep real identity if the user confirms.

## Workflow

1. **Gather identity and content**
   - Extract project categories, links, resume handling, audience, and privacy constraints.
   - Prefer GitHub/project data and local resume files over invented content.
   - Separate public UI identity from resume PDF identity when needed.

2. **Define the visual contract**
   - State the core style rules before coding: no gradients, no blur/glass, no soft shadows, no purple AI aesthetic.
   - Use bold colors, hard borders, hard shadows, asymmetry, and readable dense cards.
   - Create or adapt real visual assets for hero/project subjects; do not rely on decorative filler.

3. **Structure content for maintenance**
   - Centralize copy and project data in typed data files.
   - For bilingual sites, keep a language state and content table. Make the default language explicit.
   - If a mixed-language mode is desired, keep UI labels in the original visual language and translate only descriptive copy.

4. **Implement interactions**
   - Buttons: hard border, offset shadow, hover lift, active press to zero shadow.
   - Cards: hard border, offset shadow, brutal hover snap, active physical compression.
   - Respect `prefers-reduced-motion`.

5. **Validate with production reality**
   - Run tests, static scans, `npm run build`, and `vite preview` against `dist`.
   - Browser-check desktop and mobile, links, resume PDF, image loading, console errors, and horizontal overflow.
   - Do not rely only on the dev server.

6. **Deploy and publish**
   - Use Vercel for Vite/React unless project needs another host.
   - Add `.vercelignore` carefully: ignore root `/images/` QA screenshots without excluding `public/images/`.
   - Push only source, config, public assets, and README. Ignore local designs, screenshots, `dist`, `node_modules`, and platform links.

## Reference

Read `references/portfolio-playbook.md` when building or reviewing a real portfolio. It contains the detailed style rules, component recipes, content model, QA checklist, and deployment notes distilled from this project.
