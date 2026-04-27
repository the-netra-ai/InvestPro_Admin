# InvestPro Admin Dashboard
This is the React + Vite admin dashboard for InvestPro.

## Requirements
- Node.js 18 or newer (LTS recommended)
- npm 9 or newer

## Setup
1. Open terminal in this folder:
   - `/admin`
2. Install dependencies:
   - `npm install`

## Run (Development)
Start local dev server:
- `npm run dev`

Open the URL shown in terminal (usually `http://localhost:5173`).

## Build for Production
- `npm run build`

Preview production build locally:
- `npm run preview`

## Environment / API
Environment example file:
- `.env.example`

API base URL logic is in:
- `src/api.js`

Current behavior:
- In development: uses same origin (`""`)
- In production: uses `https://invpro.onrender.com`
