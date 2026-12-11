# SafeHaven Developer Onboarding Guide

SafeHaven is an open source, crowdsourced disaster management platform. It helps people stay informed, prepared and connected during emergencies through SOS actions, alerts, evacuation guidance, community updates, volunteering and donations, plus an AI chatbot ("SafeBot").

---

## 1. Quick Start

### 1.1 Prerequisites

| Requirement | Notes |
|---|---|
| **Node.js** (v20 LTS or newer recommended) | Express 5 and the OpenAI SDK v6 target modern Node |
| Git | Any recent version | Cloning and branching |
| *(Optional)* OpenAI API key | Enables the chatbot. |
| *(Optional)* WeatherAPI key | Enables the weather proxy. |

### 1.2 Local installation

Obtain the project source folder by whatever means your team provides it (zip, internal share, etc.), then from the project root, where `package.json` lives:

```bash
npm install
```

Dependencies installed (from `package.json`):

- `express` ^5.2.1 (HTTP server)
- `cors` ^2.8.5 (cross-origin middleware)
- `dotenv` ^17.2.3 (loads `.env` into `process.env`)
- `openai` ^6.15.0 (chatbot completions)

### 1.3 Environment variables

Create a file named `.env` in the project root. `dotenv.config()` loads it at startup.

```env
# Optional: chatbot. Without it, POST /chatbot returns 503.
OPENAI_API_KEY=your-openai-key

# Optional: weather proxy. Without it, GET /api/weather returns 503.
WEATHER_API_KEY=your-weatherapi-key

# Optional: defaults to 3000
PORT=3000
```

| Variable | Used by | Behavior when missing |
|---|---|---|
| `OPENAI_API_KEY` | `POST /chatbot` | The OpenAI client is never created; the endpoint returns `503` with `Chatbot service is currently unavailable.` |
| `WEATHER_API_KEY` | `GET /api/weather` | Returns `503` with `Weather service is currently unavailable.` |
| `PORT` | `app.listen` | Falls back to `3000`. |

Keep `.env` out of version control, since it holds secrets.

### 1.4 Run it

```bash
npm start      # runs: node server.js
```

Expected console output:

```
SafeHaven chatbot backend running on port 3000
```
Then open `http://localhost:3000/`.

---

## 2. Architecture Overview

SafeHaven is a **static multi-page front-end** served by a **small Express backend** that exists mainly to keep API keys off the client.

```
┌──────────────────────────┐        ┌──────────────────────────┐
│  Browser (HTML/CSS/JS)   │        │  Node + Express server   │
│  - Page-per-feature      │ <────> │  - Serves static files   │
│  - Leaflet map           │  HTTP  │  - API routes │
│  - Chatbot widget        │        │  - CORS enabled          │
└───────────┬──────────────┘        └───────────┬──────────────┘
            │                                   │
            ▼                                   ▼
   Third-party services                     OpenAI API
   - OpenStreetMap tiles
   - Leaflet / Geocoder
```

### Technology stack

HTML, CSS and vanilla JavaScript on the front-end. Node.js with Express 5 on the back-end.

---

## 3. Key Entry Points

### Front-end

| File | Role |
|---|---|
| `index.html` | Home page: SOS section, six feature cards, Emergency Assistance card, Get Involved card, map. |
| `components/navbar.js` / `navbar.css` | Shared navbar, injected into `#sh-navbar-root`. Configured via `data-page-title="Safe Haven"` and `data-show-status="true"`. |
| `8.AIAssistant/chatbot.js` | SafeBot UI. `index.html`'s `openSafeBot()` expects it to define `window.openChatbot`. |

**Where things live inside `index.html`:**
- Styles: one large `<style>` block in `<head>`. The six cards are color-coded using `.grid-item:nth-child(n)` rules, so **card order matters** for styling.
- Scripts at the bottom: tab switching, copy buttons, SOS modal, SafeBot opener, map initialization.

### Back-end

| File | Role |
|---|---|
| `server.js` | The entire back-end: middleware, `GET /api/weather`, `POST /chatbot`, server start. |
| `package.json` | Scripts (`start`, `test`) and dependencies. |

---

## 4. Common Development Workflows

### 4.1 Running the app

```bash
npm start
```

There is no `dev`/watch script in `package.json`. Restart the process after editing `server.js`. Front-end edits only need a browser refresh, since files are served statically.

### 4.2 Running tests

The only test script is a placeholder:

```json
"test": "echo \"Error: no test specified\" && exit 1"
```

So `npm test` **intentionally fails** today. There is no test framework configured. 

### 4.3 Database migrations

**Not applicable.** The provided code has no database, ORM or migration tooling. All state is either in the browser or fetched live from the OpenAI and WeatherAPI services.

### 4.4 Local debugging

**Browser (front end)**
- Open DevTools. Check **Console** for JS errors and **Network** for failed CDN, tile, or script requests.
- Use **Elements** to confirm `.map-wrapper` gets the `visible` class.
- Temporarily scroll the map section out of view and back to retest the lazy-load observer.

**Server (back end)**
- Watch the terminal running `npm start`.
- Use `node --inspect server.js` and attach Chrome DevTools or your IDE debugger.
- Test API routes with `curl` or a REST client once you've found the routes in `server.js`.

---

## 5. Things to Know Before Contributing

- **The SOS flow is a UI mock.** The modal says "Your location has been sent to emergency services," but no request is made in the provided code. Treat any change here as safety-critical and raise it with maintainers.
- **CORS is open** (`origin: '*'`). Be deliberate before exposing the server publicly.
- **The system prompt lives in `server.js`.** Chatbot behavior is tuned there, not in the front-end.
- **Emergency numbers are hard-coded** in `index.html` (India list: 100, 102, 101, 1078, 011-24363260; Global list: 112, 911). Verify any numbers you add.
- **The default map location and weather city are fixed** (India Gate / New Delhi). Changing them affects defaults for all users.
- **Never commit `.env`** or paste API keys into front-end code. The proxy pattern in `server.js` exists to avoid that.
- **Unverified files:** `navbar.js`, `chatbot.js` and the feature pages weren't provided. Read them before changing anything that depends on them, and extend this guide as you learn.
