# User Authentication API

A simple REST API built with Node.js, Express.js, and MongoDB.

## Tech Stack
- Node.js / Express.js
- MongoDB Atlas / Mongoose
- Morgan / bcrypt

## How Run

1. Run `npm install`
2. Replace `your_mongodb_connection_link_here` in `index.js` with your Atlas connection string
3. Run `npm start`
4. Server runs on `http://localhost:3000`

## Endpoints

GET /health — Health check
 POST /register — Register user
 POST /login — Login user
 GET /users — Get all users
 GET /users/:id — Get single user
 PATCH /users/:id — Update user
 DELETE /users/:id — Delete user


This backend task was completed and tested manually.