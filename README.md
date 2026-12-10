# Grocify — Grocery Delivery Landing Page

**Live:** [grocery-flame.vercel.app](https://grocery-flame.vercel.app)

A single-page hero section for a fictional 15-minute grocery delivery brand, built with plain HTML and Tailwind CSS. A front-end practice project for layout, background imagery and hover transitions with utility classes.

> A learning project: the links and buttons are placeholders and there is no shopping or ordering logic.

## What it includes

- **Navigation bar** — logo, Home / About / Features / Contact links and a cart icon (Font Awesome), laid out with Flexbox.
- **Hero section** — full-screen background image, large headline ("Groceries Delivery in 15 mins"), short pitch and two call-to-action buttons.
- **Hover transitions** — "Order Now" and "Download Now" buttons animate colour, border and background with Tailwind `transition-all` utilities.
- **Product imagery** — a grocery illustration anchored to the bottom-right of the hero, sized responsively with breakpoint classes (`xl:w-1/2`).
- **Learning comments** — inline comments in `index.html` explain the Flexbox, spacing, line-height, transition and breakpoint utilities used.

## Tech stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5 |
| Styling | Tailwind CSS (Play CDN) |
| Icons | Font Awesome 6 (CDN) |

## Project structure

```
index.html            The whole page: navbar and hero section
assets/images/        Background, logo, product and cart images
tailwind.config.js    Placeholder (Tailwind is loaded from the CDN)
```

## Running locally

No build step or install is needed.

```bash
git clone https://github.com/sulthanularief148/Grocery-app.git
cd Grocery-app
```

Open `index.html` in a browser, or use the VS Code Live Server extension (the workspace is set to port 5501 in `.vscode/settings.json`).

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
