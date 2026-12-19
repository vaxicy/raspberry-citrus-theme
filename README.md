<p align="center">
  <img src="logo/logo.png" width="128" alt="Raspberry Citrus Theme logo">
</p>

<h1 align="center">Raspberry Citrus Theme</h1>

<p align="center">
  A playful fruit-sorbet Chrome theme with a raspberry frame, a pink-grapefruit toolbar and a pastel green New Tab Page.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/manifest-v3-bc2f59" alt="Manifest V3">
  <img src="https://img.shields.io/badge/version-1.0.0-d57187" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/colors-only-edf4d8" alt="Solid colors">
  <img src="https://img.shields.io/badge/license-non--commercial-5a6830" alt="Non-commercial license">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/vaxicy/raspberry-citrus-theme/main/store-assets/promo/1400x560.png?v=2" alt="Raspberry Citrus Theme promo" width="700">
</p>

## Overview

Raspberry Citrus is a bright fruit-stand palette: raspberry red anchors the window, pink grapefruit softens the toolbar, and lemon and lime add sorbet accents on a pastel green page. Deep green New Tab ink keeps shortcuts readable while the chrome stays dark and lively.

## Design Concept

| Color | Hex | RGB | Role |
|---|---|---|---|
| Raspberry | `#BC2F59` | 188, 47, 89 | Frame |
| Pink Grapefruit | `#D57187` | 213, 113, 135 | Toolbar, active tab |
| Lemon | `#EBB235` | 235, 178, 53 | Buttons, header |
| Lime | `#BEB852` | 190, 184, 82 | Secondary buttons |
| Vanilla | `#EDE3D0` | 237, 227, 208 | Accent |
| Pastel Green | `#EDF4D8` | 237, 244, 216 | New Tab background |
| Deep Green Ink | `#5A6830` | 90, 104, 48 | New Tab text |
| Deep Berry Ink | `#3A1E26` | 58, 30, 38 | Chrome text, button text |

Four choices hold it together:

1. **Raspberry anchors the chrome** — cream text on `#BC2F59` reaches roughly 5.1:1.
2. **Pink grapefruit lifts the toolbar** — deep ink `#3A1E26` keeps tabs, bookmarks and icons readable.
3. **The page was softened to pastel green** — the first cream page felt wrong with the fruit palette; `#EDF4D8` keeps the garden note without competing with lemon and lime.
4. **NTP text uses a separate deep green** — `#5A6830` reaches about 5.4:1 on the page and matches the lime family better than raspberry ink.

## Features

- Pure color, no wallpaper, no textures, no gradients
- Raspberry frame with a pink-grapefruit toolbar
- Pastel green New Tab Page with deep green ink
- Lemon buttons and lime secondary buttons
- Transparent 128×128 fruit-sorbet icon
- No scripts, no permissions, no data collection

## Screenshots

| Browser | Introduction |
|:-:|:-:|
| <img src="https://raw.githubusercontent.com/vaxicy/raspberry-citrus-theme/main/store-assets/screenshots/en/screenshot-1-browser.png?v=2" width="420" alt="Raspberry Citrus new tab"> | <img src="https://raw.githubusercontent.com/vaxicy/raspberry-citrus-theme/main/store-assets/screenshots/en/screenshot-2-introduction.png?v=2" width="420" alt="Raspberry Citrus palette"> |

The first screenshot is the real installed Chrome window. Personal bookmarks, extension icons, the profile avatar and the second tab are covered with matching colours; the browser frame, native new-tab layout, window controls, AI cards and the Google wordmark stay untouched.

## Installation

### Load unpacked (development)

1. Download or clone this repository.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode** in the top right.
4. Click **Load unpacked** and select this folder (`raspberry-citrus-theme`).
5. The theme is active immediately.

### Package for the Chrome Web Store

The upload zip contains `manifest.json` and `logo/logo.png`:

```
raspberry-citrus-theme-1.0.0.zip
```

## Store listing copy

Suggested description:

> Raspberry Citrus is a playful fruit-sorbet Chrome theme with a raspberry frame, a pink-grapefruit toolbar and a pastel green New Tab Page. Deep green NTP ink keeps shortcuts readable, while dark chrome text covers tabs and icons. Lemon and lime accents. Solid colors only, no wallpaper.

## Project structure

| File | Purpose |
|---|---|
| `manifest.json` | Theme definition (inlined `theme` field, solid colors only) |
| `theme.config.json` | Config-driven source of colors, logo candidates, screenshot redaction, and store copy |
| `logo/logo.png` | 128×128 transparent store icon — fruit-sorbet rings |
| `store-assets/screenshots/en/screenshot-1-browser.png` | Redacted real-browser screenshot (1280×800) |
| `store-assets/screenshots/en/screenshot-2-introduction.png` | Palette introduction (1280×800) |
| `store-assets/promo/1400x560.png` | Marquee promo tile |
| `store-assets/promo/440x280.png` | Small promo tile |
| `scripts/` | Regeneration helpers from the `chrome-theme-workflow` skill |
| `LICENSE` | Non-Commercial License (English / 中文) |

## Regenerating assets

```bash
py -3 path/to/chrome-theme-workflow/scripts/init_theme.py . --force
py -3 path/to/chrome-theme-workflow/scripts/generate_logo_candidates.py .
py -3 path/to/chrome-theme-workflow/scripts/prepare_native_screenshot.py .
py -3 path/to/chrome-theme-workflow/scripts/generate_store_assets.py .
py -3 path/to/chrome-theme-workflow/scripts/package_upload.py .
```

Update `theme.config.json` before regenerating: the screenshot redaction rectangles must be re-measured for every new source image.

## License

Raspberry Citrus Theme is released under the Non-Commercial License. See `LICENSE` for full text (English / 中文).
