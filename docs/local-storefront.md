# Run the API and load the catalog

## Configure local origins

Create `server/.env` with a dedicated development database and a Stripe test key.

```dotenv
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017/audioverse_dev
STRIPE_KEY=
```

In your local copy of [server/index.js](../server/index.js), change the CORS `origin` to `http://localhost:3000` and keep credentials enabled. For local checkout, also change the hard-coded success and cancel origins to the client URL, preserving the `/success` path where present.

Run these commands in a dedicated terminal from the project root. Node preloads the environment because the entry point constructs its Stripe client before calling `dotenv.config()`.

```sh
cd server
node --env-file=.env index.js
```

## Populate an empty catalog

Check `curl -i http://localhost:4000/products`. An empty array means the API can answer but has no products to display. The sample insert in the server entry point is commented out.

In another terminal, run the following from `server/` against the development database. It skips insertion if any product already exists.

```sh
node --env-file=.env --input-type=module <<'JS'
import mongoose from 'mongoose'
import Product from './models/Product.js'
import products from './data.js'

await mongoose.connect(process.env.MONGO_URI)
try {
  if (await Product.countDocuments() === 0) {
    await Product.insertMany(products)
  }
  console.log('Products:', await Product.countDocuments())
} finally {
  await mongoose.disconnect()
}
JS
```

## Check the storefront

1. Reload `/products` on the API and use an `_id` from the array to check `GET /product/:id`.
2. Start the root client and open a category, then a product. If curl works but the browser fails, compare the browser origin with CORS and inspect `REACT_APP_URL`.
3. Add an item and inspect `POST /create-checkout-session` from the cart. Use Stripe test mode only. The server also defines `/api/checkout`, a separate checkout path.
4. To test order updates, forward Stripe test events to `POST /webhook` and configure the handler’s signing secret locally for that listener. Inspect delivery of `payment_intent.succeeded` and the user record separately from the browser redirect.
