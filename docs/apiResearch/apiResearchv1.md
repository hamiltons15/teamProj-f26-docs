# Ball Knowledge Bulletin - ESPN API Integration Plan

**Project:** Ball Knowledge Bulletin  
**Scope:** NFL only MVP  
**Status:** API research and terminal verification complete; application integration not started  
**Last Updated:** November 22, 2026

---

## 1. Purpose

Ball Knowledge Bulletin needs NFL team information, schedules, matchups, scores, and game identifiers to support favorite team selection, a personalized dashboard, matchup pages, and event specific discussion threads.

This document records the ESPN API endpoints identified during research, what our team verified using `curl`, and a proposed implementation approach for our MERN application.

**Important:** These are publicly accessible but unofficial and undocumented ESPN API endpoints. Our tests demonstrate that they responded on November 22, 2026. They do not establish ongoing availability, rate limits, licensing rights, or permission to redistribute ESPN data, logos, or news.

Before relying on the service for a public deployment, the team should review applicable ESPN terms and consider a documented or licensed alternative if needed.

## 2. Sources

**Primary Reference:**

[ESPN API Endpoints — GitHub Gist](https://gist.github.com/bhaidar/b2fdd34004250932a4a354a2cc15ddd4)

The GitHub Gist identifies several ESPN API endpoints, including:

- NFL scoreboard
- NFL news
- NFL teams
- Individual NFL team information

Additional endpoints for game summaries and team schedules were successfully tested using our Ubuntu VM.

**Base URL:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl`

All requests should use HTTPS.

## 3. ESPN API Endpoints

### 3.1 NFL Teams

**Endpoint:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams`

**Purpose:**

Retrieve information about NFL teams.

**Relevant Data:**

- ESPN team ID
- Team name
- Team abbreviation
- Team colors
- Team logos
- Active status

**Ball Knowledge Bulletin Usage:**

This endpoint will be used to populate the favorite team selection feature. When a user registers or selects their favorite team, Ball Knowledge Bulletin can display the available NFL teams and save the selected ESPN team ID.

**Verification:** Successfully returned all 32 NFL teams.

### 3.2 Individual NFL Team

**Endpoint:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/{teamId}`

**Example:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/23`

**Purpose:**

Retrieve information about a specific NFL team.

**Ball Knowledge Bulletin Usage:**

This endpoint may be useful when displaying additional information about a user's favorite team.

**Verification:** Listed in the GitHub Gist but not separately tested.

### 3.3 NFL Scoreboard

**Endpoint:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard`

**Purpose:**

Retrieve NFL games, matchups, schedules, and scores.

**Relevant Data:**

- Unique game ID
- Competing teams
- Scheduled game date
- Game status
- Game scores where available

**Ball Knowledge Bulletin Usage:**

This endpoint will support the dashboard and matchup listings.

Each game has a unique ESPN event ID that can also be used to associate a Ball Knowledge Bulletin discussion thread with the correct matchup.

**Verification:** Successfully returned 13 NFL games during testing, including games with Scheduled, In Progress, and Final statuses.

### 3.4 Individual Game Summary

**Endpoint:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/summary?event={gameId}`

**Example:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873076`

**Purpose:**

Retrieve detailed information about a specific NFL matchup.

**Relevant Data:**

- Home and away teams
- Game scores
- Game information
- Team and player statistics
- Scoring plays
- Other matchup details

**Ball Knowledge Bulletin Usage:**

This endpoint will support individual matchup pages.

When a user selects a matchup, Ball Knowledge Bulletin can retrieve information using its ESPN event ID and display the relevant game details alongside the matchup's discussion thread.

**Verification:** Successfully retrieved information for the Pittsburgh Steelers vs. Philadelphia Eagles game.

### 3.5 Individual Team Schedule

**Endpoint:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/{teamId}/schedule`

**Example:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/23/schedule`

**Purpose:**

Retrieve the schedule for an individual NFL team.

**Relevant Data:**

- Team name
- Game IDs
- Opponents
- Game dates

**Ball Knowledge Bulletin Usage:**

This endpoint will support the personalized dashboard.

After a user selects their favorite team, Ball Knowledge Bulletin can retrieve that team's schedule and display upcoming and previous matchups.

**Verification:** Successfully retrieved 17 Pittsburgh Steelers games for the 2026 NFL season.

### 3.6 NFL News

**Endpoint:**

`https://site.api.espn.com/apis/site/v2/sports/football/nfl/news`

**Purpose:**

Retrieve NFL news information.

**Ball Knowledge Bulletin Usage:**

This endpoint could support a future news section if the team decides to expand the application.

**Verification:** Listed in the GitHub Gist but not tested.

NFL news is not required for the currently agreed MVP.

## 4. How the ESPN API Supports Ball Knowledge Bulletin

| Ball Knowledge Bulletin Feature | ESPN Endpoint | Intended Functionality |
|---|---|---|
| Favorite Team Selection | `/teams` | Display NFL teams and save the selected team ID |
| Personalized Dashboard | `/teams/{teamId}/schedule` | Display the user's favorite team schedule |
| NFL Matchup Listings | `/scoreboard` | Display games, dates, statuses, and scores |
| Individual Matchup Pages | `/summary?event={gameId}` | Display information about a selected matchup |
| Matchup Discussion Threads | ESPN game IDs + Ball Knowledge Bulletin database | Associate each discussion thread with a specific NFL game |
| Optional NFL News | `/news` | Display NFL news if added later |

The ESPN API will provide sports information only.

Ball Knowledge Bulletin will be responsible for user accounts, authentication, favorite team preferences, discussion threads, and message storage.

## 5. Proposed MERN Integration Architecture

The application will use the MERN stack:

- **MongoDB:** Store users, favorite team selections, and matchup messages.
- **Express.js:** Provide backend API routes and communicate with ESPN.
- **React:** Display NFL information and provide the user interface.
- **Node.js:** Run the Express backend.

### Proposed Data Flow

```text
           ESPN NFL API
                |
                v
        Node.js / Express
 Ball Knowledge Bulletin Backend
                |
       +--------+--------+
       |                 |
       v                 v
   React Frontend     MongoDB
       |                 |
       |             User Accounts
       |             Favorite Teams
       |             Matchup Threads
       |             Chat Messages
       |
   Favorite Team Selection
   Personalized Dashboard
   Matchup Pages
   Group Messaging
```

The React frontend should communicate with the Ball Knowledge Bulletin Express backend rather than requesting ESPN data directly.

This allows the backend to control which ESPN endpoints are used, process the returned information, and handle unavailable or invalid responses.

## 6. Proposed Backend API Routes

The following routes are proposed for Ball Knowledge Bulletin. They have not been implemented.

| Ball Knowledge Bulletin Backend Route | ESPN Endpoint | Purpose |
|---|---|---|
| `GET /api/nfl/teams` | `/teams` | Retrieve NFL team information |
| `GET /api/nfl/games` | `/scoreboard` | Retrieve NFL matchups |
| `GET /api/nfl/games/:eventId` | `/summary?event={gameId}` | Retrieve individual matchup information |
| `GET /api/nfl/teams/:teamId/schedule` | `/teams/{teamId}/schedule` | Retrieve an individual team's schedule |

These route names can be adjusted when the team begins implementing the Express backend.

### Example Request Flow

When a user opens the NFL matchup page:

1. React sends a request to the Ball Knowledge Bulletin Express backend.
2. Express requests the relevant information from ESPN.
3. ESPN returns JSON data.
4. Express processes the response and returns the required information to React.
5. React displays the matchup information.

This approach separates the external sports API from the frontend.

## 7. MongoDB Data Relationships

Ball Knowledge Bulletin will use MongoDB to store application specific information.

### User Information

A user account will include a reference to the user's selected favorite NFL team.

The ESPN team ID can be used to identify the selected team when requesting schedules and other team information.

### Matchup Threads

Each NFL matchup will have a unique ESPN event ID.

Ball Knowledge Bulletin can associate a discussion thread with that ID.

For example:

**ESPN Event ID:** `401873076`  
**Matchup:** Pittsburgh Steelers at Philadelphia Eagles

Messages associated with this event ID should only appear in the discussion thread for that matchup.

### Chat Messages

Messages will be stored in MongoDB and associated with the appropriate matchup thread.

Relevant information includes:

- Message author
- Associated matchup or event ID
- Message content
- Message timestamp

Using ESPN event IDs prevents messages from different matchups from being mixed together.

The exact MongoDB schemas will be determined during implementation.

## 8. Proposed Implementation Plan

The following phases describe a suggested implementation sequence. They are not completed tasks or additional commitments by the team.

### Phase 1: Express Backend and ESPN Connection

1. Set up the Express backend in the Ball Knowledge Bulletin MERN repository.
2. Create a backend route to retrieve NFL teams from ESPN.
3. Extract the team information needed for favorite team selection.
4. Handle failed requests and unexpected API responses.
5. Test the route locally.

**Expected Result:**

The Ball Knowledge Bulletin backend successfully retrieves NFL team information and returns it in a format that React can use.

### Phase 2: NFL Schedule and Matchup Information

1. Create a backend route for the NFL scoreboard.
2. Retrieve game IDs, matchup names, dates, and statuses.
3. Create a route to retrieve an individual team's schedule.
4. Create a route to retrieve individual matchup details.
5. Extract home and away teams and their scores.
6. Test scheduled, in progress, and completed games.

**Expected Result:**

The backend can retrieve NFL schedules, scores, and individual matchup information using ESPN team and event IDs.

### Phase 3: React Frontend Integration

1. Display NFL teams for favorite team selection.
2. Connect the selection feature to the Ball Knowledge Bulletin user account system.
3. Display the selected team's schedule on the personalized dashboard.
4. Display NFL matchups and available scores.
5. Create individual matchup pages.
6. Handle loading, missing data, and API errors.

**Expected Result:**

A user can select a favorite NFL team, view personalized schedule information, and navigate to an individual matchup page.

### Phase 4: Matchup Specific Group Messaging

1. Associate each matchup discussion thread with its ESPN event ID.
2. Store messages in MongoDB.
3. Retrieve messages for the selected matchup.
4. Require appropriate authentication and authorization for messaging.
5. Implement real time message delivery if Socket.IO is used.
6. Verify that messages remain associated with the correct matchup.

**Expected Result:**

Users can participate in game specific discussion threads, and messages remain separated by matchup and persist after refreshing the application.

### Phase 5: Testing and Reliability

1. Verify that NFL team information loads correctly.
2. Verify that schedules and matchup information display correctly.
3. Test unavailable ESPN API responses.
4. Test missing or incomplete game information.
5. Verify that game IDs correctly associate matchups with their discussion threads.
6. Determine whether caching or periodic data refreshes are necessary.
7. Document the API dependency and application setup.

**Expected Result:**

Ball Knowledge Bulletin can retrieve and display the required NFL information while handling API errors without crashing the application.

## 9. API Verification Commands

The following commands were successfully used to investigate ESPN's response structures.

### Retrieve NFL Teams

```bash
curl -sL "https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams" | python3 -c "import json,sys; d=json.load(sys.stdin); teams=d['sports'][0]['leagues'][0]['teams']; [print(t['team']['id'], t['team']['displayName']) for t in teams]"
```

**Observed Result:** 32 NFL teams with their ESPN IDs.

### Retrieve NFL Matchups

```bash
curl -sL "https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard" | python3 -c "import json,sys; d=json.load(sys.stdin); [print(e['id'], '|', e['name'], '|', e['date'], '|', e['status']['type']['description']) for e in d['events']]"
```

**Observed Result:** 13 NFL games with IDs, matchups, dates, and statuses.

### Retrieve Individual Matchup Scores

```bash
curl -sL "https://site.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873076" | python3 -c "import json,sys; d=json.load(sys.stdin); teams=d['header']['competitions'][0]['competitors']; [print(t['team']['displayName'], '|', t['homeAway'], '| Score:', t.get('score', 'N/A')) for t in teams]"
```

**Observed Result:**

```text
Philadelphia Eagles | home | Score: 13
Pittsburgh Steelers | away | Score: 0
```

These scores were observed during testing and are not final results.

### Retrieve Individual Team Schedule

```bash
curl -sL "https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/23/schedule" | python3 -c "import json,sys; d=json.load(sys.stdin); print('Team:', d['team']['displayName']); print('Games:', len(d['events'])); [print(e['id'], '|', e['name'], '|', e['date']) for e in d['events']]"
```

**Observed Result:**

```text
Team: Pittsburgh Steelers
Games: 17
```

The response included game IDs, opponents, and scheduled dates.

These commands are development checks. Production code must handle unsuccessful responses and missing data.

## 10. Verification Summary

**Testing Date:** November 22, 2026

| Test | Result | Status |
|---|---|---|
| Retrieve NFL Teams | Returned 32 teams | Passed |
| Retrieve NFL Team IDs | Returned unique ESPN IDs | Passed |
| Retrieve NFL Scoreboard | Returned 13 games | Passed |
| Retrieve Matchup IDs | Returned unique event IDs | Passed |
| Retrieve Game Dates | Returned scheduled dates | Passed |
| Retrieve Game Statuses | Returned Scheduled, In Progress, and Final | Passed |
| Retrieve Home/Away Teams | Returned both teams | Passed |
| Retrieve Game Scores | Returned scores | Passed |
| Retrieve Individual Team Schedule | Returned 17 Steelers games | Passed |
| Retrieve Individual Team Information | Not separately tested | Pending |
| Retrieve NFL News | Not tested | Optional |
| Express Backend Integration | Not started | Pending |
| React Frontend Integration | Not started | Pending |
| MongoDB Messaging Integration | Not started | Pending |

These results confirm that the tested ESPN endpoints provide the core NFL information needed for Ball Knowledge Bulletin's MVP.

They do not establish long term API reliability or permission for public deployment.

## 11. Risks and Considerations

### Unofficial API

The ESPN endpoints are undocumented and may change or become unavailable without notice.

Ball Knowledge Bulletin should handle failed requests and unexpected response formats.

### External API Availability

The application depends on ESPN for current NFL information.

If ESPN is unavailable, Ball Knowledge Bulletin should display an appropriate error or fallback rather than crashing.

### Data Refresh

NFL scores and game statuses change during live games.

The team will need to determine an appropriate refresh strategy during implementation.

### ESPN API Rate Limits and Caching

**Testing Date:** November 22, 2026

The team inspected the HTTP response headers from the ESPN NFL Scoreboard and NFL Teams APIs to determine whether rate-limit information was provided.

**Endpoints Tested:**

- NFL Scoreboard: `https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard`
- NFL Teams: `https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams`

**Command Used:**

```bash
curl -sS -L -D - -o /dev/null \
"https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard"
```

The same command was used for the NFL Teams endpoint by replacing the URL.

**Results:**

| Endpoint | HTTP Status | Cache-Control | Rate-Limit Headers |
|---|---|---|---|
| NFL Scoreboard | 200 OK | `max-age=9` | Not present |
| NFL Teams | 200 OK | `max-age=160` | Not present |

**Conclusion:**

Both ESPN endpoints responded successfully but did not provide rate-limit information in their HTTP response headers. Therefore, the team cannot determine an official request limit from these tests.

The `Cache-Control` headers indicate freshness lifetimes of 9 seconds for the scoreboard and 160 seconds for the teams endpoint. These values are not API rate limits.

**Implementation Considerations:**

Ball Knowledge Bulletin should use backend caching to reduce unnecessary requests to ESPN. The application should handle unsuccessful API requests, including potential HTTP `429` responses, and avoid excessive repeated requests.

The team will determine appropriate refresh intervals during implementation and review applicable ESPN usage restrictions before deployment.

### Missing Information

Some games may not have scores or detailed statistics available.

The frontend should handle missing information without assuming every field exists.

### Data Usage

The team should review applicable ESPN terms and restrictions before using ESPN data or logos in a publicly deployed application.

## 12. Open Decisions

The team still needs to determine:

1. Whether ESPN's unofficial API is suitable for the intended deployment.
2. How frequently Ball Knowledge Bulletin should refresh NFL scores and schedules.
3. Whether ESPN responses should be cached or stored in MongoDB.
4. Which additional matchup statistics, if any, should be displayed.
5. The final Express route structure and MongoDB schemas.

These decisions can be addressed as implementation begins.

## 13. Conclusion

The ESPN API testing confirmed that the endpoints provide NFL teams, team IDs, schedules, matchups, game IDs, statuses, and scores.

This information supports Ball Knowledge Bulletin's planned favorite team selection, personalized dashboard, and individual matchup pages.

The unique ESPN event IDs can also be used to associate each matchup with its own Ball Knowledge Bulletin discussion thread.

The proposed implementation will use Express to retrieve ESPN data, React to display the information, and MongoDB to store Ball Knowledge Bulletin user information and persistent matchup messages.

The next development step will be integrating the verified ESPN endpoints into the Ball Knowledge Bulletin Express backend once the team begins implementing the MERN application.

---

**References**

1. ESPN API endpoint reference: https://gist.github.com/bhaidar/b2fdd34004250932a4a354a2cc15ddd4
2. ESPN NFL Teams API: https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams
3. ESPN NFL Scoreboard API: https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard
4. ESPN NFL Game Summary API: https://site.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873076
5. ESPN NFL Team Schedule API: https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/23/schedule
6. ESPN NFL News API: https://site.api.espn.com/apis/site/v2/sports/football/nfl/news
