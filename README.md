<p align="center"><img src="assets/matchdrobe-icon.png" alt="Matchdrobe logo: an M shaped like a clothes hanger" width="128" /></p>

# Matchdrobe: your wardrobe, with a stylist

> **Showcase only.** This repository presents Matchdrobe, a project I designed and built.
> The source code is private and is **not** included here. See [LICENSE](LICENSE): all rights reserved.

Matchdrobe is a private wardrobe app that runs on a Windows laptop. Photograph your clothes and it cuts each garment out,
redraws it clean and flat, suggests outfits, plans your week, and shows whole looks on a photo of you or on a mannequin.

![Wardrobe rail](screenshots/01-wardrobe-rail.jpg)

---

## What it does

| Area | How it works |
|---|---|
| **Wardrobe** | Every garment hangs on a 3D rail or sits in a grid, with search, filters and your own categories. Your original photo is always kept. |
| **Garment rebuild** | An image model running on the PC redraws a photographed garment front on, so it can be worn open, tucked, rolled or cuffed. |
| **Today** | Puts together outfits for the day from clothes you own, and explains each one. |
| **Chat** | Tell the stylist where you are going or what is wrong with an outfit, in your own words. |
| **Spin** | Lock the pieces you love and let chance do the rest. It only stops on pieces that go together. |
| **Mix and match** | Build a look layer by layer and choose how each piece is worn. |
| **My week** | One look per day. Drag a look onto another day to swap them. |
| **Goes with** | A local matching engine scores pairings on colour, pattern, style, formality and season. |
| **Copy a look, pack a trip** | Recreate an outfit from a picture with what you own, or pack a small case that covers every day. |
| **Shop** | Search for products, keep a wishlist, ask whether something is worth buying, and see which piece would open up the most outfits. |
| **Mirror** | Virtual try-on in layers, on your own photo or on a mannequin with your measurements, drawn on your own computer. |
| **Numbers** | What your wardrobe is made of, and what it says about you. |
| **Profiles** | Each person signs in to a wardrobe of their own. An admin manages profiles without ever seeing a password. |

## Screenshots

*These screenshots show my own wardrobe.*

### Every garment at a glance
![Wardrobe grid](screenshots/02-wardrobe-grid.jpg)

### Today: outfits from your own clothes, with the reasoning
![Today's outfits](screenshots/03-todays-outfits.jpg)

### Your week, planned
![Week planner](screenshots/04-your-week.jpg)

### Mix and match, layer by layer
![Mix and match](screenshots/05-mix-and-match.jpg)

### Saved looks, each with a match score
![Saved looks](screenshots/06-saved-looks.jpg)

### Mirror: a whole outfit on the mannequin
![Mirror](screenshots/07-mirror.jpg)

### Spin: lock what you love
![Spin](screenshots/08-spin.jpg)

### What goes with a garment, and why
![Goes with](screenshots/09-goes-with.jpg)

### A garment, rebuilt from a photo
![Garment details](screenshots/10-garment-details.jpg)

### Chat with the stylist
![Stylist chat](screenshots/11-stylist-chat.jpg)

### Shop: the pieces that open up your wardrobe
![Shop](screenshots/12-shop.jpg)

### Numbers: things you did not know
![Numbers](screenshots/13-numbers.jpg)

## Tech stack

**Backend:** Python, FastAPI, SQLite, NumPy for outfit scoring, OpenCV and ONNX Runtime for image work, and a
background job queue.

**Frontend:** React, TypeScript, Vite, Three.js for the clothes rail, Motion, TanStack Query, Zustand.

**AI:** Claude is the stylist. FLUX.2 klein 4B runs on the PC to draw garments and try-on pictures.

**Privacy by design:** the app and its data stay on your computer. Body photos never leave it. Clothing photos may be
sent to an AI model for styling and tagging.

## Source code

The source code is in a private repository. If you're a recruiter or hiring manager and want a walkthrough, contact me
through my [GitHub profile](https://github.com/aaryyan1).

---

© 2026 Aaryyan Bahl. All rights reserved. No part of this project may be copied, used, modified or distributed
without written permission.
