# Zerodha Clone — Frontend (Landing Page)

The marketing/landing website for the Zerodha clone — mirrors the public-facing pages of zerodha.com (Home, Products, Pricing, About, Support, Sign Up). This is separate from the `dashboard` app, which handles the actual trading interface.

**Live:** _add your Vercel URL here once deployed_

## Tech Stack
- React 18
- React Scripts (Create React App)

## Pages / Sections

| Page | Path | Description |
|---|---|---|
| Home | `landing_page/home/` | Hero, Stats, Awards, Education, Pricing preview |
| Products | `landing_page/products/` | Product listing with left/right feature sections, Universe section |
| Pricing | `landing_page/pricing/` | Brokerage details and pricing hero |
| About | `landing_page/about/` | Company hero and Team section |
| Support | `landing_page/support/` | Support hero and Create Ticket form |
| Sign Up | `landing_page/signup/` | Account signup flow |
| Not Found | `landing_page/NotFound.js` | 404 fallback page |

Shared components: `Navbar.js`, `Footer.js`, `OpenAccount.js`

## Project Structure
```
frontend/
├── public/
│   ├── index.html
│   └── manifest.json
├── src/
│   ├── index.js
│   ├── index.css
│   └── landing_page/
│       ├── Navbar.js
│       ├── Footer.js
│       ├── OpenAccount.js
│       ├── NotFound.js
│       ├── home/
│       ├── products/
│       ├── pricing/
│       ├── about/
│       ├── support/
│       └── signup/
└── package.json
```

## Getting Started

### Prerequisites
- Node.js (v18 or v20 LTS recommended)

### Install & Run
```bash
cd frontend
npm install
npm start
```
Opens at `http://localhost:3000`.

### Build for production
```bash
npm run build
```
Outputs a production-ready build to the `build/` folder.

## Deployment (Vercel)
1. Import the repo on [Vercel](https://vercel.com)
2. Set **Root Directory** to `frontend`
3. Framework Preset: **Create React App** (auto-detected)
4. Add environment variable `CI=false` — prevents ESLint warnings from failing the build (a default CRA + Vercel quirk)
5. Deploy

## Notes
- This app is purely presentational/marketing — it does not connect to the backend API. The actual trading functionality (Holdings, Orders, Positions) lives in the `dashboard` app.
- Part of the same repo as `backend` and `dashboard`; see the [main README](../README.md) for the full project overview and live links.
