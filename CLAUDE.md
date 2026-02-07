# CLAUDE.md - Philosophy Matcher

## Project Overview

AI-powered web app that matches users with philosopher book recommendations based on their interests, then enables interactive chat with philosophers via Claude AI. Deployed on Netlify with serverless functions.

## Architecture

```
index.html          -- Entire frontend SPA (HTML + CSS + JS in one file)
api/chat.js         -- Netlify serverless function proxying Anthropic Claude API
netlify.toml        -- Netlify build config
```

**Stack:** Vanilla HTML/CSS/JS frontend, Netlify Functions (Node.js) backend, Anthropic Claude API (`claude-sonnet-4-20250514`).

No frameworks, no build step, no package.json, no bundler.

## How It Works

1. User enters interests in search box
2. Frontend calls `/api/chat` with a prompt requesting JSON book recommendations
3. `api/chat.js` proxies the request to Anthropic's API (using `ANTHROPIC_API_KEY` env var)
4. Frontend parses JSON response and renders book cards with ratings, reviews, match %
5. User can click "Discuss" on a book to open a chat modal with the philosopher (conversation history maintained client-side in memory)

## Key Code Locations

- **CSS styles:** `index.html` lines 7-495
- **HTML structure:** `index.html` lines 497-551
- **JavaScript logic:** `index.html` lines 553-861
  - `search()` -- sends recommendation request
  - `displayResults()` -- renders book cards
  - `openDiscussion()` -- opens philosopher chat modal
  - `sendMessage()` -- handles chat messages
  - `escapeHtml()` -- XSS sanitization
- **API proxy:** `api/chat.js` -- CORS handling, API key injection, request forwarding

## Development

### Local Development

Open `index.html` directly in a browser. The API endpoint (`/api/chat`) requires Netlify's local dev server:

```sh
netlify dev
```

Requires `ANTHROPIC_API_KEY` set in Netlify dashboard or local `.env`.

### No Build/Test/Lint

There is no package.json, no test framework, no linter, and no build step. Changes to `index.html` or `api/chat.js` are deployed directly.

### Deployment

Push to `main` branch triggers Netlify deployment automatically.

## Code Conventions

- **Single-file frontend:** All HTML, CSS, and JS live in `index.html`
- **Naming:** camelCase for JS functions/variables, hyphenated CSS classes (`.search-input`, `.result-card`)
- **Async patterns:** async/await with Fetch API
- **State:** Global JS variables (`currentPhilosopher`, `currentBook`, `conversationHistory`)
- **DOM updates:** Direct `innerHTML` and `insertAdjacentHTML`
- **No modules/imports** -- everything is in global scope

## Environment Variables

| Variable | Where | Purpose |
|----------|-------|---------|
| `ANTHROPIC_API_KEY` | Netlify env | Required for Claude API access |

## API Details

- Endpoint: `POST /api/chat` (proxied to `https://api.anthropic.com/v1/messages`)
- Model: `claude-sonnet-4-20250514`
- Max tokens: 4000 (search), 1500 (chat)
- API version header: `2023-06-01`

## Known Issues / Notes

- `netlify.toml` references `functions` directory but actual functions are in `api/` (Netlify auto-detects `api/` directory)
- CORS is open to all origins (`*`)
- Conversation history is lost on page refresh (stored in JS memory only)
- No input validation beyond `trim()` on search queries
- JSON parsing of API responses has no error handling
