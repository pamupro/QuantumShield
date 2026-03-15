# QuantumShield Sim 🛰️⚛️

> The world's first AI-powered quantum satellite communication security simulator.

## Overview

QuantumShield Sim is a browser-based simulation and visualisation platform for quantum key distribution (QKD) satellite networks. It allows quantum researchers, cybersecurity teams, and universities to simulate, test, and analyse QKD protocols over satellite constellations — with an AI-powered threat intelligence engine built in.

## Features

- **3D Satellite Network Builder** — Drag and drop satellites, ground stations and relay nodes
- **QKD Protocol Simulator** — BB84, E91 and BBM92 protocols with real-time visualisation
- **AI Threat Intelligence Engine** — Automatic vulnerability detection and recommendations
- **Attack Injection** — Simulate PNS, intercept-resend and man-in-the-middle attacks
- **Research Analytics** — Track QBER, key generation rates, link uptime and entropy
- **One-Click Audit Reports** — Professional PDF security reports for grants and clients

## Pages

| File | Description |
|------|-------------|
| `index.html` | Main landing page |
| `docs.html` | Technical documentation |
| `about.html` | About / company page |
| `contact.html` | Contact form |
| `signin.html` | Sign in page |
| `signup.html` | Create account page |
| `privacy.html` | Privacy policy |
| `css/style.css` | All styles |
| `js/main.js` | All JavaScript |

## Getting Started

This is a static HTML/CSS/JS website. To run locally:

```bash
# Clone the repo
git clone https://github.com/yourusername/quantumshield-sim.git
cd quantumshield-sim

# Open in browser (no build step needed)
open index.html

# Or serve with a simple HTTP server
npx serve .
# or
python3 -m http.server 3000
```

## Deploying to GitHub Pages

1. Push to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch → main → / (root)**
4. Your site will be live at `https://yourusername.github.io/quantumshield-sim`

## Tech Stack

- Pure **HTML5 / CSS3 / Vanilla JavaScript** — no frameworks, no build step
- **Bricolage Grotesque** + **Instrument Serif** + **DM Mono** (Google Fonts)
- CSS custom properties for theming
- IntersectionObserver for scroll animations
- Fully responsive — mobile, tablet, desktop

## Customisation

### Colours
All colours are defined as CSS variables in `css/style.css`:
```css
:root {
  --blue: #1a6bff;      /* Primary accent */
  --ink: #0f0f0e;       /* Main text */
  --muted: #6a6a64;     /* Secondary text */
  --off: #f7f7f5;       /* Off-white background */
}
```

### Content
Replace placeholder content (team names, email addresses, pricing) in the HTML files directly.

### Fonts
Fonts are loaded via Google Fonts in each HTML file's `<head>`. Change the import URL and update `font-family` in `css/style.css`.

## Roadmap

- [ ] Interactive 3D globe (Three.js / CesiumJS)
- [ ] Live QKD simulation engine (Qiskit / Python microservice)
- [ ] AI threat analysis API (OpenAI GPT-4o integration)
- [ ] PDF audit report generator
- [ ] User dashboard and workspace
- [ ] Stripe billing integration

## Licence

MIT © 2026 QuantumShield Sim
