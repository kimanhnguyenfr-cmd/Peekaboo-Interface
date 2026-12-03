<div align="center">

# Peekaboo — Step Inside History

**Website & interface concept for an immersive XR cultural platform**

[![Live demo](https://img.shields.io/badge/▶_Live_demo-GitHub_Pages-8b6f47?style=for-the-badge)](https://kimanhnguyenfr-cmd.github.io/Peekaboo-Interface/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

<img src="docs/screenshots/tour.gif" alt="Peekaboo — animated tour of the interface" width="100%">

**[View the live site →](https://kimanhnguyenfr-cmd.github.io/Peekaboo-Interface/)**

</div>

---

## Table of contents

- [About the project](#about-the-project)
- [Preview](#preview)
- [What's on the page](#whats-on-the-page)
- [Séance catalogue](#séance-catalogue)
- [Design system](#design-system)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Code map](#code-map)
- [Run locally](#run-locally)
- [Deploy with GitHub Pages](#deploy-with-github-pages)
- [Credits](#credits)

---

## About the project

**Peekaboo** is a concept for a streaming-style platform of *virtual séances*: immersive 3D experiences that
recreate places and moments that no longer exist — a Roman forum in 43 BC, a sealed prehistoric cave,
an 18th-century frigate under sail. Visitors step inside, move freely, and are guided by an AI companion that narrates and answers questions.

The platform is designed to work **in the browser** (laptop, tablet, phone) and to switch to full stereoscopic mode
on XR headsets — *a headset is a bonus, not a requirement.*

This repository contains the **front-end interface** of the platform: a single static landing / catalogue page,
designed with a cinematic, museum-grade look (dark UI, serif display type, frosted glass, video everywhere).

> Status: design prototype (V20). Séance content, pricing and partner logos are demo content for presentation purposes.

---

## Preview

> All screenshots are taken from the live site at 1440 × 900 (desktop) and 390 × 844 (mobile).

### 1 · Hero slider — 3 featured séances

Full-screen video backgrounds, auto-rotating every 6 seconds, with arrows and progress dots.

| Antiquity — *Walk Through Ancient Lugdunum* | Medieval — *The Lady and the Unicorn* | Maritime — *Inside the Frigate, 1780* |
|---|---|---|
| <img src="docs/screenshots/hero-1.jpg" alt="Hero slide 1 — Lugdunum"> | <img src="docs/screenshots/hero-2.jpg" alt="Hero slide 2 — The Lady and the Unicorn"> | <img src="docs/screenshots/hero-3.jpg" alt="Hero slide 3 — Inside the Frigate"> |

### 2 · Discover the séances

| Demo video — *"See what a séance looks like"* | Catalogue — Netflix-style rows by era |
|---|---|
| <img src="docs/screenshots/video-intro.jpg" alt="Video intro section"> | <img src="docs/screenshots/catalogue.jpg" alt="Séance catalogue"> |
| **Category filter** — here: *Maritime* | **Séance detail** — opens on click |
| <img src="docs/screenshots/category-filter.jpg" alt="Category filter set to Maritime"> | <img src="docs/screenshots/seance-modal.jpg" alt="Séance detail modal"> |

### 3 · The platform

| AI assistant — the guide inside every séance | Compatible devices — draggable coverflow carousel |
|---|---|
| <img src="docs/screenshots/ai-assistant.jpg" alt="AI assistant section"> | <img src="docs/screenshots/devices.jpg" alt="Compatible XR devices carousel"> |

<p align="center"><img src="docs/screenshots/subscribe.jpg" alt="Subscribe section with plans" width="80%"><br><sub>Subscribe — mission statement, plans and free trial</sub></p>

### 4 · Partners, FAQ & community

| Museum & media partners | FAQ — accordion |
|---|---|
| <img src="docs/screenshots/partners.jpg" alt="Partner logo wall"> | <img src="docs/screenshots/faq.jpg" alt="FAQ accordion"> |
| **Follow the journey & Collabs** | **Footer** |
| <img src="docs/screenshots/follow-collabs.jpg" alt="Follow and collabs sections"> | <img src="docs/screenshots/footer.jpg" alt="Footer"> |

### 5 · Bilingual — English / French

Every text on the page switches language from the nav bar.

<p align="center"><img src="docs/screenshots/hero-fr.jpg" alt="French version — La Dame à la Licorne" width="80%"><br><sub>French version — <i>La Dame à la Licorne</i></sub></p>

### 6 · Mobile

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile-hero.jpg" alt="Mobile — hero" width="240"><br><sub>Hero slider</sub></td>
    <td align="center"><img src="docs/screenshots/mobile-catalogue.jpg" alt="Mobile — catalogue" width="240"><br><sub>Catalogue</sub></td>
    <td align="center"><img src="docs/screenshots/mobile-modal.jpg" alt="Mobile — séance detail" width="240"><br><sub>Séance detail</sub></td>
  </tr>
</table>

---

## What's on the page

| # | Section | What it does |
|---|---|---|
| 1 | **Navigation** | Fixed glass nav bar, EN / FR language switcher, Sign in & Subscribe buttons. Turns solid on scroll. |
| 2 | **Hero slider** | 3 full-screen video slides (Lugdunum · The Lady and the Unicorn · Inside the Frigate, 1780), auto-rotating every 6 s with arrows and dots. |
| 3 | **Video intro** | "See what a séance looks like" — autoplaying, muted demo video. |
| 4 | **Category filter** | All · Antiquity · Medieval · Prehistoric · Maritime · Arts & Décor. |
| 5 | **Content rows** | Netflix-style horizontal rows of séance cards (thumbnail, museum, title, duration, category). |
| 6 | **Detail modal** | Click any card → overlay with image, description, year, duration and call to action. |
| 7 | **AI assistant** | Presents the AI companion that guides visitors through each séance. |
| 8 | **Compatible devices** | Draggable coverflow carousel: Meta Quest 3/3S, Pico 4 Ultra, Samsung Galaxy XR, Apple Vision Pro, Viture Luma, Valve Steam Frame, Rokid Glasses, XREAL. |
| 9 | **Subscribe** | Mission statement + free-trial call to action. |
| 10 | **Partners** | Logo wall of museums and media (Louvre, Orsay, Pompidou, Versailles, Quai Branly, France TV, Arte…). |
| 11 | **FAQ** | 7-question accordion (what is a séance, headset needed?, languages, schools, accuracy…). |
| 12 | **Follow the journey** | Community / social section. |
| 13 | **Collabs** | "Schedule a call" section for partnership requests. |
| 14 | **Footer** | Platform, company and legal links. |

All interface text is available in **English and French** (switch in the nav bar).

---

## Séance catalogue

25 séances across 5 categories:

| Antiquity & Rome | Medieval France | Prehistoric Wonders | Maritime Heritage | Arts & Decorative |
|---|---|---|---|---|
| Walk Through Ancient Lugdunum | The Lady and the Unicorn | Building the Megaliths, 4700 BC | Inside the Frigate, 1780 | Inside the Sculptor's Workshop |
| The Amphitheatre at Full Roar | The Roman Baths of Lutetia | Inside the Tumulus | The Great Storm of 1703 | The Alsatian Village, 1880 |
| Deciphering the Rosetta Stone | A Knight's Chamber, 1380 | The First Fire, 4500 BC | The Corsair's Last Voyage | The Lacemakers of Alsace |
| The Temple of Augustus at Dawn | The Scriptorium at Midnight | The Cave Painters of Font-de-Gaume | The Port of La Rochelle, 1628 | The Weavers of Aubusson |
| Pont du Gard — Under Construction | The Tournament at Vincennes, 1337 | Carnac Alignments at Sunrise | Jean Bart's Last Battle, 1696 | A Perfumer's Workshop, 1850 |

---

## Design system

**Mood:** cinematic, dark and quiet — the imagery and video carry the colour; the UI stays neutral.

| Token | Value | Use |
|---|---|---|
| `--bg` | `#080808` | Page background |
| `--bg2` | `#0c0c0c` | Secondary surfaces |
| `--t1` | `#ffffff` | Primary text |
| `--t2` | `#b4b4be` | Secondary text |
| `--t3` | `#7a7a8a` | Muted text, metadata |
| `--g1 / --g2 / --g3` | white at 5 / 9 / 14 % | Glass surfaces (rest / hover / active) |
| `--gbl` | `blur(36px) saturate(200%)` | Frosted-glass blur |

**Typography**

| Role | Font |
|---|---|
| Display (titles) | Cormorant Garamond |
| Body | New Spirit → fallback DM Serif Text |
| Card titles | Outfit |
| UI (nav, buttons, labels) | Inter |

**Signature details:** Apple-style glassmorphism on nav, buttons and menus · metallic "shine" gradient on key text ·
slow 1.1 s cross-fades between hero slides · 16:10 card thumbnails · responsive down to mobile.

---

## Tech stack

- **HTML5 / CSS3 / vanilla JavaScript** — no framework, no build step, no dependencies
- **Google Fonts** for typography
- **MP4 video** for the hero slider and demo
- **GitHub Pages** for hosting

---

## Project structure

```
.
├── index.html                 # Page markup
├── css/
│   └── style.css              # All styles, organised in numbered sections (see Code map)
├── js/
│   └── main.js                # Translations (EN/FR), séance data, slider, filter, modal, FAQ, carousel
├── assets/
│   ├── images/
│   │   ├── seances/           # Séance thumbnails      seance-1a.jpg … seance-5e.jpg
│   │   ├── devices/           # XR device visuals      device-01.jpg … device-08.jpg
│   │   ├── logos/             # Partner logos          louvre.png, orsay.png, arte.png…
│   │   ├── backgrounds/       # Section backgrounds    contact.jpg
│   │   └── ai-assistant.png   # AI assistant visual
│   └── videos/
│       ├── hero-1.mp4 … hero-3.mp4   # Hero slider
│       └── demo.mp4                  # "See what a séance looks like"
└── docs/
    └── screenshots/           # Images used in this README
```

---

## Code map

`css/style.css` is split into numbered sections so any part of the page is quick to find:

| § | Section | § | Section |
|---|---|---|---|
| 1 | Design tokens | 9 | Subscribe / pricing |
| 2 | Reset & base | 10 | Footer |
| 3 | Gold / shine utilities | 11 | Detail modal |
| 3b | Glassmorphism | 12 | Responsive |
| 4 | Navigation | 13 | AI assistant |
| 5 | Hero slider | 13b | Compatible devices carousel |
| 6 | Video intro | 14 | FAQ |
| 7 | Category filter bar | 15 | Follow us |
| 8 | Content rows & cards | 16 | Collabs |

`js/main.js` holds the EN/FR translation dictionary, the séance data (title, museum, year, duration, category, description, image),
and the interactions: hero slider, category filter, detail modal, FAQ accordion, device carousel and nav scroll state.

**To add a séance:** add an image to `assets/images/seances/`, then add an entry to the séance data in `js/main.js`.
**To change a text:** edit it in both the `en` and `fr` blocks of the translation dictionary in `js/main.js`.

---

## Run locally

No installation needed. Serve the folder so the videos load reliably:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

(Opening `index.html` directly also works in most browsers.)

---

## Deploy with GitHub Pages

1. **Settings → Pages**
2. **Build and deployment** → *Deploy from a branch* → branch `main`, folder `/ (root)` → **Save**
3. The site is published at **https://kimanhnguyenfr-cmd.github.io/Peekaboo-Interface/**

Every push to `main` updates the live site automatically within a minute or two.

---

## Credits

**Concept, art direction, UI design, 3D & motion:** Kym — [kym-design.com](https://kym-design.com)

Fonts: Cormorant Garamond, DM Serif Text, Inter, Outfit (Google Fonts).
Museum and media logos are the property of their respective owners and are used here for presentation purposes only.

© 2026 Peekaboo XR — Paris, France. All rights reserved.
