# 2.0 Development Methodology

The Smart Campus app was built using Agile, following the Scrum framework. Scrum still goes through every phase of the software development life cycle (SDLC) such as planning, requirements analysis, design, implementation, testing, deployment and maintenance. Scrum runs through these phases repeatedly in short cycles called sprints, each covering a small part of the system. We used standard two-week sprints. Each sprint ends with a working, tested part of the app that stakeholders can try.

## 2.1 Scrum and the SDLC

In Scrum, each SDLC phase happens inside a sprint and covers only a small set of features at a time. The table maps each phase to the part of Scrum where it takes place.

| SDLC Phase | Where it happens in Scrum |
|---|---|
| Planning | The Product Owner builds the product backlog. At the start of each sprint, Sprint Planning sets a Sprint Goal and decides which backlog items the team will deliver in that sprint. |
| Requirement Analysis | The requirements in this report are written as user stories and grouped into seven epics, which make up the product backlog. Backlog refinement keeps it ordered and adds detail to stories before they enter a sprint. |
| Design | Each feature is designed in the sprint that builds it, so its design can use what earlier sprints have already delivered. |
| Implementation | Developers build the selected items during the sprint and report progress and blockers at the Daily Scrum. |
| Testing | Testing is part of each item's Definition of Done, so a feature is not counted as finished until its tests pass. |
| Deployment | Each sprint produces an increment that could be released. The team demonstrates it at the Sprint Review. |
| Maintenance and Evaluation | Bugs and stakeholder feedback go back into the product backlog. The Sprint Retrospective looks at how the team worked and what to change in the next sprint. |

## 2.2 Why Scrum suits the Smart Campus app

The app covers many separate modules: authentication, academic services, attendance, campus navigation, facility booking, payments, notifications, issue reporting, IoT monitoring and administration. These modules are grouped into seven epics of user stories, each of which can be delivered over one or two sprints. Users get a working version early, such as sign-in and the timetable, and more features are added each sprint, so the team does not have to wait until the end of the project to deliver anything.

The Product Owner orders the backlog using the MoSCoW priorities together with the dependencies between features. The early sprints build the base that every other feature needs, such as sign-in, user management and course and timetable data. Features that rely on external systems, such as fee payment through the gateway and the live building dashboard, are planned for later sprints so the team first delivers features that work with the university's own data. Could items come last, and if the deadline gets close they can be dropped while the app still has its core features.

Several parts of the system depend on things outside the team's control: the university's SSO, the external payment gateway, the IoT sensor network and existing campus systems such as the LMS. Problems are most likely to appear when the app is integrated with these systems. In Scrum, a problem with the payment gateway shows up in the sprint that builds payments, while it is still cheap to fix, and the team can adjust the backlog around it.

The app has four groups of users (students, lecturers, administrators and facility staff), and each uses it differently. Sprint Reviews let representatives of each group try real features every two weeks. NFR-07 requires a new user to finish core tasks without training. The only way to check that is to watch real users try the app, and the Sprint Reviews give the team a chance to do so every sprint.

Scrum is designed for small teams of roughly three to ten people, and our group of six fits that size. The Scrum roles are assigned as follows.

| Scrum role    | Responsibility                                                                                                                           |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Product Owner | Owns the product backlog, keeps it ordered by MoSCoW priority and speaks for the students, lecturers, administrators and facility staff. |
| Scrum Master  | Runs the scrum events, removes blockers such as waiting on access to campus systems, and makes sure the team follows the process.        |
| Developers    | Design, build and test the backlog items in each sprint, covering the mobile app, web app, backend and integrations.                     |

# 3.0 Requirement Specification

This section describes what the Smart Campus App must do and the standards it must meet. It starts with the scope and actors, then lists the functional and non-functional requirements, the user stories that make up the product backlog, and the class and use case diagrams.

## 3.1 Scope

The scope sets the boundary of the system, so the team and stakeholders agree on what the app will cover.

| Item   | Description                                                                                                                                                                                                                                                  |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| System | A mobile and web application that gives students, lecturers, administrators, and facility staff a single point of access to academic services, campus navigation, facility booking, attendance, payments, notifications and smart building monitoring (IoT). |

## 3.2 Actors

Actors are the people and external systems that interact with the app. Four are human users with different roles and permissions, and two are external systems that the app exchanges data with.

| Actor                | Type            |
|----------------------|-----------------|
| Student              | User            |
| Lecturer             | User            |
| Campus Administrator | User            |
| Facility Staff       | User            |
| Payment Gateway      | External System |
| IoT Sensor Network   | External System |

## 3.3 Functional Requirements

The functional requirements describe what the system must do. They are grouped by module, and each one has a MoSCoW priority (Must, Should or Could) that the Product Owner uses when ordering the backlog.

### Authentication & Profile

| ID    | Requirement                                                                                          | Priority |
|-------|------------------------------------------------------------------------------------------------------|----------|
| FR-01 | The system shall allow users to log in with university credentials via single sign on.               | Must     |
| FR-02 | The system shall support multi-factor authentication for administrator and staff accounts.           | Must     |
| FR-03 | The system shall allow users to view and update their profile and notification preferences.          | Should   |
| FR-04 | The system shall enforce role-based access control for Student, Lecturer, Admin, and Facility Staff. | Must     |

### Academic Services

| ID    | Requirement                                                                                             | Priority |
|-------|---------------------------------------------------------------------------------------------------------|----------|
| FR-05 | The system shall display a personalised timetable with room and lecturer details.                       | Must     |
| FR-06 | The system shall notify users of timetable changes, room changes, and class cancellations in real time. | Must     |
| FR-07 | The system shall allow students to view enrolled courses, grades, and exam schedules.                   | Must     |
| FR-08 | The system shall allow lecturers to post course materials and announcements to enrolled students.       | Should   |

### Attendance

| ID    | Requirement                                                                                                                                   | Priority |
|-------|-----------------------------------------------------------------------------------------------------------------------------------------------|----------|
| FR-09 | The system shall allow lecturers to start an attendance session that generates a time-limited QR code or an alphanumeric code for check in.   | Must     |
| FR-10 | The system shall allow students to check in by scanning the QR/alphanumeric code within the session window and within the classroom geofence. | Must     |
| FR-11 | The system shall allow lecturers to view, correct, and export attendance records.                                                             | Must     |
| FR-12 | The system shall alert students whose attendance falls below configured threshold.                                                            | Should   |

### Campus Navigation

| ID    | Requirement                                                                                                                | Priority |
|-------|----------------------------------------------------------------------------------------------------------------------------|----------|
| FR-13 | The system shall provide an interactive indoor/outdoor campus map with buildings, rooms, and points of interests labelled. | Must     |
| FR-14 | The system shall provide walking directions.                                                                               | Should   |
| FR-15 | The system shall show real-time campus shuttle bus locations and estimated arrival times.                                  | Should   |
| FR-16 | The system shall show real-time parking availability.                                                                      | Could    |

### Facility Booking

| ID    | Requirement                                                                                                                   | Priority |
|-------|-------------------------------------------------------------------------------------------------------------------------------|----------|
| FR-17 | The system shall allow users to search for available rooms, labs and sports facilities by date, time, capacity and equipment. | Must     |
| FR-18 | The system shall allow users to create, modify and cancel bookings and shall prevent double booking.                          | Must     |
| FR-19 | The system shall route bookings of restricted facilities to an administrator for approval.                                    | Should   |
| FR-20 | The system shall release a booking automatically if the user does not check in within a grace period.                         | Could    |

### Payments & Campus Services

| ID    | Requirement                                                                                                               | Priority |
|-------|---------------------------------------------------------------------------------------------------------------------------|----------|
| FR-21 | The system shall allow students to view invoices and pay tuition and other fees through an external payment gateway.    | Must     |
| FR-22 | The system shall provide a digital campus card (ID, library, access control, cafeteria) with a wallet balance and top-up. | Should   |
| FR-23 | The system shall issue digital receipts and maintain payment history.                                                     | Must     |

### Notifications and Communication

| ID    | Requirement                                                                                          | Priority |
|-------|------------------------------------------------------------------------------------------------------|----------|
| FR-24 | The system shall allow administrators to broadcast announcements to all users or targeted groups.    | Must     |
| FR-25 | The system shall deliver push, in-app and email notifications and let users opt in/out per category. | Must     |
| FR-26 | The system shall deliver emergency alerts with highest priority, bypassing quiet-hour settings.      | Must     |

### Issue Reporting and Facility Management

| ID    | Requirement                                                                                              | Priority |
|-------|----------------------------------------------------------------------------------------------------------|----------|
| FR-27 | The system shall allow users to report facility issues with description, location and photo.             | Must     |
| FR-28 | The system shall allow administrators to assign issues to facility staff and track status until closure. | Must     |
| FR-29 | The system shall notify the reporter when the issue status changes.                                      | Should   |

### Smart Campus/ IoT

| ID    | Requirement                                                                                                    | Priority |
|-------|----------------------------------------------------------------------------------------------------------------|----------|
| FR-30 | The system shall ingest data from IoT sensors (occupancy, temperature, energy, air quality).                   | Should   |
| FR-31 | The system shall provide a dashboard of energy usage and room occupancy for administrators and facility staff. | Should   |
| FR-32 | The system shall raise automatic alerts when sensor readings exceed configured thresholds.                     | Should   |

### Administration and Reporting

| ID    | Requirement                                                                                                        | Priority |
|-------|--------------------------------------------------------------------------------------------------------------------|----------|
| FR-33 | The system shall allow administrators to create, update, deactivate and import users in bulk.                      | Must     |
| FR-34 | The system shall allow administrators to manage courses, timetables, rooms and facility catalogue                  | Must     |
| FR-35 | The system shall generate reports (attendance, facility utilisation, payments, issues) and export them as PDF/CSV. | Should   |
| FR-36 | The system shall keep an audit log of administrative actions.                                                      | Must     |

## 3.4 Non-Functional Requirements

The non-functional requirements describe how well the system must work rather than what it does. They cover performance, availability, security, usability, compatibility, maintainability and data protection, and most have a measurable target so they can be tested.

### Performance

| ID     | Requirement                                                                                                                                                                                                                                                          |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-01 | 95% of user interactions (page load, search, booking) shall respond within 2 seconds, and QR attendance check-in within 3 seconds even at peak (a 300-student lecture hall), with the system supporting at least 20,000 registered users and 5,000 concurrent users. |
| NFR-02 | Push notifications shall be delivered within 10 seconds of the triggering event (emergency alerts within 5 seconds), and IoT data shall appear on dashboards with no more than 30 seconds of latency.                                                                |

### Availability and Reliability

| ID     | Requirement                                                                                                                      |
|--------|----------------------------------------------------------------------------------------------------------------------------------|
| NFR-03 | System availability shall be at least 99.5% monthly (99.9% for emergency alert functions), supported by automated daily backups. |
| NFR-04 | Core features (timetable, campus card, map) shall remain viewable offline using cached data.                                     |

### Security

| ID     | Requirement                                                                                                                                                                                           |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-05 | All data in transit shall be encrypted with TLS 1.2 or higher and sensitive data at rest with AES-256; authentication shall use OAuth 2.0/OpenID Connect, and passwords are never stored by the app.  |
| NFR-06 | The system shall resist OWASP Top 10 vulnerabilities and undergo penetration testing before each major release; IoT devices shall authenticate to the platform using unique credentials/certificates. |

### Usability and Accessibility

| ID     | Requirement                                                                                                                                                                                          |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-07 | A new user shall be able to complete core tasks (view timetable, book a room, check in) without training, and the UI shall conform to WCAG 2.1 AA, supporting screen readers and dynamic font sizes. |
| NFR-08 | The UI shall be responsive across phones, tablets and desktop browsers and support English and Bahasa Malaysia, with extensibility for further languages.                                            |

### Compatibility and Portability

| ID     | Requirement                                                                                                                                                                                                                                                                          |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-09 | The mobile app shall run on Android 10+ and iOS 15+ and the web app on the latest two versions of Chrome, Edge, Safari and Firefox; the system shall integrate with existing campus systems (student information system, LMS, library, access control) through documented REST APIs. |

### Scalability and Maintainability

| ID     | Requirement                                                                                                                                                                               |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-10 | The architecture shall be modular (microservices or modular monolith) and horizontally scalable in the cloud, with public APIs versioned and documented (OpenAPI).                        |
| NFR-11 | Automated test coverage shall be at least 80% for business logic, CI/CD shall enable zero-downtime deployment, and the system shall provide centralised logging, monitoring and alerting. |

### Data and Compliance

| ID     | Requirement                                                                                                                                                                                                                                                 |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NFR-12 | The system shall comply with applicable data-protection law (e.g., Malaysia PDPA) and the institution's privacy policy, collecting location data only with consent; payments shall be PCI-DSS compliant by delegating card handling to the payment gateway. |
| NFR-13 | Personal and academic records shall be retained according to institutional policy and deleted/anonymised on request where permitted; all administrative and data-access actions shall be logged and the logs retained for at least 12 months.               |

### Assumptions and Constraints

| ID    | Requirement                                                                       |
|-------|-----------------------------------------------------------------------------------|
| AC-01 | The university provides an identity provider (SSO) and student/staff master data. |
| AC-02 | Campus Wi-Fi/BLE beacons and IoT sensors are installed or procured separately.    |
| AC-03 | Payment processing is performed by a third-party licensed payment gateway.        |

## 3.5 User Stories

The requirements are also written as user stories in the form "As a \[role\], I want \[goal\], so that \[reason\]", and grouped into seven epics. Each story has acceptance criteria that decide when it counts as done. Some of the stories are based on real problems that students and staff face on campus, while others were written by the team from each stakeholder's point of view to cover the remaining requirements. The tables below show two stories from each epic.

### Epic 1: Access and Accounts

| User Story | Acceptance Criteria |
|---|---|
| As a student, I want to sign in with my university account, so that I do not need a separate password. | (1) Login is handled through university SSO.<br>(2) After login, users see only the features available to their role. |
| As an administrator, I want to create, deactivate and bulk-import users behind multi-factor authentication, so that onboarding each semester is fast and secure. | (1) Users can be imported in bulk from a CSV file, with an error report.<br>(2) Administrator login requires an MFA.<br>(3) Every administrative action is recorded in the audit log. |

### Epic 2: Academic Information and Communication

| User Story | Acceptance Criteria |
|---|---|
| As a student, I want my personal timetable with instant alerts about room changes or cancellations, so that I do not go to a class that is not taking place. | (1) The times table shows the course, room and lecturer.<br>(2) A change triggers a push alert within 10 seconds.<br>(3) The timetable remains viewable offline. |
| As an administrator, I want to broadcast announcements to all users or to a target group, and to send emergency alerts, so that the campus is informed immediately. | (1) Announcements can target all users, a faculty, a course or a role.<br>(2) Emergency alerts bypass quiet hours and arrive within 5 seconds. |

### Epic 3: Smart Attendance

| User Story | Acceptance Criteria |
|---|---|
| As a lecturer, I want to start attendance with one tap that displays a time-limited QR code, so that I save lecture time and prevent proxy sign-ins. | (1) The QR code expires when the session window closes.<br>(2) A live check-in count is displayed. |
| As a student, I want to check in by scanning the class QR code, so that my attendance is recorded immediately without a paper sign-in sheet. | (1) Check-in works only within the session window and the classroom geofence.<br>(2) Confirmation appears within 3 seconds, even when 300 students check in at once.<br>(3) Students whose attendance falls below the threshold receive a warning. |

### Epic 4: Campus Navigation and Facility Booking

| User Story | Acceptance Criteria |
|---|---|
| As a student, I want to search for a room and receive walking directions and live shuttle times, so that I reach class on time. | (1) Buildings, rooms and points of interest can be searched.<br>(2) Turn-by-turn directions include an accessible-route option.<br>(3) Live shuttle positions and arrival times are shown. |
| As a student, I want to find and book a free room by time, capacity and equipment, so that my group always has a place to meet. | (1) Rooms can be searched by date, time, capacity and equipment.<br>(2) Bookings can be created, changed or cancelled, and double bookings are prevented.<br>(3) A booking is released automatically if no one checks in within the grace period. |

### Epic 5: Payments and Digital Campus Card

| User Story | Acceptance Criteria |
|---|---|
| As a student, I want to view invoices and pay fees in the app, so that I do not have to queue at the finance office. | (1) Payment is handled by the external payment gateway (PCI-DSS).<br>(2) A digital receipt is issued and the payment history is retained. |
| As a student, I want my ID, library and cafeteria card on my phone with a wallet that I can top up, so that I no longer need to carry the physical card. | (1) The card works for identification, library, door access and the cafeteria.<br>(2) The wallet balance is shown, and top-ups go through the payment gateway.<br>(3) The card remains viewable offline. |

### Epic 6: Facility Maintenance

| User Story | Acceptance Criteria |
|---|---|
| As a student, I want to report a broken facility with a photo and its location, so that it is repaired quickly. | (1) Each report includes a description, a location and a photo.<br>(2) The reporter is notified whenever the status changes. |
| As an administrator, I want to assign reported issues to facility staff and track them until they are closed, so that no issue is overlooked. | (1) An issue can be assigned or reassigned.<br>(2) Issues follow the status flow Open, Assigned, In Progress, Resolved, Closed. |

### Epic 7: Smart Building and Campus Insights

| User Story | Acceptance Criteria |
|---|---|
| As a facility staff member, I want a live dashboard of energy use, temperature, air quality and room occupancy, so that I can reduce waste and keep rooms comfortable. | (1) IoT sensor data appears within 30 seconds.<br>(2) The data can be filtered by building, floor or room. |
| As a facility staff member, I want automatic alerts when a sensor exceeds its threshold, so that I can act before users are affected. | (1) A threshold can be set for each sensor type.<br>(2) Each alert includes the location. |

The full product backlog, including every story and the sprint it belongs to, is on the team's Trello board: [https://trello.com/b/qHtUYmz4/pse-assignment](https://trello.com/b/qHtUYmz4/pse-assignment)
