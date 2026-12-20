# 🎮 PlayRadar

> **The right game, at the right price, at the right time.**
>
> PlayRadar gathers what you need to know before buying a game: offers, editions, key facts and prices, with a simple flow to search, compare and keep your favourites.

**Web Project · Group 9 · Sup’Com** · **This app (Objective 3):** Next.js / React · **Interface language:** French

---

## At a glance

| | |
|---|---|
| 🎯 **Who is it for?** | Players who want to compare before buying and follow the games they care about. |
| 💡 **The problem** | A game's prices and information are scattered across several stores and pages. |
| 🧭 **PlayRadar's answer** | One place to explore the catalogue, examine a game page and keep a personal list. |
| 🧪 **Project status** | Working demonstrator. Some prices and histories are simulated; it is not yet a continuously connected comparator. |

## How the site is organised

```mermaid
flowchart LR
  H[Home] --> S[Search and filters]
  S --> G[Game page]
  G --> W[My list]
  H --> G
  W --> G
```

### 🏠 Home — `/`

An entry point to the catalogue: featured games, demo deals, upcoming releases and direct access to search.

### 🔎 Search — `/search`

The catalogue can be browsed with a text search and filters:

- platform;
- maximum price;
- deals;
- released or upcoming games;
- sort order.

Results open the matching game page. The URL keeps the criteria, so a filtered search can be shared or reopened.

### 🎮 Game page — `/games/<id>`

One page gathers what is known about the game: studio, publisher, platforms, rating, editions, offers per store and description. Games with history data also show a demo chart.

### ❤️ My list — `/wishlist`

The list lets you add or remove a game, set a target price, and pause or resume a local alert. Data is kept in the browser's storage: it does not follow the user to another device.

---

## 🔍 Try the site yourself

The Next.js application must be served by Node.js. **Do not open `app/page.js` or any application file directly in the browser**: the server handles the routes and the API.

1. Install **Node.js 20.9+** and npm.
2. From the repository's `objectif3-next/` folder, open a terminal and run:

   ```bash
   npm install
   npm run dev
   ```

3. Keep that terminal open. Open **http://localhost:3000** (or the address Next.js prints if the port is already in use).
4. Try this flow:

   **Home → search for “Red Dead Redemption 2” → open its page → add it to My list → set a target → switch EUR/DT.**

### What to look for

- 🔎 Search and filters update the results without reloading the whole application.
- 🎮 The game page details the offers, editions and game information.
- ❤️ Adding to the list shows in the header and survives navigation or a reload in the same browser.
- 💱 The **€ / DT** button changes how prices are displayed. The conversion rate is a fixed approximation for the mock-up.
- ⚠️ Alerts are not real notifications: no email is sent.

The server stops when the terminal is closed. To start the site again, run `npm run dev`. Internal links won't work while no server is running.

---

## ⚙️ How data flows

```mermaid
flowchart LR
  V[Visitor] --> UI[Next.js interface]
  UI --> API[Local demo API]
  API --> JSON[(data/games.json)]
  UI --> LS[(Browser local storage)]
```

| Item | Role |
|---|---|
| `app/` | Pages, shared components and Next.js API routes. |
| `lib/games.js` | Catalogue search and filtering. |
| `data/games.json` | 14-game fixture used by the application and the demo API. |
| `public/assets/` | Fonts, styles, covers and visuals reused from the prototype. |
| `app/api/games/route.js` | `GET /api/games`: filterable catalogue (`q`, `platform`, `genre`, `maxPrice`, `promos`, `sort`). |
| `app/api/games/[id]/route.js` | `GET /api/games/:id`: one game's details, or a 404 response if the id is unknown. |

The games come from a Steam snapshot taken on **7 November 2026**. Steam prices are labelled on the game page; other stores' prices and the histories are not live measurements. The list and settings are stored locally, with no user account and no remote database.

---

## ✅ Features available now

- Next.js interface with four navigable flows.
- Catalogue search, filters and sorting.
- Game pages with prices, editions and descriptive information.
- EUR/DT comparison with an indicative rate.
- Local wishlist, target price and local alert state.
- Demo API to list/search games or fetch one game page.
- Design prototype and Objective 2 presentation kept in the repository.

## 🛣️ Ideas for later — not implemented yet

These items extend the prototype's vision and the course scope. They are **not** features the current application already provides.

### Priority 1 · Prices that are really tracked

- Connect several official sources instead of using demo offers.
- Automate price checks and record real histories.
- Add a database to keep games, stores, offers and check dates.

### Priority 2 · Alerts that are useful day to day

- User accounts and a list synced across devices.
- Notifications actually sent when a price drops below the target.
- Currency and notification preferences tied to the account.

### Priority 3 · Complete the prototype's site map

- Dedicated pages for deals and the release calendar.
- A buying guide for Tunisia.
- Sign-in, profile and preferences.
- Game news and gradually richer game pages.

Future work must keep a clear distinction between **measured** prices, **estimated** data and **simulated** data.

> These were later delivered in the final application (Objective 4, at the repository root): live Steam prices in 9 regions, a real backend with persistent data, server-side lists and live price alerts. See the [main README](../README.md).

---

## 🧪 Local checks

From the `objectif3-next/` folder:

```bash
npm test
npm run build
```

To then serve the production version, after the build:

```bash
npm run start
```

The Steam data, screenshot and PDF tools live in `../tools/`. For the repository overview, go back to the [main README](../README.md).

## 📁 Related deliverables

- [Next.js application — Objective 3 archive](../livrables/previous-objectives/Groupe9_Projet_Web_Objectif3.zip)
- [PDF presentation — Objective 2](../livrables/previous-objectives/Groupe9_Projet_Web_Objectif2.pdf)
- [Animated presentation](../presentation/index.html)
- [HTML prototype](../prototype/index.html)
- [Phase 3 report and checklist](PHASE-3-REPORT.md)

---

*Student project. Game brands, covers and visuals remain the property of their owners. Demo data and prices are not a commercial offer.*
