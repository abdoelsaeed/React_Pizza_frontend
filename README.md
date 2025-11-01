# Fast React Pizza — Frontend (final-1-after-tailwind)

An educational React + Redux app for ordering pizza from the "Ultimate React" course. This README is an advanced guide covering structure, running, debugging, deployment, and developer notes.

---

## Table of contents

- Project overview
- Tech stack
- Prerequisites
- Install & run (development)
- Build & production
- Project structure & key files
- Important implementation notes (forms, actions, hidden inputs)
- Debugging & troubleshooting
- Security & validation notes
- Deployment
- Suggested improvements & next steps

---

## Project overview

This repository contains the frontend for a pizza ordering app built with React, React Router (data APIs), Redux Toolkit, and Tailwind CSS. The app demonstrates client-side state management (cart, user), server interaction via small service modules, and HTML form-based data flows using `Form` + `action` handlers.

## Tech stack

- React (JSX)
- React Router (Data APIs: `<Form />`, `action`, `useNavigation`)
- Redux Toolkit (slices for `cart` and `user`)
- Tailwind CSS
- Vite for dev server & build
- Node / npm

## Prerequisites

- Node.js 16+ (or current LTS)
- npm (comes with Node)

## Install & run (development)

Open PowerShell in the project root and run:

```powershell
npm install
npm run dev
```

Typical npm scripts (see `package.json`):

- `dev` — start Vite dev server
- `build` — produce a production build
- `preview` — preview production build locally (via Vite)

## Build & production

```powershell
npm run build
npm run preview
```

The production files are generated under `dist/` by Vite.

## Project structure & key files

Top-level files:

- `index.html` — app entry
- `vite.config.js`, `tailwind.config.js`, `postcss.config.js` — build and styling configs
- `package.json` / `package-lock.json`

Main source folder: `src/`

- `main.jsx` — React entry, router provider, store provider
- `App.jsx` — application routes and layout
- `index.css` — Tailwind + global styles
- `store.js` — Redux store configuration

UI components: `src/ui/`

- `AppLayout.jsx`, `Header.jsx`, `Button.jsx`, `Loader.jsx`, `Error.jsx`, `Home.jsx`, `LinkButton.jsx`

Features (domain logic): `src/features/`

- `cart/` — `cartSlice.js`, `Cart.jsx`, `CartItem.jsx`, `CartOverview.jsx`, `EmptyCart.jsx`, `UpdateItemQuantitty.jsx`, `DeleteItem.jsx`
- `menu/` — `Menu.jsx`, `MenuItem.jsx`
- `order/` — `CreateOrder.jsx`, `Order.jsx`, `OrderItem.jsx`, `SearchOrder.jsx`, `UpdateOrder.jsx`
- `user/` — `userSlice.js`, `CreateUser.jsx`, `Username.jsx`

Services: `src/services/`

- `apiRestaurant.js` — API client for orders/restaurant
- `apiGeocoding.js` — geocoding helper (get position/address)

Utilities: `src/utils/helpers.js` — helpers such as `formatCurrency`.

## Important implementation notes

- Forms & `action` handlers:

  - The app uses React Router's data API: `<Form method="POST">` in components (e.g. `CreateOrder.jsx`).
  - The `action({request})` reads `await request.formData()` and converts to an object with `Object.fromEntries(formData)`.
  - Hidden inputs are used to send complex client-side data (e.g. `cart` is `JSON.stringify(cart)` and parsed server-side with `JSON.parse(data.cart)`).
  - Be aware: any data coming from the client (especially hidden inputs) can be tampered with — always re-validate on server.

- Checkboxes:

  - Browsers send checkbox values in different ways depending on `value` prop. The code sets `value={withPriority}` producing `'true'` or `'false'` strings. Alternatively, you can check presence with `!!data.priority`.

- Position field:
  - `CreateOrder.jsx` includes a hidden `position` field with `value={`${lat},${lon}`}` when available. Watch for typos (`value` vs `vale`).

## Debugging & troubleshooting

- Dev server console: open browser devtools for network/form submission issues.
- Redux state: use React DevTools and Redux DevTools to inspect `cart` and `user` slices.
- If form fields don't appear in the `action`, ensure the `name` attribute exists and there are no typos in `value`.
- If `request.formData()` returns unexpected values, `console.log([...formData.entries()])` in the `action` can help inspect raw pairs.

## Security & validation notes

- Never trust `cart` or `totalPrice` provided by the client. Recompute prices and validate product IDs on the server.
- Validate phone/address server-side (the front-end uses a regex but server must also check).
- Rate-limit API endpoints and sanitize any string before storing/echoing.

## Deployment

- The app builds with `npm run build` (Vite). You can deploy `dist/` to static hosts: Netlify, Vercel, Surge, or a CDN.
- If you have server endpoints (the course uses a mock API), ensure CORS and API base URLs are configured correctly.

## Suggested improvements & next steps

- Move cart validation and total recalculation to the server API (don't rely on hidden client cart).
- Add unit tests (Jest / Testing Library) for critical components and reducers.
- Add E2E tests (Cypress) for ordering flow.
- Harden UX: show clear state for address fetch failures and allow manual override.
- Make `CreateOrder` action more defensive: guard against missing/invalid `data.cart` and malformed `position` strings.

---

If you'd like, I can:

- Add example server-side validation for `cart` and `total`.
- Add a small script that re-computes order totals in `CreateOrder.jsx` before sending (client-side guard).
- Create a CI workflow (GitHub Actions) to run lint and tests on push.

Tell me which of the above you'd like next and I'll implement it.
