# PWA Factory

> Describe a focused utility → get a working offline-installable PWA as a single HTML file.

No app store. No build step. No dependencies. Installs on your phone home screen and works offline.

## What it is

A browser-based tool where you describe a small personal app in plain language, and the factory generates a complete, self-contained HTML file that:

- Works offline (service worker + cache)
- Installs on iOS and Android as a home-screen PWA
- Stores data locally on-device (localStorage / IndexedDB)
- Has zero external runtime dependencies
- Is yours to download and own

## What it is NOT

- Not a general SaaS builder or Lovable clone
- Not a backend / database / auth system
- Not trying to build complex multi-user apps

## MVP scope

**v0.1 — the factory itself is a single HTML file.**

The factory runs entirely in the browser:
1. User types a prompt describing their app
2. Calls an AI API (Claude / OpenAI) with a constrained system prompt
3. Renders a live preview of the generated app in an iframe
4. User can download the generated HTML or copy the code

No server, no deployment, no account. Just open `factory.html`.

**First dogfood test:** regenerate the [Daily Conditioning PWA](https://github.com/tiagovalverde/milo-minderbinder-kb/tree/feature/daily-exercises-app/tools/mental-health/daily-conditioning) from a one-line description.

## Repo structure

```
factory.html          — the factory app (open this in a browser)
examples/             — example generated PWAs
  daily-conditioning/ — dogfood test output
docs/                 — notes, decisions, iteration log
```

## Running it

1. Open `factory.html` in a browser
2. Enter your AI API key when prompted (stored in localStorage, never sent anywhere else)
3. Describe your app
4. Download or copy the generated HTML

## Roadmap

- **v0.1** — factory.html: prompt → generated PWA, download button ✅
- **v0.2** — hosted version with stable URLs per generated app
- **v0.3** — gallery of published apps, one-click remix
- **v1.0** — monetization: free tier (download only) + paid tier (hosted stable URL + updates)

## Stack

- The factory: vanilla HTML/CSS/JS, no framework
- Generated apps: vanilla HTML/CSS/JS, no framework, no CDN dependencies
- AI: Claude API (anthropic) or OpenAI API, user-supplied key for v0.1
