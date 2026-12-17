# Audioverse

Audioverse is a React storefront for headphones, speakers and other electronics. Shoppers can browse categories, open a product page, save items to a wishlist and start Stripe Checkout from the cart.

This repository contains both the Create React App client at the root and an Express API in `server/`. The API reads the catalog and user records from MongoDB.

## Start developing

Use Node.js 22, npm, an empty development MongoDB database and Stripe test credentials. Install both dependency sets from the repository root.

```sh
npm ci
npm ci --prefix server
```

Follow [Run the API and load the catalog](docs/local-storefront.md) before starting the app. The API currently allows a deployed storefront origin and the product seed is disabled at startup.

With the API on port 4000, set `REACT_APP_URL=http://localhost:4000` in the root `.env.local`. Run `npm start` from the root and open [localhost:3000](http://localhost:3000). Restart the client after changing its API URL.

## Explore the code

| Task | Starting point |
| --- | --- |
| Change category, product or sign-in routes | [React router](src/App.jsx) |
| Edit the cart and checkout handoff | [Cart](src/components/Cart/Cart.jsx) |
| Add catalog fields | [Product schema](server/models/Product.js) and [sample data](server/data.js) |
| Inspect product queries and Stripe callbacks | [Express entry point](server/index.js) |

Run `npm run build` at the root for a production client bundle. `npm test` starts the React test runner. The server test script is a placeholder.
