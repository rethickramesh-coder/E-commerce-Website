# Little Market

A beginner-friendly full-stack shop starter built with React, TypeScript, Express, and MongoDB.

## Requirements

- Node.js LTS and npm
- MongoDB Community Server running locally, or a MongoDB Atlas connection string

## Run it

1. Copy `.env.example` to `server/.env` and set a private `JWT_SECRET` and your MongoDB connection string.
2. In a terminal at the project root, run `npm install`, `npm --prefix client install`, and `npm --prefix server install`.
3. Run `npm run dev` and open http://localhost:5173.

The API runs on http://localhost:5000. On its first start it adds sample products to an empty database. Orders are mock orders only; no payment card details are collected.

## Architecture

The React client calls the Express REST API. Express validates requests and uses Mongoose models to read and write MongoDB documents. The server calculates order totals from database prices. Product browsing, search, category filters, cart, checkout, and order confirmation are included in this starter. Authentication and admin controls are planned next; this starter does not yet expose public account or admin routes.

## Useful commands

- `npm run dev` starts client and server in watch mode.
- `npm run build` creates the optimized frontend build.
- `npm start` starts the API server.

## API

- `GET /api/products?search=&category=` list and filter products.
- `GET /api/products/:id` get one product.
- `POST /api/orders` validate customer details, calculate prices, and create a mock order.
- `GET /api/orders/:id` view order confirmation.
- `GET /api/health` check API status.
