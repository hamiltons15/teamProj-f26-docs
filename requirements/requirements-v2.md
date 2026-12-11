# Engineering Requirements - Ball Knowledge Bulletin

**Version:** 2 (finalization candidate, December 10, 2026)  
**Predecessor:** [Original engineering requirements](requirements.md)  
**Implementation baseline:** `689d21f276e7f979fa6bb6f67bdd4eba3b291ad9`  
**Sources:** [Statement of Work](../docs/SoW/StatementOfWork.md), [D03 Verification](../docs/Verification/verification.md), [Terminal evidence](../docs/Verification/evidence/terminal-verification.txt), [Ethics Reflection](../docs/Ethics/ethics-reflection.md).

This version preserves the original requirement statements, identifiers, deliverable mappings and priorities. It completes the missing engineering sections and records implementation and verification limitations without approving scope changes. The original file remains unchanged. The Statement of Work names `requirements.md` for D01; recognition of this version as the submitted artifact requires confirmation.

---

## Requirements Overview:

- **(1)** - System Context

- **(2)** - Functional Requirements

- **(3)** - Non-functional Requirements

- **(4)** - Acceptance Criteria

- **(5)** - Assumptions and unresolved questions

- **(6)** - Traceability

---

### (1) - System Context

#### System Boundary:

*Ball Knowledge Bulletin* includes the React web interface, Express and Node.js backend, MongoDB persistence, sports data synchronization, authentication, favorite team preferences, NFL dashboard, matchup pages and matchup specific discussion threads. Socket.IO distributes discussion messages, while Server-Sent Events notify the frontend of score updates. The application retrieves sports information from ESPN and stores the information required by its users. MongoDB is an internal persistence component of this system boundary.

#### Boundary Exclusions:

- **B-01:** Sporting leagues other than the NFL and postseason matchups are excluded from the MVP.
- **B-02:** Private or direct messaging and user created rooms unrelated to an NFL matchup are excluded.
- **B-03:** Sports betting, gambling and predictions involving financial transactions are excluded.
- **B-04:** Video streaming or broadcasting of sporting events is excluded.
- **B-05:** A dedicated mobile application separate from the web application is excluded.
- **B-06:** Advanced message priority, message deletion and additional dashboard customization are optional enhancements, not required MVP functionality.

#### Major Actors:

- Registered users: select favorite teams, view sporting information and participate in matchup discussions.
- Unauthenticated visitors: register or log in; public sports data API access is described in Q-06.
- System administrators: operate and maintain the application and its infrastructure. This stakeholder role does not imply an implemented administrator interface.
- ESPN: supplies external NFL team, schedule and score information.

#### External Systems:

- **ESPN Public API:** The external sports data endpoint from which *Ball Knowledge Bulletin* retrieves NFL team, schedule, and score data (BK-FR-01). The API is publicly accessible, requires no authentication, and is undocumented by ESPN.

---

### (2) - Functional Requirements

The following functional requirements define and outline the observable behaviors that *Ball Knowledge Bulletin* shall perform and exhibit. Each requirement is sourced from, ordered by, and in agreement with the deliverables defined in Section **(4)** of the Statement of Work, i.e. D10–D44. In defining these functional requirements, each application deliverable is recognized and further fleshed-out by at least one functional requirement.

Each of the following functional requirements consists of the following:

- **FR Statement:** This is the explicit promise that the system will uphold, such that this promise can be evaluated as either satisfactory or non-satisfactory.

- **Traces to:** This is how the functional requirement will remain accountable through its traceability to its source-deliverable(s).

- **Priority:** This is how we will determine the implications of a satisfactory or non-satisfactory fulfillment of the FR Statement; this will happen in one of two ways:
  
  - **Minimum Viable Product (MVP):** in this case, requirements must be satisfied for the project to be accepted.
  
  - **Optional:** in this case, requirements may be deferred should they interfere with implementation of MVP-priority functional requirements, testing, or verification.

Where a requirement references an unresolved question (e.g. Q-05), Section **(5)** records the proposed resolution, implemented behavior and approval status. An implemented resolution does not by itself establish formal team approval.

#### BK-FR-01 - NFL Data Retrieval

- **FR Statement:** Ball Knowledge Bulletin shall retrieve data required to determine NFL team, schedule, and score data from an external sports data endpoint.

- **Traces to:** D10

- **Priority:** MVP

#### BK-FR-02 - NFL Data Storage

- **FR Statement:** Ball Knowledge Bulletin shall store retrieved NFL data such that it can be reused without retrieving it from the endpoint again.

- **Traces to:** D10

- **Priority:** MVP

#### BK-FR-03 - NFL Data Aggregation

- **FR Statement:** Ball Knowledge Bulletin shall aggregate retrieved NFL data into Team, Schedule, and Matchup data before it is stored.

- **Traces to:** D11

- **Priority:** MVP

#### BK-FR-04 - NFL Data Validation

- **FR Statement:** Ball Knowledge Bulletin shall validate its data aggregate such that any retrieved records missing data required for creating a Team, Schedule, or Matchup are discarded.

- **Traces to:** D11

- **Priority:** MVP

#### BK-FR-05 - Team Data

- **FR Statement:** Ball Knowledge Bulletin shall store each NFL Team with its name and unique identifier, allowing the Team to be retrieved at-will.

- **Traces to:** D20

- **Priority:** MVP

#### BK-FR-06 - Schedule Data

- **FR Statement:** Ball Knowledge Bulletin shall store the schedule of the NFL season such that the season contains the regular season organized by weeks where each week contains a set of Matchups, allowing the schedule of any individual Team to be retrieved at-will.

- **Traces to:** D21

- **Priority:** MVP

#### BK-FR-07 - Matchup Data

- **FR Statement:** Ball Knowledge Bulletin shall store each Matchup as a pair of two Teams within a given week of the NFL season, with its scheduled time, its score or result (once available), and a unique identifier, allowing the Matchup to be retrieved at-will.

- **Traces to:** D22

- **Priority:** MVP

#### BK-FR-08 - Matchup Pages

- **FR Statement:** Ball Knowledge Bulletin shall provide a unique page for each Matchup, reachable by its identifier, with information regarding the Matchup available to the user.

- **Traces to:** D30

- **Priority:** MVP

#### BK-FR-09 - Team Matchup Threads

- **FR Statement:** Ball Knowledge Bulletin shall provide exactly one thread on each Matchup page, such that messages sent in one Matchup's thread do not appear in another Matchup's thread.

- **Traces to:** D31

- **Priority:** MVP

#### BK-FR-10 - Matchup Thread Limited Persistence

- **FR Statement:** Ball Knowledge Bulletin shall open each Matchup Thread a defined period before its Matchup, keep it open during the Matchup, and close it a defined period after the Matchup ends, as defined in Q-05.

- **Traces to:** D32

- **Priority:** MVP

#### BK-FR-11 - Matchup Thread Messages

- **FR Statement:** On Ball Knowledge Bulletin, Team Matchup Thread Messages shall be stored uniquely with their associated user, timestamp, and Matchup; these Messages shall remain retrievable even after the user returns to the thread.

- **Traces to:** D33

- **Priority:** MVP

#### BK-FR-12 - Team Matchup Thread Message Priority

- **FR Statement:** Ball Knowledge Bulletin shall display Team Matchup Thread Messages in order of message priority, as defined in Q-04.

- **Traces to:** D34

- **Priority:** Optional

#### BK-FR-13 - User Identification

- **FR Statement:** Ball Knowledge Bulletin shall uniquely identify users such that they can register, login, and be identified for purposes of interacting with Team Matchup Threads; login attempts with invalid credentials shall be rejected.

- **Traces to:** D40

- **Priority:** MVP

#### BK-FR-14 - User Favorite Team Selection & Representation

- **FR Statement:** Ball Knowledge Bulletin shall enable users to select one of the stored Teams as their favorite, and represent that alongside their user identification.

- **Traces to:** D41

- **Priority:** MVP

#### BK-FR-15 - User Accessibility of Team Matchup Data on Team Matchup Page

- **FR Statement:** Ball Knowledge Bulletin shall make Team Matchup Data on the Team Matchup Page available to all registered users.

- **Traces to:** D42

- **Priority:** MVP

#### BK-FR-16 - User Matchup Thread Participation

- **FR Statement:** Ball Knowledge Bulletin shall make each open Team Matchup Thread available to all registered users such that each user can view, send, and receive messages, with new messages appearing without a page refresh.

- **Traces to:** D43

- **Priority:** MVP

#### BK-FR-17 - Personalized User Dashboard

- **FR Statement:** Ball Knowledge Bulletin shall display each registered user's dashboard with scores, results, and upcoming Matchups, prioritizing Matchups involving their favorite Team.

- **Traces to:** D44

- **Priority:** MVP

---

### (3) - Non-functional Requirements

#### BK-NFR-01 - Message Length

- **NFR Statement:** Ball Knowledge Bulletin shall reject Team Matchup Thread Messages that are empty or exceed 500 characters once leading and trailing whitespace is removed.

- **Traces to:** D33, BK-FR-11

- **Priority:** MVP

#### BK-NFR-02 - Message History Paging

- **NFR Statement:** Ball Knowledge Bulletin shall retrieve Team Matchup Thread Messages in pages of no more than 100 Messages, newest first, such that retrieving a page does not require retrieving the entire thread.

- **Traces to:** D33, BK-FR-11

- **Priority:** MVP

---

### (4) - Acceptance Criteria

The criteria below describe expected behavior, not observed results. Verification evidence and status are recorded separately in Section (6). Multiple checks within a criterion must all be satisfied for full acceptance. Q-04 remains undefined; its conditional criterion does not establish an approved priority formula.

| Acceptance Criterion ID | Requirement | Expected Result |
| --- | --- | --- |
| AC-FR-01-01 | BK-FR-01 | Retrieve NFL teams and regular-season matchup data from the external provider, including available scores and results. |
| AC-FR-02-01 | BK-FR-02 | After synchronization, retrieve stored teams and matchups from MongoDB without a new provider request for each user request. |
| AC-FR-03-01 | BK-FR-03 | Transform provider records into team identifiers and names, season/week schedule groupings and matchup participants, times, statuses and scores before storage. |
| AC-FR-04-01 | BK-FR-04 | Discard each record missing required team, schedule or matchup fields without interrupting processing of other valid records; do not store invalid team references. |
| AC-FR-05-01 | BK-FR-05 | Store and retrieve all 32 NFL teams with names and distinct identifiers. |
| AC-FR-06-01 | BK-FR-06 | Store all regular-season matchups organized by season and weeks 1–18; retrieve the schedule of any selected team at will, including all its scheduled games and no unrelated games. |
| AC-FR-07-01 | BK-FR-07 | Retrieve a stored matchup by its unique identity with two distinct teams, season/week, scheduled time and available score or result; scheduled games without scores must not present fabricated scores. |
| AC-FR-08-01 | BK-FR-08 | Navigate to a distinct matchup page using its identifier and display the correct participants, time and available score or result. |
| AC-FR-09-01 | BK-FR-09 | Provide exactly one thread per matchup; messages submitted to one thread must not appear in another. |
| AC-FR-10-01 | BK-FR-10 | Permit submissions at the defined opening instant and during the thread window; reject submissions before opening and at or after closing; retain readable history after closure. Apply the proposed Q-05 window pending approval. |
| AC-FR-11-01 | BK-FR-11 | Persist each accepted message with a unique identity, authenticated user, timestamp and associated matchup; retrieve it when the user returns. |
| AC-FR-12-01 | BK-FR-12 | Once a priority formula is approved under Q-04, submit messages with differing priorities and verify their display order against that formula. No concrete priority ordering can be accepted until the formula is defined. |
| AC-FR-13-01 | BK-FR-13 | Register a valid unique account, authenticate valid credentials, reject duplicate registration and invalid credentials, and reject invalid authentication for protected operations. |
| AC-FR-14-01 | BK-FR-14 | Allow an authenticated user to select a stored NFL team, retain the selection across refresh/login, and represent the favorite team alongside the user's identity; reject invalid team identifiers and prevent changes to another account. |
| AC-FR-15-01 | BK-FR-15 | Allow registered users with different favorite teams to access the same matchup and view its correct information. |
| AC-FR-16-01 | BK-FR-16 | Allow two authenticated users in an open matchup thread to view, send and receive messages without refreshing; reject unauthorized submissions and isolate broadcasts by matchup. |
| AC-FR-17-01 | BK-FR-17 | Display upcoming games, available scores and results on the authenticated dashboard; place matchups involving the selected favorite team ahead of unrelated matchups when present. |
| AC-NFR-01-01 | BK-NFR-01 | Reject empty and whitespace-only messages and messages exceeding 500 characters after trimming; accept otherwise valid messages of 1–500 characters in an open thread. |
| AC-NFR-02-01 | BK-NFR-02 | Retrieve at most 100 messages per page, newest first; retrieve older messages through a subsequent page without retrieving the entire thread. |

#### Statement of Work error handling

Section (3) of the Statement of Work additionally requires an appropriate user-facing message when current sporting information cannot be retrieved, rather than presenting unavailable or outdated information as current. This obligation is retained without assigning a new engineering requirement identifier. Acceptance requires simulating an external provider outage while stored data exists and confirming that the frontend identifies unavailable or outdated current information. D03 ERR-12 remains Not Verified.

---

### (5) - Assumptions and Unresolved Questions

#### Unresolved Questions

The following entries distinguish proposed resolutions from implementation at the verified commit. Implementation and merge history alone do not establish formal approval of a requirements change.

- **Q-01:** How long shall stored NFL data be considered current before it is retrieved again, and does this differ between team, schedule and score data?
  - **Updated proposed resolution:** Synchronize teams and the regular-season schedule at startup and every 24 hours; additionally refresh scores during applicable game windows.
  - **Implemented behavior:** `sportsSync.js` checks every 10 seconds for a non-final matchup scheduled no more than 15 minutes in the future or five hours in the past. If one exists, it synchronizes that matchup's season and week and notifies SSE subscribers when records change. Failures are logged. The interval is a polling schedule, not a guarantee of provider freshness or request completion within ten seconds.
  - **Status:** Implemented; revised resolution pending formal approval. D03 does not separately verify live synchronization timing or frontend outage notification (ERR-12).

- **Q-02:** What does it mean for data to be discarded when information is missing, and what shall be done as a result?
  - **Proposed resolution:** Discard records missing required information, including matchups referencing unknown stored teams; reconsider discarded records during subsequent synchronization.
  - **Implemented behavior:** `services/matchups.js` filters unknown team references. `sports/espn.js` maps provider records directly and malformed nested fields can throw, interrupting synchronization. ERR-11 failed.
  - **Status:** Partial; BK-FR-04 remains mandatory and unchanged. No waiver is established.

- **Q-03:** How should matchups handle Bye-Weeks?
  - **Proposed resolution:** No special handling is required. A team has no matchup during its bye week.
  - **Implemented behavior:** Weekly provider records are stored without creating artificial bye-week matchups. D03 records varying weekly counts and 272 regular-season games.
  - **Status:** Consistent with implementation and evidence; formal approval not established.

- **Q-04:** What should be the exact formula for message priority?
  - **Status:** Undefined and deferred under optional BK-FR-12. The frontend displays messages chronologically; history is retrieved newest first. Neither constitutes an approved priority formula.

- **Q-05:** How long before and after a Matchup shall its thread be open, and shall the thread follow the scheduled or actual game time if a game is delayed?
  - **Proposed resolution:** A thread opens at the rollover beginning its matchup week and closes at the following rollover; delayed games do not alter this window.
  - **Implemented behavior:** Windows are calculated from the ESPN Week 1 calendar anchor using `rolloverForWeek`, stored with matchups and preserved during routine synchronization. The opening instant is inclusive and the closing instant exclusive. Invalid or missing windows block submissions. Authenticated history retrieval and room membership remain available outside the submission window. A delayed game does not extend the stored window.
  - **Status:** Implemented and supported by D03 thread window tests, DATA-17 and MAN-18–20; formal approval not established. A game extending beyond the window could conflict with BK-FR-10's requirement to remain open during the matchup; the team should clarify that case.

- **Q-06:** Should we consider making the matchup pages (barring thread participation) available to non-registered users?
  - **Implemented behavior:** React requires an authenticated session for dashboard and matchup navigation. GET /api/teams, GET /api/matchups, GET /api/matchups/current and GET /api/matchups/stream do not enforce user authentication. Message history, submission and Socket.IO connections require authentication.
  - **Status:** Public frontend matchup pages remain unresolved; public sports data endpoints do not imply approval of a public frontend access policy.

#### Assumptions

- **A-01:** Only the NFL regular season is supported; postseason Matchups are excluded. The provider requests regular-season type 2 and synchronization iterates weeks 1–18.
- **A-02:** The ESPN Public API remains available and its response format remains unchanged for the duration of the project. This is a dependency assumption, not a guarantee; D03 records provider failure handling and an unverified frontend freshness notification.
- **A-03:** *(Proposed)* The NFL week rolls over every Tuesday at 3:00 AM Eastern Time. `WeekRollover.js` implements this using America/New_York and daylight saving offsets. The dashboard derives its current week from stored schedule dates and retains Week 18 after the season ends until a later season starts; unavailable schedule information can result in HTTP 503. Formal approval is not established.
- **A-04:** *(Proposed)* An NFL season is identified by the year in which it begins. `Season.js` returns the previous year in January and February and the current year from March onward, using the server's local calendar. The dashboard considers stored current and preceding seasons. Formal approval is not established.

---

### (6) - Traceability

The evidence identifiers and classifications below refer to [D03](../docs/Verification/verification.md), Sections 2–8, and its [terminal evidence](../docs/Verification/evidence/terminal-verification.txt). They are recorded results, not new test executions. Pass, Partial and Deferred retain the D03 meanings.

#### Functional Requirements

| Requirement | SoW Deliverable | Acceptance Criterion | D03 Evidence | D03 Status |
| --- | --- | --- | --- | --- |
| BK-FR-01 | D10 | AC-FR-01-01 | ESPN tests; DATA-01–10; API-02–06 | Pass |
| BK-FR-02 | D10 | AC-FR-02-01 | DATA-01–10; API-02–06; ERR-05–07; source inspection | Pass |
| BK-FR-03 | D11 | AC-FR-03-01 | ESPN tests; DATA-09–17; API-05 | Pass |
| BK-FR-04 | D11 | AC-FR-04-01 | DATA-11–17; ERR-11; source inspection | Partial |
| BK-FR-05 | D20 | AC-FR-05-01 | DATA-01–03; DATA-09; API-02 | Pass |
| BK-FR-06 | D21 | AC-FR-06-01 | DATA-04–05; API-03–06; MAN-22; ISSUE-06 | Partial |
| BK-FR-07 | D22 | AC-FR-07-01 | DATA-06–07; DATA-10; DATA-12–16; API-05 | Pass |
| BK-FR-08 | D30 | AC-FR-08-01 | MAN-09; MAN-21; ISSUE-07; source inspection | Partial |
| BK-FR-09 | D31 | AC-FR-09-01 | DATA-08; MAN-17; message tests | Pass |
| BK-FR-10 | D32 | AC-FR-10-01 | DATA-17; MAN-18–20; thread window and synchronization tests | Pass |
| BK-FR-11 | D33 | AC-FR-11-01 | MAN-12–16; message tests | Pass |
| BK-FR-12 | D34 | AC-FR-12-01 | ISSUE-08; Q-04 | Deferred |
| BK-FR-13 | D40 | AC-FR-13-01 | MAN-01–04; registration, login, current user, token and password tests | Pass |
| BK-FR-14 | D41 | AC-FR-14-01 | MAN-05; MAN-14; favorite team tests | Pass |
| BK-FR-15 | D42 | AC-FR-15-01 | MAN-09; MAN-21; API-04–06 | Pass |
| BK-FR-16 | D43 | AC-FR-16-01 | MAN-09–11; MAN-15; MAN-17; Socket.IO and message tests | Pass |
| BK-FR-17 | D44 | AC-FR-17-01 | MAN-05–08; MAN-21–22; current week tests | Pass |

#### Non-functional Requirements

| Requirement | SoW Deliverable / Requirement | Acceptance Criterion | D03 Evidence | D03 Status |
| --- | --- | --- | --- | --- |
| BK-NFR-01 | D33; BK-FR-11 | AC-NFR-01-01 | Message tests | Pass |
| BK-NFR-02 | D33; BK-FR-11 | AC-NFR-02-01 | Message tests; source inspection | Pass |

#### Boundary Statements

| Boundary | SoW Source | Related Requirements | Evidence / Limitation |
| --- | --- | --- | --- |
| B-01 NFL regular season only | Sections (3), (5); A-01 narrows season scope | BK-FR-01–08 | DATA-03–05, DATA-13; ESPN provider source |
| B-02 No private messaging or unrelated rooms | Section (3), Out of Scope | BK-FR-09–11, BK-FR-16 | MAN-17; message and Socket.IO tests; matchup-scoped routes. No exhaustive exclusion test recorded. |
| B-03 No gambling or financial predictions | Section (3), Out of Scope | Not applicable | Scope exclusion; no dedicated D03 test. |
| B-04 No video broadcasting | Section (3), Out of Scope | Not applicable | Scope exclusion; no dedicated D03 test. |
| B-05 Web application only | Section (3), Out of Scope | BK-FR-13–17 | MAN-01–23; frontend build. No dedicated mobile exclusion test. |
| B-06 Optional enhancements | Section (3), Optional Enhancements; D34 | BK-FR-12 | D03 Deferred; ISSUE-08. Other optional enhancements are not required acceptance criteria. |
| Authentication for discussion and preferences | Sections (3), (5), (7); D40, D43 | BK-FR-13–16 | Authentication, favorite team, message and Socket.IO tests; MAN-01–05, MAN-09–11. Public sports endpoints remain as described in Q-06. |
| External provider and database dependency | Sections (3), (5), (7); D10 | BK-FR-01–04 | ERR-01–12; malformed records and frontend freshness notification remain limitations. |

#### Verification Limitations and Decisions

D03 records 15 passing requirements, three partially satisfied mandatory requirements and one deferred optional requirement. All 96 automated tests and 23 reported manual checks passed, and the production build passed. These results do not establish full MVP compliance.

| Issue | Disposition |
| --- | --- |
| BK-FR-04 / ISSUE-01 | Preserve the requirement and Partial status. ERR-11 demonstrates a malformed record can interrupt processing. |
| BK-FR-06 / ISSUE-06 | Preserve the requirement and Partial status. Weekly data can be filtered by team, but a dedicated individual team schedule retrieval interface was not identified. The team must clarify the intended retrieval behavior. |
| BK-FR-08 / ISSUE-07 | Preserve the requirement and Partial status. React selects a matchup object using state; direct identifier-based URL navigation is not implemented. The team must clarify whether state-based navigation satisfies the requirement. |
| ERR-12 / ISSUE-02 | Frontend notification of outdated provider data remains Not Verified; backend exceptions and stored data availability do not establish user notification. |
| BK-FR-12 / ISSUE-08 | Optional and deferred; no approved priority formula. |
| Q-05 / BK-FR-10 | Retain the recorded D03 Pass for the implemented week window; formal approval and behavior for games extending beyond the rollover remain unresolved. |

No mandatory requirement has been waived or reduced. The proposed resolutions and assumptions in Section (5), any change to mandatory acceptance criteria, and the versioned D01 submission filename should be reviewed by the team. D03 remains the verification record for the baseline; this document does not replace or revise its recorded results.
