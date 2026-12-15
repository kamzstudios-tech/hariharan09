# Hariharan V — Creative Portfolio & Admin CMS

Full-stack portfolio website and Content Management System for **Hariharan V** (Multimedia & UI/UX Designer), built with React, TypeScript, Tailwind CSS, Express.js, and Node's built-in SQLite (`node:sqlite`).

## Project Structure

- `client/` — React + TypeScript + Vite + Tailwind CSS frontend
  - `src/pages/PortfolioPage.tsx` — Public portfolio experience
  - `src/pages/AdminLoginPage.tsx` — Admin authentication page (`/admin/login`)
  - `src/pages/AdminDashboardPage.tsx` — Full CMS dashboard (`/admin`)
- `server/` — Express API, authentication, file upload & SQLite persistence
  - `index.js` — Main Express server (serves API, `/uploads`, and built `client/dist`)
  - `db.js` — SQLite schema & helpers (`server/data/portfolio.db`)
  - `auth.js` — `scrypt` password hashing + HMAC-signed `HttpOnly` cookie sessions
  - `upload.js` — `multer` image/video upload handling (`server/uploads/`)
  - `seed.js` — Initial portfolio & admin seeding
  - `routes/` — `public.js`, `auth.js`, `admin.js`

## Requirements

- **Node.js v22.5+ or v24+/v26+** (uses built-in `node:sqlite`)

## Setup & Running Locally

1. Copy `.env.example` to `.env` and update credentials/secrets:
   ```bash
   cp .env.example .env
   ```
2. Install dependencies:
   ```bash
   npm install
   npm --prefix client install
   ```
3. Build the frontend and start the server:
   ```bash
   npm run build
   npm start
   ```
4. Open in your browser:
   - Portfolio: `http://localhost:5000`
   - Admin CMS: `http://localhost:5000/admin`

### Development Mode (Hot Reload)
```bash
npm run dev
```
This runs the Express API on `http://localhost:5000` and the Vite dev server on `http://localhost:5173`.
