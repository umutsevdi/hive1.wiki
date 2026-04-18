# Individual Contributions

---

## [Eylül Erdinç](https://github.com/eylul-commits)

**Member:** Eylül Erdinç

**Responsibilities:** Presentation, Front-end, Mobile

**Main contributions:** Contributed to front-end development, mobile development, and architecture decisions. For Customer Milestone 2, implemented key mobile screens including notifications, user profile editing, reviews with image upload, timebank balance, forum navigation, and event pages. Also resolved several cross-cutting bugs including Nominatim rate-limit handling and mobile map filter regression.

**API contributions:**

Used the `POST /service/search` endpoint to implement geo-aware service discovery in the mobile and web clients. This endpoint accepts a rich `ServiceQuery` body that supports filtering by title, date range, service type (OFFER or REQUEST), proximity radius, and a geohash representing the user's current location. It is used on the Discover/Map screen to populate nearby services based on the authenticated user's position.

**Example call:**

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

**Example response:**

```json
[
  {
    "id": 42,
    "title": "Guitar Lessons",
    "ownerId": 7,
    "type": "OFFER",
    "duration": 60,
    "tags": ["music", "education"],
    "geohash": "sxk9m",
    "nonNegotiableDate": null
  },
  {
    "id": 55,
    "title": "Web Design Help",
    "ownerId": 12,
    "type": "OFFER",
    "duration": 120,
    "tags": ["design", "tech"],
    "geohash": "sxk9v",
    "nonNegotiableDate": "2025-05-15T14:00:00Z"
  }
]
```

This endpoint is called from the shared `API.service.search()` wrapper (`apps/shared/src/api/api.ts`) and is used in both the web Discover page and the mobile Map screen to show services filtered by the user's geolocation and preferences.

**Code-related significant issues:**

*Sprint 8 – Milestone 2*

- [Implement Forum Threads - Mobile](https://github.com/umutsevdi/hive1/issues/26)
- [Implement Questions in Service Detail Mobile](https://github.com/umutsevdi/hive1/issues/254)
- [Add proper user data scenarios](https://github.com/umutsevdi/hive1/issues/235)

*Sprint 7*

- [Implement Discover/Home Page](https://github.com/umutsevdi/hive1/issues/11)
- [Implement notification - front-end](https://github.com/umutsevdi/hive1/issues/72)
- [Implement notification - mobile](https://github.com/umutsevdi/hive1/issues/73)
- [Implement User Profiles - Mobile](https://github.com/umutsevdi/hive1/issues/71)
- [Implement Review System - mobile](https://github.com/umutsevdi/hive1/issues/79)
- [Service Details Display Availability in Front-end and Mobile](https://github.com/umutsevdi/hive1/issues/212)
- [Implement TimeBank Mechanism - mobile](https://github.com/umutsevdi/hive1/issues/182)
- [Implement Event - mobile](https://github.com/umutsevdi/hive1/issues/225)
- [Mobile Chat Web Socket Bindings](https://github.com/umutsevdi/hive1/issues/226)
- [Frontend Refactor](https://github.com/umutsevdi/hive1/issues/234)

*Sprint 6*

- [Implement Chat](https://github.com/umutsevdi/hive1/issues/8)
- [Implement Offer/Request Posting - frontend](https://github.com/umutsevdi/hive1/issues/163)
- [Implement Offer/Request Posting - mobile](https://github.com/umutsevdi/hive1/issues/164)
- [Implement Review System - front-end](https://github.com/umutsevdi/hive1/issues/78)

*Sprint 5*

- [Implement components related to "Service" using our API for Mobile](https://github.com/umutsevdi/hive1/issues/162)
- [Implement components related to "Service" using our API for Web](https://github.com/umutsevdi/hive1/issues/159)

*Sprint 4*

- [Implement Handshakes Page](https://github.com/umutsevdi/hive1/issues/115)
- [UX Improvements](https://github.com/umutsevdi/hive1/issues/66)
- [Use Consistent Mock Data](https://github.com/umutsevdi/hive1/issues/141)
- [Fix Displaying User Names in Forum](https://github.com/umutsevdi/hive1/issues/152)

*Bug fixes & other completed work*

- [Front-end & Mobile Bug Fixes](https://github.com/umutsevdi/hive1/issues/270)
- [Nominatim Rate Limit Error](https://github.com/umutsevdi/hive1/issues/274)
- [Fix Handshake Service Bugs](https://github.com/umutsevdi/hive1/issues/201)
- [Implement Community Tabs (Forum and Events) in mobile](https://github.com/umutsevdi/hive1/issues/211)
- [Handshake Service Refactor](https://github.com/umutsevdi/hive1/issues/209)
- [Material Icon Dependency Missing Error](https://github.com/umutsevdi/hive1/issues/105)

**Management-related significant issues:**

- Created the main user scenario used for the presentation: [Add proper user data scenarios](https://github.com/umutsevdi/hive1/issues/235)

**Pull requests:**

- Created Pull Requests:
  - feature/ee/add-report (#146)
  - feature/ee/159/add-home-page (#160)
  - feature/ee/162/home-page-mobile (#175)
  - feature/ee/162/service-components-mobile (#178)
  - feature/ee/8/implement-chat (#208)
  - feature/ee/75-76/handshake-front-end (#213)
  - fix/ee/226/fix-mobile-live-chat (#236)
  - feature/ee/212/display-available-dates (#239)
  - refactor/ee/234/frontend-refactor (#240)
  - feature/ee/225/implement-mobile-event-and-forum (#269)
  - feature/ee/26/implement-mobile-forum (#271)
  - feature/ee/182/implement-mobile-timebank (#272)
  - fix/ee/274/nominatim-rate-limit-error (#278)
  - feat/ee/79/mobile-review (#279)
  - fix/ee/270/bug-fixes (#282)
  - feature/ee/71/implement-mobile-profile (#285)
  - feature/ee/73/implement-mobile-notification (#289)
- Reviewed & Merged Pull Requests:
  - feature/us/reorder-handshake (#292)
  - feature/us/161/service-search (#277)
  - feature/us/219/badge-items (#284)
  - feature/ra/176/event-page-implementation (#288)
  - fix/ra/273/chat-page-enhancements (#281)
  - fix/ra/291/reviews-profile-page (#295)
  - feature/sed/231/review-thanks-message (#265)
  *Notable conflict:* During the mobile review PR, a merge conflict arose in `apps/mobile/package.json` and the shared API types due to concurrent changes in the development branch. Resolved by rebasing onto the latest development branch and aligning the dependency versions.

**Additional information:** Managed the mobile local setup and APK build configuration (EAS), ensuring the team could test on physical devices throughout development.

---

## [Umut Can Sevdi](https://github.com/umutsevdi)

**Member:** Umut Can Sevdi

**Responsibilities:** Back-end, Project Management, CI/CD (DevOps), Maintenance

**Main contributions:** Contributed to back-end development, maintained the web server, and drove architecture decisions. For Customer Milestone 2, implemented the service search with geo-proximity and semantic tag support, extended the handshake state machine (accept ordering fix), implemented the timebank enforcement logic, implemented badges backend, and resolved critical timebank logic bugs.

**API contributions:**

Developed the stateful `POST /handshake/{serviceId}` → `POST /handshake/start/{handshakeId}` → `PUT /handshake/{handshakeId}` (suggest date) → `PUT /handshake/{handshakeId}/respond` (respond to date) flow — the core of the platform's service agreement system. The handshake lifecycle enforces strict state transitions (SENT → NEGOTIATING → ACCEPTED → REVIEWED), integrates the timebank to freeze credits when a handshake starts, triggers real-time notifications at each state change, and automatically confirms the date for non-negotiable services. Implemented in `HandshakeService.java`.

**Example call — send a handshake request:**

```http
POST /handshake/42
Authorization: Bearer <token>
```

**Example response:**

```json
{
  "id": 101,
  "state": "SENT",
  "serviceId": 42,
  "ownerId": 7,
  "senderId": 15,
  "settleDate": null,
  "settleDateProvider": null,
  "chatId": null,
  "createdAt": "2025-04-10T09:00:00Z",
  "updatedAt": "2025-04-10T09:00:00Z",
  "reviewedByMe": false
}
```

The service enforces business rules: a user cannot send a handshake on their own service, cannot re-open an already active handshake, and must have sufficient timebank balance (for OFFER type services). For non-negotiable-date services, accepting the handshake auto-confirms the date and skips the negotiation phase.

**Code-related significant issues:**

*Sprint 8 – Milestone 2*

- [Add SVG animations around the application](https://github.com/umutsevdi/hive1/issues/220)
- [Add badge items](https://github.com/umutsevdi/hive1/issues/219)
- [Implement image picker component for mobile](https://github.com/umutsevdi/hive1/issues/257)
- [Implement image picker component for web](https://github.com/umutsevdi/hive1/issues/256)
- [Implement slideshow component for mobile](https://github.com/umutsevdi/hive1/issues/259)
- [Implement slideshow component for web](https://github.com/umutsevdi/hive1/issues/258)
- [Handshake Page Avatar Update](https://github.com/umutsevdi/hive1/issues/227)

*Sprint 7*

- [Services should be able to be searched by semantic tags](https://github.com/umutsevdi/hive1/issues/161)
- [Add asset management system](https://github.com/umutsevdi/hive1/issues/216)
- [Implement image uploads](https://github.com/umutsevdi/hive1/issues/217)
- [Implement garbage collector for unused images](https://github.com/umutsevdi/hive1/issues/218)
- [Implement notification - front-end](https://github.com/umutsevdi/hive1/issues/72)
- [Timebank Page and Sidebar Improvements](https://github.com/umutsevdi/hive1/issues/228)

*Sprint 6*

- [Implement Review System](https://github.com/umutsevdi/hive1/issues/14)
- [Implement TimeBank Mechanism](https://github.com/umutsevdi/hive1/issues/4)
- [Implement negotiation back-end](https://github.com/umutsevdi/hive1/issues/184)
- [Add jacoco to pipeline](https://github.com/umutsevdi/hive1/pull/190)

*Sprint 5*

- [Implement User Registration and Login](https://github.com/umutsevdi/hive1/issues/2)
- [Implement Offer/Request Posting - backend](https://github.com/umutsevdi/hive1/issues/147)
- [Formatting & Tests & Missing classes](https://github.com/umutsevdi/hive1/pull/172)
- [Avatar component](https://github.com/umutsevdi/hive1/pull/174)

*Sprint 4*

- [Add Forum Thread Buttons](https://github.com/umutsevdi/hive1/issues/157)
- [Create Forum Threads UI should use semantic search API for tags](https://github.com/umutsevdi/hive1/issues/155)
- [Add linter](https://github.com/umutsevdi/hive1/issues/149)

*Bug fixes & other completed work*

- [Badge login popup](https://github.com/umutsevdi/hive1/issues/280)
- ["service/search" not returning services with "non-negotiable" dates](https://github.com/umutsevdi/hive1/issues/202)
- [Fix Handshake Service Bugs](https://github.com/umutsevdi/hive1/issues/201)
- [TimeBank checks should be made as requests, not offers during service creation](https://github.com/umutsevdi/hive1/issues/255)
- [Refactor: API should implicitly use token if available](https://github.com/umutsevdi/hive1/issues/245)
- [Performance Improvements](https://github.com/umutsevdi/hive1/pull/262)
- [UI/UX Improvements](https://github.com/umutsevdi/hive1/pull/260)

**Management-related significant issues:**

- Created the main user scenario used for the presentation: [Add proper user data scenarios](https://github.com/umutsevdi/hive1/issues/235)

**Pull requests:**

- Created Pull Requests:
  - feature/us/147/services (#148)
  - feature/us/149/add-linter (#150)
  - feature/us/70/user-profiles (#154)
  - feature/us/155/forum-semantic-tag (#156)
  - feature/us/157/forum-buttons (#158)
  - feature/us/165/event-service-fixes (#172)
  - feature/us/avatar-component (#174)
  - feature/us/avatar-component (#177)
  - feature/us/184/implement-negotiation (#189)
  - feature/us/jacoco (#190)
  - feature/us/189/formatting (#191)
  - feature/us/163-164/service-posting (#194)
  - feature/us/201/bug-fixes (#203, #204, #205)
  - feature/us/4/time-bank (#206)
  - feature/us/72/time-bank (#242)
  - refactor/245/implicit-api (#247)
  - feature/us/format (#248)
  - feature/216/asset-store (#250, #260, #261)
  - feature/us/performance-improvements (#262)
  - feature/us/255/timebank-bug (#264)
  - feature/us/161/service-search (#277)
  - feature/us/219/badge-items (#284)
  - feature/us/reorder-handshake (#292)
- Reviewed & Merged Pull Requests:
  - feature/ee/73/implement-mobile-notification
  - feature/ee/71/implement-mobile-profile
  - feat/ee/79/mobile-review
  - feature/ee/182/implement-mobile-timebank
  - feature/ee/225/implement-mobile-event-and-forum
  - fix/ee/270/bug-fixes
  - fix/ee/274/nominatim-rate-limit-error
  - feature/ra/176/event-page-implementation (#288)
  - fix/ra/273/chat-page-enhancements (#281)
  - fix/ra/291/reviews-profile-page (#295)
  - feature/sed/231/review-thanks-message (#265)
  *Notable conflict:* The timebank bug-fix PR conflicted with a concurrent service-creation refactor on the development branch. Resolved by coordinating rebase order with the team to ensure both sets of business-rule changes were applied correctly.

**Additional information:** Maintained the Linux deployment server throughout the milestone, monitored CI/CD pipeline health and acted as the primary code reviewer for back-end PRs to ensure architectural consistency.

---

## [Rumeysa Akgün İleri](https://github.com/rumeysaai)

**Member:** Rumeysa Akgün İleri

**Responsibilities:** Software Design, UI/UX Design, Mobile, Front-end

**Main contributions:** Contributed to UI/UX design of the mobile and web applications, and drove architecture decisions. For Customer Milestone 2, implemented the web event pages, resolved critical chat page issues, and fixed the reviews display on the profile page. Also continued to maintain the responsive layout and design consistency across the application.

**API contributions:**

Used the `GET /handshake/review/user/{id}` and `GET /handshake/review/service/{id}` endpoints to display aggregated review data on profile and service detail pages. These endpoints return all reviews associated with a user or service, including rating, comment, and reviewer information. Used in the Profile page and Service Detail page to give users visibility into their reputation and the quality of services offered.

**Example call — get reviews for a user:**

```http
GET /handshake/review/user/7
Authorization: Bearer <token>
```

**Example response:**

```json
[
  {
    "id": 9,
    "handshakeId": 101,
    "fromId": 15,
    "toId": 7,
    "rating": 5,
    "comment": "Very professional and punctual!",
    "imageUrls": ["uuid-abc123"],
    "createdAt": "2025-04-12T10:30:00Z"
  },
  {
    "id": 11,
    "handshakeId": 108,
    "fromId": 22,
    "toId": 7,
    "rating": 4,
    "comment": "Great session, would recommend.",
    "imageUrls": [],
    "createdAt": "2025-04-15T14:00:00Z"
  }
]
```

This endpoint is called via `API.handshake.review.getUserReviews(id)` in the shared API client and rendered in both the web profile page and the mobile profile screen, enabling users to build trust through transparent feedback.

**Code-related significant issues:**

*Sprint 8*

- [Implement Questions in Service Detail page - web](https://github.com/umutsevdi/hive1/issues/252)
- [Chat page frontend enhancements](https://github.com/umutsevdi/hive1/issues/273)
- [Chat preview update](https://github.com/umutsevdi/hive1/issues/276)
- [Handshake messages sorting](https://github.com/umutsevdi/hive1/issues/275)
- [Fix: Review in profile page](https://github.com/umutsevdi/hive1/issues/291)
- [Fix: Event date picker & map view change](https://github.com/umutsevdi/hive1/issues/283)

*Sprint 7*

- [Implement Review System - mobile](https://github.com/umutsevdi/hive1/issues/79)
- [Time bank maximum amount limit](https://github.com/umutsevdi/hive1/issues/233)
- [Unify all button designs](https://github.com/umutsevdi/hive1/issues/230)

*Sprint 6*

- [Implement Offer/Request Posting - frontend](https://github.com/umutsevdi/hive1/issues/163) collaboration with Eylül
- [Handshake page implementation web](https://github.com/umutsevdi/hive1/issues/167)
- [Implement Review System - front-end](https://github.com/umutsevdi/hive1/issues/78) collaboration with Eylül
- [Event create & event detail page implementation](https://github.com/umutsevdi/hive1/issues/176)

*Sprint 5*

- [Implement Discover Page - mobile](https://github.com/umutsevdi/hive1/issues/82)

*Sprint 4*

- [UX Improvements](https://github.com/umutsevdi/hive1/issues/66)
- [Web pages design](https://github.com/umutsevdi/hive1/issues/85)

*Bug fixes & other completed work*

- [Implement Questions in Service Detail page web](https://github.com/umutsevdi/hive1/issues/252)
- [Chat page frontend enhancements](https://github.com/umutsevdi/hive1/issues/273)
- [fix: review in profile page](https://github.com/umutsevdi/hive1/issues/291)
- [fix: event date picker & map view change](https://github.com/umutsevdi/hive1/issues/283)

**Management-related significant issues:**

- Created the main user scenario used for the presentation: [Add proper user data scenarios](https://github.com/umutsevdi/hive1/issues/235)

**Pull requests:**

- Created Pull Requests:
  - feature/ra/167/handshake-web-implementation (#168)
  - feature/ra/176/event-page-implementation (#196)
  - feature/ra/94/notification-page-design (#197)
  - feature/ra/167/handshake-web-implementation (#198)
  - feature/ra/78/review-system (#207)
  - refactor/ra/233/timebank-limit (#241)
  - refactor/ra/230/unify-buttons-design (#251)
  - feature/ra/252/implement-questions (#253)
  - fix/ra/273/chat-page-enhancements (#281)
  - feature/ra/176/event-page-implementation (#288)
  - fix/ra/291/reviews-profile-page (#295)
- Reviewed & Merged Pull Requests:
  - feature/ee/79/mobile-review
  - feature/ee/225/implement-mobile-event-and-forum
  - fix/ee/270/bug-fixes
  *Notable conflict:* The event page PR conflicted with concurrent mobile event changes on the development branch. Resolved by carefully merging shared utility functions (e.g., `formatEventDate`) that were moved to the shared package during the same sprint.

**Additional information:** Continued ownership of the Figma UI/UX designs, updating them as feature requirements evolved.

---

## [Selman Esat Doğan](https://github.com/Selman-Dogan)

**Member:** Selman Esat Doğan

**Responsibilities:** Testing, Documentation

**Main contributions:** Contributed to tests, architecture decisions, and documentation. For Customer Milestone 2, added a post-review thank-you message flow to improve user experience after a handshake is reviewed, and continued to maintain and expand unit test coverage for core services.

**API contributions:**

Developed the `POST /event` endpoint as part of implementing the Event backend (#165). This endpoint creates a community event with a title, description, geolocation (geohash), start/end times, and semantic tags. It validates the request, associates the event with the authenticated creator, and returns the full event object including the auto-assigned owner and an empty participant list. The endpoint also integrates with the tag system to support semantic tag filtering on events. Event questions were added as an extension via a separate sub-feature (#173).

**Example call:**

```http
POST /event
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Neighbourhood Repair Café",
  "description": "Bring broken items and fix them together!",
  "geohash": "sxk9m",
  "eventStart": "2025-05-10T10:00:00Z",
  "eventEnd": "2025-05-10T14:00:00Z",
  "tags": ["Q11523", "Q28877"]
}
```

**Example response:**

```json
{
  "id": 17,
  "title": "Neighbourhood Repair Café",
  "description": "Bring broken items and fix them together!",
  "geohash": "sxk9m",
  "eventStart": "2025-05-10T10:00:00Z",
  "eventEnd": "2025-05-10T14:00:00Z",
  "cancelled": false,
  "tags": [
    { "qid": "Q11523", "label": "repair" },
    { "qid": "Q28877", "label": "community" }
  ],
  "ownerId": 5,
  "participantIds": [],
  "questions": [],
  "createdAt": "2025-04-18T09:00:00Z",
  "updatedAt": "2025-04-18T09:00:00Z"
}
```

This endpoint is consumed via `API.event.create()` in the shared client and used in the web CreateEventPage and mobile CreateEventScreen. The related `POST /event/{eventId}/attend` and `DELETE /event/{eventId}/attend` endpoints (also implemented by Selman) handle participant join/leave flows.

**Code-related significant issues:**

*Sprint 8 – Milestone 2*

- [UX - Thank user for review - web](https://github.com/umutsevdi/hive1/issues/231)

*Sprint 7*

- [Add review option for cases where participant did not show up](https://github.com/umutsevdi/hive1/issues/232)
- [fix: EventService bugs](https://github.com/umutsevdi/hive1/issues/221)
- [fix: ReviewService allows only one review](https://github.com/umutsevdi/hive1/issues/223)

*Sprint 6*

- [Implement Review System - back-end](https://github.com/umutsevdi/hive1/issues/77)
- [Implement Badge - back-end](https://github.com/umutsevdi/hive1/issues/186)

*Bug fixes & other completed work*

- [Implement Event - backend](https://github.com/umutsevdi/hive1/issues/165)
- [Implement Event questions - backend](https://github.com/umutsevdi/hive1/issues/173)
- [fix: updateEvent bug](https://github.com/umutsevdi/hive1/issues/199)
- [fix: Review pop-up issue](https://github.com/umutsevdi/hive1/issues/238)

**Management-related significant issues:**

- Created the main user scenario used for the presentation: [Add proper user data scenarios](https://github.com/umutsevdi/hive1/issues/235)

**Pull requests:**

- Created Pull Requests:
  - feature/sed/165/implement-eventservice (#170)
  - feature/sed/173/implement-event-questions (#187)
  - feature/sed/77/implement-review-system-backend (#188)
  - fix/sed/77/review-system-cache-evict (#192)
  - feature/sed/186/badge-service (#193)
  - fix/sed/199/update-event-null-participants (#200)
  - fix/sed/221/event-service-tags (#222)
  - fix/sed/223/review-service-two-reviews (#224)
  - feature/sed/238-232/review-pop-up-no-show-combined (#249)
  - feature/sed/231/review-thanks-message (#265)
- Reviewed & Merged Pull Requests:
  - *(No additional PRs reviewed outside those listed above)*

**Additional information:** OPIONAL