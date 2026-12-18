# Macy's Gift Finder Email Modules

A library of reusable **"Gifts for every budget" modules** for Macy's holiday emails. They're side-by-side cards with **background images and live text on top**, built with **VML so the backgrounds show up in Outlook**, with **dark mode** support and five design treatments that share one code pattern.

**[View the live preview →](https://macys-gift-finder-modules.netlify.app/)**

![A gift finder module: price tiles and a gift card tile](screenshots/gift-finder-module.png)

---

## Overview

Gift finder modules point shoppers to price-based gift edits: **$25 and under**, **$50 and under**, **$100 and under**, **Luxe gifts**, **Top 100 gifts** and **Gift cards**. The marketing team needed one module they could restyle for different campaigns without rebuilding it each time. This repo holds five treatments of that module, ready to drop into a larger email template:

| Treatment | Tiles | Look |
| --- | --- | --- |
| Solid color border | 5 | Grey frame, light fill |
| Solid color border | 6 | Adds a "Top 100" tile and a split gift card tile |
| Patterned background border | 5 | Illustrated pattern frame behind each tile |
| Wooden border | 6 | Wood-grain frame |
| Golden border | 6 | Gold frame with a red gradient fill and white text |

<img src="screenshots/all-treatments.png" alt="All five gift finder treatments stacked" width="360">

## Tech stack

| Tool | Used for |
| --- | --- |
| **HTML** | Two-column hybrid table layout for the tiles |
| **CSS** | Background images, media queries, dark mode rules, the Macy's Sans webfont with fallbacks |
| **VML** | `v:rect` and `v:fill` background images behind live text, so Outlook for Windows shows the artwork |
| **FreeMarker (Responsys)** | Template variable blocks for the sending platform (commented out for the preview) |
| **Litmus** | Rendering checks across clients and devices |

## How it's built

### Background images with live text in every client
Each tile is a cell with a CSS `background-image`. Outlook for Windows ignores CSS backgrounds, so every tile also has a VML rectangle sized to the tile (302×93 or 302×128 for half-width tiles, 628×108 for full-width ones) with the image as its fill. The price text is placed inside a `v:textbox`:

```html
<!--[if gte mso 9]>
<v:rect fill="true" stroke="false" style="width:302px;height:93px;">
  <v:fill type="frame" src="…/tile-bg.png" />
  <v:textbox inset="0,0,0,0">
<![endif]-->
      <p>$25</p> and under
<!--[if gte mso 9]></v:textbox></v:rect><![endif]-->
```

The prices stay as live text: easy to edit, readable with images off and crisp on high-density screens.

### Dark mode
- `@media (prefers-color-scheme: dark)` utility classes (`.dm_bg_dark`, `.dm_bg_darkgrey` and others) control colors in Apple Mail and iOS.
- `[data-ogsc]` overrides (`.dm-black-ol`, `.dm-white-ol`) handle Outlook.com and the Outlook apps, which apply their own dark mode.
- `color-scheme` meta tags tell clients the email supports both modes.

### One pattern, many looks
All five treatments share the same table structure and class names. Only the frame art, colors and tile count change, so a new seasonal look is mostly a swap of images and colors.

### Responsive
Below 480px, the tiles keep their tap-friendly two-column grid and the type scales down to fit.

## Accessibility

- `lang="en"` on the document, and layout tables marked `role="presentation"`
- Section titles are real `h3` headings, and each tile's link text describes where it goes ("$25 and under", "Luxe gifts")
- Prices are live text, not baked into images, so screen readers and image-blocking clients get the full message

## Project structure

```
macys-gift-finder-modules/
└── index.html   # All five module treatments, styles and dark mode rules
```

Images are hosted externally on the email platform's image server, as they would be in a real send.

## What this project shows

- Building a modular, reusable email component library
- Bulletproof background images with VML
- Dark mode support across Apple Mail and the Outlook family
- Code shaped to slot into an enterprise ESP template (Responsys and FreeMarker)

---

*Macy's names, fonts and imagery belong to their owner. This repository is shared as a portfolio sample.*
