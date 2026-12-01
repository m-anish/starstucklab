# Changelog

All notable changes to starstucklab are documented here.

---

## [Unreleased — v2-overhaul branch]

### 2026-12-01 — dowsy joins the machines grid

**Added**
- dowsy card in `src/data/machines.json` — a sleepy water tank level sensor for rooftop tanks and sumps (Node 000 · Dozing), linking to dowsy.starstucklab.com, accent `#5cc3c9` (tank-water cyan, previously unused in the family).
- `public/assets/machine-dowsy/machine-dowsy.webp` — card image, imported from the spoke's `og.png` by `gen_machine_cards.py --no-blurb`. Blurb hand-written in the canonical voice.
- dowsy added to `kit/sync-kit.sh` spoke list.

---

### 2026-10-11 — boreth joins the machines grid

**Added**
- boreth card in `src/data/machines.json` — synchronised clocks for campuses (Dial 000 · Keeping vigil), linking to boreth.starstucklab.com, accent `#ff2d16` (LED red; adjacent to Sirious's `#ff5b50` but distinctly more saturated — the colour is the product's, since a seven-segment display is red).
- `public/assets/machine-boreth/machine-boreth.svg` — card mark, imported from the spoke's `assets/mark.svg` by `gen_machine_cards.py --no-blurb`. Blurb hand-written in the canonical voice; **og:image still a TODO** on the spoke, so the card renders as `image_kind: icon` rather than a hero.
- boreth added to `kit/sync-kit.sh` spoke list.

**Fixed**
- `LICENSE` added to jigawatt, forsyth and clear-skies, which had none (MIT, matching the family default and jigawatt's existing README badge).

---

### 2026-07-30 — gliim joins the machines grid

**Added**
- gliim card in `src/data/machines.json` — knob-controlled lighting for large indoor spaces (Unit 000 · Trying), linking to gliim.starstucklab.com, accent `#9b8ec4` (dusk violet, previously unused in the family).
- `public/machines/gliim.jpg` — card image, the hall render from the spoke's hero.
- gliim added to `kit/sync-kit.sh` spoke list.

---

### 2026-07-27 — kuhu joins the machines grid

**Added**
- kuhu card in `src/data/machines.json` — a power-cut notice service (Season 0 · Clearing its throat), linking to kuhu.starstucklab.com with card image imported from the spoke's og image via `gen_machine_cards.py`.
- kuhu added to `kit/sync-kit.sh` spoke list.

---

### 2026-07-27 — New Machine Playbook

**Added**
- `docs/NEW_MACHINE_PLAYBOOK.md` — a reusable bootstrap prompt for spinning up a new machine in the family. Carries the process (naming → explore → scaffold repo → hub card → GitHub) and the conventions (voice, kit adoption, card contract, README archetype) so a new project only needs a short description to get started. Modeled on `forsyth-fable5-brief.md`, generalized.
- README docs table links the playbook.

---

### 2026-04-09 — Hero scroll fix, dvh units, doc pruning

**Fixed**
- Hero scroll "dead zone" on desktop: spacer reduced from `300vh` → `200vh`. Previously, pressing Space/Down twice completed the hero fade-animation but landed in 100vh of blank space before the workshop content entered the viewport. Now animation completes at `scrollY = 100vh` (one keypress) and post-zoom content enters the viewport at exactly that point.
- Mobile spacer set to `250vh` via media query for comfortable touch swipe room.
- All `100vh` viewport references (`hero-layer`, `hero-overlay`, spacer, mobile CTA/padding) now use `dvh` (dynamic viewport height) with `vh` fallback — correctly accounts for iOS/Android browser chrome appearing/disappearing. Replaces the old JS `--stage-vh` workaround.

**Removed**
- `--stage-vh` JS script (superseded by `dvh` CSS).
- Orphaned `data-zoom-scale` attribute on the herozoom spacer (zoom was removed in a prior refactor).
- Unused `MEDIA.ultra_wide` constant from `index.astro`.
- 49 stale files: `archive-docs/`, `generated/`, `data/` (pre-V2 content fragments), `content/` (hello-world sample), `ADMIN_INTERFACE_PLAN.md`, `ARCHITECTURE.md`, `HEROZOOM_CHANGES.md`, `OPENAI_FIX_DOCUMENTATION.md`, `V2_OVERHAUL.md`, `master.webp`, `public/placeholder.html`.

---

### 2026-04 — Phase 4: V1 visual restoration (`2011ffe`)

**Added**
- Playfair Display typography for hero and product headings.
- Parchment-style product cards with CSS design tokens.
- Scene backgrounds for shop and lab pages.
- YouTube embed component.
- Hero scroll transition fully stabilised (fade-only, no parallax/zoom).

---

### 2025-12 — V2 Overhaul (`2d85b83`)

**Added / Changed**
- Complete architectural overhaul from V1 (static site) to V2 (SSR + e-commerce).
- **Keystatic CMS** replaces TinaCMS. Admin UI at `/admin`, local-storage mode, edits committed directly to repo.
- **Stripe** payments integration: Checkout Sessions, webhook handler, cart system (drawer, badge, add-to-cart).
- **Resend** email integration for the contact form.
- **Cloudflare Workers** deployment via `@astrojs/cloudflare` adapter.
- Astro content collections for `products` and `lab-notes` (Markdown with frontmatter).
- M42 3D model viewer (Three.js / STL files in `public/models/m42/`).
- M42 telescope customisation panel.
- Settings page for API key status (`/settings`).
- Python CLI tools for content and image management (`tools/`).
- Design token system (`src/styles/tokens.css`) — single source of truth for colours, spacing, typography.

---

### Pre-V2 (archived)

Earlier work is preserved in git history. The `archive-docs/` directory (now removed) contained planning documents from the pre-V2 era.
