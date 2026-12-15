<div align="center">
  <img src="assets/ai-agent-banner.svg" alt="AI_AGENT — thoughtful intelligence, built to move ideas forward" width="100%" />
  <br />
  <p><strong>A lightweight, responsive AI-inspired landing page with a living particle network.</strong></p>
</div>

## 🧰 Tech Stack

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-markup-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="Vanilla JavaScript" />
  <img src="https://img.shields.io/badge/Canvas-2D%20animation-7B61FF?style=for-the-badge" alt="Canvas 2D animation" />
</div>

| Technology | Role |
| --- | --- |
| **HTML5** | Semantic page structure and accessible controls |
| **CSS3** | Responsive layout, gradients, transitions, and motion effects |
| **Vanilla JavaScript (ES6+)** | Particle simulation, animation controls, and page interactions |
| **HTML Canvas 2D** | High-DPI particle rendering and network connections |

No framework, package installation, external font, or build step is required.

## ✨ About

**AI_AGENT** is a single-page experience built around a calm, modern visual identity. A softly animated canvas of particles and connecting lines brings the hero to life, while the responsive layout and accessible motion controls keep the page comfortable to use.

## 🚀 Run locally

Open `index.html` in a modern browser, or start a local static server:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## 🎇 Motion and accessibility

- A live canvas animation moves softly glowing particles and draws links between nearby points.
- Canvas rendering adapts to high-density screens, with device-pixel-ratio scaling capped for performance.
- Use the **Pause animation** button to stop or resume motion.
- The animation honors the system's reduced-motion preference and pauses when the page is hidden.
- The layout adapts to mobile, tablet, and desktop widths; interactive controls have visible keyboard focus.
- The README banner is a scalable SVG with subtle motion, echoing the original mark in the page header.

## 🗂️ Project structure

```text
.
├── assets/
│   ├── ai-agent-banner.svg   # Animated, scalable README banner
│   └── ai-agent-mark.svg     # Scalable project logo mark
├── index.html                # Complete landing page, styles, and animation
└── README.md
```

## 🎨 Customize

Edit the copy and theme variables in the `<style>` block in `index.html`. The canvas particle count and movement are configured in the inline script. The logo and README banner are standalone SVG files in `assets/`.

## 🌐 Browser support

Designed for current browsers supporting HTML5 Canvas, CSS custom properties, and modern JavaScript.

## 📄 License

No license has been specified for this project. Add a license file if you intend to grant reuse or distribution rights.
