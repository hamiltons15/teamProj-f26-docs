# Verification Documentation: Ball Knowledge Bulletin

**Course:** CPS 490
**Team:** Team 21
**Deliverable:** D03
**Verification Date:** December 10, 2026

## 1. Overview and Environment

Verification evaluated the NFL regular season MVP against the Statement of Work and Engineering Requirements through automated tests, manual checks, database inspection, API requests, simulated failures, source inspection, and dependency auditing.

| Component | Configuration |
|---|---|
| Operating system | Ubuntu VM |
| Application | MongoDB, Express, React, Node.js, Socket.IO |
| Database environment | Docker Compose |
| Provider | ESPN Public NFL API |
| Branch | main |
| Verified commit | `689d21f276e7f979fa6bb6f67bdd4eba3b291ad9` |

Local, personal, and class code main branches were synchronized. The manually tested integration branch had no tracked file differences from final main. Manual results are tester reported; screenshots supplement those observations.

Pass means the available evidence supports the expected behavior. Partial means a limitation or evidence gap remains. Fail means observed behavior contradicts the expected result. Deferred denotes optional work. Not Verified means insufficient evidence.

## 2. Automated Verification

Procedure: start MongoDB with `docker compose up -d`, install dependencies with `npm ci`, run `npm test`, and build with `npm run build --workspace client`.

Expected: all tests pass and production assets compile. Actual: 96 tests passed, zero failed, skipped, or cancelled, in approximately 12.50 seconds. Vite transformed 55 modules and built successfully in 520 ms. Status: Pass.

| Test area | Passed |
|---|---:|
| Current user | 8 |
| Current week | 6 |
| ESPN | 5 |
| Favorite team | 9 |
| Login | 7 |
| Matchup synchronization | 1 |
| Messages | 10 |
| Password | 1 |
| Registration | 7 |
| Season | 2 |
| Socket.IO | 5 |
| Startup | 1 |
| Thread window | 11 |
| Token | 3 |
| User | 1 |
| Registration validation | 2 |
| Week rollover | 11 |
| Total | 96 |

## 3. Manual Functional Verification

| ID | Procedure | Expected | Actual | Status |
|---|---|---|---|---|
| MAN-01 | Open while logged out | Login displayed | Displayed | Pass |
| MAN-02 | Inspect registration | Input requirements displayed | Displayed | Pass |
| MAN-03 | Register valid account | Account created | Created | Pass |
| MAN-04 | Log in | Access granted | Granted | Pass |
| MAN-05 | Select favorite and refresh | Selection persists | Persisted | Pass |
| MAN-06 | Inspect dashboard | Favorite matchup first when present | Prioritized | Pass |
| MAN-07 | Change week and refresh | Week persists | Persisted | Pass |
| MAN-08 | Log out and back in | Current week restored | Restored | Pass |
| MAN-09 | Open same matchup in two accounts | Both can access | Both accessed | Pass |
| MAN-10 | Send from first account | Second receives without refresh | Received | Pass |
| MAN-11 | Reply from second account | First receives without refresh | Received | Pass |
| MAN-12 | Inspect messages | Usernames displayed | Displayed | Pass |
| MAN-13 | Inspect messages | Timestamps displayed | Displayed | Pass |
| MAN-14 | Inspect messages | Favorite team represented | Displayed | Pass |
| MAN-15 | Observe transmission | No duplicates | None observed | Pass |
| MAN-16 | Refresh and reopen discussion | Messages persist | Persisted | Pass |
| MAN-17 | Open different matchup | Messages isolated | Isolated | Pass |
| MAN-18 | Open previous week | Historical data accessible | Accessible | Pass |
| MAN-19 | Attempt closed discussion submission | Disabled | Disabled | Pass |
| MAN-20 | Open future week discussion | Submission disabled | Disabled | Pass |
| MAN-21 | Inspect matchup information | Logos, scores and information displayed | Displayed | Pass |
| MAN-22 | Navigate weeks | Corresponding data displayed | Displayed | Pass |
| MAN-23 | Inspect backgrounds and console | Expected presentation and no unexpected errors | Reported successful | Pass |

## 4. NFL Data Verification

Procedure: inspect MongoDB collections with read only queries and retrieve data from the running backend.

| ID | Check | Expected | Actual | Status |
|---|---|---|---|---|
| DATA-01 | NFL team count | 32 | 32 | Pass |
| DATA-02 | Distinct team identifiers | 32 | 32 | Pass |
| DATA-03 | League identifier | Consistent NFL value | nfl | Pass |
| DATA-04 | Regular season matchup count | 272 | 272 | Pass |
| DATA-05 | Weeks | 1 through 18 | 1 through 18 | Pass |
| DATA-06 | Duplicate matchup identifiers | 0 | 0 | Pass |
| DATA-07 | Invalid team references | 0 | 0 | Pass |
| DATA-08 | Invalid thread associations | 0 | 0 | Pass |
| DATA-09 | Sample team | Name and identifier | Present | Pass |
| DATA-10 | Sample matchup | Required fields | Present | Pass |
| DATA-11 | Teams missing required fields | 0 | 0 | Pass |
| DATA-12 | Matchups missing required fields | 0 | 0 | Pass |
| DATA-13 | Matchups outside regular season weeks | 0 | 0 | Pass |
| DATA-14 | Identical home and away teams | 0 | 0 | Pass |
| DATA-15 | Final matchups missing scores | 0 | 0 | Pass |
| DATA-16 | Scheduled matchups containing scores | 0 | 0 | Pass |
| DATA-17 | Missing or reversed thread windows | 0 | 0 | Pass |

Weekly matchup counts for weeks 1 through 18: 16, 16, 16, 16, 15, 14, 14, 14, 15, 14, 13, 16, 14, 15, 16, 16, 16, 16. Total: 272. Bye weeks account for varying counts. At inspection, 193 were final, 1 in progress, and 78 scheduled.

Stored data integrity does not prove every malformed provider record is discarded.

| ID | API procedure | Expected | Actual | Status |
|---|---|---|---|---|
| API-01 | GET /api/health | Connected | status ok, db connected | Pass |
| API-02 | GET /api/teams | 32 teams | 32 | Pass |
| API-03 | GET /api/matchups/current | Current season and week | 2026, 14 | Pass |
| API-04 | GET /api/matchups?season=2026&week=1 | 16 matchups | 16 | Pass |
| API-05 | Inspect returned matchup | Teams, scores, dates, identifiers and windows | Present | Pass |
| API-06 | GET /api/matchups?season=2026&week=18 | 16 matchups | 16 | Pass |
| API-07 | Submit noninteger week | HTTP 400 | HTTP 400 | Pass |
| API-08 | Omit query parameters | HTTP 400 | HTTP 400 | Pass |

## 5. Error Handling and Recovery

Procedure: stop MongoDB using `docker compose stop mongo` while the backend runs, request health and current week, then restart using `docker compose start mongo` and repeat.

| ID | Check | Expected | Actual | Status |
|---|---|---|---|---|
| ERR-01 | Stop MongoDB | Stopped | Stopped | Pass |
| ERR-02 | Health during outage | HTTP 200, disconnected | HTTP 200, disconnected | Pass |
| ERR-03 | Current week during outage | HTTP 503 | HTTP 503 | Pass |
| ERR-04 | Error response | Descriptive error | Database unavailable. | Pass |
| ERR-05 | Restart MongoDB | Running | Running | Pass |
| ERR-06 | Health after recovery | Connected | HTTP 200, connected | Pass |
| ERR-07 | Current week after recovery | Correct data | HTTP 200, 2026 week 14 | Pass |

Recovery required no backend restart. Automated tests also cover database unavailability for registration, login, current user and favorite team operations.

Provider procedure: in a separate Node.js process, mock fetch to return HTTP 503 and invoke the ESPN provider functions. Invoke toMatchup with a malformed record.

| ID | Check | Expected | Actual | Status |
|---|---|---|---|---|
| ERR-08 | Team request failure | Descriptive exception | ESPN teams request failed: 503 | Pass |
| ERR-09 | Matchup request failure | Descriptive exception | ESPN scoreboard request failed: 503 | Pass |
| ERR-10 | Calendar request failure | Descriptive exception | ESPN Week Calendar Request Failed: 503 | Pass |
| ERR-11 | Malformed matchup | Discard invalid record safely | Exception reading undefined property 0 | Fail |
| ERR-12 | Frontend notification during provider outage | User informed of unavailable current data | Not tested from provider through frontend | Not Verified |

Unknown team references are filtered before storage. Malformed records may interrupt transformation rather than being individually discarded.

## 6. Dependency and Security Verification

Automated tests cover password hashing, registration and login validation, JWT signature and claims, nonexistent users, Socket.IO authentication and expiration, message ownership association, unauthenticated access rejection, favorite team isolation, closed discussion restrictions, and message length validation. These are not comprehensive penetration tests.

Procedure: run `npm audit`, `npm audit --omit=dev`, `npm ls cross-spawn minimatch`, and `npm install-scripts ls`.

| Check | Actual |
|---|---|
| Full audit | 2 vulnerabilities: 1 critical, 1 low |
| Production audit | 0 reported vulnerabilities |
| cross-spawn 7.0.6 | Windows specific injection advisories |
| minimatch 11.0.9 | Low severity shared matcher cache vulnerability |
| bcrypt 6.0.0 | Installation script approval warning |

Both vulnerable packages originate from ESLint development dependencies. Windows specific conditions do not directly apply to the tested Ubuntu environment. Password hashing and authentication worked despite the bcrypt warning. No dependency updates were made to preserve the verified baseline.

## 7. Requirements Traceability

| Requirement | Deliverable | Evidence | Status |
|---|---|---|---|
| BK-FR-01 NFL data retrieval | D10 | ESPN tests, DATA-01 through DATA-10, API-02 through API-06 | Pass |
| BK-FR-02 NFL data storage | D10 | DATA-01 through DATA-10, API-02 through API-06, ERR-05 through ERR-07 | Pass |
| BK-FR-03 NFL data aggregation | D11 | ESPN tests, DATA-09 through DATA-17, API-05 | Pass |
| BK-FR-04 NFL data validation | D11 | DATA-11 through DATA-17, ERR-11, source inspection | Partial |
| BK-FR-05 Team data | D20 | DATA-01 through DATA-03, DATA-09, API-02 | Pass |
| BK-FR-06 Schedule data | D21 | DATA-04, DATA-05, API-03 through API-06, MAN-22 | Partial |
| BK-FR-07 Matchup data | D22 | DATA-06, DATA-07, DATA-10, DATA-12 through DATA-16, API-05 | Pass |
| BK-FR-08 Matchup pages | D30 | MAN-09, MAN-21, source inspection | Partial |
| BK-FR-09 Matchup threads | D31 | DATA-08, MAN-17, message tests | Pass |
| BK-FR-10 Thread limited persistence | D32 | DATA-17, MAN-18 through MAN-20, thread window and synchronization tests | Pass |
| BK-FR-11 Matchup messages | D33 | MAN-12 through MAN-16, message tests | Pass |
| BK-FR-12 Message priority | D34 | Optional; Q-04 unresolved | Deferred |
| BK-FR-13 User identification | D40 | MAN-01 through MAN-04, authentication tests | Pass |
| BK-FR-14 Favorite team | D41 | MAN-05, MAN-14, favorite team tests | Pass |
| BK-FR-15 Matchup accessibility | D42 | MAN-09, MAN-21, API-04 through API-06 | Pass |
| BK-FR-16 Thread participation | D43 | MAN-09 through MAN-11, MAN-15, Socket.IO and message tests | Pass |
| BK-FR-17 Personalized dashboard | D44 | MAN-05 through MAN-08, MAN-21, MAN-22, current week tests | Pass |
| BK-NFR-01 Message length | D33 | Message tests reject empty, whitespace only and oversized messages | Pass |
| BK-NFR-02 History paging | D33 | Message tests verify newest messages first and maximum 100 per page | Pass |

D11, D21 and D30 are partially verified; D34 is deferred. Other listed application deliverables have passing evidence. Retrieval and aggregation classifications rely on combined source inspection, stored data, API responses and transformation tests rather than a separately recorded live synchronization test.

## 8. Unresolved Issues

| ID | Issue | Recommended disposition |
|---|---|---|
| ISSUE-01 | Malformed ESPN records may interrupt synchronization | Improve validation and add malformed record integration tests |
| ISSUE-02 | Frontend notification of outdated provider data not verified | Verify outage behavior and add freshness notification if necessary |
| ISSUE-03 | Critical Windows specific cross-spawn development vulnerabilities | Update dependencies and repeat regression tests |
| ISSUE-04 | Low severity minimatch development vulnerability | Future dependency update |
| ISSUE-05 | bcrypt installation script warning | Review policy and test fresh deployment |
| ISSUE-06 | Individual team schedule can be derived from weekly data, but dedicated retrieval interface not identified | Clarify BK-FR-06 |
| ISSUE-07 | Matchup selection uses React state rather than direct identifier URL navigation | Clarify BK-FR-08 |
| ISSUE-08 | Optional message priority formula undefined | Defer until defined |

Q-01 describes daily synchronization without live scores, while the implementation additionally performs live score synchronization. Future requirements maintenance should address this difference. No comprehensive load testing, penetration testing, or live provider outage test was conducted. Results are specific to the tested Ubuntu environment.

## 9. Summary

All 96 automated tests and 23 reported manual checks passed. Production build, stored data inspection, API retrieval and database recovery passed. Provider failure verification revealed a malformed record limitation. Production dependency auditing reported zero vulnerabilities.

Of 19 requirements, 15 passed (13 functional and 2 nonfunctional), 3 mandatory functional requirements remain partial, and 1 optional requirement is deferred. These results support successful operation of core functionality but do not establish complete MVP compliance.

## 10. Supporting Evidence

The tables above summarize recorded terminal results and tester observations. Supporting terminal results are consolidated in [Terminal Verification Evidence](evidence/terminal-verification.txt). This file contains recorded observations and selected response excerpts rather than an original uninterrupted transcript. The following screenshots supplement manual verification. Static images do not independently establish message delivery without refresh or persistence across refresh; both procedures were performed and confirmed by the tester.

| Figure | Evidence | Tests |
|---|---|---|
| 1 | [Registration requirements](evidence/01-registration.png) | MAN-02 |
| 2 | [Registration input](evidence/02-registration-input.png) | MAN-03 |
| 3 | [Personalized dashboard](evidence/03-personalized-dashboard.png) | MAN-05, MAN-06, MAN-21 |
| 4 | [Matchup page](evidence/04-matchup-page.png) | MAN-09, MAN-21 |
| 5 | [Discussion messages](evidence/05-discussion-messages.png) | MAN-12 through MAN-14 |
| 6 | [Thread isolation](evidence/06-thread-isolation.png) | MAN-17 |
| 7 | [Closed historical discussion](evidence/07-closed-thread.png) | MAN-18, MAN-19 |
| 8 | [Future discussion](evidence/08-future-thread.png) | MAN-20 |
| 9 | [Real time messaging and persistence](evidence/09-realtime-messaging.png) | MAN-09 through MAN-11, MAN-16 |

## 11. References

- [Statement of Work](../SoW/StatementOfWork.md)
- [Engineering Requirements](../../requirements/requirements.md)
- [Ethics Reflection](../Ethics/ethics-reflection.md)
- Application source commit: `689d21f276e7f979fa6bb6f67bdd4eba3b291ad9`

## 12. Containerized Release Verification — December 11, 2026

This supplemental verification applies to code branch `dev/containerization-deployment`, implementation commit `1c23f00` (README-only follow-up `6161573`). Sections 1–11 retain the earlier main-branch baseline results.

Environment: Ubuntu VM, Node.js 24.22.0, npm 11.19.1, Docker 29.1.3, Compose 2.40.3, linux/amd64. The release uses a separate MongoDB 8 container and named volume, with the application available at http://127.0.0.1:8080.

| ID | Procedure | Expected | Actual | Status |
|---|---|---|---|---|
| REL-01 | Approve bcrypt 6.0.0 installation script and run strict npm installation | Installation succeeds | Passed | Pass |
| REL-02 | Run regression suite and production build | All tests and build succeed | 97 tests passed; build succeeded | Pass |
| REL-03 | Run production dependency audit | No reported vulnerabilities | 0 reported | Pass |
| REL-04 | Build and start release with Compose | Both services healthy | Both healthy; initial build 16.3 s | Pass |
| REL-05 | Run deploy/smoke.mjs | Six checks pass | 6/6 passed | Pass |
| REL-06 | Register, log in, select favorite team and open discussion | Core browser functions available | Two test accounts and three messages recorded; history visible after login | Pass |
| REL-07 | Restart application and repeat smoke tests | Healthy application and passing checks | 6/6 passed | Pass |
| REL-08 | Remove containers without deleting volume, recreate without build | Healthy services and retained records | 6/6 smoke checks passed; original records retained | Pass |
| REL-09 | Build Trial 2 with temporary heading change | Distinct image and passing checks | Build 2.6 s; distinct image; 6/6 passed | Pass |
| REL-10 | Restore source and redeploy Trial 1 without build | Original image and data retained | Original image ID matched; 6/6 passed; original records retained | Pass |
| REL-11 | Confirm authenticated browser message delivery without refresh in release | Messages arrive automatically | Not explicitly confirmed for containerized release | Not Verified |
| REL-12 | Verify public cloud deployment | Hosted application passes acceptance checks | Hosting not performed at time of this verification | Not Verified |

The six smoke checks verify frontend HTML (200), health (200), database readiness (200), unauthenticated current-user access (401), unknown API route (404), and Engine.IO polling handshake (200). The handshake does not independently verify authenticated messaging. The regression suite includes the added database readiness assertions. ISSUE-05 is addressed for this release by explicit bcrypt script approval and successful strict installation; the development dependency audit findings remain.

### Persistence and rollback evidence

| Collection | Before restart | After container recreation | After rollback |
|---|---:|---:|---:|
| Users | 2 | 2 | 2 |
| Messages | 3 | 3 | 3 |
| Teams | 32 | 32 | 32 |
| Matchups | 272 | 272 | 272 |

Read-only MongoDB queries confirmed that both original user ObjectIds, both favorite team references, and all three original message ObjectIds matched before and after recreation and rollback. The named volume `bkb-release_release-data` remained present.

- Trial 1 image ID: `sha256:74f1d19e14d900590e413b720cab2d347e25395db0e4fe6e8ca6dff586ab45a6`
- Trial 2 image ID: `sha256:d1fb822b5fd4b825a64bbed5dabb41c743d36451fbb6d9c59464882b2df62eca`

Trial 1 was restored with `up -d --no-build --wait` and its original image ID matched exactly. The temporary heading change was restored without committing it. Visual confirmation of the changed and restored headings was not recorded. Git whitespace validation passed and the working tree was clean.

These results establish local containerized operation, persistence of the inspected records, and image rollback. They do not establish public hosting, database backup recovery, comprehensive security testing, or complete MVP compliance. Existing requirements traceability classifications remain unchanged.
