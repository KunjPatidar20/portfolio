# Smart Campus Marketplace

A campus-focused marketplace prototype for students to list, browse, sell, and donate used academic items such as books, lab coats, and components.

## Features
- Student registration and login
- JWT-protected API routes
- Create and browse item listings
- Search and category filtering
- Item condition and usage-age fields
- Rule-based resale price estimate
- Admin endpoints for listing moderation and user overview

## Technology
Node.js, Express, MongoDB, Mongoose, HTML, CSS, JavaScript, JWT, bcryptjs.

## Architecture
A browser-based frontend communicates with a Node.js/Express REST API backed by MongoDB. Authentication protects account-specific operations and administrative endpoints.

## Important implementation note
The price estimate is a deterministic depreciation heuristic with a small random adjustment. It is not a trained machine-learning model or an AI prediction service.

## Security and status
Configure unique secrets and administrator credentials locally. Never commit `.env` files or credentials. Review moderation, CORS, rate limiting, and administrator provisioning before production deployment.
