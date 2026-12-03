<div align="center">

# Peekaboo — Step Inside History

**Immersive XR cultural platform · website prototype (V20)**

[![Live demo](https://img.shields.io/badge/▶_Live_demo-GitHub_Pages-8b6f47?style=for-the-badge)](https://USERNAME.github.io/REPO-NAME/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

<img src="docs/screenshots/hero.jpg" alt="Peekaboo — hero section" width="100%">

</div>

## About

Peekaboo lets visitors *step inside history*: immersive "séances" built with museums and cultural partners
(Lugdunum, Pont du Gard, Champollion…), browsable by era — Antiquity, Medieval, Prehistoric, Maritime, Arts & Décor.

This repository contains the marketing / catalogue website: a single static page, no build step, no framework.

## Preview

| Séance catalogue | Partners & footer |
|---|---|
| <img src="docs/screenshots/catalog.jpg" alt="Catalogue"> | <img src="docs/screenshots/footer.jpg" alt="Footer"> |

<p align="center"><img src="docs/screenshots/mobile.jpg" alt="Mobile view" width="280"><br><sub>Mobile view</sub></p>

## Features

- Full-screen video hero slider with auto-play and manual navigation
- Demo video section
- Séance catalogue filtered by category, with a detail modal for each experience
- Museum & media partner logo wall
- Language switcher (EN / FR), FAQ accordion, subscription & contact sections
- Responsive layout (desktop → mobile)

## Project structure

```
.
├── index.html              # Page markup
├── css/
│   └── style.css           # All styles (design tokens, layout, components, responsive)
├── js/
│   └── main.js             # Slider, filters, modal, FAQ, i18n
├── assets/
│   ├── images/
│   │   ├── seances/        # Séance thumbnails (seance-1a … 5e)
│   │   ├── devices/        # Device mock-ups
│   │   ├── logos/          # Partner logos
│   │   └── backgrounds/    # Section backgrounds
│   └── videos/             # hero-1…3.mp4 (slider), demo.mp4
└── docs/
    └── screenshots/        # Images used in this README
```

## Run locally

Open `index.html` in a browser — or, so the videos load reliably, serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://USERNAME.github.io/REPO-NAME/` — update the link at the top of this README.

## Credits

Design & 3D/motion: **Kym** — [kym-design.com](https://kym-design.com)
Fonts: Cormorant Garamond, DM Serif Text, Inter, Outfit (Google Fonts).
Partner logos are the property of their respective owners and are shown for presentation purposes.

© 2026 Peekaboo XR — Paris, France. All rights reserved.
