# Smart Yatra Backend

Backend API for Smart Yatra, an AI-powered travel assistant mobile application.

## Technology Stack

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT Authentication
- bcryptjs

## Features

- User registration and login
- JWT-based authentication
- Password hashing
- Saved destinations
- My Trips management
- Reviews and subscriptions
- Place search
- Translation API
- MongoDB database integration

## Requirements

- Node.js 18+
- MongoDB Atlas account

## Installation

Install dependencies:

```bash
npm install
```

Start the server:

```bash
npm start
```

## Environment Variables

Configure these variables:

- `PORT`
- `NODE_ENV`
- `MONGO_URI`
- `JWT_SECRET`

Never upload `.env` or expose database credentials.

## Deployment

The backend is intended for deployment on Render with MongoDB Atlas as its cloud database.

## Security

- Environment variables are used for secrets.
- Passwords are hashed using bcryptjs.
- JWT is used for authentication.
- MongoDB Atlas stores application data.

## Project

Smart Yatra - AI-Based Travel Assistant Mobile Application.