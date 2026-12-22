<p align="center"><img src="assets/matchdrobe-icon.png" alt="Matchdrobe icon" width="112" /></p>

# Matchdrobe: your wardrobe, with a stylist

> **Showcase only.** This repository presents Matchdrobe, a project I designed and built.
> The source code is private and is **not** included here. See [LICENSE](LICENSE): all rights reserved.

Matchdrobe is a private wardrobe app that runs on a Windows laptop. Add photos of your clothes and it turns them into
a digital rail, plans outfits for the day's weather, scores what goes with what, and helps you decide whether
something new is worth buying.

![Wardrobe rail](screenshots/01-wardrobe-rail.jpg)

---

## What it does

| Area | How it works |
|---|---|
| **Wardrobe** | Upload garments one at a time or in bulk. Browse them on a 3D rail or in a grid, with search, filters and your own categories. Your original photo is always kept. |
| **Garment rebuild** | An image model running on the PC can redraw a photographed garment as a clean, flat picture. |
| **Today** | Plans outfits around the local weather and explains each choice in a sentence or two. |
| **Ask the stylist** | Describe the occasion in your own words. The answer uses only clothes you own. |
| **Mix and match** | Build a look piece by piece and choose how each one is worn: tucked, open, rolled or turned up. |
| **Goes with** | A local matching engine scores pairings on colour, pattern, style, formality and season. |
| **Copy a look, pack a trip** | Recreate an outfit from a picture with what you own, or plan clothes for a trip day by day. |
| **Shop** | Search for products, keep a wishlist, get a buy, think or skip verdict, and find the pieces that would unlock the most new outfits. |
| **Mirror** | Virtual try-on from one photo of yourself, drawn on your own computer. It needs a consent and 18+ confirmation. |
| **Numbers** | What your wardrobe is made of: colours, categories, styles and total worth. |

## Screenshots

*All screenshots use the built-in sample wardrobe, not real personal data.*

### Every garment at a glance
![Wardrobe grid](screenshots/02-wardrobe-grid.jpg)

### Today: outfits planned around the weather
![Today's outfits](screenshots/03-todays-outfits.jpg)

### Mix and match
![Mix and match](screenshots/04-mix-and-match.jpg)

### Saved looks, each with a match score
![Saved looks](screenshots/05-saved-looks.jpg)

### What goes with a garment, and why
![Goes with](screenshots/06-goes-with.jpg)

### Garment details
![Garment details](screenshots/07-garment-details.jpg)

### Ask the stylist
![Ask the stylist](screenshots/08-ask-the-stylist.jpg)

### Shop search
![Shop search](screenshots/09-shop-search.jpg)

### Mirror: photo guide for virtual try-on
![Mirror](screenshots/10-mirror.jpg)

### Numbers
![Numbers](screenshots/11-numbers.jpg)

## Tech stack

**Backend:** Python, FastAPI, SQLite, NumPy for outfit scoring, OpenCV and ONNX Runtime for image work, and a
background job queue.

**Frontend:** React, TypeScript, Vite, Three.js for the clothes rail, Motion, TanStack Query, Zustand.

**AI:** Claude is the stylist. FLUX.2 klein 4B runs on the PC to draw garments and try-on pictures.

**Privacy by design:** the app and its data stay on your computer. Body photos never leave it. Clothing photos may be
sent to Claude for styling and tagging.

## Source code

The source code is in a private repository. If you're a recruiter or hiring manager and want a walkthrough, contact me
through my [GitHub profile](https://github.com/aaryyan1).

---

© 2026 Aaryyan Bahl. All rights reserved. No part of this project may be copied, used, modified or distributed
without written permission.
