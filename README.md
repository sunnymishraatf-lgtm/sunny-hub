# 🪐 Planet Jumping — sunny.hub

Sunny Mishra's personal hub — a single-page cinematic space-portal experience.

**Live:** https://sunnymishraatf-lgtm.github.io/sunny-hub/

## What it is

One self-contained `index.html` (inline CSS/JS, no libraries, no build step): a Mars
preloader, canvas-masked fake-3D portal with pointer tilt, a custom cursor, and a
Mars → Earth → Venus travel chain with Mercury as the terminal portal image. Media
loads from remote CDN assets; page chrome stays visible if they fail.

## Structure

- `index.html` — the whole experience (this is the page GitHub Pages serves)
- `games/neon-hover/` — the playable Neon Hover game, still live at `/games/neon-hover/`
- `v2/` — the earlier experimental design, kept for reference only (not linked)

The previous data-driven site (data.js/app.js/styles.css) was replaced by this redesign;
it remains in git history. To edit the portal, facts, or planet list, edit `index.html`
directly — everything lives there.

## Local preview

```sh
npx serve .
# or
python3 -m http.server 8000
```
