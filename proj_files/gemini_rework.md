# SafeHaven Developer Onboarding Guide

**SafeHaven** is a crowdsourced disaster management platform built with HTML, CSS, and JavaScript.

---

## 1. Quick Start Environment Setup

### Prerequisites
* **Node.js:** Required to run the ES-module backend server and install dependencies via `npm`.
* **Modern Web Browser:** Required for viewing the frontend and using browser APIs.
* **Network Access (for external integrations):** Required for CDN assets, OpenStreetMap tiles, Weather API, and the OpenAI API.

### Local Installation
1. Place the project files in your local workspace directory.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Ensure static frontend files are placed where the Express server expects them (`public/` directory in the server configuration, or served via a local static web server when opening the frontend HTML directly).
4. Start the backend server using the configured start script:
   ```bash
   npm start
   ```
   This runs `node server.js` and listens on `PORT` (default `3000`).

### Environment Variables
Create a `.env` file in the project root

| Variable | Required / Optional | Purpose |
| :--- | :--- | :--- |
| `PORT` | Optional (defaults to `3000`) | Port on which the Express HTTP server listens. |
| `OPENAI_API_KEY` | Optional (service degrades gracefully if omitted) | API key used to initialize the `OpenAI` client for `/chatbot`. |
| `WEATHER_API_KEY` | Optional (returns `503` if omitted) | API key passed to WeatherAPI for `/api/weather`. |

---

## 2. High-Level Architecture Overview

### Architecture Overview

SafeHaven uses a decoupled client-server architecture:
* **Frontend**: Multi-page static web application built with vanilla HTML, CSS, and JavaScript, relying on third-party CDNs for Leaflet maps and Font Awesome icons.
* **Backend**: Lightweight Node.js + Express REST API server (`server.js`) that serves static assets from the `public` directory and acts as a secure proxy for third-party AI and weather services.


## 3. Key Entry Points for the Codebase

### Front-End Entry Point
* **Home Page HTML (`index.html`):**
  * Loads `./components/navbar.css`, `./components/navbar.js` (`data-sh-navbar`, `data-page-title="Safe Haven"`, `data-show-status="true"`), Leaflet CSS/JS, and Leaflet Control Geocoder CSS/JS.
  * Defines the SOS section, critical and learning navigation cards, `EMERGENCY ASSISTANCE` sidebar card, `Help Others Stay Safe` card, `#map-section`, `#sos-modal`, inline `<script>` handlers (`sendSOS`, `closeSOS`, `openSafeBot`, `initMap`), and `./8.AIAssistant/chatbot.js`.

### Back-End Entry Point
* **Express Server (`server.js`):**
  * Started via `"start": "node server.js"` in `package.json` (note that `package.json` also lists `"main": "index.js"`, while the runtime script invokes `server.js`).
  * Initializes Express, `cors`, `express.json()`, `express.static('public')`, the `OpenAI` client, `GET /api/weather`, and `POST /chatbot`.

---

## 4. Common Development Workflows

### Running Tests
* `"scripts.test"` is currently a placeholder that exits with code `1`:
  ```bash
  npm test
  # Runs: echo "Error: no test specified" && exit 1
  ```
* No automated test framework or test files.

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
