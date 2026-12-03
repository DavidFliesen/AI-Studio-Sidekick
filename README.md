# AI Studio Sidekick — v1.0.1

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
| **iClone vs CC** | When to use Character Creator, iClone 8 or AI Studio alone: a tap-a-goal route finder and the version requirements |
| **CC4 vs CC5** | A capability table for AI Studio work and an upgrade verdict for the vent project |
| **Plan Workflow** | The test ladder, 8 production phases, golden rules and a **shot budget planner** with a vent-sketch template and a "plan vs blind 1080p" comparison |
| **Vent Act** | The ventriloquist two-shot playbook: trigger names, staging diagram, step-by-step, the "not talking" mouth trick, hiding hands, a reaction library and a **prompt builder** |
| **Sources** | Official links used, checked Dec 3, 2026 |

## Files

```
index.html               App (HTML + CSS + ES5 JS in one file)
manifest.json            PWA manifest
sw.js                    Service worker (offline cache, network-first page)
icons/icon-192.png
icons/icon-512.png
icons/icon-maskable-512.png
icons/apple-touch-icon.png
README.md
```

## Turning on GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save. The live link above works a minute or two later.

## Notes

- ES5-only JavaScript, no CSS custom properties, hex colors hard-coded.
- Everything you type (checklists, planner, names, prompt builder) is saved in `localStorage` on that device only.
- Prices and models change often. Re-check https://ai.reallusion.com/plans.html before a big production, and update the `MODELS` array in `index.html`.
- When you bump the version, update `APP_VERSION` and the two `v1.x.x` labels in `index.html`, `CACHE` in `sw.js` and `version` in `manifest.json`.
- Not affiliated with or endorsed by Reallusion.

## Version history

- **1.0.1** (Dec 3, 2026): renamed from Studio Sidekick to **AI Studio Sidekick**; new repo and Pages link.
- **1.0.0** (Dec 3, 2026): first release.
