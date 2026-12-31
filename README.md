# 🌐 E-Commerce Backend API

A Node.js and Express REST API for a PostgreSQL-backed e-commerce application. It demonstrates user registration and login, JWT-protected routes, administrator-only catalog management, carts, checkout, and order history.

## Features

- Password hashing with bcrypt and JWT-based authentication.
- Public product catalog reads and administrator-only product mutations.
- Input validation for product creation and cart additions.
- Transaction-based checkout with stock checks and inventory updates.
- Authenticated profile and order-history endpoints.

## Technology stack

- Node.js and Express
- PostgreSQL and `pg`
- bcrypt and jsonwebtoken
- dotenv

## Prerequisites

- Node.js and npm
- PostgreSQL
- A REST client such as Postman or Thunder Client

## Setup

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/pranavv1210/E-Commerce-Backend-API.git
   cd E-Commerce-Backend-API
   npm install
   ```

2. Create a PostgreSQL database named `ecommerce_api_db` and apply the schema below (or the equivalent schema in your database setup).

   ```sql
   CREATE TABLE users (
     id SERIAL PRIMARY KEY,
     email VARCHAR(255) UNIQUE NOT NULL,
     password_hash VARCHAR(255) NOT NULL,
     is_admin BOOLEAN DEFAULT FALSE,
     created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
   );

   CREATE TABLE products (
     id SERIAL PRIMARY KEY,
     name VARCHAR(255) NOT NULL,
     description TEXT,
     price NUMERIC(10, 2) NOT NULL,
     stock INTEGER NOT NULL,
     image_url VARCHAR(255),
     created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
   );

   CREATE TABLE orders (
     id SERIAL PRIMARY KEY,
     user_id INTEGER NOT NULL REFERENCES users(id),
     total_amount NUMERIC(10, 2) NOT NULL,
     status VARCHAR(50) DEFAULT 'pending',
     created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
   );

   CREATE TABLE order_items (
     id SERIAL PRIMARY KEY,
     order_id INTEGER REFERENCES orders(id) ON DELETE CASCADE,
     product_id INTEGER NOT NULL REFERENCES products(id) ON DELETE CASCADE,
     quantity INTEGER NOT NULL,
     price NUMERIC(10, 2) NOT NULL
   );
   ```

3. Create a root `.env` file:

   ```dotenv
   PORT=3000
   DB_HOST=localhost
   DB_USER=postgres
   DB_PASSWORD=YOUR_POSTGRES_PASSWORD
   DB_NAME=ecommerce_api_db
   DB_PORT=5432
   JWT_SECRET=replace_with_a_random_secret_at_least_32_characters_long
   ```

   Generate a strong secret locally:

   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

   The server exits at startup if `JWT_SECRET` is missing or shorter than 32 characters. Keep `.env` out of version control and never reuse the example value.

4. Start the API:

   ```bash
   npm start
   ```

   The `npm start` script launches the existing `server.js` entry point. The default base URL is `http://localhost:3000`.

## Authentication and authorization

- Register with `POST /api/register`, then log in with `POST /api/login`.
- Send the returned token on protected requests using `Authorization: Bearer <token>`.
- Catalog creation, update, and deletion require a valid token **and** a database user whose `is_admin` value is `true`.
- New users default to non-admin. Grant administrator access only through a trusted database administration process; do not expose an unauthenticated admin-promotion endpoint.

## API endpoints

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/api/register` | Public | Create an account |
| `POST` | `/api/login` | Public | Authenticate and receive a JWT |
| `GET` | `/api/profile` | Authenticated | Read the token's user profile |
| `GET` | `/api/products` | Public | List products |
| `POST` | `/api/products` | Admin | Create a product |
| `PUT` | `/api/products/:id` | Admin | Update a product |
| `DELETE` | `/api/products/:id` | Admin | Delete a product |
| `POST` | `/api/cart` | Authenticated | Add a product and quantity |
| `GET` | `/api/cart` | Authenticated | Read cart items |
| `POST` | `/api/checkout` | Authenticated | Create an order and update stock |
| `GET` | `/api/orders` | Authenticated | Read order history |

## Authentication response behavior

- Registration and login reject missing, non-string, or whitespace-only email/password values with HTTP 400.
- Registration trims surrounding email whitespace before storing it and returns HTTP 409 when the email is already registered.
- Login returns the same HTTP 401 `Invalid credentials.` response for an unknown email or a password mismatch.
- Protected routes return HTTP 401 when the Bearer token is missing or malformed, and HTTP 403 when a supplied token cannot be verified.

## Request validation currently implemented

- Product creation requires a non-empty name, a finite non-negative price, and a non-negative integer stock value.
- Cart additions require positive integer product IDs and quantities.
- Missing or invalid product/cart values are rejected with HTTP 400.
- A cart addition for an unknown product returns HTTP 404.

Use valid JSON request bodies and send `Content-Type: application/json`.

## Notes and limitations

This repository is a learning project. Before using it for real customers, add automated API/database tests and review cart ownership, checkout concurrency, and transaction behavior. The current endpoint implementation should not be treated as a production-ready multi-user commerce system.

## Contributing

Improvements are welcome through focused issues and pull requests.

---

© 2025 Pranav. All Rights Reserved.
