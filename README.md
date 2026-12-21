# Chartwatch

Top charts from YouTube, Apple Music and Deezer on one page, for Nigeria, Ghana, South Africa, Kenya, the United Kingdom and the United States (plus Deezer's worldwide chart). Each chart shows the top 10 with a button for the top 50, and most rows have a 30-second preview. Spotify and SoundCloud are not listed because neither gives new developers open access to chart data (checked November 2026: Spotify's Development Mode can't read public playlists like Top 50, and SoundCloud's self-serve API needs an Artist Pro plan). The footer links to their official charts.

## Movies

A Music / Movies switch at the top opens three film lists from TMDB: Trending this week, In cinemas (films with a cinema release in the last 45 days) and Popular. All three are worldwide, so the country picker is hidden in Movies mode. Rows show the poster, year, genres and TMDB's score (hidden for films with fewer than 20 votes). The play button opens the film's YouTube trailer, limited to a 30-second slice, and the server looks the trailer up only when someone presses play.

Setup: create a free account at themoviedb.org, request an API key under Settings, API, and add it as `TMDB_API_KEY` (on Render: Environment tab, Add Environment Variable). Without it the Music section works as before and the Movies lists show sample-data notices. TMDB's terms require crediting TMDB with its logo and the line "This product uses the TMDB API but is not endorsed or certified by TMDB." The line is in the page footer (shown in Movies mode). TMDB's own logo file (the approved "blue short" version, unaltered) is at `public/logos/tmdb.svg` and appears beside the line. Free for non-commercial use only; if the site ever earns money, TMDB requires a commercial license.

## Games

A third switch, Games, shows games from RAWG (rawg.io). Tabs: All platforms, PC, PlayStation (PS5, PS4), Xbox (Series X|S, One), Switch and Mobile (Android, iOS). The list picker where the country picker normally sits chooses the ranking. RAWG has no "trending" feed, so each list is built from release dates and "added" (how many people put a game on their lists): Trending now (released in the last 120 days), Most anticipated (unreleased, next two years), Coming soon (the 40 most-added games of the next 120 days, in date order, with a days-to-go count) and New releases (last 45 days). Rows show a cover, platforms, release date and RAWG rating. There are no trailer previews, because RAWG's trailer data is patchy and I haven't tested it.

Setup: create a free account at rawg.io, request an API key at rawg.io/apidocs, and add it as `RAWG_API_KEY` (on Render: Environment tab). The free plan allows 20,000 requests a month and requires a visible link back to RAWG on every page that shows its data (the Games footer has it). The server keeps each game list for 3 hours, which uses roughly 6,000 requests a month. Platform ids are in `GAME_PLATFORMS` in `server.js` (Switch 2 is not included because I don't know its RAWG id). RAWG's cover images are large, so the server asks for a 640-pixel copy, and the page falls back to the original if that copy can't be loaded.

## Run it on your computer

1. Get a YouTube API key: in Google Cloud Console, create a project, enable "YouTube Data API v3", then create an API key. A standard key starts with `AIza`.
2. Copy `.env.example` to `.env` and paste the key in.
3. Run `node server.js` (Node 18 or newer) and open http://localhost:3000.

Without a key the page still works. YouTube shows sample data for Nigeria only, and Apple Music and Deezer need no key at all.

## How it works

- Deezer's Nigeria chart is Deezer's own "Top Nigeria" playlist, found by name the first time it is needed. If it can't be found, the page shows Deezer's worldwide chart and says so.
- An open page reloads its chart every 5 minutes and shows how long ago the server fetched it.

- `server.js` fetches each chart, keeps the result for an hour, and serves it at `/api/charts/<platform>?region=ng`.
- Once an hour the server also refreshes every chart by itself, so history is saved and charts stay fresh even when nobody visits.
- `public/index.html` asks the server for each chart. If the server has nothing for a platform (or is down), the page falls back to made-up sample data and shows a "Sample data" tag.
- The keys stay on the server and are never sent to the browser.
- YouTube lists show view counts. Apple's feed gives a ranking only, so Apple rows have no number.
- `/health` answers `{"ok":true}`. It exists so a pinger can keep a free host awake.

### Previews and countries

- Deezer rows play the 30-second preview file Deezer provides. Deezer's links expire after a while, so the page asks the server (`/api/preview/deezer/<track id>`) for a fresh one each time a song is played. Apple Music rows play Apple's preview, looked up from Apple's public lookup (rows without one get no button). YouTube rows open YouTube's own embedded player under the row. Some videos block embedding, and the page says so.
- Countries are listed in `COUNTRIES` in `server.js` (and the same list in `public/index.html`). To add one, add it to both. Not every platform publishes a chart for every country.
- Deezer's country charts are Deezer's own "Top <country>" playlists, found by name. If one can't be found, the page shows Deezer's worldwide chart and says so.

### Install icon

`public/manifest.webmanifest` and `public/icons/` give the page a name and an icon, so "Add to Home screen" installs it as Chartwatch with the red bars.

### Platform logos

Opening splash: a dark screen where the logo bars rise and pulse, the wordmark blurs in, then the page slides up (about 2.5 seconds, skipped for reduced-motion users). The timings (`HOLD_MS`, `LEAVE_MS`, `SHOW_ONCE_PER_SESSION`) are in the script at the bottom of `public/index.html`, and the artwork is `public/logos/chartwatch-wordmark.png`.

Official logos live in `public/logos/` and must be used exactly as the platform supplies them (no recoloring or editing). A platform gets one by adding a `logo` entry in `PLATFORMS` in `public/index.html`, with a version for light pages and one for dark pages. Check each platform's brand rules first. YouTube, Apple Music (app icon, with the name written beside it) and Deezer all have logos. Deezer only supplies a black-wordmark version, so on dark pages it sits on a white badge; swapping in Deezer's white logo from its brand kit would be tidier.

### Movement arrows

Each chart's ranks are saved once a day. The server compares the latest chart with the last saved day and marks each row up, down, unchanged or NEW. The header says which day it compared against. Nothing shows until two different days have been saved. Days are counted in UTC.

Where the history is saved:
- On your computer: `data/history.json`.
- When hosted: an Upstash Redis database, used automatically whenever `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are set. If the database can't be reached at startup, the server serves charts without arrows and does not overwrite the saved history.

## Hosting it online for free, always on

Three free services work together: Render runs the server, Upstash keeps the history, and an uptime pinger stops Render from sleeping.

1. **Upstash.** Sign up at upstash.com and create a Redis database on the free plan. On its page, copy the REST URL and the REST token.
2. **GitHub.** Create a repository and push this folder to it. `.gitignore` already keeps `.env` and `data/` out.
3. **Render.** On render.com choose New, then Blueprint, and select the repository. `render.yaml` sets everything up. When asked, enter three values: `YOUTUBE_API_KEY`, `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`. Deploy and note the `onrender.com` address.
4. **Pinger.** Sign up for a free uptime service such as UptimeRobot or cron-job.org and add a check for `https://YOUR-SERVICE.onrender.com/health` every 5 minutes. Render puts free services to sleep after 15 minutes without traffic, so any interval under 15 minutes keeps it awake.

Things to know:
- Render's free plan gives each workspace 750 free hours a month, which covers one always-on service. Don't run other free web services in the same workspace.
- Render may restart the service at any time. That's fine, because history lives in Upstash and the server reloads it at startup.
- The Upstash free plan allows 500,000 commands a month. Chartwatch uses a few thousand.
- Free plans change. Check Render's and Upstash's current free-plan pages if something stops working.
- Treat the YouTube key and the Upstash token like passwords. Never commit them to GitHub.

## Adding another platform

Add a function to `FETCHERS` in `server.js` that returns `{ unit, items: [{ id, rank, title, artist, value, cover, url, preview, embed }] }` (`value`, `preview` and `embed` are optional), then add the platform to `PLATFORMS` in `public/index.html`. The hourly refresh and the movement arrows pick it up with no other changes.
