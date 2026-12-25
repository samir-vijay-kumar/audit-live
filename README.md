<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Audit Live

One live view of an audit for the finance team and the auditor: what is blocking, what "done" looks like, uploads checked before they are sent, and on-site evidence from a phone.

**Unofficial concept.** Not affiliated with, or endorsed by, EY. No EY logos or brand assets are used; the interface follows EY's public visual language. Companies, people and figures in the prototype are fictional.

Concept, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype, one self-contained HTML file |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Desktop (900px and wider) shows the client and auditor views; narrower screens show the phone layout (Meera, Ravi on site, Rohan).
- `app/?embed=1`: no top strip, used inside the story page. The page's "Try it in 5 steps" drives it through `postMessage` (same origin only).
- `app/?device=phone`: forces the phone layout.
- `app/?view=overview|request|onsite|approve|auditor`: opens at that step.

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.
