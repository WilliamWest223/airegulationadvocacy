# The Algorithmic Horizon

A one-page informational website that makes the case for proactive AI
regulation. I built it for the ENGL 102 "Public Turn" project.

## Structure

- `index.html`: the single page, with a hero, 4 argument sections, and a footer
- `styles.css`: the design system, going for an editorial, authoritative look
  (Fraunces + IBM Plex Sans, a warm paper palette, and a signal-orange accent)
- `script.js`: navigation, reveal effects, lazy-loaded charts, modals, and the
  interactive widgets
- `vercel.json`: static deployment config

## Interactive features

- Sticky progress bar and chapter-dot navigation that stay in sync with your
  scroll position
- Animated particle field in the hero, a horizon SVG, and fallbacks for reduced
  motion
- News ticker that loops forever, with article modals that go deeper and embed
  charts
- Chart.js charts for workforce, education, and infrastructure data, loaded
  lazily
- Job-risk analyzer with deterministic scoring that you can submit from the
  keyboard
- Modal dialogs for the hallucination case studies, with focus and scroll
  locking
- Matrix-rain background and live resource-use counters in the action section
- A small Turing-test game with round tracking and a restart

## Content sections

1. Workforce Disruption: exposure to automation, and the Amazon hiring-bias case
   (2018)
2. Educational Dilemma: the argument that learning needs cognitive struggle, and
   false positives from AI detectors
3. Societal Risks: misinformation from synthetic media, and how concentrated AI
   compute is
4. The Turn: three policy principles (Transparency, Human-in-the-Loop, Inclusive
   Policy Making)

## Local preview

Open `index.html` in a browser. There's no build step and nothing to install for
a local preview.

## Dependencies and runtime notes

- The main runtime dependency is [Chart.js from its CDN](https://cdn.jsdelivr.net/npm/chart.js),
  loaded in `index.html`
- Fonts come from Google Fonts (`Fraunces`, `IBM Plex Sans`, `IBM Plex Mono`)
- Everything else is plain HTML/CSS/JavaScript, with no framework or bundler
- If third-party CDNs are blocked, the charts and fonts degrade, but the core
  content is still there

## Deployment

It's a static site, so it deploys straight to Vercel through the connector. No
framework and no build.
