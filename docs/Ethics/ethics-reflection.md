# Ethics Reflection - Ball Knowledge Bulletin

---

## Ethics Reflection Overview:

- **(1)** - Introduction
- **(2)** - Cultural Impacts
- **(3)** - Economic Impacts
- **(4)** - Environmental Impacts
- **(5)** - Global Impacts
- **(6)** - Health Impacts
- **(7)** - Safety Impacts
- **(8)** - Welfare Impacts
- **(9)** - Social Impacts
- **(10)** - Concluding Reflection

---

### (1) - Introduction

The purpose of *Ball Knowledge Bulletin* is to provide NFL fans with a centralized platform where they can view schedules, scores, and results, personalize their experience based on their favorite team, and communicate with other registered users through matchup specific discussion threads.

Throughout the development of this application, our team has had to consider not only the functional requirements defined in our Statement of Work, but also the potential impacts that our application may have on its users, external service providers, and the communities that interact with it.

This reflection evaluates the cultural, economic, environmental, global, health, safety, welfare, and social impacts of *Ball Knowledge Bulletin*. It identifies the measures implemented within our MVP, the limitations of our current implementation, and additional considerations that should be addressed if the application is developed beyond the scope of this project.

---

### (2) - Cultural Impacts

Sports bring together individuals from different backgrounds, communities, and geographic locations. *Ball Knowledge Bulletin* provides users with an opportunity to interact with other NFL fans, regardless of their team affiliation. By allowing registered users to access matchup discussions regardless of their selected favorite team, our application encourages interaction between different fan communities.

However, sports rivalries can also lead to hostile interactions, offensive language, discrimination, and exclusion. Representing a user's favorite team alongside their username may encourage conversation, but it could also make users targets of negative behavior based on their team affiliation.

Our application associates messages with identifiable user accounts and separates discussions by matchup. These measures provide a degree of accountability and help maintain the intended context of each discussion. However, they do not prevent culturally insensitive or offensive messages from being submitted.

If the application were expanded beyond the MVP, we would need to consider establishing community guidelines, implementing message moderation, and providing users with the ability to report inappropriate behavior. These measures would help promote respectful communication between users with different backgrounds and perspectives.

---

### (3) - Economic Impacts

*Ball Knowledge Bulletin* provides users with a centralized location to access NFL information and participate in discussions, reducing the need to navigate between multiple platforms. Our use of the MERN technology stack and publicly accessible sports data endpoints has allowed us to develop the application without purchasing a commercial sports data subscription.

Despite this, operating the application on a larger scale would introduce costs associated with server hosting, database storage, network traffic, and application maintenance. Users would also require access to an internet connection and a compatible device, which may limit accessibility for some individuals.

Our application retrieves NFL data from publicly accessible but undocumented ESPN API endpoints. As identified in our API integration research, public accessibility does not establish permission to use or redistribute the retrieved data. ESPN may also modify its endpoints, restrict access, or discontinue their availability.

To reduce unnecessary requests to ESPN, our application stores retrieved sports data in MongoDB and makes that data available through our own backend. This reduces repeated requests from individual users and helps limit our dependency on continuous access to the external API.

Before making the application publicly or commercially available, we would need to review the applicable terms of use, determine whether additional permissions or licensing are necessary, and consider a documented or licensed alternative if appropriate.

---

### (4) - Environmental Impacts

Although *Ball Knowledge Bulletin* is a software application, its operation requires computing resources, network communication, and database storage. These resources consume energy, and their usage would increase as the number of users, stored messages, and application requests increases.

Our application retrieves and stores NFL team and matchup data upon server startup and once daily thereafter. During applicable game windows, the server checks for score updates at intervals of 10 seconds. External live score requests are limited to periods in which a qualifying matchup exists, rather than continuously requesting updated scores throughout the entire week.

The application also uses stored sports data, bulk database operations, and indexed message queries. Message history is retrieved in pages of no more than 100 messages, in accordance with BK-NFR-02, rather than retrieving an entire discussion each time a user accesses it.

These decisions help reduce unnecessary external requests, database operations, and data transfers. However, persistent messages and historical sports data may continue to accumulate over time. Our current implementation does not establish an automated data retention or cleanup policy.

If the application were expanded, we would need to evaluate server resource consumption, synchronization frequency, and database growth to determine whether further improvements are necessary. While our current implementation incorporates measures intended to improve resource efficiency, we have not measured its overall energy consumption or environmental impact.

---

### (5) - Global Impacts

As a web based application, *Ball Knowledge Bulletin* has the potential to connect NFL fans across different geographic locations. Users are not required to be physically located near their favorite team or attend sporting events to participate in discussions.

However, our MVP exclusively supports the NFL regular season and does not currently support other sporting leagues, postseason matchups, or multiple languages. These limitations reduce the application's usefulness to individuals who primarily follow other sports or do not understand English.

Time zone differences are another consideration when displaying scheduled matchups and determining discussion availability. Our application stores matchup dates as standardized timestamps and uses local date and time formatting when displaying relevant information. Discussion windows are calculated using Eastern Time, with consideration for daylight saving time, to maintain consistent opening and closing periods.

Our login and registration interfaces also incorporate basic accessibility measures, including associated form labels, alternative image text, registration instructions, and error notifications. However, we have not established comprehensive accessibility compliance or verified the application across all assistive technologies.

Future development could include additional language support, clearer communication of time zone information, accessibility testing, and support for additional sporting leagues. These improvements would help make the application available to a broader range of users.

---

### (6) - Health Impacts

*Ball Knowledge Bulletin* provides users with a recreational platform where they can follow their favorite NFL teams and interact with other individuals who share similar interests. These interactions may provide entertainment, encourage positive social engagement, and help users feel connected to a community.

However, real time score updates and group messaging may encourage excessive application usage. Users may feel obligated to continuously monitor scores or discussions, particularly during competitive matchups. Hostile interactions and negative comments may also contribute to stress or negatively affect a user's mental wellbeing.

Our application limits the period during which users can submit messages to each matchup thread. Discussion windows follow the defined NFL week rollover, and new messages cannot be submitted after a thread closes. This establishes a defined period for active participation rather than allowing every discussion to remain active indefinitely.

While these restrictions limit the availability of individual discussions, they do not prevent excessive application usage or exposure to harmful messages. Previously submitted messages also remain retrievable after a thread closes.

Future improvements could include giving users the ability to mute, block, and report other users. These measures would provide users with greater control over their interactions and help reduce exposure to negative behavior.

---

### (7) - Safety Impacts

Providing a platform for communication between registered users introduces risks associated with unauthorized access, harassment, spam, and inappropriate content. Our team is responsible for implementing measures that protect user accounts and restrict unauthorized application activity.

Passwords are hashed using bcrypt before being stored in MongoDB. Authentication is implemented using signed JSON Web Tokens (JWTs), which expire after eight hours. The backend verifies authentication tokens and performs server side validation when processing requests. Users can only update the favorite team preference associated with their own authenticated account.

Message retrieval and submission require authentication, and message ownership is determined by the authenticated user rather than a user identifier supplied in the message request. Messages must contain between 1 and 500 characters after leading and trailing whitespace is removed, as defined in BK-NFR-01. The backend also rejects attempts to submit messages outside the associated discussion window.

Our real time messaging implementation on the `proposal/matchup-messaging` branch additionally verifies Socket.IO authentication, disconnects expired sessions, and separates connections into matchup specific rooms. These measures are intended to prevent unauthorized participation and unintended message delivery between discussions.

However, authentication and input validation do not prevent users from submitting harmful or inappropriate content. Our application does not currently implement content moderation, user reporting, user blocking, or request rate limiting. The documented local deployment also uses HTTP rather than HTTPS.

Before a public deployment, additional security measures should be considered, including HTTPS, rate limiting, content moderation, and mechanisms for reporting abusive behavior. Our existing safeguards reduce certain risks but do not eliminate all potential security and safety concerns.

---

### (8) - Welfare Impacts

Protecting user privacy and maintaining responsible control over stored information are important considerations for *Ball Knowledge Bulletin*. Our application stores registered user accounts, favorite team preferences, and messages associated with individual matchup discussions.

To limit the amount of personal information collected, registration only requires a username and password. Users are not required to provide their legal name, email address, phone number, or geographic location. Passwords are stored as hashes, and password hashes are excluded from normal user queries and authentication responses.

Message retrieval includes the username and favorite team information associated with the message author rather than exposing their password or complete account information. This allows users to identify other participants without requiring additional personal information.

However, users may voluntarily disclose sensitive information through discussion threads. Because messages are persistent and remain retrievable after a thread closes, users may not fully understand how long their information remains available. Our current implementation does not provide users with the ability to delete their accounts or previously submitted messages, and no automated message retention policy has been established.

Authentication tokens are also stored in browser session storage, which introduces additional considerations regarding protection against malicious scripts and unauthorized access.

If the application were expanded beyond the MVP, we would need to establish a privacy policy, define appropriate data retention periods, and provide users with greater control over their stored information. These measures would help ensure that users understand how their information is collected, stored, and used.

---

### (9) - Social Impacts

One of the primary objectives of *Ball Knowledge Bulletin* is to provide NFL fans with a centralized platform for social interaction. Matchup specific discussions allow users to communicate with others who are following the same game, share their opinions, and participate in conversations related to their interests.

Our application maintains a separate discussion thread for each matchup, in accordance with BK-FR-09. Messages are associated with registered users and stored with timestamps, allowing participants to return to previous discussions and maintain the context of a conversation.

However, online group discussions may also be used to spread misinformation, target other users, or create hostile communities. While identifiable accounts provide some accountability, users can still register under usernames that do not represent their real world identities.

The application retrieves structured NFL information from an external sports data provider and stores that information separately from messages submitted by users. This provides users with access to game information without relying entirely on statements made by other participants. However, external data may be delayed, unavailable, or inaccurate, and the application does not verify the accuracy of statements made within discussion threads.

To promote positive social interaction, future development should consider community guidelines, user reporting, moderation, and clearer communication when sports data may be outdated. These improvements would help maintain the intended purpose of the application while reducing opportunities for misuse.

---

### (10) - Concluding Reflection

The development of *Ball Knowledge Bulletin* has required our team to consider the responsibilities associated with developing an application that stores user information, relies on external data, and facilitates communication between individuals.

Throughout the implementation of our MVP, we have incorporated measures intended to protect user accounts, limit unnecessary data collection, validate requests, maintain separate matchup discussions, and reduce unnecessary external data retrieval. These decisions address several of the ethical considerations associated with our application's intended functionality.

However, our current implementation does not address every potential ethical concern. Content moderation, user privacy controls, data retention, accessibility, secure public deployment, and external data usage permissions remain important considerations if the application is expanded beyond the scope of this project.

As developers, we recognize that meeting the functional requirements of an application does not eliminate our responsibility to consider its broader impacts. Continued development of *Ball Knowledge Bulletin* should account for the safety, privacy, accessibility, and wellbeing of its users, as well as the resources and external services required to maintain the application.

---
