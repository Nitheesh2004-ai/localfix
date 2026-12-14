# LocalFix – Your Local Services, Made Simple.

Full-stack local service booking marketplace (Customer · Provider · Admin).
Stack: React + Vite + Tailwind · Node + Express · MongoDB + Mongoose · JWT · Cloudinary.

> Work in progress. Currently at **Milestone 0 – Setup**.

## Getting started

```bash
# 1. API
cd server
cp .env.example .env      # fill MONGO_URI and JWT_SECRET
npm install
npm run dev               # http://localhost:5000/api/v1/health

# 2. Client (new terminal)
cd client
cp .env.example .env
npm install
npm run dev               # http://localhost:5173
```

## Structure
- `server/` – Express API (config, models, controllers, routes, middleware, validators, utils)
- `client/` – React SPA (components, layouts, pages, context, hooks, services)

Full README (features, ER diagram, API docs, screenshots) will be completed in Milestone 7.
