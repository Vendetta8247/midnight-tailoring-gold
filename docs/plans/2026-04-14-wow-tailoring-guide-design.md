# WoW Tailoring Gold Guide — Design Document

## Overview

A single-page static website hosted on GitHub Pages. A World of Warcraft: The War Within (Midnight) tailoring profession gold-making guide with an authentic WoW fantasy aesthetic.

## Technology

- **Single `index.html` file** with inline CSS, no JS frameworks
- **GitHub Pages** deployment
- **No build step** — pure HTML/CSS with vanilla JS for effects

## Content Sections

1. **Navigation Bar** — Fixed top nav with site title + section anchor links
2. **Hero Section** — Title, subtitle, description, CTA button
3. **Cloth Farming Spots** — 3 cards with location, cloth type, description, gold/hr estimate
4. **Crafting Order Strategies** — 2 panels (Public Orders, Personal Orders) with bullet tips
5. **Auction House Strategy** — 3 icon-led cards (Timing, Undercutting, Market Control)
6. **Footer** — Disclaimer, credits

## Design Language

### Colors (WoW UI Palette)
| Token | Hex | Usage |
|-------|-----|-------|
| Gold | `#FFD100` | Headers, titles, accents |
| Gold Light | `#FFE680` | Hover states, glows |
| Gold Border | `#C79C6E` | Borders, muted gold text |
| Gold Dark | `#8B6914` | Subtle borders, divider edges |
| BG Dark | `#0D0D1A` | Primary background |
| BG Panel | `#1A1A2E` | Alternating section bg |
| Cloth Purple | `#6B3FA0` | Tailoring-themed accents |
| Cloth Lavender | `#C0A0E0` | Tailoring section headers |
| Text White | `#E2E8F0` | Body text |

### Item Quality Colors (for content hierarchy)
| Quality | Hex | Usage |
|---------|-----|-------|
| Uncommon (Green) | `#1EFF00` | Common cloth names, icons |
| Rare (Blue) | `#0070DD` | Location names |
| Epic (Purple) | `#A335EE` | Premium cloth names |
| Legendary (Orange) | `#FF8000` | Gold estimates, highlights |

### Typography
- **Titles:** MedievalSharp (Google Fonts) — fantasy blackletter for hero
- **Headings:** Cinzel (Google Fonts) — classical serif, WoW header feel
- **Body:** Open Sans (Google Fonts) — clean readable body text

### Visual Effects (CSS)
- Gold gradient dividers with diamond ornaments
- Beveled metallic borders on panels (gradient border-image)
- Gold text-shadow glow on headers
- Radial purple gradient on hero background
- Inner shadow on panels for depth
- Corner ornaments via pseudo-elements

### Interactive Effects (Implementation)
- **Card hover:** Gold border glow + subtle scale(1.02) + box-shadow expansion
- **Button hover:** Border color brightens, outer gold glow intensifies
- **Nav links:** Gold color transition on hover
- **Scroll animations:** Fade-in-up on sections as they enter viewport (IntersectionObserver)
- **Divider animation:** Shimmer/pulse on the gold gradient dividers
- **Smooth scrolling:** CSS scroll-behavior for anchor links
- **Parallax-lite:** Subtle background movement on hero section

### Layout
- Max-width 1440px, responsive down to 375px
- 3-column card grid collapses to single column on mobile
- 2-column crafting orders collapses to stacked on mobile
- Sticky nav on scroll

## Content Source
- User will provide initial content briefs for each section
- AI will expand bullet points into full guide text
- Placeholder content from design phase to be replaced

## Deployment
- GitHub repo: `midnight-tailoring-gold`
- Branch: `main`
- GitHub Pages served from root `/`
