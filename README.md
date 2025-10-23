# Downtown Fashions – React (Vite)

A ready-to-run React storefront with:
- Home (video hero)
- Products (Men/Women/Shoes -> product lists, add-to-cart with quantity)
- Hot Deals
- Contact Us
- Cart & Checkout
- Account menu: Dashboard, Edit Account, Products, Open Orders, Closed Orders

## Prerequisites
- Node.js 18+ (Node 20 recommended)

## Run locally
```bash
npm install
npm run dev
# open the URL shown (default http://localhost:5173)
```

## Build for production
```bash
npm run build
npm run preview
```

## Notes
- Product & deal data is static (see `src/data/products.js`).
- Cart state is in a React Context (`src/store/CartContext.jsx`).
- Video uses a short sample video from a public URL. Replace the `<source>` in `VideoHero.jsx` if needed.
