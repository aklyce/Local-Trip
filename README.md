# Local-Trip
Group 8 final project repo for INFO 253A (Fall 2026): Angel Klyce, Sohamm Joshii, Chesley Guo, Henrik Zabel.

Local Trip helps you plan a short trip without juggling separate weather, events, holiday, route and packing tools. Browse curated ideas on **Discover**, plan a trip, and get one dashboard with everything for those dates. Trips are saved in your browser.

See [PROPOSAL.md](PROPOSAL.md) for the original idea and [README_final_project.md](README_final_project.md) for the course requirements.

## Features

- **Discover** (`#/`): six curated California trips from Berkeley; search, category chips, distance filter and *Surprise me*.
- **Plan a trip** dialog: city autocomplete, date validation (no past dates, return after departure, different cities). Saves before opening the dashboard.
- **Trip dashboard** (`#/trip/:id`): weather (forecast, or last year's weather labeled as such), events, public holidays, map with road route and straight line, driving time, flight estimate, Google Flights / Rome2Rio links, and a packing checklist with weather-based suggestions.
- **My trips** (`#/history`): saved trips newest first, search by city, upcoming/past counts, packing progress, confirmed delete.
- **Accounts, trip alerts & dark mode** (`src/account/`): optional **Sign in / Create account** (Supabase Auth) to save each user's *My trips* wishlist across sessions, a **homepage updates banner** that checks upcoming saved trips for weather shifts or new events, and a **Light / Dark mode toggle** (top-right on desktop, inside the nav bar on mobile). Everything in `src/account/` is isolated and optional—without Supabase keys, the app runs offline-first in this browser's IndexedDB.

## Getting started

```bash
npm install
cp .env.example .env   # then add your Ticketmaster key
npm run dev
```

Open http://localhost:5173. Without a Ticketmaster key everything works; the Events card says it isn't configured.

| Command | What it does |
|---|---|
| `npm run dev` | Dev server with hot reload |
| `npm run build` | Strict type-check and build to `dist/` |
| `npm run lint` | Lint with oxlint |

### Environment variables

| Variable | Needed for | Notes |
|---|---|---|
| `VITE_TICKETMASTER_KEY` | Events card | Free key from developer.ticketmaster.com. **Never commit it.** `.env` is gitignored. |
| `VITE_GROQ_KEY` | "Describe your trip" search (fast online model) | Optional. Free key from console.groq.com. Without it the search uses the on-device model (WebLLM, needs WebGPU). **Never commit it.** |
| `VITE_SUPABASE_URL` | Optional account login & per-user My Trips sync | Optional. Project URL from supabase.com. Without it, trips stay local in IndexedDB. **Never commit it.** |
| `VITE_SUPABASE_ANON_KEY` | Optional account login & per-user My Trips sync | Optional. Publishable/anon key from supabase.com (protected by Postgres Row Level Security). **Never commit it.** |

Anything prefixed `VITE_` is compiled into the JavaScript bundle, so the key is visible to anyone using the deployed site. That is acceptable for this course demo; a real product would call Ticketmaster and Groq through a server-side proxy.

## APIs and their limits

| Service | Used for | Key | Limits / caveats |
|---|---|---|---|
| [Photon](https://photon.komoot.io) | City autocomplete | none | Public instance is rate limited; we search after 3 characters with a 350 ms debounce. If it's down, curated cities are offered instead. |
| [Open-Meteo](https://open-meteo.com) | Weather | none | Forecast covers 16 days. Later trips show last year's same dates from the archive (labeled *historical*). Trips more than a year out have no data yet. |
| [Ticketmaster Discovery](https://developer.ticketmaster.com) | Events within 50 km | `VITE_TICKETMASTER_KEY` | 5,000 calls/day on the free tier. |
| [Nager.Date](https://date.nager.at) | Public holidays | none | Not every country is covered. Regional holidays are flagged. |
| [OSRM demo server](https://project-osrm.org) | Driving route and time | none | Fair-use demo server, no uptime guarantee. Cities with no road connection show "No road route". |
| [Groq](https://console.groq.com) | "Describe your trip" → form fields (`qwen/qwen3.8-27b`) | `VITE_GROQ_KEY` | Free tier is rate limited. Users can switch to the on-device model. |
| [WebLLM](https://webllm.mlc.ai) | Same, on-device (`Qwen2.5-1.5B`) | none | Needs WebGPU (Chrome/Edge; Firefox gets the f32 build or a fallback message). ~1 GB download on first use, then cached. |
| [Supabase](https://supabase.com) | Optional auth & per-user My Trips cloud sync | `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Free tier (50,000 MAU, 500 MB DB). Protected by Postgres Row Level Security; without keys, trips stay local in IndexedDB. |

Every request has a 10-second timeout. Each service loads and fails on its own, so one broken API never blanks the dashboard.

## Data, persistence and privacy

- Trips live in **this browser's IndexedDB** (via Dexie). There are no accounts and no sync: another browser or device won't see them, and clearing site data deletes them.
- API results are cached on the trip with a timestamp, so reopening a trip needs no network. *Refresh data* fetches again; if a service fails, its last successful data stays visible and is marked as saved/stale.
- The packing checklist is stored on the trip. Refreshing data only *adds* new suggestions; your ticks, custom items and removed suggestions are kept.
- API requests send the relevant city coordinates, country code and dates to the providers above. Nothing else leaves the browser.

## Project structure

```
src/
├── account/            # isolated optional features (safe to disable without affecting core app)
│   ├── supabase.ts       Supabase client (returns null when env vars are missing)
│   ├── authContext.ts    Auth context & useAuth() hook
│   ├── AuthProvider.tsx  Email/password session & sign-in/sign-out sync
│   ├── AuthMenu.tsx      Sign in / Create account modal & Sign out button
│   ├── cloudSync.ts      Dexie hooks mirroring per-user My Trips to Supabase
│   ├── TripUpdatesBanner.tsx  Homepage banner for weather/event updates & upcoming trip digest
│   ├── ThemeToggle.tsx   Light/dark mode toggle (BoardUI `.dark` tokens)
│   └── dark-mode.css     Dark-mode Leaflet map tile overrides
├── api/                # one module per external API, each with a header comment
│   ├── geocode.ts        Photon place search
│   ├── weather.ts        Open-Meteo forecast / archive
│   ├── events.ts         Ticketmaster (throws ConfigError without a key)
│   ├── holidays.ts       Nager.Date
│   ├── route.ts          OSRM driving route
│   ├── distance.ts       straight-line distance (no API)
│   ├── groq.ts           Groq chat completions for the trip search (ConfigError without a key)
│   └── index.ts          fetchService(): one service, 10 s timeout → ServiceState
├── components/         # cards, dialogs, filters, map, checklist, transport
│   ├── base/             BoardUI components (source-owned, React Aria): buttons, inputs, modal, tabs…
│   ├── foundations/      BoardUI helpers (direction, scroll fade, chevrons)
│   ├── TopoArt.tsx       generative contour-map art used across the app
│   └── Logo.tsx          contour-ring mark (same drawing as public/favicon.svg)
├── data/destinations.ts  # curated Discover places
├── lib/                # pure helpers: dates, checklist rules, discover filters, transport, hooks
├── pages/              # DiscoverPage, TripPage, HistoryPage
├── styles/             # BoardUI theme tokens, type scale and base styles
├── utils/              # BoardUI's cx() class merger and helpers
├── db.ts               # Dexie schema (v3) and transactional writes
└── types.ts            # shared types
```

**How data flows:** the plan dialog saves a `Trip` (with its starting checklist) and opens `#/trip/:id`. `useTripServices` fetches any service missing from `trip.snapshot`, and `saveService()` stores each result as soon as it arrives. Cards render from the saved trip, so they work offline once loaded.

Stack: Vite + React 19 + TypeScript (strict), Tailwind CSS v4, [BoardUI](https://www.boardui.com) components (React Aria), React Router (hash routing for GitHub Pages), Dexie, Recharts, Leaflet, lucide-react. Imports use the `@/` alias for `src/`.

**Design:** BoardUI provides the controls and tokens; `src/index.css` adds the app's own layer: a display face (Bricolage Grotesque) for titles and place names, cobalt header bands, and the contour-map art. Distances are stored in km and shown in miles.

## Accessibility

Visible labels and focus rings, keyboard-operable autocomplete (↑/↓/Enter/Escape), React Aria modal dialogs (Escape closes, focus is trapped and restored), arrow keys between dashboard tabs, a skip link, reduced-motion support, and no horizontal scrolling from 375 to 1440 px. This has been checked by hand, not formally audited.
