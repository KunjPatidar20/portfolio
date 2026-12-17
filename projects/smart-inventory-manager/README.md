# Smart Inventory Manager

A full-stack MERN inventory management application designed to help small businesses maintain product records and monitor stock levels.

## Features
- JWT-based registration and login with protected dashboard routes
- Create, view, update, and delete product records
- Product search, sorting, and SKU identification
- Configurable low-stock thresholds and alerts
- Dashboard summaries for product count, stock quantity, and inventory value
- Request validation and centralized API error handling

## Technology
React, Vite, React Router, Axios, Node.js, Express, MongoDB, Mongoose, JWT, bcryptjs, Helmet, express-validator.

## Architecture
The React frontend communicates with an Express REST API. MongoDB stores user and product records. Authentication uses signed JWTs, and protected API routes validate the token before allowing inventory operations.

## Local setup
The complete source bundle includes separate `frontend` and `backend` applications. Install Node.js LTS and MongoDB, configure the environment variables from each `.env.example`, run `npm install` in each application, then start the backend and frontend in separate terminals.

## Security and status
Never commit real `.env` files, database URLs, or JWT secrets. This is an academic project; production deployment and automated test coverage are not claimed.
