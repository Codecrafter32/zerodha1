# Zerodha Clone

A full-stack clone of the Zerodha trading platform, built with the MERN stack (MongoDB, Express, React, Node.js). Includes a marketing landing page and a live trading dashboard with holdings, positions, orders, and a buy/sell order flow connected to a real database.

**Live Demo:** [zerodha1-lyart.vercel.app](https://zerodha1-lyart.vercel.app)
**Backend API:** [zerodha1-yi1v.onrender.com](https://zerodha1-yi1v.onrender.com)

---

## Features

- Landing/marketing page (`frontend`)
- Trading dashboard (`dashboard`) with:
  - Live holdings and positions view
  - Order placement (buy/sell) window
  - Equity and margin summary
- REST API backend (`backend`) with MongoDB persistence
- Fully deployed with CI/CD — pushing to `main` auto-redeploys backend and dashboard

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Dashboard | React |
| Backend | Node.js, Express |
| Database | MongoDB (Mongoose ODM) |
| Hosting — Backend | Render (free tier) |
| Hosting — Dashboard/Frontend | Vercel |
| Database Hosting | MongoDB Atlas (free M0 cluster) |

## Project Structure

```
zerodha1/
├── backend/       # Express API server + MongoDB models
├── dashboard/     # React trading dashboard (holdings, orders, positions)
├── frontend/      # React landing/marketing page
└── readme.md
```

## Getting Started Locally

### Prerequisites
- Node.js (v18 or v20 LTS recommended)
- A MongoDB connection string (local MongoDB or a free MongoDB Atlas cluster)

### 1. Clone the repo
```bash
git clone https://github.com/Codecrafter32/zerodha1.git
cd zerodha1
```

### 2. Backend setup
```bash
cd backend
npm install
```
Create a `.env` file in `backend/`:
```
MONGO_URL=your_mongodb_connection_string
PORT=3002
```
Run it:
```bash
node index.js
```

### 3. Dashboard setup
```bash
cd ../dashboard
npm install
npm start
```
Runs on `http://localhost:3000` by default. Update the API base URL in `src/components/Holdings.js` and `src/components/BuyActionWindow.js` to point to your local backend (`http://localhost:3002`) if testing locally.

### 4. Frontend setup
```bash
cd ../frontend
npm install
npm start
```

## Deployment

- **Backend** is deployed on [Render](https://render.com) (free web service), connected to a [MongoDB Atlas](https://mongodb.com/cloud/atlas) free-tier cluster.
- **Dashboard** and **Frontend** are deployed separately on [Vercel](https://vercel.com), each pointing to the repo with a different Root Directory (`dashboard` and `frontend` respectively).
- Every push to `main` triggers an automatic redeploy on both platforms.

## Environment Variables

| Variable | Where | Purpose |
|---|---|---|
| `MONGO_URL` | Render (backend) | MongoDB Atlas connection string |
| `CI` | Vercel (dashboard/frontend) | Set to `false` to prevent ESLint warnings from failing the build |

## Known Limitations

- Free-tier Render backend sleeps after 15 minutes of inactivity; first request after idle may take 30–50 seconds to respond.
- No authentication/authorization implemented — this is a UI/data-flow clone, not a production trading system.

## Acknowledgements

Based on the Apna College Zerodha Clone tutorial series.
