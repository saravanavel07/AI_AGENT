<div align="center">
  <img src="assets/ai-agent-banner.svg" alt="AI_AGENT — Intelligence in motion" width="100%" />
  <br />
  <p><strong>A focused, responsive landing page exploring thoughtful AI-inspired design.</strong></p>
  <p>Clear ideas. Calm interactions. A living particle network.</p>
</div>

## Contents

- [Overview](#overview)
- [Live animation preview](#live-animation-preview)
- [Technology stack](#technology-stack)
- [Highlights](#highlights)
- [Motion and accessibility](#motion-and-accessibility)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Customization](#customization)
- [Scope](#scope)

## Overview

**AI_AGENT** is a single-page, static web experience. Its dark, responsive interface pairs concise product messaging with a canvas-based particle animation. The project is intentionally lightweight: the page, styles, and interactive behavior are implemented directly in `index.html`, with no framework, package manager, build process, or runtime service.

> [!NOTE]
> This repository contains the landing-page experience and visual concept. It does not include an AI model, API integration, account system, or backend service.

## Live animation preview

<div align="center">
  <img src="assets/ai-agent-live-preview.gif" alt="Looping animated preview of the AI_AGENT particle field" width="100%" />
  <br />
  <sub>Looping preview of drifting particles and nearby connections, inspired by the page's Canvas animation.</sub>
</div>

GitHub README content cannot run the page's JavaScript or interactive Canvas directly. This embedded GIF provides an automatically looping preview; open `index.html` to use the live pause and play control.

## Technology stack

<div align="center">
  <img src="assets/ai-agent-mark.svg" alt="Original AI_AGENT logo mark" width="72" height="72" />
  <p><strong>Core technologies</strong></p>
  <table>
    <tr>
      <td align="center" width="33%">
        <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" alt="HTML5 logo" width="76" height="76" />
        <br /><strong>HTML5</strong><br />Semantic document structure
      </td>
      <td align="center" width="33%">
        <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" alt="CSS3 logo" width="76" height="76" />
        <br /><strong>CSS3</strong><br />Responsive layout and visual system
      </td>
      <td align="center" width="33%">
        <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" alt="JavaScript logo" width="76" height="76" />
        <br /><strong>JavaScript ES6+</strong><br />Page interactions and animation logic
      </td>
    </tr>
  </table>
</div>

**Graphics and motion:** The browser's native Canvas 2D API renders the animated particle field. CSS keyframes provide page entrance, glow, and status-indicator effects. No additional graphics or animation library is used.

<div align="center">
  <img src="assets/readme-tech-flow.svg" alt="Animated diagram showing HTML structure, CSS styling, JavaScript behavior, and Canvas rendering working together" width="100%" />
  <sub>How the page's browser-native layers work together</sub>
</div>

## Highlights

- **Particle network:** Softly glowing points drift across the page, with subtle lines connecting nearby particles.
- **Responsive presentation:** A flexible hero layout and stacked feature cards adapt to narrow screens.
- **Motion controls:** Visitors can pause and resume the canvas animation with a clearly labeled button.
- **Motion-aware behavior:** Continuous canvas drawing is disabled when the operating system requests reduced motion, and the animation pauses when the document is hidden.
- **High-density rendering:** Canvas resolution follows the display pixel ratio, capped at 2 to limit rendering cost.
- **Self-contained runtime:** Open the HTML page directly or serve it with any static file server; there is no installation step.

<div align="center">
  <img src="assets/readme-particle-network.svg" alt="Animated particle-network illustration inspired by the landing page canvas animation" width="100%" />
  <sub>Animated vector illustration of the particle-and-connection effect</sub>
</div>

## Motion and accessibility

The canvas is decorative and marked as hidden from assistive technology. The motion button has an accessible name and pressed state, and keyboard users get a visible focus outline. The page uses semantic landmarks and headings, adapts its feature cards for smaller screens, and respects the system reduced-motion preference.

The README's **1600 × 640 SVG banner** is a separate visual asset. It uses scalable vector artwork for a 3D-inspired animated core and orbiting particles; it does not add a 3D engine to the landing page itself. The additional animated diagrams are also standalone SVG illustrations, not recordings of the page.

## Getting started

### Open directly

Open `index.html` in a current desktop or mobile browser. No build or dependency installation is needed.

### Run a local server

From the repository root, start Python's built-in static server:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

Any static server can be used instead. The repository has no package scripts or build command.

## Project structure

```text
.
├── assets/
│   ├── ai-agent-banner.svg        # Animated, high-resolution README banner
│   ├── ai-agent-live-preview.gif  # Auto-looping particle animation preview
│   ├── ai-agent-mark.svg          # Original project mark as a scalable SVG
│   ├── readme-particle-network.svg # Animated particle-network illustration
│   └── readme-tech-flow.svg       # Animated browser technology flow
├── index.html                     # Page structure, styles, and particle animation
└── README.md                      # Project documentation
```

## Customization

- **Content:** Edit the hero copy and feature cards in `index.html`.
- **Visual theme:** Adjust the CSS custom properties near the top of the `<style>` block, including the background, accent, and text colors.
- **Particle behavior:** Tune the particle count, speed, radius, connection distance, or rendering logic in the inline script.
- **Brand artwork:** Update the SVG files in `assets/`; their vector format scales cleanly at different display sizes.

## Scope

AI_AGENT is a static front-end showcase, not a production AI product. It currently has no data persistence, server-side processing, external API calls, or automated test/build pipeline. Its implementation can be hosted on any static web host that serves HTML, CSS, JavaScript, and SVG files.

## Browser support

Designed for current browsers with HTML5 Canvas, CSS custom properties, SVG support, and modern JavaScript.