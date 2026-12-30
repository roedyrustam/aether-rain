# Aether Rain · Google 2026

[![Antigravity Theme](https://img.shields.io/badge/Antigravity-Theme%20Plugin-1a73e8?style=flat-square)](https://github.com/roedyrustam/aether-rain)
[![Mode: Dark](https://img.shields.io/badge/Mode-Dark-0b101a?style=flat-square)](themes/aether-rain.json)
[![WCAG AA](https://img.shields.io/badge/Contrast-WCAG%20AA-34a853?style=flat-square)](#palette)
[![License: MIT](https://img.shields.io/badge/License-MIT-fbbc04?style=flat-square)](LICENSE)

A dark **Antigravity** UI theme inspired by a rain-slicked global utopia and Google's 2026 milestones — blending **Google & Gemini gradients**, WCAG AA-verified syntax highlighting, and **seamless animated WebP wallpapers**.

![Aether Rain · Google 2026 Home Preview](assets/aether-home-3d.jpg)

## Features

- **Dark UI Palette (WCAG AA)** — Deep midnight-navy canvas (`#0b101a`) paired with Google Blue (`#1a73e8`), Red (`#ea4335`), Yellow (`#fbbc04`), Green (`#34a853`), and Gemini Violet (`#c58af9`) accents. Every core text and control pairing meets WCAG AA (`>= 4.5:1` for body and primary controls, `>= 3.0:1` for accents and comments).
- **Animated Home Wallpaper** (`assets/aether-home-animated.webp`) — Seamless looping 3D isometric eco-citadel depicting:
  - **Gemini 4 Core Spire** (Argon · Carbon · Neon · Helium) with pulsing aurora halo & 4-point star flare
  - **Project Suncatcher** orbital TPU satellite beaming data pulses down to the spire
  - **Waymo** autonomous transit loop with gliding emerald light trails
  - **Project Genie 4** eco-garden & greenhouse dome
  - **Co-Scientist** warm amber research pavilion & **Quantum AI** lab dome
  - Volumetric motion-blurred rain & concentric rainwater basin ripples
- **Animated Chat Wallpaper** (`assets/aether-chat-animated.webp`) — Calm midnight-navy rain-on-glass macro backdrop with subtle breathing corner bokeh so prose and code stay razor-sharp.
- **Fallback Assets Included** — Static 3D renders (`JPG`) and lightweight CSS-animated `SVG` wallpapers for lower-power devices.

## Assets

| Surface | Animated WebP (Default) | Static 3D JPG | Lightweight SVG |
| :--- | :--- | :--- | :--- |
| Home | `assets/aether-home-animated.webp` (718 KB) | `assets/aether-home-3d.jpg` (526 KB) | `assets/aether-home.svg` (19 KB) |
| Chat | `assets/aether-chat-animated.webp` (158 KB) | `assets/aether-chat-glass.jpg` (429 KB) | `assets/aether-chat.svg` (5 KB) |

## Palette

| Role | Color | Contrast |
| :--- | :--- | :--- |
| Background | `#0b101a` | — |
| Card | `#111827` | — |
| Sidebar | `#0d1320` | — |
| Foreground (on Background / Card) | `#edf2f7` | `16.90:1` / `15.75:1` |
| Primary — Google Blue (with `#ffffff` text) | `#1a73e8` | `4.51:1` |
| Link (on Background / Card) | `#8ab4f8` | `9.03:1` / `8.42:1` |
| Success — Google Green (on Background / Card) | `#34a853` | `6.23:1` / `5.81:1` |
| Warning — Google Yellow (on Background / Card) | `#fbbc04` | `11.15:1` / `10.39:1` |
| Error — Google Red (on Background / Card) | `#ea4335` | `4.85:1` / `4.52:1` |
| Comment (on Background / Card) | `#8492a6` | `6.02:1` / `5.61:1` |

## Installation

1. Clone this repository into your Antigravity plugins directory:

   - **Windows (PowerShell):**
     ```powershell
     git clone https://github.com/roedyrustam/aether-rain.git "$env:USERPROFILE\.gemini\config\plugins\aether-rain-utopia"
     ```
   - **macOS / Linux:**
     ```bash
     git clone https://github.com/roedyrustam/aether-rain.git ~/.gemini/config/plugins/aether-rain-utopia
     ```

2. Open Antigravity → **Settings > Appearance > Preset** and select **Aether Rain · Google 2026**.

## Switching Wallpaper Variant

Edit `wallpapers` in `themes/aether-rain.json` to use the static JPG or lightweight SVG assets instead of animated WebP:

```json
"wallpapers": {
  "home": { "src": "assets/aether-home.svg", "rendering": "auto", "opacity": 0.98 },
  "chat": { "src": "assets/aether-chat.svg", "rendering": "auto", "opacity": 0.62 }
}
```

## License

[MIT](LICENSE) © 2026 Roedy Rustam
