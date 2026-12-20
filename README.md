<div align="center">

<img src="./app/icon.svg" alt="" width="68" height="68" />

# mockme

**Turn a ZEC price call on X into a verifiable receipt.**

See whether the price reached its target before the deadline, with a chart and a signed record you can share.

[How it works](#how-it-works) · [Run locally](#run-locally) · [Project status](#project-status) · [Repositories](#repositories)

![Next.js 16](https://img.shields.io/badge/Next.js-16-111111?logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-067A96?logo=tailwindcss&logoColor=white)
![Zcash testnet](https://img.shields.io/badge/Zcash-testnet-F4B728?logo=zcash&logoColor=161616)

</div>

---

<div align="center">
  <img src="./public/landing/art-candles.svg" alt="Price chart illustration" width="30%" />
  <img src="./public/landing/art-receipt.svg" alt="Mockme receipt illustration" width="30%" />
  <img src="./public/landing/art-report-card.svg" alt="Caller report card illustration" width="30%" />
</div>

## What is mockme?

A price call makes a claim about a target and a deadline. mockme reads the call, checks CoinGecko's historical ZEC prices for that window, and issues a receipt with the starting price, the high and low, and the verdict. The receipt carries an issuer signature and a link to the previous entry in the backend ledger.

This repository contains the public landing page and the web app. The Go backend reads posts, retrieves prices, handles checkout, and issues receipts.

## How it works

1. **Submit a completed call.** Paste an X post link or enter the post text and its original timestamp. No mockme account is required.
2. **Review the call.** Confirm the direction, price target, and deadline before checkout. The receipt records any edits to the extracted fields.
3. **Complete checkout.** In wallet mode, scan the invoice QR code or copy the payment details into a wallet that supports shielded Zcash testnet payments. The app follows the order through confirmation and receipt creation.
4. **Read the result.** Open the receipt and price chart, then export it or share a link. Receipts are private by default. You can publish one if you want it to appear in Explore.

## What you can do

| Page | What it does |
| --- | --- |
| **New check** (`/check`) | Review a single ZEC call, complete checkout, and open the receipt and its price chart. |
| **Report card** (`/report`) | Submit up to 10 X posts from one account and see the results together. |
| **Explore** (`/explore`) | Browse public receipts and see how callers have performed on published checks. |
| **Verify** (`/verify`) | Look up a receipt by ID, share link, or exported JSON file and check it against the backend ledger. |
| **Ledger** (`/ledger`) | Browse receipt hashes, their links to previous entries, and aggregate activity. |
| **My receipts** (`/receipts`) | Reopen receipts saved to this browser. Restore receipts from an exported backup in **Bring back receipts** (`/restore`). |

## Project status

mockme is a **testnet prototype**. The backend checks completed calls on **ZEC** and uses CoinGecko price samples to determine whether a target was reached. The landing page uses illustrative receipts.

The backend issues signed receipts and records their hashes in its ledger. On-chain receipt anchoring is pending, so receipts are currently issued with `pending_notary: true`. Shielded checkout, when enabled, uses Zcash testnet.

## Run locally

Use Node.js **20.9 or newer** and pnpm. To create and verify receipts, start the [mockmee backend](https://github.com/mockmee/mockmee-backend) or use a running instance you can access. The landing page can run on its own.

```sh
git clone https://github.com/mockmee/mockmee-frontend.git
cd mockmee-frontend
pnpm install --frozen-lockfile
```

In the frontend directory, create or update `.env.local` with the backend origin. Use the host and port without an API path.

```dotenv
MOCKMEE_API_ORIGIN=http://127.0.0.1:8080
```

| Variable | Purpose |
| --- | --- |
| `MOCKMEE_API_ORIGIN` | Server-side origin of the Go API. The frontend forwards browser requests from `/api/mockmee/*` to this origin. |
| `NEXT_PUBLIC_APP_URL` | Optional destination for the landing page's **Open App** links. Defaults to `/start`. |

```sh
pnpm dev
```

Open the [landing page](http://localhost:3300) or go straight to the [app](http://localhost:3300/start). With the backend running, [check the proxied health endpoint](http://localhost:3300/api/mockmee/v1/health) to confirm the connection. Restart the dev server after changing `.env.local`.

For local checkout testing, set `MOCKMEE_PAYMENT_MODE=free` **in the backend environment**. Free mode confirms orders immediately without a wallet payment.

### Checks and production build

```sh
pnpm typecheck
pnpm build
pnpm start
```

`pnpm start` serves the production build on port `3300`.

## Project structure

| Path | Contents |
| --- | --- |
| [`app/`](./app/) | Landing page, app routes, styles, and install manifest. |
| [`components/`](./components/) | Landing sections, app screens, and shared UI. |
| [`lib/app/`](./lib/app/) | API client, receipt types, and browser-local state. |
| [`public/`](./public/) | Artwork, app icons, and service worker. |
| [`docs/PRD.md`](./docs/PRD.md) | Product requirements and technical design. |

## Repositories

| Repository | Role |
| --- | --- |
| [mockmee-frontend](https://github.com/mockmee/mockmee-frontend) | This web app, built with Next.js, React, TypeScript, and Tailwind CSS. |
| [mockmee-backend](https://github.com/mockmee/mockmee-backend) | Go API for post parsing, historical prices, checkout, and the receipt ledger. |
| [mockmee-sdk](https://github.com/mockmee/mockmee-sdk) | Rust SDK and CLI for independent receipt verification. |
| [mockmee-packages](https://github.com/mockmee/mockmee-packages) | Shared Rust crates for receipt verification and Zcash payment requests. |

Historical price data is provided by [CoinGecko](https://www.coingecko.com/). Shielded checkout uses [Zcash](https://z.cash/).
