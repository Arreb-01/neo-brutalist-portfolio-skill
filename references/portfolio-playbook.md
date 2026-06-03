# Neo-Brutalist Portfolio Playbook

## Style Rules

- Use solid backgrounds only. Avoid `linear-gradient`, `radial-gradient`, blur, transparency, glassmorphism, soft shadow utilities, and decorative orbs.
- Use thick black borders, hard offset shadows, pure color blocks, and compressed display typography.
- Keep radius low or zero. Cards should feel printed, punched, and physical.
- Use visible, inspectable hero/project imagery. SVG is acceptable for handmade diagrams, project icons, robots, boards, carts, circuit traces, and zine-style collages.
- Keep imagery subject-specific. Do not use vague abstract AI visuals.
- Avoid negative letter spacing. Use uppercase display text with 0 letter spacing.

## Component Recipes

### Neo-Brutalist Button

Use this interaction model:

```css
.brutal-button {
  border: 4px solid #111;
  box-shadow: 6px 6px 0 #111;
  transition: transform 150ms ease-out, box-shadow 150ms ease-out;
}

.brutal-button:hover {
  box-shadow: 10px 10px 0 #111;
  transform: translate(-4px, -4px);
}

.brutal-button:active {
  box-shadow: 0 0 0 #111;
  transform: translate(6px, 6px);
}
```

Use icon + label + arrow for primary CTAs. Keep labels short.

### Card

- Use black border and hard shadow.
- On hover, increase shadow and shift the card left/up.
- On active, remove shadow and compress/shift the card.
- Use a snap flash or hard color panel only if it does not reduce readability.
- Keep repeated project cards dense and scannable.

### Header

- Use a blocky logo/initials cell.
- Keep nav compact.
- If adding language switching, make the toggle a physical button, not a subtle text link.
- On mobile, show the toggle before the menu button.

## Content Model

Keep portfolio content in typed data modules:

```ts
type Language = "en" | "zh";
type LocalizedText = Record<Language, string>;

type Project = {
  caseNo: string;
  title: string;
  description: LocalizedText;
  role: LocalizedText;
  stack: string[];
  github?: string;
  image: string;
  imageAlt: string;
};
```

For bilingual portfolios:

- Default language should be explicit in React state.
- Store UI copy and project copy in one source of truth.
- Test default language and toggle behavior.
- If the user wants "English title + Chinese explanation", translate descriptive fields only and keep nav, section headings, buttons, and labels in English.

## Privacy and Resume Handling

- Do not expose a user's real name in source or visible UI if they ask for initials or a codename.
- It is acceptable for `public/JT-Resume.pdf` to retain the real name only after the user confirms.
- Run a real-name scan against source/config/public non-PDF files:

```powershell
rg -n "Real Name|Known Aliases" src public index.html package.json README.md -g "!*.pdf"
```

## QA Checklist

Run these before claiming done:

```powershell
npm test -- --run
npm run build
npm run preview -- --host 127.0.0.1 --port 4173
```

Then use browser automation or manual browser checks:

- Desktop and mobile screenshots.
- `document.documentElement.scrollWidth <= window.innerWidth`.
- No missing images or 4xx resources.
- Resume PDF returns `200 application/pdf`.
- Primary GitHub and resume links exist.
- Mobile menu opens and closes.
- Language switch toggles expected text and does not change layout width.

Run style scans on source and production CSS:

```powershell
rg -n "gradient|linearGradient|radialGradient|linear-gradient|radial-gradient|backdrop-filter|mix-blend-mode|opacity|filter:|rounded|shadow-sm|shadow-md|shadow-lg" src public index.html
```

Expect no matches unless a match is intentionally part of SVG roughening or a library runtime false positive. Explain false positives clearly.

## Deployment Notes

For Vite + React on Vercel:

- Build command: `npm run build`
- Output directory: `dist`
- Keep `public/` assets committed.
- Add `.vercelignore` for local-only files:

```text
/dist/
/docs/
/images/
/node_modules/
/*.log
/design-file.pen
```

Use leading slashes so root screenshots are ignored without excluding `public/images`.

After deploy, QA the production alias, not only the unique deployment URL:

- Home page returns 200.
- PDF returns 200 and correct content type.
- Images under `/images/...` return 200.
- Desktop/mobile no horizontal overflow.
