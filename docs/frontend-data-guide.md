# Frontend Data Guide - Ball Knowledge Bulletin

---

## Guide Overview:

- **(1)** - Purpose

- **(2)** - Local Setup

- **(3)** - Endpoints

- **(4)** - Terminology

- **(5)** - Worked Example

---

### (1) - Purpose

This guide outlines how to start up the *Ball Knowledge Bulletin* backend and access its NFL data, such that frontend development can proceed against real data. Everything described lives on the `proposal/espn-provider` branch of the code repository, pending team approval.

---

### (2) - Local Setup

From the root of the code repository:

```
git fetch
git switch proposal/espn-provider
npm install
Copy-Item .env.example .env
docker compose up -d
npm start
```

On startup, the server retrieves and stores every Team and Matchup for the current season; give it roughly 20 seconds. The client runs in a second terminal:

```
npm run dev --workspace client
```

A Vite proxy forwarding `/api` requests to `http://localhost:3001` must first be implemented in `client/vite.config.js`, such that the client can reach the backend, i.e. `fetch("/api/teams")`.

---

### (3) - Endpoints

- **`GET /api/teams`:** every Team, sorted by `name`.

- **`GET /api/matchups?season=<season>&week=<week>`:** every Matchup for said season and week, sorted by `startTime`. Both parameters are required integers; otherwise the request is rejected with a `400`.

---

### (4) - Terminology

- **`externalId`:** the unique identifier of a Team or Matchup, as given by ESPN.

- **`name`:** a Team's full name, e.g. `"Houston Texans"`.

- **`season`:** the year the season begins; January and February belong to the prior year's season.

- **`week`:** the regular season week, `1` through `18`. A week may contain fewer than 16 Matchups due to bye weeks.

- **`startTime`:** the Matchup's kickoff, in UTC.

- **`homeTeam` / `awayTeam`:** the two Teams of a Matchup, each as `{ externalId, name }`.

- **`homeScore` / `awayScore`:** the score of each Team; `null` until the Matchup begins.

- **`status`:** one of `"scheduled"`, `"in_progress"`, or `"final"`.

Stored data refreshes on startup and once daily thereafter, such that scores may be up to one day old.

---

### (5) - Worked Example

With the server running, visit `http://localhost:3001/api/matchups?season=2026&week=11`. The first Matchup returned:

```json
{
  "externalId": "401873066",
  "season": 2026,
  "week": 11,
  "startTime": "2026-11-20T01:15:00.000Z",
  "homeTeam": { "externalId": "34", "name": "Houston Texans" },
  "awayTeam": { "externalId": "11", "name": "Indianapolis Colts" },
  "homeScore": 26,
  "awayScore": 3,
  "status": "final"
}
```