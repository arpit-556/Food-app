# PatelEats — Food App (MERN + Vite + TypeScript)

A full-stack food ordering application (client + server) built with React + Vite on the frontend and Node.js + Express + MongoDB on the backend. This repository contains a ready-to-run developer setup and a production build flow that serves the compiled client from the server.

---

## Table of Contents

- About
- Features
- Tech stack
- Repo structure
- Getting started (local)
- Environment variables
- Scripts
- API endpoints (overview)
- Deployment notes
- Known caveats
- Contributing
- License

---

## About

PatelEats is a sample food-ordering platform intended as a learning/demo project. It includes user authentication, restaurant and menu management, image uploads (Cloudinary), email flows (Mailtrap), and Stripe webhook support for orders.

## Features

- User signup / login with JWT stored in cookie
- Email verification, password reset flows (Mailtrap used in development)
- Manage restaurants and menus with image uploads (Cloudinary)
- Create and manage orders (Stripe integration for payments)
- Frontend built with React + TypeScript + Vite and Tailwind utilities

## Tech stack

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Node.js, Express, TypeScript, Mongoose (MongoDB)
- Auth: JWT (cookie-based)
- Image hosting: Cloudinary
- Email (dev): Mailtrap
- Payments: Stripe (webhook forwarding configured)

## Repo structure (top-level)

- `client/` — React + Vite frontend (TypeScript)
- `server/` — Express + TypeScript backend
- `package.json` — root scripts for building / starting server + client

See the project tree in the repository for files and folders used by the frontend and backend.

## Getting started (local development)

Prerequisites:

- Node.js (v18+ recommended)
- npm (or yarn)
- MongoDB access (Atlas or local)
- Cloudinary account (for image uploads)
- Mailtrap account (or configure a real SMTP provider)
- Stripe account (if testing payments / webhooks)

1. Clone the repository

```powershell
git clone <repo-url>
cd food-app-yt-main
```

2. Install dependencies

```powershell
npm install
npm install --prefix client
```

3. Create an `.env` file in the `server/` folder (or at project root if you prefer). See the `Environment variables` section below for the full list.

4. Run backend and frontend in development

Open two terminals.

Terminal 1 — start backend (server)

```powershell
npm run dev
```

Terminal 2 — start frontend (client)

```powershell
cd client
npm run dev
```

The frontend default Vite dev server will show the dev URL (usually http://localhost:5173). The backend listens on `process.env.PORT` (default 3000). The server is configured to serve the built client from `client/dist` when running in production (or when you build the client).

## Production build (quick)

From the project root you can build the client and prepare assets to be served by the Express server:

```powershell
npm run build
# then start the server (it serves client/dist)
npm run start
```

## Environment variables

Create a `.env` file for the server and include at minimum the following variables (names inferred from code):

```text
# Server
PORT=3000
MONGO_URI=your_mongo_connection_string
SECRET_KEY=your_jwt_secret

# Cloudinary
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
CLOUD_NAME=your_cloudinary_cloud_name

# Mailtrap (using Mailtrap SDK)
MAILTRAP_API_TOKEN=your_mailtrap_api_token

# Stripe (optional, used for webhook forwarding)
STRIPE_API_KEY=sk_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
```

Notes:

- `MONGO_URI` should be a valid MongoDB connection string.
- `SECRET_KEY` is used by the backend to sign JWTs (see `server/utils/generateToken.ts`).
- Cloudinary credentials are required to upload restaurant/menu images.
- Mailtrap token is used to send emails in development.
- If you use Stripe webhooks, set `STRIPE_WEBHOOK_SECRET` and follow Stripe docs for local testing (`stripe listen --forward-to ...` — a helper script is provided in `package.json`).

## Scripts (summary)

Root `package.json`:

- `npm run dev` — run backend in dev mode with `nodemon server/index.ts` (doesn't run client)
- `npm run stripe` — runs `stripe listen --forward-to localhost:8000/api/v1/order/webhook` (forward webhooks to your local server)
- `npm run build` — installs packages and builds the client (`npm install && npm install --prefix client && npm run build --prefix client`)
- `npm run start` — start the server (currently runs `nodemon server/index.ts`)

Client `package.json` (frontend):

- `npm run dev` — start Vite dev server
- `npm run build` — type-check and build the Vite app
- `npm run preview` — preview the production build

## API endpoints (overview)

All API routes are prefixed with `/api/v1`.

User routes (`/api/v1/user`):

- `POST /signup` — register a new user
- `POST /login` — login and receive cookie JWT
- `POST /logout` — clear auth cookie
- `POST /verify-email` — verify user's email with token
- `POST /forgot-password` — request password reset
- `POST /reset-password/:token` — reset password with token
- `PUT /profile/update` — update user profile (requires auth)
- `GET /check-auth` — verify token & return user info

Restaurant routes (`/api/v1/restaurant`):

- `POST /` — create restaurant (auth, multipart image upload)
- `GET /` — get restaurants (auth)
- `PUT /` — update restaurant (auth, multipart image upload)
- `GET /order` — get restaurant orders (auth)
- `PUT /order/:orderId/status` — update order status (auth)
- `GET /search/:searchText` — search restaurants (auth)
- `GET /:id` — get single restaurant (auth)

Menu routes (`/api/v1/menu`):

- `POST /` — add new menu item (auth, multipart image upload)
- `PUT /:id` — edit menu item (auth, multipart image upload)

Order routes (`/api/v1/order`):

- (See `server/controller/order.controller.ts`) — typical order creation, Stripe webhook endpoint, and order retrieval. The repo contains Stripe webhook forwarding script in `package.json`.

Auth: most restaurant/menu/order routes require the `isAuthenticated` middleware. The server sets a cookie named `token` on login (signed JWT).

## Deployment notes

- The server serves `client/dist` (the built frontend). For a production deploy, run `npm run build` from root then start the server.
- Use environment variables provided by your host (Render, Heroku, Vercel for frontend + separate backend) — ensure sensitive keys are not committed.
- Cloudinary and Stripe are 3rd-party services that require configuration in their dashboards.

## Known caveats & tips

- Root `start` and `dev` both invoke `nodemon server/index.ts`. In production you may prefer `node dist/server.js` (compile server or use a PM2 process manager).
- The CORS options in `server/index.ts` whitelist `https://food-app-yt.onrender.com` — if running locally or deploying to another origin, update this.
- Mailtrap is used for development emails — replace with a real SMTP provider in production.

## Contributing

Contributions are welcome. If you open a PR, please:

1. Fork the repository and create a feature branch
2. Add or update tests where appropriate
3. Keep changes small and focused
4. Update README or docs for any public-facing changes
