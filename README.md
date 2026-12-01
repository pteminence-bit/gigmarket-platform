# Gigmarket — marketplace and delivery-gig web app

Mobile-first starter for customers, merchants and logistics partners. Built for GitHub + Render and usable from Android Chrome.

## Included
- Responsive marketplace dashboard with customer, merchant, logistics, wallet and order views.
- Node.js/Express API with registration, login, merchant/logistics profiles, product creation, store listing, delivery quotes, order creation, gig acceptance, pickup confirmation and withdrawal requests.
- PostgreSQL schema for users, merchant stores, logistics profiles, products, orders, wallets, ledger, withdrawals and signatures.
- Render Blueprint (`render.yaml`).

## Business rules configured
- Delivery fee: 0–5km ₦1,500; >5–10km ₦2,000; >10–15km ₦2,500; >15–20km ₦3,000; above 20km custom quote.
- Delivery fee split: platform 30%, logistics partner 70%.
- Merchant withdrawal fee: ₦100; logistics withdrawal fee: ₦100.
- Product proceeds and logistics earnings should remain pending until delivery and payment verification.

## IMPORTANT — not ready for live money
This is a working starter/scaffold, not a production-ready payment marketplace. Flutterwave secret keys must only be stored as Render environment variables, never in browser code or GitHub. The webhook endpoint currently verifies the webhook secret and records events only; it deliberately does NOT credit wallets. Before accepting live payments, implement server-side Flutterwave payment creation and transaction verification, validate amount/currency/reference, process webhooks idempotently, implement payout transfers and reconciliation, and only release balances after verified completion. Withdrawal requests are queued but this starter does not initiate bank transfers. Also implement admin approval/dashboard, refunds, disputes, KYC, notifications, live maps, route distance calculation, rate limiting, audit logs and tests.

The current API trusts the supplied distance value for quoting and order creation. In production, calculate distance server-side from verified pickup/delivery coordinates; do not trust browser-submitted distance or prices. A production cart must revalidate stock and prices, payment status and order state in one transaction.

## Deploy from Android with GitHub + Render
1. Download and extract the ZIP on your Android phone.
2. Open GitHub in Chrome, create a repository named `gigmarket-platform`.
3. Upload the extracted files and folders to the repository (use Chrome desktop mode if folder upload is awkward).
4. Open Render, choose **New → Blueprint**, connect the GitHub repository and deploy. Render reads `render.yaml` and provisions the Node service and PostgreSQL database.
5. In Render environment settings, set `APP_URL` to the deployed Render URL. Add Flutterwave test keys as `FLW_SECRET_KEY` and `FLW_SECRET_HASH` only when you implement the payment flow.
6. Open the Render URL in Android Chrome. Use Chrome menu → **Add to Home screen**.

## Local setup
- Node.js 20+, PostgreSQL
- Run `schema.sql` against your database.
- Copy `.env.example` to `.env`, set `DATABASE_URL` and a long random `JWT_SECRET`.
- Run `npm install` then `npm start`; visit `http://localhost:3000`.

## API endpoints
`POST /api/auth/register`, `POST /api/auth/login`, `GET /api/me`; `POST /api/merchant/profile`, `POST /api/logistics/profile`; `POST /api/products`, `GET /api/stores`, `GET /api/stores/:id/products`; `POST /api/delivery/quote`, `POST /api/orders`, `GET /api/orders`; `POST /api/orders/:id/accept`, `GET /api/gigs`, `POST /api/gigs/:id/accept`; `POST /api/orders/:id/confirm-pickup`; `GET /api/wallet`, `POST /api/withdrawals`; `POST /api/flutterwave/webhook`.
