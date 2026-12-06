# Dylan Dugadko — Portfolio

Vue 3 + Vite portfolio, hosted on GitHub Pages at `/Portfolio/`.

## Development

```sh
npm ci
npm run dev
```

## Production check

```sh
npm run build
npm run preview
```

The existing GitHub Actions workflow deploys pushes to `main`.

## Updating content

- Project descriptions, repositories, and showcase order: `projects` in `src/App.vue`. The first project is featured initially.
- Showcase previews are illustrative HTML/CSS concepts, not live services or actual project screenshots.
- Contact address and social links: `src/App.vue`.
- Résumés: `public/resume/`.
- Theme variables and responsive styles: `src/style.css`.

Light mode is selected from 07:00 to 19:00 using the visitor's local time on page load. The theme toggle saves an override when local storage is available. Project rotation runs every eight seconds, pauses after manual selection, and is disabled initially for reduced-motion preferences. Animations also respect reduced motion.

Fonts load from Google Fonts, with system fallbacks when unavailable.
