<div align="center">

# Escuelita Bitcoin

### Institutional website for a Bitcoin education nonprofit serving Latin America. Zero templates. Built from scratch.

Astro · Tailwind · TypeScript · Preact · Cloudflare Pages

[![Live Site](https://img.shields.io/badge/Visit_Live-escuelitabitcoin.com-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://escuelitabitcoin.com/)
[![Status](https://img.shields.io/badge/Status-Production-22c55e?style=for-the-badge)](https://escuelitabitcoin.com/)
[![Showcase](https://img.shields.io/badge/Showcase-Public-blue?style=for-the-badge)](#license)

![Hero](screenshots/01-hero.png)

</div>

---

## What is this?

**Escuelita Bitcoin** is the institutional website of a nonprofit founded by Ernesto Aharonian in 2021. Their mission: teach Bitcoin for free to communities across Ibero-America — no cost, no prerequisites, workshop by workshop.

The site communicates that mission in full. Impact stats, field projects, workshop culture, the founder's story, sponsors, a donation flow over Lightning, and a live countdown to the organization's first paid online course launching on Bitcoin Pizza Day 2026.

This repository is a **showcase** — a public portfolio of the project's design and engineering. The source code is private and managed in coordination with the client.

> 🌐 **Live:** [escuelitabitcoin.com](https://escuelitabitcoin.com/) · 📍 Latin America · ⚡ Lightning-native donations

---

## The Pillars

### Design System — Bitcoin Brutalist Modern

The site doesn't use a UI library or a template. Every visual decision comes from a custom design language built on top of Tailwind.

![Hero](screenshots/01-hero.png)

- **Token system:** all design values live in `tokens.css` as CSS custom properties (`--bb-orange`, `--bb-paper`, `--bb-ink`, etc.) and are mapped to Tailwind via a `bb-*` prefix in `tailwind.config.ts`
- **Zero border-radius:** every element is square — buttons, cards, images, panels. No rounding anywhere except isolated avatar use
- **Hard shadows only:** `shadow-brutal`, `shadow-brutal-sm`, `shadow-brutal-lg` — offset solid blacks, no blur, no transparency
- **Visible grid:** `bg-grid-paper` and `bg-grid-ink` utility classes lay a fine dot/line grid over hero and dark sections
- **Typography stack:** Space Grotesk (display, headers) · JetBrains Mono (data, labels, stats) · Inter (body text)
- **Animation:** `glitch-in` keyframe on hero load, `marquee` loop on the sponsors strip

---

### Hero — First Impression

The hero is the hardest section to get right on an institutional site. It has to communicate mission, credibility, and urgency at the same time.

![Hero](screenshots/01-hero.png)

- **Background treatment:** real workshop photo at 55% opacity, gradient overlay from `bb-ink` to transparent, fine grid overlay at 40% — the photo stays human, the text stays readable
- **Glitch entrance:** the heading block animates in with a brutalist glitch keyframe on first load, no JS required — pure CSS `@keyframes` via Tailwind
- **Live countdown:** custom `setInterval` countdown wired to `data-target` on the DOM node, targeting Bitcoin Pizza Day 2026 (`2026-05-22T19:00:00-04:00`). No library. Four monospace blocks with `--`  as placeholder before hydration
- **CTA buttons:** primary in `bb-orange` with an 8px hard shadow that shifts on hover, secondary in ghost style — both built from scratch with Tailwind utility classes

---

### Impacto — Animated Stats

The numbers are the proof. 3000+ people trained, 300+ workshops, 10 countries.

![Impacto](screenshots/02-impacto.png)

- **Preact island:** `ImpactCounter.tsx` runs as a Preact component with `client:visible` — it doesn't load or run until the section scrolls into the viewport
- **IntersectionObserver:** the counter animation only fires once, guarded by a `animatedRef` flag so rapid scroll doesn't re-trigger it
- **Cubic ease-out:** progress uses `1 - (1 - t)³` easing via `requestAnimationFrame`, 1600ms default duration — numbers count up smoothly from zero as the section appears
- **Why Preact:** ~3kb vs React's ~45kb. For a static marketing site, the difference matters. Preact's hooks API is identical — `useEffect`, `useRef`, `useState` — so the component reads exactly like React

---

### Proyectos — Field Work

Four real projects, four real communities. Orfanato Guadalupe, AC Sports Light, Club Rubatto, Koerory.

![Proyectos](screenshots/03-proyectos.png)

- Cards built with the `shadow-brutal` system and 2px ink borders
- Photos are real field photography, not stock — loaded via Astro's `<Image />` with automatic AVIF/WebP conversion
- Each card carries a tag in JetBrains Mono uppercase, consistent with the token system

---

### Talleres — Workshop Culture

The workshops are the product. This section shows what they actually look like.

![Talleres](screenshots/04-talleres.png)

- Warm photography of real sessions with kids and communities as visual counterweight to the brutalist grid
- Layout adapts from a single-column stack on mobile to a mixed grid on wider screens
- Image loading is `lazy` with `decoding="async"` on every asset below the fold

---

### Patrocinadores — Sponsors

Main sponsors, tool sponsors, field sponsors — three tiers, one scrolling strip.

![Patrocinadores](screenshots/05-patrocinadores.png)

- **Marquee loop:** pure CSS `@keyframes marquee` animation, no JS — logos scroll horizontally in a continuous loop
- Logos are served as static assets, mixed formats (SVG, PNG, WebP) based on what each sponsor provided
- The section is structured to distinguish tier levels visually without overcomplicating the layout

---

### Donar — Lightning-Native Donations

No payment processor. No middleman. Sats go directly to the mission.

![Donar](screenshots/06-donar.png)

- **Lightning QR:** static QR image linking to `escuelitabitcoin@walletofsatoshi.com`
- **Copy button:** `navigator.clipboard.writeText()` with a graceful fallback to `window.prompt()` for browsers that block clipboard access — the label switches to "Copiado" for 1500ms, then resets
- **Stats strip:** 3-column grid below the photo showing 3000+ formados, 300+ talleres, 10 países — reinforces the ask with evidence

---

### Mobile

The site is fully responsive from 320px up. The header collapses into a hamburger menu powered by a second Preact island.

![Mobile](screenshots/07-mobile.png)

- **MobileMenu island:** `client:idle` — loads after the main thread is free, not blocking page paint
- Navigation, CTAs, countdown, and all section layouts reflow gracefully across breakpoints
- Touch targets sized for thumbs, not cursors

---

## Tech Stack

<div align="center">

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=for-the-badge&logo=astro&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Preact](https://img.shields.io/badge/Preact-673AB8?style=for-the-badge&logo=preact&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

### Framework
- **Astro 4.16** — static output (`output: "static"`), zero server, zero database
- **TypeScript strict** — path aliases `@components/`, `@layouts/`, `@styles/`, `@lib/`
- **MDX** — wired for blog and content collections in future phases

### Styling
- **Tailwind 3.4** — custom config with full `bb-*` token mapping, brutalist shadow utilities, grid background patterns
- **CSS custom properties** — all tokens defined in `tokens.css`, consumed by Tailwind and raw CSS alike
- **Motion One** (~6kb) — animation library for any JS-driven motion

### Islands
- **Preact** (`@astrojs/preact`) — `ImpactCounter.tsx` and `MobileMenu.tsx`
- `client:visible` for the counter (fires when in viewport), `client:idle` for the menu (fires when browser is free)

### Deploy
- **Cloudflare Pages** — CDN-distributed global delivery, automatic HTTPS, zero cold starts
- **GitHub → auto-deploy** — every push to `master` triggers a build and deploys in under 2 minutes

---

## Engineering Highlights

### Static-first by design

The site has no server, no database, no CMS, no API calls at runtime. Astro's static output means every page is a pre-built HTML file served directly from Cloudflare's edge. For a nonprofit's institutional site, this is the right call — zero infrastructure to maintain, zero attack surface, and hosting that costs nothing.

### Islands architecture over SPA

Astro's island model meant the team could use Preact where interactivity was genuinely needed (the animated counter, the mobile menu) without shipping a full JavaScript framework to every visitor. The two Preact islands on the page total under 15kb combined. A React SPA version of the same page would have started at 45kb before writing a single component.

### Design system from tokens up

Most projects bolt Tailwind onto an existing design. This one defined the design language first — colors, type scale, border rules, shadow behavior, animation curves — then mapped every token to Tailwind. The result is a config that reads like a style guide: `text-bb-orange`, `shadow-brutal`, `font-mono`. Constraints are explicit, deviations are obvious, and the visual language stays consistent across every component.

### Countdown without a library

The hero countdown is a 25-line `<script>` block inside the Astro component. It reads a `data-target` attribute from the DOM, runs a `setInterval` every second, and updates four text nodes. No library, no hydration cost, no framework — just the platform. When the target date passes, the interval clears itself.

### Copy button with graceful fallback

The Lightning address copy button tries `navigator.clipboard.writeText()` first. If the browser denies it (older browsers, non-HTTPS contexts, certain mobile WebViews), it falls back to `window.prompt()` with the value pre-filled so the user can copy manually. Two lines of `try/catch`, no external dependency, works everywhere.

### Git push to deploy

The entire deploy pipeline is: write code → `git push` → done. Cloudflare Pages watches the `master` branch, runs `npm run build`, and publishes `dist/` to the edge in under 2 minutes. No FTP, no SSH, no manual upload. The site is always in sync with the repository.

---

## About the build

Designed and developed by [@tokiopy](https://github.com/tokiopy) for **Escuelita Bitcoin** — a nonprofit Bitcoin education initiative led by Ernesto Aharonian, operating across Latin America since 2021.

The organization's mission, content, and editorial direction belong to Ernesto and his team. Every technical decision, design system, and line of code is the work of one engineer.

**Project span:** 2025 → ongoing
**Status:** Live in production at [escuelitabitcoin.com](https://escuelitabitcoin.com/)

---

## Other projects

- **[BitcoinLab Bolivia](https://github.com/tokiopy/bitcoinlab-bolivia-showcase)** — Bitcoin education platform with courses, calculator, business map, AI agent, blog, and certification
- **[Satoshi's Playroom](https://github.com/tokiopy/satoshis-playroom-showcase)** — Bitcoin gaming platform with real-money multiplayer on Lightning Network
- **[TokioHub](https://github.com/tokiopy/tokiohub-showcase)** — AI software and automation agency site

---

## Connect

- 🌐 **Website:** [tokiohub.com](https://tokiohub.com/)
- 💬 **GitHub:** [@tokiopy](https://github.com/tokiopy)
- 🐦 **X:** [@tokiobtc](https://x.com/tokiobtc)
- 📧 **Email:** info@tokiohub.com
- 📱 **WhatsApp:** [+1-809-852-4542](https://wa.me/18098524542)

---

## License

This showcase repository (text and screenshots) is released under the MIT License. The underlying source code is proprietary and managed in coordination with the client.

Brand, content, and photography of Escuelita Bitcoin belong to the organization and its community.

---

<div align="center">

**From Tokio With ⚡**

</div>
