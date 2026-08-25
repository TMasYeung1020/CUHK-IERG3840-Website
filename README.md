# Travel Diary

[![Live Demo](https://img.shields.io/badge/Live%20Demo-TMasYeung1020.github.io-purple?style=for-the-badge)](https://TMasYeung1020.github.io/CUHK-IERG3840-Website/)

**Student:** Thomas Yeung (1155203181)

---

## Overview

A personal travel map dashboard built with React, Supabase, and Leaflet. Users can register, log in, place custom markers on an interactive map, build a prioritised travel route, and manage their profile.

---

## Features

- **Authentication** — Username/password and Google OAuth via Supabase Auth
- **Interactive Map** — React-Leaflet with OpenStreetMap; click anywhere to drop a marker
- **Marker Management** — Edit names, add comments, set priority (High/Medium/Low)
- **Travel Route** — Drag-to-reorder checklist with priority colour-coding and jump-to-location
- **Profile** — Nickname, bio, age, and avatar upload (Supabase Storage)

---

## Tech Stack

- **Frontend:** React 19 + Vite 7 + Tailwind CSS 3
- **Backend:** Supabase (Auth + Storage)
- **Map:** React-Leaflet + OpenStreetMap
- **Deployment:** GitHub Pages (via GitHub Actions)

---

## Local Setup

1. **Install dependencies:**
```bash
npm install
```

2. **Create `.env` file:**
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

3. **Run dev server:**
```bash
npm run dev
```

---

## Deployment (GitHub Pages)

The project deploys automatically on every push to `main` via GitHub Actions.

**One-time setup — add these two GitHub Secrets:**

Go to: **GitHub repo → Settings → Secrets and variables → Actions → New repository secret**

| Secret name | Where to find it |
|---|---|
| `VITE_SUPABASE_URL` | Supabase Dashboard → Settings → API → Project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase Dashboard → Settings → API → `anon` `public` key |

Then enable GitHub Pages: **Settings → Pages → Source → GitHub Actions**

---

## Supabase Setup

1. Create a new project at [supabase.com](https://supabase.com)
2. Go to **Storage → New bucket** → name it `avatars` → set to **Public**
3. Copy the Project URL and anon key into GitHub Secrets (see above)

---

## Project Structure

```
src/
├── components/
│   ├── Dashboard.jsx   # Main map + sidebar
│   ├── Login.jsx       # Login page
│   ├── Register.jsx    # Registration page
│   └── Profile.jsx     # Profile editor
├── App.jsx             # Routing + auth guard
├── main.jsx            # Entry point
├── supabaseClient.js   # Supabase init
└── index.css           # Global styles + Tailwind
```

---

## Test Accounts

Register any username + password (min 8 chars) on the live site, or use Google OAuth.
