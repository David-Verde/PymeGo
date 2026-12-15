# PymeGo

[Open the web app](https://pymego.netlify.app/)

PymeGo helps small businesses manage product records, inventory and financial transactions through one dashboard. A user signs in, manages products and reviews financial activity without switching between separate tools.

## Architecture

- [Web client](front/src) — React, TypeScript and Vite. [Zustand](front/src/store/authStore.ts) manages authentication state. The client calls the API over HTTP.
- [API](Backend/src) — Node.js, Express and TypeScript. [Routes](Backend/src/routes/index.ts) connect requests to authentication, product, transaction and analytics controllers. Middleware handles JWT verification, validation, uploads and errors.
- **Storage** — MongoDB via Mongoose for business data and Cloudinary for images.

## Local setup

Use Node.js, pnpm, a development MongoDB instance and a dedicated Cloudinary development account. Install from the workspace root:

```sh
git clone https://github.com/David-Verde/PymeGo.git
cd PymeGo
pnpm install
```

Create Backend/.env locally. Supply private values for the empty fields. The [server configuration](Backend/src/config/config.ts) validates the database, signing key and Cloudinary settings at startup. Never commit this file.

```dotenv
NODE_ENV=development
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/pymego_dev
JWT_SECRET=
JWT_EXPIRES_IN=1d
CORS_ORIGIN=http://localhost:5173
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

For front/.env use `VITE_API_BASE_URL=http://localhost:3000/api`. Vite exposes client variables to the browser, so keep all secrets in the backend.

Start each service in its own terminal from the project root:

```sh
pnpm --dir Backend run dev
pnpm --dir front run dev
```

Open the Vite URL, normally http://localhost:5173. Use synthetic records for local testing.

## Verification

```sh
pnpm --dir Backend run build
pnpm --dir front run build
pnpm --dir Backend run test
```

The backend defines a Jest script but the reviewed tree has no conventional test files. Expect a no-tests result until tests are added. For a manual check, register a local user, add a product, record a transaction and compare the resulting dashboard with the transaction list after a reload.
