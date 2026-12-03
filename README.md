# Anurag Studios

> *We don't just make films. We create experiences that stay.*

A single-file cinematic showcase website for **Anurag Studios**, an independent film house specializing in feature films, branded films, music videos, and in-house post-production.

## Description

`Anurag Studios2.html` is a self-contained editorial and cinema-inspired web experience built around a black, ivory, electric-blue, and signal-orange palette. It combines expressive condensed and serif typography with smooth scrolling, custom cursor states, procedural canvas and SVG visuals, and interactive modals for film previews and journal articles.

## Features

- **Cinematic Preloader & Curtain Transitions** — Split-screen 35mm-inspired intro loader with progress counter and skip option.
- **Custom Cursor & Film Grain** — Pointer-reactive cursor states (`link`, `play`, `drag`, `read`) on fine-pointer devices, paired with an animated SVG noise grain overlay.
- **Full-Screen Navigation Menu** — Animated overlay menu with section previews and smooth anchor scrolling.
- **Hero & Client Marquee** — Full-viewport letterboxed hero with an HTML5 `<canvas>` backdrop (`#heroCv`), magnetic CTA buttons, and an infinite client marquee.
- **About & Animated Stats** — Editorial statement with scroll-triggered highlights and animated counters.
- **Festival Programme & Showcase** — Asymmetric film grid with hover preview lenses, `REC` timecodes, a pinned showcase (`Marrow Bay`), and a project detail modal with a trailer playback scrubber.
- **Services, Testimonials, Team & Journal** — Interactive service list with floating previews, draggable/clickable client testimonials carousel, horizontal team strip, and a journal section with full article modals.
- **Contact CTA** — Magnetic project-inquiry trigger and one-click email copy (`hello@anuragstudios.example`).

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** (single self-contained file: [`Anurag Studios2.html`](Anurag%20Studios2.html))
- **[GSAP 3.12.5 + ScrollTrigger](https://gsap.com/)** — Scroll choreography, split-text reveals, and parallax motion
- **[Lenis 1.1.13](https://lenis.darkroom.engineering/)** — Smooth scroll interpolation
- **Google Fonts** — `Barlow Condensed`, `Instrument Serif`, `DM Sans`, and `JetBrains Mono`

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/anuragkoirala51-crypto/anuragstudios.git
   cd anuragstudios
   ```
2. Open `Anurag Studios2.html` directly in any modern browser, or serve the folder locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000/Anurag%20Studios2.html`.

> **Note:** Internet access is needed on load to fetch Google Fonts, GSAP, and Lenis from their CDNs.
