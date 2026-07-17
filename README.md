# 🎬 CineVerse - https://agent-6a59e435d8be3798150d6955--movie12332.netlify.app/

A production-style, cinematic movie discovery and booking web app built with **React 18 + Vite**. Netflix-and-BookMyShow-inspired dark UI, live movie data from the **OMDb API**, an interactive seat-selection booking flow, and a full checkout experience — no backend required.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-v4-38BDF8?logo=tailwindcss&logoColor=white)

## ✨ Features

- **Live movie data** via the OMDb API — search, detail pages, curated "trending / popular / upcoming / top rated" rows
- **Interactive seat selector** with premium rows, live pricing, and a 10-seat cap
- **Full booking flow**: cinema → date → time → seats → checkout → confirmation, with a QR-coded ticket
- **Client-side auth UI** (login, register, forgot password, protected checkout route) — no backend needed
- **Watchlist** persisted to `localStorage`
- **Search** with debounced suggestions, recent history, and trending terms
- **Cinematic dark theme**: glassmorphism, neon accents, Framer Motion animations
- Responsive across mobile, tablet, desktop
- SEO-ready via `react-helmet-async` on every page
- Accessible: keyboard navigation, ARIA labels, focus states

## 📸 Screenshots

> Add screenshots here after your first run, e.g. `docs/screenshot-home.png`, `docs/screenshot-booking.png`.

## 🛠 Tech Stack

React 18 · Vite · React Router DOM · Axios · Tailwind CSS v4 · Framer Motion · React Icons · React Helmet Async · React Hot Toast · React Hook Form · Context API · OMDb API

## 🚀 Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up your environment variables

Copy the example file and add your OMDb API key:

```bash
cp .env.example .env
```

```env
VITE_OMDB_API_KEY=your_omdb_api_key_here
```

### 3. Get a free OMDb API key

1. Go to https://www.omdbapi.com/apikey.aspx
2. Choose the **FREE** tier (1,000 requests/day)
3. Verify via the email they send you
4. Paste the key into `.env`

### 4. Run the dev server

```bash
npm run dev
```

### 5. Build for production

```bash
npm run build
npm run preview   # optional local preview of the production build
```

## 📁 Folder Structure

```text
movie-booking-app/
├── public/
├── src/
│   ├── assets/
│   ├── components/       # Navbar, Footer, Hero, MovieCard, SeatSelector, etc.
│   ├── pages/             # Home, Movies, MovieDetails, Booking, Checkout, Success, ...
│   ├── layouts/           # MainLayout (Navbar + Footer shell)
│   ├── hooks/              # useDebounce, useMovies
│   ├── context/           # AuthContext, BookingContext, ThemeContext
│   ├── services/          # omdb.js (API layer), api.js (mock endpoints)
│   ├── utils/               # constants.js, helpers.js
│   ├── routes/             # AppRoutes.jsx
│   ├── App.jsx
│   └── main.jsx
├── .env.example
├── package.json
└── vite.config.js
```

## 🌐 Deploying to Netlify

1. Push this project to GitHub
2. In Netlify: **Add new site → Import an existing project**
3. Build command: `npm run build` · Publish directory: `dist`
4. Add environment variable `VITE_OMDB_API_KEY` in **Site settings → Environment variables**
5. Deploy — the included `public/_redirects` file handles client-side routing

## ▲ Deploying to Vercel

1. Push this project to GitHub
2. In Vercel: **Add New → Project → Import**
3. Framework preset: **Vite** (auto-detected)
4. Add environment variable `VITE_OMDB_API_KEY` in **Settings → Environment Variables**
5. Deploy

## ⚠️ A note on OMDb vs. TMDB

This project uses the **OMDb API**, which — unlike TMDB — has no "trending / popular / discover" endpoints. To power those home-page rows, `src/services/omdb.js` resolves a small curated list of well-known IMDb IDs (`CURATED_IDS`) into full movie details. Swap those IDs for anything you like; the rest of the app doesn't care where they came from.

## 🔮 Future Improvements

- Swap curated ID lists for a real backend + database of showtimes
- Real authentication (JWT / OAuth) and persisted bookings
- Real payment integration (Stripe)
- Code-splitting per route to reduce the initial bundle size
- Automated tests (Vitest + React Testing Library)

## 📄 License

MIT — free to use for portfolio and learning purposes. Movie data provided by [OMDb API](https://www.omdbapi.com/).
