# Advance Ecommerce

A multi-service online store. Shoppers browse products, keep a cart, pay with Razorpay, and leave reviews. Admins manage the catalog, order fulfillment, and reviews. Each backend concern runs as its own Express service with its own MongoDB database. Nginx load-balances three copies of the API gateway, which is the only HTTP entry the frontend uses.

## Architecture

```text
Browser (React, port 3000)
        |
        v
Nginx load balancer (port 8000)
        |
        +-- api-gateway-1 :7000
        +-- api-gateway-2 :7000
        +-- api-gateway-3 :7000
                |
                +-- auth-service    :5001   auth_db
                +-- product-service :5002   product_db
                +-- cart-service    :5003   cart_db
                +-- order-service   :5004   order_db
                +-- review-service  :5005   review_db
```

Services do not share databases. Cart, order, and review store a user id from the JWT and call product-service over HTTP when they need catalog data. Order-service adjusts stock through a private product route protected by `INTERNAL_SERVICE_TOKEN`.

## Features

**Shoppers**

- Register and log in with email and password
- Short-lived access tokens and rotating refresh tokens
- Search, filter, and sort the catalog
- Product detail pages with ratings and reviews
- Persistent cart (one cart per account)
- Checkout with a shipping address and Razorpay
- Order history, payment verification, and cancellation of unpaid orders

**Admins**

- Dashboard counts for products and orders
- Create, edit, and delete products, with up to five images uploaded to Cloudinary
- List every order and move paid orders through `processing`, `shipped`, and `delivered`
- Edit or remove reviews

Public registration always creates a `customer`. Promote an admin by setting `role` to `"admin"` on that user in `auth_db`.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, Vite, React Router, Tailwind CSS 4, Axios, Lucide |
| Gateway | Express 5, `express-http-proxy`, CORS |
| Services | Express 5, Mongoose, JWT, bcrypt |
| Catalog media | Cloudinary, Multer |
| Payments | Razorpay (INR by default) |
| Edge | Nginx (API load balancer and the production frontend image) |
| Data | MongoDB, one database per service |

## Project layout

```text
.
├── docker-compose.yml
├── nginx/nginx.conf                 # upstream of the three gateways
├── frontend/                        # React storefront
│   ├── src/pages/                   # shop, cart, checkout, orders, profile
│   ├── src/pages/admin/             # dashboard, products, orders, reviews
│   ├── src/api/                     # Axios clients
│   └── src/contexts/                # auth and cart state
└── backend/
    ├── api-gateway/
    └── services/
        ├── auth-service/
        ├── product-service/
        ├── cart-service/
        ├── order-service/
        └── review-service/
```

## Prerequisites

- Docker and Docker Compose
- A MongoDB cluster (or five databases on one cluster)
- A Cloudinary account for product images
- Razorpay test or live keys for checkout

Node.js 20 or newer is enough to run the frontend dev server on the host. Backend containers use the `node` image and start with `node index.js`.

## Environment variables

Each service reads a gitignored `.env` next to its code. `docker-compose.yml` loads those files. Use the same `JWT_ACCESS_SECRET` everywhere that verifies access tokens, and the same `INTERNAL_SERVICE_TOKEN` on product-service and order-service.

`frontend/.env`

| Variable | Purpose |
| --- | --- |
| `VITE_API_BASE_URL` | Public API origin. Compose builds the image with `http://localhost:8000`. |

`backend/api-gateway/.env`

| Variable | Purpose |
| --- | --- |
| `PORT` | Gateway listen port. Default `7000`. |
| `SERVER` | Replica label written by the health check. Compose sets `1`, `2`, or `3`. |

`backend/services/auth-service/.env`

| Variable | Purpose |
| --- | --- |
| `PORT` | Default `5001`. |
| `MONGODB_URI` | Connection string for `auth_db`. |
| `JWT_ACCESS_SECRET` | Signs access tokens. |
| `JWT_REFRESH_SECRET` | Signs refresh tokens. |
| `JWT_ACCESS_EXPIRES_IN` | Default `15m`. |
| `JWT_REFRESH_EXPIRES_IN` | Default `7d`. |

`backend/services/product-service/.env`

| Variable | Purpose |
| --- | --- |
| `PORT` | Default `5002`. |
| `MONGODB_URI` | Connection string for `product_db`. |
| `JWT_ACCESS_SECRET` | Same value as auth-service. |
| `INTERNAL_SERVICE_TOKEN` | Shared secret for stock updates from order-service. |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret. |
| `CLOUDINARY_FOLDER` | Upload folder. Default `ecommerce/products`. |

`backend/services/cart-service/.env`

| Variable | Purpose |
| --- | --- |
| `PORT` | Default `5003`. |
| `MONGODB_URI` | Connection string for `cart_db`. |
| `JWT_ACCESS_SECRET` | Same value as auth-service. |
| `PRODUCT_SERVICE_URL` | Inside Compose: `http://product-service:5002`. |

`backend/services/order-service/.env`

| Variable | Purpose |
| --- | --- |
| `PORT` | Default `5004`. |
| `MONGODB_URI` | Connection string for `order_db`. |
| `JWT_ACCESS_SECRET` | Same value as auth-service. |
| `CART_SERVICE_URL` | Inside Compose: `http://cart-service:5003`. |
| `PRODUCT_SERVICE_URL` | Inside Compose: `http://product-service:5002`. |
| `INTERNAL_SERVICE_TOKEN` | Same value as product-service. |
| `RAZORPAY_KEY_ID` | Razorpay key id. |
| `RAZORPAY_KEY_SECRET` | Razorpay key secret. Used to verify payment signatures. |
| `PAYMENT_CURRENCY` | Default `INR`. |

`backend/services/review-service/.env`

| Variable | Purpose |
| --- | --- |
| `PORT` | Default `5005`. |
| `MONGODB_URI` | Connection string for `review_db`. |
| `JWT_ACCESS_SECRET` | Same value as auth-service. |
| `PRODUCT_SERVICE_URL` | Inside Compose: `http://product-service:5002`. |

Keep real credentials in those `.env` files. They are listed in `.gitignore`.

## Run the stack

From the repository root:

```bash
docker compose up --build
```

| URL | What it serves |
| --- | --- |
| http://localhost:3000 | Storefront |
| http://localhost:8000 | API through Nginx |
| http://localhost:8000/health | Whichever gateway replica Nginx selected |

Stop the stack with `docker compose down`.

The gateway proxies to Compose DNS names (`auth-service`, `product-service`, and the rest). Run the backend with Compose so those hostnames resolve.

### Frontend only, against a running API

```bash
cd frontend
npm install
npm run dev
```

Vite serves the app on port 3000. With `VITE_API_BASE_URL=http://localhost:8000`, the browser calls Nginx directly. Leave that variable empty and Vite proxies `/api` to `http://localhost:8000`.

```bash
npm run build    # production bundle in frontend/dist
npm run preview  # serve the bundle locally
npm run lint     # oxlint
```

Each service also accepts `npm run dev` (`node --watch`) from its own directory when you are iterating on one service and the rest of the Compose network is up.

## Storefront routes

| Path | Access | Page |
| --- | --- | --- |
| `/` | Public | Home |
| `/products` | Public | Catalog |
| `/products/:id` | Public | Product detail |
| `/login`, `/register` | Public | Auth |
| `/cart`, `/checkout` | Signed in | Cart and Razorpay checkout |
| `/orders`, `/orders/:id` | Signed in | Order list and detail |
| `/profile` | Signed in | Account |
| `/admin` | Admin | Dashboard |
| `/admin/products`, `/admin/products/new`, `/admin/products/:id/edit` | Admin | Catalog management |
| `/admin/orders` | Admin | All orders and status updates |
| `/admin/reviews` | Admin | Review moderation |

## HTTP API

All routes below are reached through the gateway at `http://localhost:8000`. Send `Authorization: Bearer <accessToken>` on protected routes. The frontend stores `accessToken` and `refreshToken` in `localStorage` and refreshes the pair on a 401.

### Auth — `/api/auth`

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/register` | Public | Create a customer. Body: `name`, `email`, `password` (8–128 characters). |
| `POST` | `/login` | Public | Body: `email`, `password`. Returns `user`, `accessToken`, `refreshToken`. |
| `POST` | `/refresh` | Public | Body: `refreshToken`. Rotates the refresh token. |
| `POST` | `/logout` | User | Revokes the stored refresh token. |
| `GET` | `/me` | User | Current user. |
| `GET` | `/health` | Public | Service health. |

### Products — `/api/product`

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/` | Public | Active products. Query: `q` or `search`, `category`, `inStock=true`, `minPrice`, `maxPrice`, `sort` (`newest`, `price_asc`, `price_desc`, `name`), `page`, `limit`. |
| `GET` | `/:id` | Public | One active product. |
| `POST` | `/` | Admin | Create a product. Multipart fields plus up to 5 `images`. |
| `PATCH` | `/:id` | Admin | Update a product. Same multipart shape. |
| `DELETE` | `/:id` | Admin | Delete a product. |
| `PATCH` | `/internal/:id/stock` | Internal token | Reserve or restore stock. Header `x-internal-service-token`. |
| `GET` | `/health` | Public | Service health. |

### Cart — `/api/cart`

Every cart route requires a signed-in user.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Current cart. |
| `POST` | `/items` | Add a product. |
| `PATCH` | `/items/:productId` | Change quantity. |
| `DELETE` | `/items/:productId` | Remove one line. |
| `DELETE` | `/` | Empty the cart. |
| `GET` | `/health` | Service health. |

### Orders — `/api/order`

Every order route requires a signed-in user. Checkout reads the caller’s cart, snapshots line items, reserves stock, creates a Razorpay order, and clears the cart. The client then opens Razorpay Checkout and posts the payment result to verify.

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/` | User | Body: `shippingAddress` (`name`, `phone`, `line1`, `line2`, `city`, `state`, `postalCode`, `country`). |
| `GET` | `/` | User | The caller’s orders. Admins pass `all=true` to list every order. Query: `page`, `limit`. |
| `GET` | `/:id` | User | One order. Admins can read any order. |
| `POST` | `/:id/payment/verify` | Owner | Body: `razorpay_order_id`, `razorpay_payment_id`, `razorpay_signature`. |
| `POST` | `/:id/cancel` | Owner or admin | Cancel an order still in `pending_payment` and restore stock. |
| `PATCH` | `/:id/status` | Admin | Body: `status` of `processing`, `shipped`, or `delivered`. |
| `GET` | `/health` | Public | Service health. |

Order status moves `pending_payment` → `paid` → `processing` → `shipped` → `delivered`, or `cancelled` before payment succeeds.

### Reviews — `/api/review`

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/products/:productId` | Public | Reviews plus `averageRating` and `totalReviews`. Query: `page`, `limit`. |
| `POST` | `/` | User | Body: `productId`, `rating` (1–5), optional `comment`. One review per user per product. |
| `PATCH` | `/:id` | Author or admin | Update rating or comment. |
| `DELETE` | `/:id` | Author or admin | Delete a review. |
| `GET` | `/health` | Public | Service health. |

## Checkout flow

1. The signed-in shopper submits a shipping address.
2. Order-service loads the cart, checks each product, decreases stock, and creates an order in `pending_payment`.
3. Razorpay returns an order id and the public key.
4. The browser opens Razorpay Checkout.
5. On success, the frontend posts the payment id and signature to `/api/order/:id/payment/verify`.
6. A matching HMAC marks the order `paid`. A failed signature leaves the order unpaid. Cancelling a `pending_payment` order puts the reserved stock back.
