# Cafe Noir

**Live demo:** https://cafe-noir-delta.vercel.app

A responsive restaurant menu and ordering app. The interface changes its look through the day, with separate morning, afternoon and evening palettes, and guests can browse the menu, build an order in a slide-out tray and go through checkout.

## Features

- Time-aware theming that switches the UI between morning, afternoon and evening palettes
- Multi-section menu with a detail modal for each item
- Slide-out cart (the "tray") with live totals
- Full checkout flow on its own order page
- Scroll-triggered animations
- Chef's Note sidebar
- Responsive layout for desktop, tablet and mobile

## Tech stack

- React 18 and TypeScript, built with Vite
- Tailwind CSS and shadcn/ui (Radix UI components)
- Framer Motion for animations
- React Router for page navigation
- React Context for menu and cart state
- React Hook Form and Zod for form validation

This is a frontend-only project. There is no backend, and the checkout flow is a UI demo, so no real payments are taken.

## Getting started

Requires Node.js 18 or later.

```bash
git clone https://github.com/asmitamahadik/cafe-noir.git
cd cafe-noir
npm install
npm run dev
```

The app opens at http://localhost:5173.

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
├── pages/        Index (menu), Order (checkout), NotFound
├── components/   Tray, UI components (shadcn/ui)
├── context/      MenuContext, TrayContext
└── App.tsx       Providers and routes
```

## Deployment

Cafe Noir builds to a static site, so it can be deployed to Vercel, Netlify or GitHub Pages with `npm run build`.
