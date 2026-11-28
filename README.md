# Webhub

Webhub is a personal search dashboard for opening searches across websites you save. It does not host or stream copyrighted movies or shows.

## Setup
1. Install Node.js 20+.
2. Copy `.env.example` to `.env`.
3. Set `VITE_SUPABASE_URL` to your Webhub Supabase project URL.
4. Set `VITE_SUPABASE_ANON_KEY` to the project's publishable key (never use a service-role/secret key in a browser app).
5. Run `npm install`, then `npm run dev`.

## Deploy
Import this repository into Vercel or Netlify. Build command: `npm run build`; output directory: `dist`. Add both environment variables in the hosting dashboard.

## Current functionality
- Anonymous Supabase sign-in
- Saved website list (add, enable/pause, delete)
- Search history
- Calls the deployed `webhub-search` Edge Function and opens each returned original website search URL
- Responsive dashboard UI

The current Edge Function returns website search links. It does not scrape pages or provide extracted movie metadata. Add only websites whose search functionality you are allowed to use. Anonymous sessions can be lost if browser data is cleared or you change devices.
