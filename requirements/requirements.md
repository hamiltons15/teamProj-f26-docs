# Engineering Requirements - Ball Knowledge Bulletin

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

...

#### Boundary Exclusions:

...

#### Major Actors:

...

#### External Systems:

...

---

### (2) - Functional Requirements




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

- **FR Statement:** Ball Knowledge Bulletin shall store pages for each matchup in a given week, with information regarding the matchup available to the user.

- **Traces to:** D30

- **Priority:** MVP

#### BK-FR-09 - Team Matchup Threads

- **FR Statement:** Ball Knowledge Bulletin shall store an interactive thread on each matchup page such that the user can send messages to other users, and receive messages from other users. 

- **Traces to:** D31

- **Priority:** MVP

#### BK-FR-10 - Matchup Thread Limited Persistence

- **FR Statement:** On Ball Knowledge Bulletin, Matchup Threads and Thread Messages shall persist only as long as the matchup is present.

- **Traces to:** D32

- **Priority:** Optional

#### BK-FR-11 - Matchup Thread Messages

- **FR Statement:** On Ball Knowledge Bulletin, Team Matchup Thread Messages shall be stored uniquely with their associate user timestamp as well as Matchup; these Messages shall remain retrievable even after the user returns to the thread.

- **Traces to:** D33

- **Priority:** MVP

#### BK-FR-12 - Team Matchup Thread Message Priority

- **FR Statement:** Ball Knowledge Bulletin shall display Team Matchup Thread Messages in order of message priority, where message with more 'credit/favor' appear towards the top of the Team Matchup Thread.

- **Traces to:** D34

- **Priority:** Optional

#### BK-FR-13 - User Identification

- **FR Satement:** Ball Knowledge Bulletin shall uniquely identify users such that they can login, register, and be identified for purposes of interacting with Team Matchup Threads.

- **Traces to:** D40

- **Priority:** MVP

#### BK-FR-14 - User Favorite Team Selection & Representation

- **FR Statement:** Ball Knowledge Bulletin shall enable the users to select one of the stored Teams as their favorite, and represent that along side with their user identification.

- **Traces to:** D41

- **Priority:** Optional

#### BK-FR-15 - User Accessibility of Team Matchup Data on Team Matchup Page

* **FR Statement:** Ball Knowledge Bulletin shall make Team Matchup Data on the Team Matchup Page available to all registered users.

* **Traces to:** D42

* **Priority:** MVP

#### BK-FR-16 - User Matchup Thread Participation

- **FR Statement:** Ball Knowledge shall make each Team Matchup Thread available to all registered users such that each user can view and participate in the thread.

- **Traces to:** D43

- **Priority:** MVP

#### BK-FR-17 - Personalized User Dashboard

- **FR Statement:** Ball Knowledge shall display each registered user's dashboard according to their personalization preferences.

- **Traces to:** D44

- **Priority:** Optional

---

### (3) - Non-functional Requirements

#### BK-NFR-0..

[Include Non-Functional Reqs Here]



---

### (4) - Acceptance Criteria

#### AC-0...

[Include Acceptance Criteria Here]

---

### (5) - Assumptions and Unresolved Questions

#### Unresolved Questions

- **Q-01:** How long shall stored NFL data be considered current before it is retrieved again (from the data source), and does this differ between team, schedule, and score data?

- **Q-02:** What does it mean for data to be discarded when information is missing, and what shall be done as a result?

- **Q-03:** How should matchups handle Bye-Weeks?

- **Q-04:** What should be the exact formula for message priority?

#### Assumptions

- **A-01:** Only the NFL regular season is supported; postseason Matchups are excluded.

---

### (6) - Traceability

#### Functional Requirements

#### Non-functional Requirements

#### Boundary Statements