# Bulk Tracker

A calorie, macro and body weight tracker for people trying to gain weight. It
treats the daily calorie goal as a floor to hit, not a ceiling to stay under.
It installs on a phone like a native app and keeps its log on the device.
Built by [Joseph Leung](https://josephleung-site.vercel.app).

![Three phone screens with example data: the Today screen with a calorie ring and macro bars, the 14 day calorie chart, and the Log food menu](screenshots/app.png)

*Example data.*

**Live:** [trackerformyself.vercel.app](https://trackerformyself.vercel.app)

## What it does

- **Log food four ways:** take a photo, pick one from the gallery, look an item
  up by name, or type it in. The first three use an AI model to estimate
  calories and nutrients, and you can edit the result before saving.
- **Today:** a calorie ring, protein, carbs and fat against your own targets,
  plus fibre, sugar, sodium and saturated fat.
- **Pace and suggestions:** simple rules compare what you have eaten with the
  time of day and point out what is low or high.
- **Stats:** 14 days of calories against the goal, with each day's meals.
- **Weight and creatine:** a weigh-in chart in pounds or kilograms, and a daily
  creatine streak.
- **Installable:** a service worker lets it open offline.

## Stack

React 19, Recharts and Lucide icons, bundled with esbuild into a static site.
One Vercel serverless function (`api/messages.js`) forwards the AI requests to
Claude or Gemini so the key stays off the client. No database and no accounts:
the log lives in the browser's local storage.

| Path | What it is |
| --- | --- |
| `CalorieTracker.jsx` | The whole app, one component file |
| `src/main.jsx` | Mounts the app and registers the service worker |
| `docs/` | The site that gets deployed, including the built `app.js` |
| `api/messages.js` | The AI proxy |

## Run it locally

```bash
npm install
npm run build            # bundles into docs/app.js
npx serve docs           # any static file server works
```

Photo and name estimates need the serverless function and a key (below).
Everything else works without one.

## Run it on your phone with working photo AI (Vercel, recommended)

Vercel hosts the app AND a tiny serverless function (`api/messages.js`) that holds
your AI key, so the photo estimate and name lookup work on your phone. The function
works with EITHER provider, whichever key you set:

- `GEMINI_API_KEY` - FREE. Get one at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
- `ANTHROPIC_API_KEY` - paid, from [console.anthropic.com](https://console.anthropic.com).

Steps:

1. Push this repo to GitHub.
2. Go to [vercel.com](https://vercel.com), sign in with GitHub, and import this repo.
3. Vercel reads `vercel.json` automatically (build command and output are preset).
4. In the project, open **Settings -> Environment Variables** and add ONE of:
   - `GEMINI_API_KEY` = your free Google AI Studio key (recommended), or
   - `ANTHROPIC_API_KEY` = your Anthropic key.
5. **Deploy.** Vercel gives you a URL like `https://trackerformyself.vercel.app`.

The app calls the Anthropic API directly when it can; when the browser blocks that
(any normal host), it automatically falls back to `/api/messages`, which adds your
key server-side. Your key is never exposed to the browser.

## Run it on your phone without AI (GitHub Pages)

Simplest, no extra accounts. Camera and import work; the photo estimate falls back
to manual entry because there is no key.

1. Push this repo to GitHub (the `docs/` folder is already built).
2. On GitHub: **Settings -> Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
4. Choose your branch and the **`/docs`** folder, then **Save**.
5. Wait about a minute. Pages gives you a URL like
   `https://YOURNAME.github.io/trackerformyself/`.

## Add to your home screen

- **iPhone (Safari):** open the URL, tap the Share button, tap *Add to Home Screen*.
- **Android (Chrome):** open the URL, tap the menu, tap *Add to Home screen* or
  *Install app*.

Your data is saved on the device and survives closing and reopening the app.

## Note on subscriptions vs API keys

A Claude Pro or ChatGPT Plus subscription covers those chat apps, but NOT API
access. The photo estimate and name lookup use an AI API, which is a separate key.
The easiest free key is Google Gemini (aistudio.google.com/apikey); set it as
`GEMINI_API_KEY` in the Vercel setup above and the features work at no cost.

## Changing the page

Edit `docs/index.html` for the page title, description and sharing tags. If the
site moves to another address, change it there and in `docs/robots.txt` and
`docs/sitemap.xml`. After changing any file in `docs/`, raise the cache name in
`docs/sw.js`, or phones that already installed the app keep the old version.

## Credit

Made by [Joseph Leung](https://josephleung-site.vercel.app).
