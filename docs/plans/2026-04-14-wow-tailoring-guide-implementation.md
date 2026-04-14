# WoW Tailoring Gold Guide — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single-page WoW-themed tailoring gold guide website deployable to GitHub Pages.

**Architecture:** One self-contained `index.html` with inline `<style>` and `<script>` tags. CSS custom properties for the WoW color system. Vanilla JS for scroll animations and interactive effects. No build tools, no dependencies.

**Tech Stack:** HTML5, CSS3 (custom properties, gradients, animations, grid/flexbox), Vanilla JavaScript (IntersectionObserver), Google Fonts (MedievalSharp, Cinzel, Open Sans)

---

## Task 1: HTML Skeleton + CSS Variables + Google Fonts

**Files:**
- Create: `index.html`

**Step 1: Create the base HTML file**

Create `index.html` with:
- DOCTYPE, html lang="en", head with meta charset, viewport, title
- Google Fonts import for MedievalSharp, Cinzel (400,700), Cinzel Decorative, Open Sans (400,600)
- `<style>` block with CSS reset (box-sizing, margin/padding zero, smooth scroll)
- CSS custom properties on `:root` for the full WoW color palette:
  ```
  --wow-gold: #FFD100
  --wow-gold-light: #FFE680
  --wow-gold-dark: #8B6914
  --wow-gold-border: #C79C6E
  --wow-bg-dark: #0D0D1A
  --wow-bg-panel: #1A1A2E
  --wow-brown-dark: #3C2A1A
  --wow-parchment: #F5E6C8
  --wow-parchment-mid: #D4B483
  --wow-cloth-purple: #6B3FA0
  --wow-cloth-lavender: #C0A0E0
  --wow-text-white: #E2E8F0
  --wow-epic: #A335EE
  --wow-rare: #0070DD
  --wow-uncommon: #1EFF00
  --wow-legendary: #FF8000
  ```
- Base body styles: `background: var(--wow-bg-dark)`, `color: var(--wow-text-white)`, `font-family: 'Open Sans', sans-serif`
- Empty `<body>` with a comment placeholder for each section

**Step 2: Open in browser to verify**

Open `index.html` in a browser. Should see a dark `#0D0D1A` page with no content.

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add HTML skeleton with CSS variables and font imports"
```

---

## Task 2: Navigation Bar

**Files:**
- Modify: `index.html`

**Step 1: Add nav HTML**

Inside `<body>`, add a `<nav class="navbar">` containing:
- Left side: SVG scissors icon (inline SVG, ~24px) + `<span class="nav-title">Midnight Tailoring</span>`
- Right side: 3 anchor links (`#cloth-farming`, `#crafting-orders`, `#ah-strategy`) styled as `<a class="nav-link">`

**Step 2: Add nav CSS**

```css
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 40px;
  height: 60px;
  background: #0A0A15;
  border-bottom: 2px solid transparent;
  border-image: linear-gradient(90deg, transparent 0%, var(--wow-gold-border) 30%, var(--wow-gold) 50%, var(--wow-gold-border) 70%, transparent 100%) 1;
}

.nav-title {
  font-family: 'Cinzel', serif;
  font-size: 18px;
  font-weight: 700;
  color: var(--wow-gold);
}

.nav-link {
  font-family: 'Cinzel', serif;
  font-size: 13px;
  font-weight: 600;
  color: var(--wow-gold-border);
  text-decoration: none;
  transition: color 0.3s ease, text-shadow 0.3s ease;
}

.nav-link:hover {
  color: var(--wow-gold);
  text-shadow: 0 0 8px rgba(255, 209, 0, 0.4);
}
```

**Step 3: Verify in browser**

Nav should be visible, sticky on scroll, gold gradient border at bottom, links highlight on hover.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add sticky navigation bar with gold gradient border"
```

---

## Task 3: Hero Section

**Files:**
- Modify: `index.html`

**Step 1: Add hero HTML**

Below nav, add `<section class="hero">` containing:
- `<h1 class="hero-title">MIDNIGHT TAILORING</h1>`
- `<h2 class="hero-subtitle">Gold Making Guide</h2>`
- `<div class="wow-divider"></div>` (ornamental gold divider with diamond)
- `<p class="hero-desc">` with the description text
- `<a href="#cloth-farming" class="wow-button">` with an inline SVG scroll icon + "START READING"

**Step 2: Add hero CSS**

```css
.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 80px 60px;
  min-height: 500px;
  background: radial-gradient(ellipse at center, #2A1A3A 0%, var(--wow-bg-dark) 70%);
  text-align: center;
}

.hero-title {
  font-family: 'MedievalSharp', cursive;
  font-size: 52px;
  color: var(--wow-gold);
  text-shadow: 0 0 20px rgba(255, 209, 0, 0.25), 0 0 40px rgba(255, 165, 0, 0.1);
  margin-bottom: 8px;
}

.hero-subtitle {
  font-family: 'Cinzel', serif;
  font-size: 28px;
  color: var(--wow-gold-border);
  letter-spacing: 6px;
  font-weight: 400;
}

/* Gold gradient divider with diamond center ornament */
.wow-divider {
  width: 400px;
  height: 3px;
  margin: 24px 0;
  background: linear-gradient(90deg, transparent 0%, var(--wow-gold-dark) 15%, var(--wow-gold) 50%, var(--wow-gold-dark) 85%, transparent 100%);
  position: relative;
}
.wow-divider::after {
  content: '\u25C6';
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  color: var(--wow-gold);
  font-size: 14px;
  background: var(--wow-bg-dark);
  padding: 0 8px;
  text-shadow: 0 0 6px rgba(255, 209, 0, 0.5);
}

/* WoW-styled button */
.wow-button {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 32px;
  background: linear-gradient(180deg, #4a3c28 0%, #2a1e14 50%, #4a3c28 100%);
  border: 2px solid var(--wow-gold-border);
  border-radius: 2px;
  color: var(--wow-gold);
  font-family: 'Cinzel', serif;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 2px;
  text-decoration: none;
  text-transform: uppercase;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.8);
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: inset 0 1px 0 rgba(255, 209, 0, 0.1), 0 2px 8px rgba(0, 0, 0, 0.5);
}
.wow-button:hover {
  border-color: var(--wow-gold);
  color: var(--wow-gold-light);
  box-shadow: inset 0 1px 0 rgba(255, 209, 0, 0.2), 0 0 16px rgba(255, 209, 0, 0.3);
}
.wow-button:active {
  transform: translateY(1px);
}
```

**Step 3: Verify in browser**

Hero should show centered title with golden glow, subtitle, ornamental divider with diamond, description text, and a styled button. Button should glow on hover.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add hero section with gold glow effects and WoW button"
```

---

## Task 4: Cloth Farming Section

**Files:**
- Modify: `index.html`

**Step 1: Add section HTML**

Add `<section id="cloth-farming" class="content-section alt-bg">` containing:
- Section header: icon + `<h2 class="section-title">CLOTH FARMING SPOTS</h2>`
- `<div class="wow-divider section-divider"></div>`
- `<div class="card-grid">` with 3x `<div class="wow-card">` each containing:
  - `.card-location` (rare blue) — location name
  - `.card-cloth` (uncommon green or epic purple) — cloth name
  - `.card-desc` — description paragraph
  - `.card-gold` (legendary orange) — gold/hr estimate

**Step 2: Add section + card CSS**

```css
.content-section {
  padding: 60px 80px;
}
.alt-bg {
  background: var(--wow-bg-panel);
  border-top: 2px solid var(--wow-gold-dark);
  border-bottom: 2px solid var(--wow-gold-dark);
}

.section-title {
  font-family: 'Cinzel', serif;
  font-size: 24px;
  font-weight: 700;
  color: var(--wow-gold);
  letter-spacing: 3px;
  display: flex;
  align-items: center;
  gap: 12px;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.wow-card {
  background: linear-gradient(180deg, #1A1A2E 0%, #0F0F20 100%);
  border: 1px solid var(--wow-gold-dark);
  border-radius: 4px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
  transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
}
.wow-card:hover {
  transform: translateY(-4px) scale(1.02);
  border-color: var(--wow-gold-border);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.5), 0 0 12px rgba(255, 209, 0, 0.1);
}

.card-location { font-family: 'Cinzel', serif; font-size: 18px; font-weight: 700; color: var(--wow-rare); }
.card-cloth { font-size: 13px; font-weight: 600; }
.card-cloth.uncommon { color: var(--wow-uncommon); }
.card-cloth.epic { color: var(--wow-epic); }
.card-desc { font-size: 13px; line-height: 1.6; color: var(--wow-text-white); }
.card-gold { font-family: 'Cinzel', serif; font-size: 12px; font-weight: 600; color: var(--wow-legendary); }
```

**Step 3: Verify in browser**

3-column card grid, cards lift and glow on hover. Item quality colors visible.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add cloth farming section with hoverable cards"
```

---

## Task 5: Crafting Orders Section

**Files:**
- Modify: `index.html`

**Step 1: Add section HTML**

Add `<section id="crafting-orders" class="content-section purple-section">`:
- Section header with hammer icon + title
- Purple-tinted divider
- `<div class="two-col">` with 2x `<div class="wow-panel purple">` for Public Orders and Personal Orders
- Each panel has a title + `<ul>` bulleted list

**Step 2: Add CSS**

```css
.purple-section {
  background: linear-gradient(180deg, var(--wow-bg-dark) 0%, #1A0A2E 50%, var(--wow-bg-dark) 100%);
}

.two-col {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
}

.wow-panel {
  padding: 28px;
  border-radius: 4px;
  background: linear-gradient(180deg, #2A1A3A 0%, #1A0F25 100%);
  border: 1px solid var(--wow-cloth-purple);
  transition: border-color 0.25s ease, box-shadow 0.25s ease;
}
.wow-panel:hover {
  border-color: var(--wow-cloth-lavender);
  box-shadow: 0 0 16px rgba(107, 63, 160, 0.2);
}

.panel-title {
  font-family: 'Cinzel', serif;
  font-size: 20px;
  font-weight: 700;
  color: var(--wow-cloth-lavender);
  margin-bottom: 20px;
}

.wow-panel ul {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.wow-panel li {
  font-size: 14px;
  line-height: 1.8;
  color: var(--wow-text-white);
  padding-left: 20px;
  position: relative;
}
.wow-panel li::before {
  content: '\u25C6';
  position: absolute;
  left: 0;
  color: var(--wow-cloth-purple);
  font-size: 8px;
  top: 6px;
}
```

**Step 3: Verify**

Two purple-bordered panels side by side, diamond bullet points, panels glow on hover.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add crafting orders section with purple-themed panels"
```

---

## Task 6: Auction House Strategy Section

**Files:**
- Modify: `index.html`

**Step 1: Add section HTML**

Add `<section id="ah-strategy" class="content-section alt-bg">`:
- Section header with trending-up icon + title
- Orange-tinted divider
- `<div class="card-grid">` with 3 cards, each with:
  - SVG icon (clock/timer, coins, package)
  - `.card-title` — card name
  - `.card-desc` — strategy text

**Step 2: Add any new CSS needed**

AH cards reuse `.wow-card` from Task 4. Add icon-specific styling:
```css
.card-icon {
  width: 32px;
  height: 32px;
  color: var(--wow-gold);
}
.card-title {
  font-family: 'Cinzel', serif;
  font-size: 18px;
  font-weight: 700;
  color: var(--wow-gold);
}
```

**Step 3: Verify**

Same 3-column card grid as farming section but with icons and gold titles.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add auction house strategy section"
```

---

## Task 7: Footer

**Files:**
- Modify: `index.html`

**Step 1: Add footer HTML**

Add `<footer class="site-footer">`:
- Title: "MIDNIGHT TAILORING GOLD GUIDE"
- Disclaimer paragraph
- Server variation note

**Step 2: Add footer CSS**

```css
.site-footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  padding: 40px 80px;
  background: #0A0A15;
  border-top: 2px solid transparent;
  border-image: linear-gradient(90deg, transparent 0%, var(--wow-gold-border) 30%, var(--wow-gold) 50%, var(--wow-gold-border) 70%, transparent 100%) 1;
  text-align: center;
}
```

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add footer with disclaimer"
```

---

## Task 8: Interactive Effects (JavaScript)

**Files:**
- Modify: `index.html`

**Step 1: Add scroll-reveal animations**

Add a `<script>` before `</body>`:

```javascript
// Scroll-reveal: fade-in-up as sections enter viewport
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('revealed');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.content-section, .wow-card, .wow-panel').forEach(el => {
  el.classList.add('reveal');
  observer.observe(el);
});
```

**Step 2: Add reveal CSS**

```css
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.reveal.revealed {
  opacity: 1;
  transform: translateY(0);
}
/* Stagger card animations */
.card-grid .reveal:nth-child(2) { transition-delay: 0.15s; }
.card-grid .reveal:nth-child(3) { transition-delay: 0.3s; }
```

**Step 3: Add divider shimmer animation**

```css
@keyframes shimmer {
  0% { background-position: -400px 0; }
  100% { background-position: 400px 0; }
}
.wow-divider {
  background-size: 800px 3px;
  animation: shimmer 3s ease-in-out infinite;
}
```

**Step 4: Add navbar background on scroll**

```javascript
// Navbar gets more opaque on scroll
const navbar = document.querySelector('.navbar');
window.addEventListener('scroll', () => {
  navbar.classList.toggle('scrolled', window.scrollY > 50);
});
```

```css
.navbar { background: rgba(10, 10, 21, 0.8); backdrop-filter: blur(10px); transition: background 0.3s ease; }
.navbar.scrolled { background: rgba(10, 10, 21, 0.95); }
```

**Step 5: Verify all effects**

- Scroll down: sections fade in with stagger
- Dividers shimmer
- Nav gets more opaque on scroll
- Smooth scroll on anchor clicks

**Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add scroll animations, shimmer dividers, and nav scroll effect"
```

---

## Task 9: Responsive Design

**Files:**
- Modify: `index.html`

**Step 1: Add media queries**

```css
@media (max-width: 1024px) {
  .content-section { padding: 40px 40px; }
  .card-grid { grid-template-columns: repeat(2, 1fr); }
  .hero-title { font-size: 40px; }
}

@media (max-width: 768px) {
  .card-grid { grid-template-columns: 1fr; }
  .two-col { grid-template-columns: 1fr; }
  .navbar { padding: 0 20px; }
  .nav-links { gap: 16px; }
  .hero { padding: 60px 24px; }
  .hero-title { font-size: 32px; }
  .hero-subtitle { font-size: 20px; letter-spacing: 3px; }
  .wow-divider { width: 280px; }
  .content-section { padding: 40px 24px; }
}

@media (max-width: 480px) {
  .nav-links { display: none; } /* or hamburger menu */
  .hero-title { font-size: 26px; }
  .hero-subtitle { font-size: 16px; }
}
```

**Step 2: Add prefers-reduced-motion**

```css
@media (prefers-reduced-motion: reduce) {
  .reveal { opacity: 1; transform: none; transition: none; }
  .wow-divider { animation: none; }
  html { scroll-behavior: auto; }
}
```

**Step 3: Test at 375px, 768px, 1024px, 1440px**

All breakpoints should look clean. Cards stack, text sizes adjust, spacing tightens.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add responsive breakpoints and reduced-motion support"
```

---

## Task 10: GitHub Repo + Pages Deployment

**Files:**
- Modify: repo settings

**Step 1: Create GitHub repo**

```bash
cd /Users/vendetta8247/Coding/midnight-tailoring-gold
gh repo create midnight-tailoring-gold --public --source=. --push
```

**Step 2: Enable GitHub Pages**

```bash
gh api repos/{owner}/midnight-tailoring-gold/pages -X POST -f build_type=workflow -f source.branch=main -f source.path=/
```

Or enable via Settings > Pages > Source: Deploy from branch `main`, folder `/ (root)`.

**Step 3: Verify deployment**

Visit `https://<username>.github.io/midnight-tailoring-gold/` and confirm the site loads correctly.

**Step 4: Commit any final tweaks**

```bash
git add -A
git commit -m "chore: finalize for GitHub Pages deployment"
git push
```
