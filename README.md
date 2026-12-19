# Spectra Social

A MERN-stack social media app: posts, likes, follows, profiles. This repo is a clean snapshot of an earlier personal project, merged into one place for easier browsing.

## Structure

- `/api` - Node.js/Express REST API (MongoDB via Mongoose): auth, users, posts.
- `/ui` - React front end (Create React App, MUI): feed, profiles, posts.

## Stack

- Backend: Node.js, Express, MongoDB, Mongoose, bcrypt, dotenv, helmet, morgan
- Frontend: React, React Router, MUI (Material UI)

## How to run

### API

```bash
cd api
npm install
cp .env.example .env   # set MONGO_URL to your own MongoDB connection string
npm start               # runs on http://localhost:8800
```

### UI

```bash
cd ui
npm install
npm start               # runs on http://localhost:3000
```

The UI expects the API to be reachable; check the API base URL used in `ui/src` and point it at your local API if needed.

## Honest limitations

This was a learning project, not production code:

- No JWT/session tokens: login just checks the password and returns the user object. There's no auth middleware protecting routes, so anyone can hit most endpoints directly.
- Passwords are hashed with bcrypt, but there's no rate limiting, input validation library, or CSRF protection.
- No automated tests.
- `.env` is not committed; you need your own MongoDB URI to run the API (see `api/.env.example`).

Treat this as a reference for the UI/API patterns, not something to deploy as-is.
