# SafeHaven Developer Onboarding Guide

SafeHaven is an open source, crowdsourced disaster management platform that helps individuals and communities stay informed, prepared, and connected during emergencies. This guide gets a new developer from zero to a running local copy and a first contribution.

> **Scope note.** This guide is based on two artifacts: the Home page HTML (the "Location Near You" map section) and `package.json`. Server code (`server.js`), `chatbot.js`, and `full-map.html` are referenced by those files but were **not** provided, so anything about them is marked *(inferred)* or *(verify)*. Please confirm those parts against the repository and correct this document. Nothing in this guide requires changing existing code, variable names, or logic.

---

## 1. Quick Start

### 1.1 Prerequisites

| Tool | Version | Why |
|---|---|---|
| Node.js | 20 LTS or newer *(recommended)* | Express 5 and the OpenAI SDK v6 target modern Node |
| npm | Bundled with Node | Installs dependencies |
| Git | Any recent version | Cloning and branching |
| Modern browser | Chrome, Firefox, Edge, Safari | Front-end testing |
| OpenAI API key | Optional until you work on the AI assistant | Powers the chatbot *(inferred from the `openai` dependency)* |

The front end also loads Leaflet and the Leaflet Geocoder from `unpkg.com` and map tiles from `tile.openstreetmap.org`, so you need internet access to see the map.

### 1.2 Local installation

```bash
# 1. Clone the repository (URL is listed in package.json under "repository")
git clone <repository-url>
cd SafeHaven

# 2. Install dependencies
npm install

# 3. Create your environment file (see 1.3)

# 4. Start the server
npm start        # runs: node server.js
```

Then open the URL printed in the terminal (commonly `http://localhost:3000` *(verify the port in `server.js`)*).

Notes about the project setup:

- `package.json` sets `"type": "module"`, so server files use ES module syntax (`import ... from`), not `require`.
- `"main"` says `index.js`, but the real start command is `node server.js`. Treat `server.js` as the server entry point.
- The page lives in a nested folder and uses relative paths such as `../../assets/1.HomePage/favicon.ico` and `../8.AIAssistant/chatbot.js`. If assets or the chatbot don't load, check how you're serving the page (see Troubleshooting).

### 1.3 Environment variables

The `dotenv` package is a dependency, so configuration is read from a `.env` file in the project root. Never commit it.

Likely variables *(inferred, verify against `server.js`)*:

```bash
# .env
OPENAI_API_KEY=your-key-here
PORT=3000
```

Make sure `.env` is listed in `.gitignore`. Ask a maintainer for any additional keys.

---

## 2. Architecture Overview

SafeHaven is a lightweight, multi-page web application:

```
┌──────────────────────────┐        ┌──────────────────────────┐
│  Browser (HTML/CSS/JS)   │        │  Node + Express server   │
│  - Page-per-feature      │ <────> │  - Serves static files   │
│  - Leaflet map           │  HTTP  │  - API routes (inferred) │
│  - Chatbot widget        │        │  - CORS enabled          │
└───────────┬──────────────┘        └───────────┬──────────────┘
            │                                   │
            ▼                                   ▼
   Third-party services                 OpenAI API (inferred)
   - OpenStreetMap tiles
   - Leaflet / Geocoder (unpkg CDN)
   - Nominatim-style geocoding (via the Geocoder control)
```

### Technology stack

| Layer | Technology |
|---|---|
| Front end | Plain HTML, CSS, vanilla JavaScript (no framework or build step) |
| Mapping | Leaflet 1.9.4, `leaflet-control-geocoder` |
| Back end | Node.js, Express 5, `cors`, `dotenv` |
| AI | `openai` SDK v6 *(used by the assistant, inferred)* |
| Database | None visible in the provided files |

### Folder conventions (observed from relative paths)

```
assets/
  1.HomePage/        favicons and home page images
<N>.<FeatureName>/   one numbered folder per feature
  8.AIAssistant/     contains chatbot.js, shared across pages
  ...                full-map.html and other pages (verify)
server.js            Express entry point (verify)
```

Pages are organized in numbered feature folders. Shared scripts like `chatbot.js` are included by relative path from each page.

---

## 3. Key Entry Points

### Front end

| File | Role |
|---|---|
| Home page HTML (`<title>SafeHaven \| Home</title>`) | Main landing page; contains the map section, its CSS in a `<style>` block, and its JS in an inline `<script>` |
| `full-map.html` | Full-featured map page (not provided, verify) |
| `../8.AIAssistant/chatbot.js` | Shared chatbot script loaded at the bottom of the page |

**Where things live inside `index.html`:**
- Styles: one large `<style>` block in `<head>`. The six cards are color-coded using `.grid-item:nth-child(n)` rules, so **card order matters** for styling.
- Scripts at the bottom: tab switching, copy buttons, SOS modal, SafeBot opener, map initialization.

### Back end

| File | Role |
|---|---|
| `server.js` | Start script target: Express app setup, CORS, static serving, API routes *(verify)* |
| `.env` | Local secrets and config |
| `package.json` | Scripts and dependencies |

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

`npm test` currently prints `Error: no test specified` and exits with an error. **There is no test suite yet.** Until one exists, verify changes manually:

- [ ] Page loads with no console errors
- [ ] Map appears after scrolling into view (lazy load)
- [ ] Search moves the map but not the home marker
- [ ] Home button recenters and reopens the popup
- [ ] "View Full Map" opens in a new tab
- [ ] Layout holds at mobile width (the CSS breakpoint is 768px)

Adding automated tests is a good future contribution. Coordinate with maintainers on the framework first.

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

### 4.5 Branching and contributions

```bash
git checkout -b feature/short-description
# make changes, test manually
git commit -m "Describe the change"
git push origin feature/short-description
```

Then open a pull request and follow any `CONTRIBUTING` guidance in the repo.

---

## 5. Things to Know Before Contributing

- **The SOS flow is a UI mock.** The modal says "Your location has been sent to emergency services," but no request is made in the provided code. Treat any change here as safety-critical and raise it with maintainers.
- **CORS is open** (`origin: '*'`). Be deliberate before exposing the server publicly.
- **The system prompt lives in `server.js`.** Chatbot behavior is tuned there, not in the front-end.
- **Emergency numbers are hard-coded** in `index.html` (India list: 100, 102, 101, 1078, 011-24363260; Global list: 112, 911). Verify any numbers you add.
- **The default map location and weather city are fixed** (India Gate / New Delhi). Changing them affects defaults for all users.
- **Never commit `.env`** or paste API keys into front-end code. The proxy pattern in `server.js` exists to avoid that.
- **Unverified files:** `navbar.js`, `chatbot.js` and the feature pages weren't provided. Read them before changing anything that depends on them, and extend this guide as you learn.


---

## Appendix: Quick Reference

- **Start:** `npm start`
- **Test:** none defined yet
- **Default map view:** fixed home coordinates and zoom constants in the home page script
- **External dependencies at runtime:** unpkg CDN, OpenStreetMap tiles, OpenAI API *(inferred)*
- **Golden rule:** keep secrets in `.env`, never in front-end code
