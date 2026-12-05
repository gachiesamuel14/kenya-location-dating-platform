# KenyaMatch - Location-Based Dating for Kenya

A modern online dating platform focused on connecting people within Kenya using location-based matchmaking.

## Features (Demo)
- User registration / login (mock)
- Profile setup with county, bio, interests
- Location-based profiles (mock GPS + county filters)
- Swipe matching
- Matches list
- Safety notes
- Premium with M-Pesa (placeholder)

## Tech Stack
- Frontend: React + TypeScript + Vite
- Hosting: Netlify
- Backend (planned): Node.js / Supabase or Firebase for auth, real-time chat, PostgreSQL + PostGIS for location

## Local Development
```bash
npm install
npm run dev
```

## Deploy to Netlify
Connect this GitHub repo to Netlify. Build command: `npm run build`, Publish directory: `dist`.

## Important Notes for Production
- Never expose exact user coordinates to other users. Use distance buckets and server-side geospatial queries (PostGIS ST_DWithin).
- Implement proper auth (e.g. Supabase Auth or Firebase).
- Real-time chat with WebSockets or Supabase Realtime.
- Photo uploads to Cloudinary or S3 with moderation.
- M-Pesa via Safaricom Daraja API (STK Push).
- Report/block system and content moderation.
- Privacy-first location handling.
