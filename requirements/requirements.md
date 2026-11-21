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

<Dummy FR for ease of use>
#### BK-FR-0 - []

- **FR Statment:**

- **Traces to:**

- **Priority:**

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

#### Assumptions

- **A-01:** Only the NFL regular season is supported; postseason Matchups are excluded.

---

### (6) - Traceability

#### Functional Requirements

#### Non-functional Requirements

#### Boundary Statements