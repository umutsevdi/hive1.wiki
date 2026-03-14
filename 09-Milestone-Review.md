# Milestone Review

**Project:** Hive1  
**Date:** 14 March 2026  

---

## 1. Summary of Project Status and Planned Changes

**Current status:** The codebase is structured as a monorepo for front-end (Yarn workspaces) and a separate backend service. Core capabilities are in place: authentication (register, login, token renewal), user management, forum (create, read, update), tags (search, get by id), and notifications/inbox (list, count, mark read). User management and notifications are implemented in the backend only and are not yet available on the frontend. Deployment is configured via Docker (front-end and back-end images) and EAS for mobile (with development profile).

**Planned changes for moving forward:**
- **Cross-functional involvement:** So far, work has been split by role (design, backend, frontend). Going forward, the team will rotate and share tasks so that each member gains experience in different parts of the project.
- **Shift from architecture to implementation:** The milestone was spent mainly on architectural decisions (the handshake process for example). From here on, the focus will be on implementation and delivering against those decisions.

---

## 2. Summary of Customer Feedback and Reflections

- **Handshake process:** The provider should also be able to pick a date in the handshake process. The handshake flow should use a better tone than "reject" for better UX.
- **Reviews:** Being able to add videos and photos in reviews is very important, it would increase the "community" feeling.
- **Events:** People should be able to add images and videos to events.

**Reflection:** This feedback shifts priorities in two directions:

- **UX:** Handshake wording (softer than "reject") and provider side date selection in the handshake process.
- **Media:** Better content in reviews (photos and videos) and in events (images and videos).

The plan should be updated to include provider date selection, terminology changes in the handshake flow, and media support (upload, storage, display) for both reviews and events.
---

## 3. List and Status of Deliverables

| Deliverable | Status | Notes |
|------------|--------|--------|
| Software Requirements Specification | Done | [04-SRS](https://github.com/umutsevdi/hive1/wiki/04-SRS) |
| Software Design (UML diagrams) | Done | [10-UML-Diagrams](https://github.com/umutsevdi/hive1/wiki/10-UML-Diagrams) |
| Scenarios and Mockups | Done | [11-UI-Scenario & Mockup Screens](https://github.com/umutsevdi/hive1/wiki/11-UI-Scenario-&-Mockup-Screens) |
| Project Plan, Communication Plan, Responsibility Assignment Matrix | Done | [Project Plan](https://github.com/umutsevdi/hive1/wiki/08-Milestone-1-Project-Plan), [Communication Plan](https://github.com/umutsevdi/hive1/wiki/05-Communication-Plan#methodology), [RACI Matrix](https://github.com/umutsevdi/hive1/wiki/05-Communication-Plan#raci-matrix) |
| Weekly reports and any additional meeting notes | Done | [Meeting notes](https://github.com/umutsevdi/hive1/wiki/05-Communication-Plan#meeting-notes) |
| Milestone Review | Done | [09-Milestone-Review](https://github.com/umutsevdi/hive1/wiki/09-Milestone-Review) |
| Individual Contributions | Done | [07-Individual-Contributions](https://github.com/umutsevdi/hive1/wiki/07-Individual-Contributions)  |
| Pre-release version of the software | Done | [customer-milestone-1](https://github.com/umutsevdi/hive1/releases/tag/customer-milestone-1) |

---

## 4. Evaluation of Deliverables and Impact on Project Plan (Reflection)

- **Deliverables achieved:** The planning and design-oriented deliverables were completed successfully, including the SRS, UML anddesign work, mockups, and project planning documents. These helped clarify the product direction and expectations for the milestone.
- **Gaps or delays:** We underestimated the implementation effort and focused too heavily on design and architectural decisions in the early phase. As a result, our initial plan was overly optimistic and the implementation phase became rushed and weaker than intended. Because of this time pressure, team members mostly focused on their own area of the project instead of collaborating broadly across the codebase.
- **Impact on plan:** This has shown us that our planning needs to better balance design and implementation. This is also reflected in our milestone targets for **9 March**:
  - **Dockerize and deploy the system:** fully completed.
  - **Basic user flow completion:** partially completed, around **60%**.
  - **Completion of initial requirements:** around **70%** completed.

  These results again highlight that we underestimated the implementation effort. If we continue in the same way, there is a risk of weak integration, uneven code ownership and slower progress in later milestones.
- **Adjustments:** Going forward, we will allocate more time to implementation earlier in the process, reduce overemphasis on upfront design, and encourage more cross-functional task sharing. Task distribution has been difficult because team members have different levels of development experience, which also made PR assignment and shared ownership harder. To address this, we plan to share knowledge more actively and structure work in a way that gives each member exposure to different parts of the project.

---

## 5. Evaluation of Tools and Processes for Team Project Management

| Area | Tools / Processes | Evaluation |
|------|-------------------|------------|
| **Version control** | Git (branching, pull requests) | Initially our PR controls were weak, we merged early PRs without checking in detail. We have since improved and now review PRs more thoroughly before merge. Branch discipline and the PR based workflow now support collaboration well. |
| **Codebase structure** | Yarn workspaces (web, mobile, shared); separate backend folder | Clear separation of concerns, shared code reduces duplication. |
| **Testing** | Frontend: test setup in place (`@hive1/shared` with `yarn test`); backend: unit tests with good coverage. | Frontend does not yet have proper unit tests, but the tooling and structure are in place. We plan to add tests as we focus on implementation. The backend has good unit test coverage. We will extend testing to web and mobile as features stabilise. |
| **Build & deploy** | Docker (web, backend), EAS (mobile) | Aligns with deployment-on-merge and multi-platform delivery. |
| **Collaboration** | GitHub (central repo, source code); GitHub Projects (sprint planning, issue tracking, task assignment, meeting notes in Project Status Updates panel); Excalidraw (collaborative brainstorming). | These tools worked well: GitHub as the single place for code and project management, and Excalidraw for visual collaboration and diagrams. |

---

## 6. Requirements Addressed in This Milestone

### Functional Requirements

| ID | Requirement | Priority | Status | Justification |
|----|-------------|----------|--------|---------------|
| **A. Community scope & roles** |
| FR-A1 | System owner can assign/revoke admin privileges | High | Not yet met | Admin role management not implemented. |
| FR-A2 | Visitors must create account and authenticate to participate | High | Partially met | Auth (register, login, renew) exists; participation gating may not be enforced everywhere. |
| **B. User registration, identity & account lifecycle** |
| FR-B1 | New users register with valid email and password | High | Fully met | Implemented via `/auth/register`; front-end uses shared auth client. |
| FR-B2 | Identity verification via email during sign-up | High | Not yet met | Email verification flow not in place. |
| FR-B3 | Users can deactivate their accounts | Low | Partially met | User delete/update exists in backend; deactivation semantics may differ. |
| **C. Profiles & user dashboard** |
| FR-C1 | Profile page: full name, photo, bio, interests (tags), location | High | Partially met | Profile and user data in backend; front-end profile page exists; full fields may vary. |
| FR-C2 | Users can edit profile (name, bio, location, tags) | High | Partially met | Backend supports user update; front-end editing may be partial. |
| FR-C3 | View other users’ profiles and reputation (ratings/badges) | Medium | Not yet met | User preview endpoint exists; reputation/badges not implemented. |
| FR-C4 | Display TimeBank balance on profile/dashboard | High | Not yet met | TimeBank and balance not implemented. |
| FR-C5 | User notification center with recent changes and actions | Medium | Partially met | Notifications/inbox API in backend (list, count, mark read); not yet on frontend. |
| **D. Offers / requests posting & management** |
| FR-D1 | Create posts as Offer or Request | High | Partially met | Service/post types in shared types and likely backend; full flow may be partial. |
| FR-D2 | Edit and delete only own Offers/Requests | High | Partially met | Depends on full CRUD for services; ownership checks required. |
| FR-D3 | Posts include title, description, type, location, participants, duration, availability, tags | High | Partially met | Data model in shared types; backend and UI may not cover all fields. |
| FR-D4 | Auto-archive expired Offers/Requests | Medium | Not yet met | Expiry/archiving logic not in place. |
| FR-D5 | Individual post pages with full details, participants, discussions | High | Partially met | Forum-style threads exist; service-specific post pages may be partial. |
| **E. Semantic tagging** |
| FR-E1 | At least one semantic tag when creating Offer/Request | High | Partially met | Tag search and by-id in backend; enforcement on create may be partial. |
| FR-E2 | Tags shown as filterable in search and Service Map | High | Partially met | Tags API exists; filterable search and map UI not fully there. |
| FR-E3 | Tag selection via external semantic source | Medium | Not yet met | External semantic source not integrated. |
| **F. Search, filter, sort & discovery** |
| FR-F1 | Home page displays active Offers/Requests | High | Partially met | Depends on listing endpoint and home UI. |
| FR-F2 | Search, filter, sort by tags, location, distance, type, date, text | High | Partially met | Backend tag search; full search/filter/sort not complete. |
| FR-F3 | Search results show title, image, type, location, tags | Medium | Partially met | Depends on FR-F2 and listing response shape. |
| **G. Interactive service map** |
| FR-G1 | Display Offers/Requests on interactive map by approximate location | High | Not yet met | Map and geolocation not implemented. |
| FR-G2 | Map supports clustering for readability | Medium | Not yet met | Depends on FR-G1. |
| **H. Participation requests, handshake & exchange lifecycle** |
| FR-H1 | Seekers can initiate handshakes with Provider for an Offer | High | Partially met | Architecture defined; implementation in progress. |
| FR-H2 | Providers can accept or decline participation requests | High | Partially met | Terminology/UX (e.g. “reject”) to be refined per customer feedback. |
| FR-H3 | Mutual accept creates confirmed handshake (Offer–Seeker link) | High | Partially met | Designed; implementation in progress. |
| FR-H4 | Negotiation mechanism (time-boxed deal proposal) | Medium | Not yet met | Not implemented. |
| **I. Messaging & notifications** |
| FR-I1 | Public threads under Offers/Requests and private DMs between matched users | High | Partially met | Forum (public threads) exists; private DMs not in place. |
| FR-I2 | Public Q&A per service; OP can answer | High | Partially met | Forum reply flow supports similar behavior; service-scoped Q&A may be partial. |
| FR-I3 | Private “negotiation chat” after handshake | High | Not yet met | Private messaging not implemented. |
| FR-I4 | Notifications for new messages | Medium | Partially met | Notification backend exists; not exposed on frontend; message triggers TBD. |
| FR-I5 | Users can report messages; admins can remove content | High | Not yet met | Reporting and admin moderation not implemented. |
| FR-I6–I8 | Notifications for thread replies, participation, completion | Medium | Partially met | Backend inbox; event-driven notifications and frontend not complete. |
| **J. TimeBank rules, balance & transactions** |
| FR-J1–J9 | TimeBank credit, transactions, reserve/freeze, completion transfer, history, limits, admin view | High/Medium/Low | Not yet met | TimeBank and transaction logic not implemented. |
| **K. Completion, ratings, reviews, reputation & badges** |
| FR-K1 | Mutual confirmation of completion after agreed date (triggers transfer) | High | Not yet met | Depends on TimeBank and handshake completion flow. |
| FR-K2 | Both parties can rate, review, leave comments after completion | High | Not yet met | Reviews and media (photos/videos) per customer feedback not in place. |
| FR-K3 | Review scale: Not Delivered / Delivered | High | Not yet met | Not implemented. |
| FR-K4–K6 | Public ratings on profiles; badges; filter by badge | Medium | Not yet met | Reputation and badges not implemented. |
| **L. Reporting, moderation & admin panel** |
| FR-L1–L5 | Report content, audit log, admin panel, warnings, suspend, remove content, acknowledge warnings | High/Medium | Not yet met | Moderation and admin panel not implemented. |
| **M. Community forum “The Commons”** |
| FR-M1 | Dedicated community forum for general discussion | High | Fully met | Forum (create, read, update, reply, close) in backend and used from front-end. |
| FR-M2 | Create threads (title, description, tags); comments and replies | Medium | Partially met | Forum threads and replies exist; tags on threads may be partial. |
| FR-M3 | Admins oversee forum; remove posts, close threads | High | Partially met | Close thread in backend; admin roles and remove-post not in place. |
| **N. Onboarding module** |
| FR-N1–N4 | Preference screen, perceived value, new-user visibility, trending services on first login | High/Medium | Not yet met | Onboarding flow not implemented. |
| **O. Recommendation module** |
| FR-O1–O5 | Personalized recommendations, badges/location/tags, semantic similarity, popular tags, geolocation | High/Medium | Not yet met | Recommendation logic and UI not implemented. |

---

## 7. Individual Contributions

| Team member | Contributions in this milestone |
|-------------|----------------------------------|
| Umut Sevdi | https://github.com/umutsevdi/hive1/wiki/07-Individual-Contributions#umut-can-sevdi |
| Eylül Erdinç | https://github.com/umutsevdi/hive1/wiki/07-Individual-Contributions#eyl%C3%BCl-erdin%C3%A7|
| Rumeysa Akgün Ileri | https://github.com/umutsevdi/hive1/wiki/07-Individual-Contributions#rumeysa-akg%C3%BCn-i%CC%87leri |
| Selman Es'ad Dogan | https://github.com/umutsevdi/hive1/wiki/07-Individual-Contributions#selman-esat-do%C4%9Fan |
