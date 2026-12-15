<div align="center">
  <img src="assets/ai-agent-banner.svg" alt="AI_AGENT — thoughtful intelligence, built to move ideas forward" width="100%" />
  <br />
  <p><strong>A lightweight, responsive AI-inspired landing page with a living particle network.</strong></p>
</div>

## 🧰 Technology

<div align="center">
  <img src="assets/ai-agent-mark.svg" alt="Original AI_AGENT logo mark" width="88" height="88" />
  <p><strong>AI_AGENT · Core technologies</strong></p>
  <table>
    <tr>
      <td align="center" width="33%">
        <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" alt="HTML5 logo" width="76" height="76" />
        <br /><strong>HTML5</strong><br />Semantic page structure
      </td>
      <td align="center" width="33%">
        <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" alt="CSS3 logo" width="76" height="76" />
        <br /><strong>CSS3</strong><br />Responsive visual system
      </td>
      <td align="center" width="33%">
        <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" alt="JavaScript logo" width="76" height="76" />
        <br /><strong>JavaScript ES6+</strong><br />Interactions and animation logic
      </td>
    </tr>
  </table>
  <p><strong>Graphics:</strong> Native Canvas 2D API for the animated particle network.</p>
  <p><strong>Architecture:</strong> Dependency-free static page; no framework or build step.</p>
</div>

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
- The README banner is a high-resolution, scalable SVG with a 3D-inspired animated core, orbiting particles, and the original logo mark.

## 🗂️ Project structure

```text
.
├── assets/
│   ├── ai-agent-banner.svg   # High-resolution 3D-style animated README banner
│   └── ai-agent-mark.svg     # Scalable project logo mark
├── index.html                # Complete landing page, styles, and animation
└── README.md
```

## 🎨 Customize

Edit the copy and theme variables in the `<style>` block in `index.html`. The canvas particle count and movement are configured in the inline script. The logo and README banner are standalone SVG files in `assets/`.

## 🌐 Browser support

Designed for current browsers supporting HTML5 Canvas, CSS custom properties, and modern JavaScript.
