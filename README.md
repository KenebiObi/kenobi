# kenobi — portfolio

Single-page portfolio for Kenebi Obi David, frontend developer (Next.js, Supabase, WordPress, Flutter).
Static HTML, CSS and vanilla JS. No build step.

Live: https://kenobi-delta.vercel.app

## Structure

```
index.html                    page, styles and the Three.js particle scene
assets/*.jpg                  screenshots of the live projects (1200px featured, 640px thumbnails)
Kenebi-Obi-David-Resume.pdf   the downloadable résumé
```

## Adding a new project

Featured case study: copy one `<article class="cs">` block inside `#work` and edit the
label line, title, lead, `<ul class="pts">` bullets, `.out` line and the live link.
Keep the image at `assets/name.jpg`, 16:10, and update the alt text.

Smaller entry: copy one `<a class="mrow">` block inside `.more` (a `div.mrow` if there is no link).

Then bump the counts in the hero proof strip (`.proof`) if anything changed — the
numbers there are claims, so they should stay true.

## Editing content

- Hero, work, stack, about and contact are plain HTML, in document order.
- All copy lives in the markup. Nothing is rendered from a data array, so the page
  still reads if JavaScript fails.
- Palette presets and their accent colours are the `themes` object in the module script.

## Deploy

The Vercel project `kenobi` is not Git-linked, so deploys are manual from this folder:

```
vercel deploy --prod --yes
```

## Notes

- The particle scene loads Three.js from unpkg, so it needs a network connection.
- With `prefers-reduced-motion` the scene renders one still frame.
- Mobile hides the palette tools and the scene HUD to keep text readable.
