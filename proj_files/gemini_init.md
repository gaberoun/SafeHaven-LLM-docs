# SafeHaven Developer Onboarding Guide

**SafeHaven** is a crowdsourced disaster management platform built with HTML, CSS, and JavaScript. The provided codebase includes a front-end interface (`index.html` and linked sub-pages/scripts) and a Node.js/Express backend (`server.js` / `package.json`) that serves static assets, proxies weather requests, and handles AI chatbot prompts.

---

## 1. Quick Start Environment Setup

### Prerequisites
Based on the provided `package.json` and backend source:
* **Node.js** (with ES module support, since `"type": "module"` is set in `package.json`) and **npm**.
* **Browser & external CDN/API access** for client-side libraries and third-party APIs:
  * Font Awesome (`6.0.0`), Leaflet (`1.9.4`), and Leaflet Control Geocoder loaded via CDN in the HTML head.
  * OpenStreetMap tile server (`https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`).
  * WeatherAPI (`https://api.weatherapi.com/v1/current.json`) and OpenAI API (`openai` SDK) for backend endpoints.

### Local Installation
1. Place the project files in your local workspace directory.
2. Install the declared dependencies from `package.json`:
   ```bash
   npm install
   ```
   *(Installed packages: `cors`, `dotenv`, `express`, `openai`.)*
3. Start the backend server:
   ```bash
   npm start
   ```
   This runs `node server.js` and logs `SafeHaven chatbot backend running on port <PORT>` (defaulting to `3000`).

### Environment Variables
Create a `.env` file in the project root (loaded via `dotenv.config()` in the backend):

| Variable | Required / Optional | Purpose |
| :--- | :--- | :--- |
| `PORT` | Optional (defaults to `3000`) | Port on which the Express HTTP server listens. |
| `OPENAI_API_KEY` | Optional (service degrades gracefully if omitted) | API key used to initialize the `OpenAI` client for `/chatbot`. |
| `WEATHER_API_KEY` | Optional (returns `503` if omitted) | API key passed to WeatherAPI for `/api/weather`. |

---

## 2. High-Level Architecture Overview

### Architecture Summary
* **Front-end Layer:** Static HTML pages and client-side JavaScript/CSS. The main view provides emergency actions (SOS modal and `tel:112` call link), navigation links to dedicated modules, copyable emergency contact numbers (India and Global tabs), a lazy-loaded Leaflet map centered on `[28.6129, 77.2295]` (India Gate, New Delhi, India), and a hook (`./8.AIAssistant/chatbot.js`) for the SafeBot assistant.
* **Back-end Layer:** A single Express application configured with `cors({ origin: '*' })`, `express.json()`, and static file serving from the `public` directory (`app.use(express.static('public'))`).

---

## 3. Key Entry Points for the Codebase

### Front-end Entry Point
* **Main HTML Document:** The provided HTML page acts as the primary front-end entry point, mounting `#sh-navbar-root` via `./components/navbar.js` (`data-sh-navbar`, `data-page-title="Safe Haven"`, `data-show-status="true"`), rendering action cards, emergency numbers, `#map-section`, and `#sos-modal`, and loading `./8.AIAssistant/chatbot.js`.
* **Referenced Front-end Modules & Routes (from HTML):**
  * `./components/navbar.css` and `./components/navbar.js`
  * `./8.AIAssistant/chatbot.js` (exposes/checks `window.openChatbot` via `openSafeBot()`)
  * Sub-pages: `./1.HomePage/full-map.html`, `./2.AlertsRisks/AlertsRisks.html`, `./3.DisasterCoordination/DisasterCoordination.html`, `./4.EvacuationSafety/EvacuationSafety.html`, `./5.Community/Community.html`, `./6.DisasterUpdates/DisasterUpdates.html`, `./7.GetEducated/GetEducated.html`, `./9.GetInvolved/Volunteer.html`, `./9.GetInvolved/Donate.html`

### Back-end Entry Point & Manifest
* **Express Server Script:** The backend entry point (`node server.js` in `package.json` `"scripts.start"`) sets up middleware, static serving from `public`, `GET /api/weather`, `POST /chatbot`, and `app.listen(PORT, ...)`. *(Note: `package.json` also lists `"main": "index.js"`, while `"scripts.start"` runs `node server.js`.)*
* **Package Manifest (`package.json`):** Defines ES module mode (`"type": "module"`), scripts, and runtime dependencies (`cors`, `dotenv`, `express`, `openai`).

---

## 4. Common Development Workflows

### Running Tests
* In the provided `package.json`, `"scripts.test"` is currently a placeholder that exits with code `1`:
  ```bash
  npm test
  # Runs: echo "Error: no test specified" && exit 1
  ```
* No automated test framework or test files are included in the provided files.

### Database Migrations
* No database client, ORM, schema, or migration scripts are present in the provided files.

### Local Debugging
* **Server Logs:** Start with `npm start` to inspect console output (`SafeHaven chatbot backend running on port <PORT>`, `OpenAI not configured, chatbot API will be unavailable`, and `Weather API Error:` / `Chatbot Error:` logs).
* **API Endpoint Checks:** Test `/api/weather` (e.g., `GET http://localhost:3000/api/weather?city=New%20Delhi`) and `/chatbot` (`POST http://localhost:3000/chatbot` with a JSON `{"conversation": [...]}` payload) to verify `503` (missing key), `400` (invalid `conversation`), `200`, and `500` responses.
* **Front-end Inspection:** Use browser DevTools to inspect tab switching (`.tab` / `.ec-list`), clipboard copy behavior (`navigator.clipboard.writeText` on `.copy-btn`), `#sos-modal` visibility, `IntersectionObserver` firing for `#map-section`, and `window.openChatbot` availability.

---

## 5. Things to Know Before Contributing

* **No Automated Tests Yet:** `npm test` fails intentionally until a test suite is added and wired into `package.json`.
* **Manifest vs. Start Script:** `package.json` has `"main": "index.js"` alongside `"scripts": { "start": "node server.js" }`; verify which server file is deployed in your environment before making entry-point changes.
* **Static Folder & Relative Paths:** The backend serves static files from `public` (`app.use(express.static('public'))`), whereas the front-end HTML uses relative paths (`./components/...`, `./2.AlertsRisks/...`, `./8.AIAssistant/chatbot.js`). Keep directory placement consistent when testing front-end and back-end together.
* **Graceful Degradation When Keys Are Missing:** The server still boots without `OPENAI_API_KEY` or `WEATHER_API_KEY`, returning `503` responses on `/chatbot` or `/api/weather` rather than crashing at startup.
* **Strict Chatbot Prompt Constraints:** The `/chatbot` `systemPrompt` enforces platform-scoped responses, short paragraphs (2–4 lines max), specific keyword handling (`"help"`, `"alerts"`, `"evacuation"`, `"donation"`), no medical/legal advice, and `max_tokens: 120` with `temperature: 0.3`. Preserve these constraints and existing variable/function names when working on the codebase.
