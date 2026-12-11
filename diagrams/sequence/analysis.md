# Diagrams and Analysis - Ball Knowledge Bulletin

**Version:** 2 (December 11, 2026)

**Application baseline:** `689d21f276e7f979fa6bb6f67bdd4eba3b291ad9`

**Requirements baseline:** `95d599c197673073c233a794c1cb569531a71ab5`

## (1) - Overview

This document supports D02 of the [Statement of Work](../../docs/SoW/StatementOfWork.md). The [version 2 sequence source](sequence-v2.puml) describes the integrated application against the [finalized engineering requirements](../../requirements/requirements-v2.md). The original [source](sequence.puml) and [rendered diagram](sequence.svg) remain unchanged. The version 2 rendered diagram is intended to be generated from the new PlantUML source as `sequence-v2.svg`.

The sequence diagram presents representative interactions, not a complete listing of every error path or a single mandatory chronological execution. Background synchronization and live score polling operate independently of user requests. The system boundary includes React, Express/Node.js, MongoDB, the sports synchronization service and Socket.IO. ESPN and users are external to that boundary. The separate backend participants represent logical responsibilities within the same server process, not separately deployed services.

## (2) - Sequence Analysis

### 1. Background Sports Data Synchronization

The server starts synchronization after establishing its database connection and HTTP listener. The synchronization service retrieves NFL teams and regular-season matchups from ESPN at startup and every 24 hours. It maps provider data into team and matchup fields, groups schedule information by season and week, resolves stored team references, and initializes discussion windows and threads. The calendar anchor is cached per season after successful retrieval. The schedule is represented by stored matchup records rather than a separate schedule collection.

Unknown team references are filtered before storage. However, malformed provider records can throw during mapping and interrupt processing. Provider failures are logged, and previously stored records remain available when the database is accessible. The diagram does not imply that every malformed record is safely discarded.

### 2. User Authentication

Registration and login are HTTP operations. The backend validates registration information, normalizes usernames, checks uniqueness, hashes passwords and verifies login credentials. Successful authentication returns a JWT and user information; password hashes are not returned. The frontend stores the token in sessionStorage and restores a session through GET /api/auth/me. Protected requests use a Bearer token and validate the authenticated user. Database and other server failures can also produce errors beyond the representative credential errors shown.

### 3. Dashboard and Favorite Team

The authenticated frontend retrieves teams and the selected week's matchups using separate endpoints. GET /api/matchups/current resolves the current regular-season week from stored schedule dates when a valid saved selection is unavailable. Week selection is retained for the current browser session and user. React prioritizes matchups involving the favorite team. PUT /api/users/team validates the token and team identifier and persists the preference for the authenticated account. A failed update does not replace the saved preference.

The sports retrieval endpoints themselves do not require authentication; the frontend gates dashboard navigation. This distinction preserves the unresolved public matchup page question Q-06. No GET /api/dashboard endpoint is implemented.

### 4. Live Score Updates

The synchronization service checks every ten seconds for a non-final matchup whose scheduled start is within the preceding five hours or following fifteen minutes. When a qualifying matchup exists, it refreshes that matchup's week. A changed record causes an SSE notification containing season and week. React reloads the selected week's stored matchups when the notification matches its selection and on stream connection or reconnection. It also updates an open matchup from refreshed data when available. The stream uses periodic heartbeats and removes disconnected clients.

SSE is distinct from Socket.IO: score notifications do not carry discussion messages, and the browser retrieves the updated score data through HTTP. The ten-second interval is not a guarantee of ESPN freshness. D03 did not separately verify live synchronization timing or frontend notification during provider failure.

### 5. Matchup Selection and Discussion

Selecting a matchup uses an object already loaded into React state. No dedicated GET /api/matchups/{id} route or identifier-based page URL is implemented. The client connects to Socket.IO using a JWT. The server checks token validity, expiration and user existence; joining requires a valid matchup and associated thread. Room changes are serialized and a socket leaves its previous matchup room before joining another. A successful join precedes HTTP history retrieval to reduce missed messages.

History requests require authentication and an available database. The client requests 50 messages per page; the backend caps pages at 100 and retrieves newest first. React merges by message ID and displays messages chronologically. On reconnect the client rejoins and retrieves pages until it reaches previously synchronized history or exhausts the available pages. Token expiration disconnects the socket. There is no participant arrival notification.

### 6. Message Submission and Distribution

The client submits a message using HTTP POST, not a Socket.IO send event. Express checks authentication, user existence, matchup/thread existence, the stored discussion window and the trimmed message length. Accepted messages contain 1–500 characters. MongoDB stores the message with its thread and user references and timestamp. The thread identifies its associated matchup. Only after persistence does the backend emit matchup:message to the matching Socket.IO room and return HTTP 201. A broadcast failure is logged without undoing persistence.

The sender merges the HTTP response and socket event by message ID to prevent duplicate display. Other clients in the same room receive the persisted message without refreshing. Different matchup rooms do not receive that broadcast. The backend remains responsible for enforcing submission rules even if a client bypasses its local checks.

### 7. Persistent History and Thread Lifecycle

Discussion windows are initialized from the ESPN Week 1 calendar anchor and Tuesday 3 AM Eastern rollover, accounting for daylight saving time. Routine synchronization preserves existing windows. Submission is allowed from the opening instant inclusive to the closing instant exclusive. Missing or invalid windows prevent submissions. Authenticated users can join and read history outside the submission window; reopening a matchup repeats the join and history sequence. Older pages use a message ID cursor.

The implemented fixed window does not extend for delayed games. Q-05 and A-03 remain subject to the approval distinctions recorded in D01, including the possibility that a delayed game extends beyond its discussion window.

## (3) - Requirements Traceability

The following table connects diagram sections to D01 and the existing D03 verification record. It does not report new test executions or change any acceptance classifications.

| Diagram section | D01 requirements | D03 evidence |
| --- | --- | --- |
| 1. Sports synchronization | BK-FR-01–07, BK-FR-09–10 | ESPN and synchronization tests; DATA-01–17; API-02–06; ERR-08–11 |
| 2. Authentication | BK-FR-13 | MAN-01–04; registration, login, token and current user tests |
| 3. Dashboard and preference | BK-FR-02, BK-FR-05–07, BK-FR-14, BK-FR-17 | API-02–08; MAN-05–08, MAN-14, MAN-21–22; favorite team and current week tests |
| 4. Live scores | BK-FR-01–03, BK-FR-07, BK-FR-17; Q-01 | ESPN tests and MAN-21; live timing not separately verified; ERR-12 Not Verified |
| 5. Matchup and discussion | BK-FR-08–09, BK-FR-11, BK-FR-15–16, BK-NFR-02 | MAN-09, MAN-12–17, MAN-21; message and Socket.IO tests |
| 6. Message submission | BK-FR-09–11, BK-FR-13–14, BK-FR-16, BK-NFR-01 | MAN-09–17, MAN-19–20; message, thread window and Socket.IO tests |
| 7. History and lifecycle | BK-FR-10–11, BK-NFR-02; Q-05, A-03 | DATA-17; MAN-16, MAN-18–20; message and rollover tests |
| Deferred | BK-FR-12; Q-04 | Optional priority formula undefined; D03 Deferred |

## (4) - Limitations and Design Decisions

- BK-FR-04 remains Partial because malformed records can interrupt synchronization (ERR-11).
- BK-FR-06 remains Partial because weekly schedule retrieval exists but a dedicated individual team schedule retrieval interface was not identified.
- BK-FR-08 remains Partial because matchup selection is state based rather than direct identifier-based URL navigation.
- BK-FR-12 remains Deferred; chronological display does not implement an approved priority formula.
- ERR-12 remains Not Verified. Stored data and backend error logging do not establish a user-facing stale data notification.
- The fixed discussion window may close before a delayed matchup ends; D03's existing Pass for BK-FR-10 is retained without claiming that this edge case was verified.
- Public ESPN endpoints are undocumented and availability and permitted use are not guaranteed. See the [ethics reflection](../../docs/Ethics/ethics-reflection.md).

The sequence diagram was revised to describe the actual application instead of introducing additional functionality. It replaces the proposed dashboard endpoint, dashboard-triggered ESPN refresh, backend favorite-team ordering, individual matchup retrieval route, socket-based message submission and participant notification with the implemented interactions. The original artifacts are retained for historical reference.

## (5) - Implementation References

All application paths below refer to the application baseline identified above.

| Responsibility | Source files |
| --- | --- |
| Server startup and routing | `server/src/index.js`, `server/src/server.js`, `server/src/app.js` |
| Authentication and preferences | `server/src/routes/auth.js`, `server/src/routes/users.js`, `server/src/middleware/auth.js` |
| ESPN integration and scheduling | `server/src/sports/espn.js`, `server/src/services/sportsSync.js`, `server/src/services/matchups.js`, `server/src/domain/LiveWindow.js` |
| Current week and thread windows | `server/src/domain/CurrentWeek.js`, `server/src/domain/Season.js`, `server/src/domain/WeekRollover.js`, `server/src/domain/ThreadWindow.js` |
| Sports retrieval and score events | `server/src/routes/teams.js`, `server/src/routes/matchups.js`, `server/src/realtime/scoreStream.js` |
| Discussion persistence and delivery | `server/src/routes/messages.js`, `server/src/services/messages.js`, `server/src/realtime/socket.js` |
| Frontend interactions | `client/src/App.jsx`, `client/src/components/MatchupPage.jsx` |

See [D03 Verification](../../docs/Verification/verification.md) and [terminal evidence](../../docs/Verification/evidence/terminal-verification.txt) for recorded results. D02 documents design and interaction flow; it does not replace D03 or certify full MVP compliance.
