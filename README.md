# AI Studio Sidekick — v1.0.5

**Live app (GitHub Pages):** https://davidfliesen.github.io/AI-Studio-Sidekick/
**Repo:** https://github.com/DavidFliesen/AI-Studio-Sidekick

An unofficial, visual study guide to **Reallusion AI Studio**. It's built for spending AI Points wisely when making two-character dialogue shots with iClone 8 and Character Creator.

---

## What's inside

| Tab | What it teaches |
|---|---|
| **Start** | What AI Studio is, the CC → iClone → AI Studio → Edit pipeline, the 5 ways to generate, a setup checklist (saved on the device) and a glossary |
| **Models** | Every model listed on Reallusion's AI Cloud Plans page, with point cost per 5 s or per image, best use and pitfalls, plus filter chips and "quick picks" |
| **Points & $** | Plan allowances, points-to-dollars, what a month buys, a credit calculator, the 10 biggest point leaks, and the zero-point tools you already own |
| **iClone vs CC** | Tappable tool cards (Character Creator, iClone 8, AI Studio alone) showing what each is for, what it unlocks and when to skip it; goals that use the selected tool are highlighted in the route finder; version requirements |
| **CC4 vs CC5** | A capability table for AI Studio work and an upgrade verdict for the vent project |
| **Plan Workflow** | The test ladder, 8 production phases, golden rules and a **shot budget planner** with a vent-sketch template and a "plan vs blind 1080p" comparison |
| **Vent Act** | The ventriloquist two-shot playbook, illustrated in pixel art: a stage banner, cast cards with trigger names, a numbered staging diagram, a 9-step timeline with point costs, illustrated "who's talking" two-shots, hiding hands, a tappable 20-sprite reaction library and a **prompt builder** with a live sprite preview |
| **Sources** | Official links used, checked Dec 3, 2026 |

## Files

```
index.html               App (HTML + CSS + ES5 JS in one file)
og-image.png             1200×630 link-preview image (Facebook, Messenger, X, LinkedIn)
manifest.json            PWA manifest
sw.js                    Service worker (offline cache, network-first page)
icons/icon-192.png
icons/icon-512.png
icons/icon-maskable-512.png
icons/apple-touch-icon.png
img/vent-hero.png         Pixel-art stage banner
img/vent-staging.png      Pixel-art staging diagram (markers 1–4)
img/vent-dummy-speaks.png Two-shot: dummy talking
img/vent-human-speaks.png Two-shot: ventriloquist talking
img/vent-reactions.png    Sprite sheet: 10 dummy + 10 ventriloquist reactions
fonts/PressStart2P.woff2  Pixel font for Vent Act headings (SIL Open Font License)
fonts/PressStart2P.woff
README.md
```

## Turning on GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save. The live link above works a minute or two later.

## Link previews

`index.html` has Open Graph and Twitter Card tags pointing at `og-image.png`, so shared links show a large preview card. If Facebook or Messenger still shows an old preview, paste the link into https://developers.facebook.com/tools/debug/ and tap **Scrape Again**. If you change the image, bump the `?v=` number on the `og:image` tags.

## Notes

- ES5-only JavaScript, no CSS custom properties, hex colors hard-coded.
- Everything you type (checklists, planner, names, prompt builder) is saved in `localStorage` on that device only.
- Prices and models change often. Re-check https://ai.reallusion.com/plans.html before a big production, and update the `MODELS` array in `index.html`.
- When you bump the version, update `APP_VERSION` and the two `v1.x.x` labels in `index.html`, `CACHE` in `sw.js` and `version` in `manifest.json`.
- Not affiliated with or endorsed by Reallusion.

## Version history

- **1.0.5** (Dec 3, 2026): Vent Act tab redesigned with pixel art (stage banner, staging diagram, talking two-shots, 20 reaction sprites, live prompt preview) and a bundled pixel font; the vector staging diagram is gone.
- **1.0.4** (Dec 3, 2026): new pixel-art logo (ventriloquist dummy under a stage spotlight with velvet curtains) and pixel-art link-preview card; iClone vs CC cards are now tappable, with a detail panel and goal highlighting.
- **1.0.3** (Dec 3, 2026): new illustrated raster logo (shaded ventriloquist dummy "sidekick" in a teal beret and gold bow tie); all app icons and the link-preview card updated.
- **1.0.2** (Dec 3, 2026): added a large social link-preview card (Open Graph + Twitter tags, `og-image.png`).
- **1.0.1** (Dec 3, 2026): renamed from Studio Sidekick to **AI Studio Sidekick**; new repo and Pages link.
- **1.0.0** (Dec 3, 2026): first release.
