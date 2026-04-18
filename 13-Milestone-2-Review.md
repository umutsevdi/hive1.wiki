# Milestone Review

**Project:** Hive1

**Date:** 18 April 2026

---

## Requirements

The following table lists all functional requirements and their status as of this milestone (see also individual contributions for details):

**A. Community Scope & Roles**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-A1 | System owner can assign/revoke admin privileges | High | Not started |
| FR-A2 | Visitors must authenticate to participate | High | Completed |

**B. User Registration, Identity & Account Lifecycle**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-B1 | Register with a valid email address and password | High | Completed |
| FR-B2 | Identity verification via email during sign-up | High | Not started |
| FR-B3 | Users can deactivate their accounts | Low | Completed |

**C. Profiles & User Dashboard**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-C1 | Profile page: full name, photo, bio, interests (tags), location | High | Completed |
| FR-C2 | Users can edit profile: name, bio, location, tags | High | Completed |
| FR-C3 | View other users' profiles with ratings and badges | Medium | Completed |
| FR-C4 | Display TimeBank balance on profile/dashboard | High | Completed |
| FR-C5 | User notification center with recent changes and actions | Medium | Completed |

**D. Offers / Requests Posting & Management**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-D1 | Create posts as Offer or Request | High | Completed |
| FR-D2 | Edit and delete only own Offers/Requests | High | Completed |
| FR-D3 | Posts include title, description, type, location, participants, duration, availability, tags | High | Completed |
| FR-D4 | Automatically archive expired Offers/Requests | Medium | Not started |
| FR-D5 | Individual post pages with full details, participants, and Q&A | High | Completed |

**E. Semantic Tagging**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-E1 | At least one semantic tag required when creating Offer/Request | High | Completed |
| FR-E2 | Tags shown as filterable elements in search and on the Service Map | High | In progress |
| FR-E3 | Tag selection via an external semantic source (Wikidata) | Medium | Completed |

**F. Search, Filter, Sort & Discovery**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-F1 | Home page displays active Offers/Requests | High | Completed |
| FR-F2 | Search/filter/sort by tags, location, distance, type, date, text | High | Completed |
| FR-F3 | Search results show title, image, type, location, tags | Medium | Completed |

**G. Interactive Service Map**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-G1 | Display Offers/Requests on interactive map by approximate location | High | Completed |
| FR-G2 | Map supports clustering of posts for readability | Medium | Not started |

**H. Participation Requests, Handshake & Exchange Lifecycle**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-H1 | Seekers can initiate handshakes with a Provider for a specific Offer | High | Completed |
| FR-H2 | Providers can accept or decline incoming participation requests | High | Completed |
| FR-H3 | Mutual accept creates a confirmed handshake linking Offer and Seeker | High | Completed |
| FR-H4 | Negotiation mechanism: time-boxed date proposal by either party | Medium | Completed |

**I. Messaging & Notifications**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-I1 | Public async threads under Offers/Requests and private DMs between matched users | High | Completed |
| FR-I2 | Public Q&A per service; OP can answer questions | High | Completed |
| FR-I3 | Private negotiation chat after handshake is established | High | Completed |
| FR-I4 | Notifications for new messages | Medium | Completed |
| FR-I5 | Users can report messages; admins can remove violating content | High | Not started |
| FR-I6 | Notifications when an opened forum thread receives a reply | Medium | Completed |
| FR-I7 | Notifications when a participated forum thread receives a reply | Medium | Completed |
| FR-I8 | Notifications upon completion of attended Offers/Requests | Medium | Completed |

**J. TimeBank Rules, Balance Limits & Transactions**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-J1 | Newly registered users receive 3 initial TimeBank hours | High | Completed |
| FR-J2 | Completed exchanges recorded in hours; agreed duration stored per exchange | High | Completed |
| FR-J3 | Transactions processed in whole-hour units only | High | Completed |
| FR-J4 | On service acceptance, hours reserved/frozen as "Pending Credit" | High | Completed |
| FR-J5 | On mutual confirmation, hours deducted from Seeker and added to Provider | High | Completed |
| FR-J6 | Users with zero available balance cannot make new requests | Medium | Completed |
| FR-J7 | Users with over 10 hours stored cannot create new Offers | Medium | Completed |
| FR-J8 | Transaction history displayed on user profile | High | Completed |
| FR-J9 | Admins can view global TimeBank transactions | Low | Not started |

**K. Completion Confirmation, Ratings, Reviews, Reputation & Badges**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-K1 | Both parties confirm completion after agreed date; triggers TimeBank transfer | High | Completed |
| FR-K2 | After completion, both parties rate, review, and leave comments | High | Completed |
| FR-K3 | Review scale supports delivery outcomes (Not Delivered / Delivered) | High | In progress |
| FR-K4 | Ratings/reviews stored and displayed publicly on user profiles | Medium | Completed |
| FR-K5 | Badges awarded for milestones (newcomer, 10 exchanges, community helper) | Medium | Completed |
| FR-K6 | Users can filter Offers/Requests by badge category | Medium | Not started |

**L. Reporting, Moderation & Admin Panel**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-L1 | Users can report inappropriate content or behavior | High | Not started |
| FR-L2 | Reports logged with resolution status for audit | Medium | Not started |
| FR-L3 | Admin Panel: user statistics, active Offers/Requests, moderation threads | High | Not started |
| FR-L4 | Admins can issue warnings, suspend accounts, remove content | High | Not started |
| FR-L5 | Users must digitally acknowledge system warnings about community guidelines | Medium | Not started |

**M. Community Forum "The Commons"**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-M1 | Dedicated community forum for general discussion | High | Completed |
| FR-M2 | Create threads with title, description, tags; post comments and replies | Medium | Completed |
| FR-M3 | Admins can remove posts and close threads | High | Not started |

**N. Onboarding Module**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-N1 | Short preference-identification screen during onboarding | High | Not started |
| FR-N2 | Onboarding creates perception of value immediately after registration | High | Not started |
| FR-N3 | New users promoted within the community through visibility features | Medium | Not started |
| FR-N4 | Popular/trending services highlighted during first login | Medium | Not started |

**O. Recommendation Module**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-O1 | Personalized service recommendations based on user preferences and behavior | High | Not started |
| FR-O2 | Use badges, location, and tags from TimeBank transactions in recommendation score | Medium | Not started |
| FR-O3 | Semantic similarity-based recommendations using tags and contextual matching | Medium | Not started |
| FR-O4 | Display popular tags during first login to guide new users | Medium | Not started |
| FR-O5 | Geolocation-based filtering | Medium | Completed |

---

## Deliverables

### List and Status of All Deliverables

| Deliverable | Status | Notes |
|-------------|--------|-------|
| Milestone Review | Completed | This document |
| Individual Contributions | Completed | [07-Individual-Contributions](https://github.com/umutsevdi/hive1/wiki/07-Individual-Contributions) |
| Pre-release of the software (v0.2.0-alpha) | Completed | [customer-milestone-2](https://github.com/umutsevdi/hive1/releases/tag/customer-milestone-2) -both front-end and mobile functional for demo |

### UX Design

The UI/UX design follows a domain specific approach centered on the time-banking. Key design decisions are:

- **Handshake flow:** A step-by-step screen sequence (send request → negotiate date → accept → chat → review) simulates the real world exchange process. Wording was updated after customer feedback to use softer language and the provider can now also propose a meeting date.
- **TimeBank balance widget:** Prominently displayed on the profile and sidebar, with a clear distinction between available and frozen balance.
- **Service cards:** Distinguish between OFFER and REQUEST posts with visual type indicators and tag chips.
- **Review with media:** Allows photo attachments inline in the review form, reinforcing the community trust model per customer feedback from Milestone 1.
- **Unified button design:** A consistent primary/secondary/destructive button hierarchy is applied across all screens on both web and mobile to reduce visual noise.

All mockups and design decisions are documented in the [UI Scenario & Mockup Screens wiki page](https://github.com/umutsevdi/hive1/wiki/11-UI-Scenario-&-Mockup-Screens).

### Standards

**REST API design:** All endpoints follow RESTful conventions and standard HTTP status codes (200 OK, 204 No Content, 401 Unauthorized, 404 Not Found).

**JWT authentication:** All protected endpoints require a `Bearer` token in the `Authorization` header. Token renewal is supported via `GET /auth/renew` without requiring re-login.

**Geohash encoding:** Locations are stored and transmitted as Geohash strings rather than raw coordinates, enabling efficient proximity queries without exposing exact user addresses. Example: `"sxk9m"` encodes a location to approximately 5 km² precision.

**WebSocket (STOMP):** Real-time chat uses the STOMP protocol over WebSocket. Clients subscribe to a per-chat topic (the service itself in our case) and receive messages pushed by the server without polling.

**Semantic tagging (Wikidata QIDs):** Tags are stored as Wikidata QIDs (example: `Q11523`), enabling language independent semantic search and tag matching across users in different locales.

### API Documentation

Key endpoints implemented in this milestone with examples:

**Service search with geo-proximity and tag filtering (`POST /service/search`):**

```http
POST /service/search
Authorization: Bearer <token>
Content-Type: application/json

{
  "cancelled": false,
  "type": "OFFER",
  "proximity": 10,
  "userGeoHash": "sxk9",
  "startDate": "2025-04-01T00:00:00Z",
  "endDate": "2025-06-30T23:59:59Z"
}
```

Response `200 OK`:
```json
[
  {
    "id": 42,
    "title": "Guitar Lessons",
    "ownerId": 7,
    "type": "OFFER",
    "duration": 60,
    "tags": [{ "qid": "Q11401", "label": "music" }],
    "geohash": "sxk9m",
    "nonNegotiableDate": null
  }
]
```

**Sending a handshake request (`POST /handshake/{serviceId}`):**

```http
POST /handshake/42
Authorization: Bearer <token>
```

Response `200 OK`:
```json
{
  "id": 101,
  "state": "SENT",
  "serviceId": 42,
  "ownerId": 7,
  "senderId": 15,
  "settleDate": null,
  "chatId": null,
  "createdAt": "2025-04-10T09:00:00Z",
  "reviewedByMe": false
}
```

**Submitting a review (`POST /handshake/review`):**

```http
POST /handshake/review
Authorization: Bearer <token>
Content-Type: application/json

{
  "handshakeId": 101,
  "toId": 7,
  "rating": 5,
  "comment": "Excellent session!",
  "imageUuids": ["uuid-abc123"]
}
```

Response `200 OK`:
```json
{
  "id": 9,
  "handshakeId": 101,
  "fromId": 15,
  "toId": 7,
  "rating": 5,
  "comment": "Excellent session!",
  "imageUrls": ["uuid-abc123"],
  "createdAt": "2025-04-12T10:30:00Z"
}
```
We have auto-generated API documentation via springdoc-openapi. When the backend is running in dev profile, you can access it at:

  - Swagger UI: http://<your-server>/docs/swagger-ui.html
  - Raw OpenAPI JSON: http://<your-server>/docs/openapi

  This is configured in:
  - backend/Hive1/src/main/resources/application.yaml
  - backend/Hive1/src/main/java/com/hive1/config/OpenApiConfig.java - defines the "HIVE API" title and JWT Bearer auth scheme
---

## Testing

### General Test Plan

| Layer | Strategy | Tools |
|-------|----------|-------|
| **Back-end** | Unit tests per service class with mocked repositories; state machine logic tested independently | JUnit 5, Mockito, Spring Boot Test, JaCoCo |
| **Front-end (web)** | Unit tests for key page components | Vitest, React Testing Library |
| **Shared utilities** | Unit tests for geohash, date formatting, and handshake state helpers | Vitest |
| **Mobile** | Manual testing on physical device and Android emulator | Expo Go, Android Emulator |

Back-end unit tests cover the following service classes:
`UserService`, `ForumService`, `EventService`, `ChatService`, `NotificationService`, `BadgeService`, `HandshakeService`, `HandshakeTaskExecutor`, `HandshakeState`, `ReviewService`, `ServiceService`, `TagService`, `TimebankService`.

### Unit Test Reports

- **Back-end:** Test reports are generated by JaCoCo on every CI run and are available as build artifacts on the GitHub Actions runs linked to the `customer-milestone-2` release.
- **Front-end:** Unit tests for `CommonsPage` and `HandshakesPage` are run via `yarn test` in the `apps/web` workspace. Reports are output to the console and captured in CI.
- **Shared:** `utils.test.ts` covers geohash and date utilities and runs as part of `@hive1/shared` tests.
- **Mobile:** No automated test suite exists. Testing is performed manually.

Frontend and mobile test coverage remains insufficient at this stage of the project. While our backend is covered by a comprehensive suite of unit tests across all major service classes, the web frontend currently has only two unit test files, which cover a small fraction of the implemented screens. Expanding frontend test coverage is planned for the upcoming sprint: [Our issue](https://github.com/umutsevdi/hive1/issues/298)

---

## Planning and Team Process

### Changes Since Milestone 1

| Change | Impact |
|--------|--------|
| **Cross-functional task sharing:** Team members took on work outside their primary role. | Improved shared understanding of the full stack. |
| **Sprint-based issue tracking:** Issues are consistently tagged with sprint labels and linked to parent issues and PRs. | Improved visibility of progress. |
| **PR review discipline:** All PRs now require at least one review before merge. | Better shared code ownership. |
| **Asset management pipeline:** Centralised image upload, serving, and garbage collection. | Consistent media handling across features. |

### Plan for Completing the Project

| Sprint | Focus |
|--------|-------|
| Sprint 9 | Remaining bug fixes, finalise semantic tag search, complete remaining service detail features|
| Sprint 10 | Admin panel and content moderation; privacy and guideline requirements, recommendation algorithm, extend test coverage |
| Final | QA pass, performance testing and documentation review|

### Project Plan

The detailed project plan, sprint board and issue backlog are maintained in [GitHub Projects](https://github.com/umutsevdi/hive1/projects).

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/c461c1fb-0ab4-4a6d-9211-c0dba723c5e7" />
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/6491e4ae-3471-4c89-90f0-2a2d96c8ca25" />


---

## Evaluation

### Summary of Customer Feedback and Reflections

Feedback from Customer Milestone 1 directly shaped this milestone's priorities:

- **Handshake date negotiation:** The provider should also be able to propose a date. → **Addressed:** symmetric date suggestion and confirmation implemented via `PUT /handshake/{id}` and `PUT /handshake/{id}/respond`.
- **Review media:** Photos in reviews increase the community feeling. → **Addressed:** reviews now support image uploads, displayed in web and mobile.
- **Event media:** Users should be able to add images to events. → **Partially addressed:** the asset system is in place, dedicated event image galleries are in progress.
- **Handshake tone:** "Reject" wording is too harsh. → **Addressed:** UI wording updated, the flow now distinguishes between withdrawing a request and declining one.

New feedback received at Customer Milestone 2:

- **Handling sensitive topics:** Out customer raised the question of how the platform would handle serious or sensitive situations This opens a broader design question around content guidelines, moderation, and how Hive1 should respond when users post offers or requests related to health or other sensitive domains.
- **TimeBank totals on the transactions page:** A customer requested that the transactions page display not only recent transactions but also the total hours received and total hours given, providing users with a clearer picture of their overall contribution to the community.
### Evaluation of Deliverables and Impact on Project Plan

- **Deliverables achieved:** All core exchange features (handshake, TimeBank, chat, reviews, badges, events, notifications, asset management, service discovery, user profiles) are implemented and deployed.
- **Gaps:** Admin panel, privacy requirements and the recommendation engine remain unstarted and are at risk of time pressure in Sprint 10. Several known bugs remain unresolved ("in-progress"), including handshake state reactivity issues and edge cases in the handshake uniqueness check, which will be prioritized in the next sprints.
- **Impact on plan:** The team delivered substantially more than in Milestone 1. Sprint discipline made progress more predictable. The volume of features meant that some lower priority items (event image galleries, admin features) were deferred without impacting the core user flows.

### Evaluation of Tools and Processes

| Area | Tools / Processes | Evaluation |
|------|-------------------|------------|
| **Version control** | Git (feature branches, PR-based merges) | PR reviews are now consistently enforced. Branch naming conventions (`feature/{initials}/{issue}/description`) make it straightforward to trace work back to issues. |
| **Codebase structure** | Yarn workspaces (web, mobile, shared), separate Spring Boot backend | The shared package significantly reduced duplication and kept the API client consistent across platforms. |
| **Testing** | JUnit 5 + Mockito + JaCoCo (backend); Vitest (web); manual (mobile) | Backend coverage improved substantially with 13 service classes covered. Front-end tests cover the two pages. (the weakest area, planned for Sprint 10) |
| **Build & deploy** | Docker (web, backend), EAS (mobile), GitHub Actions CI | CI runs on every push, Docker images are built and deployed automatically on merge. EAS builds APKs on demand. |
| **Issue and sprint tracking** | GitHub Projects (sprint labels, issue linking, PR linking) | Sprint labels and parent issue links made planning and progress tracking significantly clearer than in Milestone 1. |


## Individual Contributions

| Team member | Contributions in this milestone |
|-------------|----------------------------------|
| Umut Sevdi | https://github.com/umutsevdi/hive1/wiki/14-Individual-Contributions-for-Milestone-2#umut-can-sevdi |
| Eylül Erdinç | https://github.com/umutsevdi/hive1/wiki/14-Individual-Contributions-for-Milestone-2#eyl%C3%BCl-erdin%C3%A7|
| Rumeysa Akgün Ileri | https://github.com/umutsevdi/hive1/wiki/14-Individual-Contributions-for-Milestone-2#rumeysa-akg%C3%BCn-i%CC%87leri |
| Selman Es'ad Dogan | https://github.com/umutsevdi/hive1/wiki/14-Individual-Contributions-for-Milestone-2#selman-esat-do%C4%9Fan |

