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

#### Assumptions

- **A-0..**

---

### (6) - Traceability

#### Functional Requirements

#### Non-functional Requirements

#### Boundary Statements