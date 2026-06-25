# Shop Nice Gadgets

Shop Nice Gadgets is a React + TypeScript e-commerce storefront built as a product catalog and shopping experience demo. It includes product browsing, favorites, shopping cart, details views, and responsive UI components.

## Features

- React 19 + TypeScript
- Vite development server
- Product list pages: Phones, Tablets, Accessories
- Cart and favorites management with localStorage persistence
- Product detail pages by category and item ID
- Hash routing for GitHub Pages compatibility
- Reusable UI components: header, sidebar, cards, carousel, pagination, filters
- Styling with SCSS
- Local JSON data and image assets in `public/`

## Getting Started

### Install dependencies

```bash
npm install
```

Then open `http://localhost:4173` in your browser.

## Project Structure

- `src/` — application source code
  - `components/` — UI components and shared elements
  - `context/` — React context providers for cart, favorites, and product data
  - `pages/` — route pages for home, phones, tablets, accessories, cart, favorites, and product details
  - `styles/` — global SCSS styles and theme variables
  - `types/` — TypeScript type definitions
  - `utils/` — API helpers and static data loaders
- `public/` — static assets, JSON API files, and product images

## Notes

- The app uses `HashRouter` in `src/Root.tsx` for compatibility with static hosting services.
- Cart and favorites data persist across page reloads and tabs using `localStorage`.
- Product data is loaded from `public/api/` via `src/utils/products.ts`.
