# SWE574 – Final Project Report

---

## Title Page

| Field | Value |
|-------|-------|
| **Project Name** | Hive1 |
| **Team (Group 1)** | Umut Can Sevdi · Eylül Erdinç · Rumeysa Akgün İleri · Selman Esat Doğan |
| **Advisor** | Suzan Üsküdarlı |
| **Course** | SWE574 – Software Development as a Team, Spring 2026 |
| **Institution** | Boğaziçi University, Department of Software Engineering |
| **Date** | 16 May 2026 |
| **Git Repository URL** | https://github.com/umutsevdi/hive1 |
| **Project Wiki** | https://github.com/umutsevdi/hive1/wiki |
| **Git Tag (Final Release)** | https://github.com/umutsevdi/hive1/releases/tag/v0.9 |
| **Deployment URL (Web)** | https://hive1.umutsevdi.com |
| **Mobile (Android APK)** | Released via Expo EAS - apk located in: https://github.com/umutsevdi/hive1/releases/tag/v0.9 |

---

## Table of Contents

1. [List of Deliverables](#1-list-of-deliverables)
2. [References / Citations](#2-references--citations)
3. [Demo Video](#3-demo-video)
4. [Demo User Credentials](#4-demo-user-credentials)
5. [Project Overview](#5-project-overview)
6. [Software Requirements Specification (SRS)](#6-software-requirements-specification-srs)
7. [System Design Documentation](#7-system-design-documentation)
   - 7.1 [UML / ER Diagram](#72-uml--er-diagram)
   - 7.2 [Mockups](#73-mockups)
8. [Requirement Completion Status](#8-requirement-completion-status)
9. [System Manual](#9-system-manual)
   - 9.1 [Runtime Requirements](#91-runtime-requirements)
   - 9.2 [Docker Setup (Recommended)](#92-docker-setup-recommended)
   - 9.3 [Manual / Developer Setup](#93-manual--developer-setup)
   - 9.4 [Mobile Build](#94-mobile-build)
10. [User Manual](#10-user-manual)
11. [API Documentation](#11-api-documentation)
12. [Test Results](#12-test-results)
    - 12.1 [Backend Unit Tests & Coverage](#121-backend-unit-tests--coverage)
    - 12.2 [Frontend & Shared Unit Tests](#122-frontend--shared-unit-tests)
    - 12.3 [Manual Testing Evidence](#123-manual-testing-evidence)
13. [Implementation Notes & Known Limitations](#13-known-limitations) 

---

## 1. List of Deliverables

| # | Deliverable | Status | Location |
|---|-------------|--------|----------|
| 1 | Software Requirements Specification (SRS) | Completed | [Wiki – 04-SRS](https://github.com/umutsevdi/hive1/wiki/04-SRS) |
| 2 | System Design – UML / ER Diagrams | Completed | [Wiki – 10-UML-Diagrams](https://github.com/umutsevdi/hive1/wiki/10-UML-Diagrams) |
| 3 | UI Scenarios & Mockup Screens (Figma) | Completed | [Wiki – 11-UI-Scenario-&-Mockup-Screens](https://github.com/umutsevdi/hive1/wiki/11-UI-Scenario-&-Mockup-Screens) |
| 4 | Project Plans (M1 & M2) | Completed | [M1 Plan](https://github.com/umutsevdi/hive1/wiki/08-Milestone-1-Project-Plan) · [M2 Plan](https://github.com/umutsevdi/hive1/wiki/15-Milestone-2-Project-Plan) |
| 5 | Communication Plan & RACI Matrix | Completed | [Wiki – 05-Communication-Plan](https://github.com/umutsevdi/hive1/wiki/05-Communication-Plan) |
| 6 | Weekly Reports & Meeting Notes | Completed | [M1 Reports](https://github.com/umutsevdi/hive1/wiki/06-Weekly-Report) · [M2 Reports](https://github.com/umutsevdi/hive1/wiki/16-Weekly-Report-for-Milestone-2) |
| 7 | Milestone 1 Review | Completed | [Wiki – 09-Milestone-Review](https://github.com/umutsevdi/hive1/wiki/09-Milestone-Review) |
| 8 | Milestone 2 Review | Completed | [Wiki – 13-Milestone-2-Review](https://github.com/umutsevdi/hive1/wiki/13-Milestone-2-Review) |
| 9 | Individual Contributions (M1) | Completed | [Wiki – 07-Individual-Contributions](https://github.com/umutsevdi/hive1/wiki/07-Individual-Contributions) |
| 10 | Individual Contributions (M2) | Completed | [Wiki – 14-Individual-Contributions-for-Milestone-2](https://github.com/umutsevdi/hive1/wiki/14-Individual-Contributions-for-Milestone-2) |
| 11 | Individual Contributions (Final) | Completed | [Wiki – Final Individual Contributions](https://github.com/umutsevdi/hive1/wiki/20-Final-Individual-Contributions) |
| 12 | Pre-release v0.1 (Customer Milestone 1) | Completed | [Release: customer-milestone-1](https://github.com/umutsevdi/hive1/releases/tag/customer-milestone-1) |
| 13 | Pre-release v0.2-alpha (Customer Milestone 2) | Completed | [Release: customer-milestone-2](https://github.com/umutsevdi/hive1/releases/tag/customer-milestone-2) |
| 14 | Final Release | Completed | [Release: v0.9](https://github.com/umutsevdi/hive1/releases/tag/v0.9), deployed at https://hive1.umutsevdi.com |
| 15 | Source Code (monorepo: web, mobile, shared, backend) | Completed | https://github.com/umutsevdi/hive1 |
| 16 | API Documentation (OpenAPI / Swagger) | Completed | `/docs/swagger-ui.html` on the running backend |
| 17 | Deployed Web Application | Completed | https://hive1.umutsevdi.com |
| 18 | Android Mobile Application (Expo / EAS APK) | Completed | EAS build, Final APK Located in: [Release: v0.9](https://github.com/umutsevdi/hive1/releases/tag/v0.9) |
| 19 | Demo Video | Completed | See [Section 3](#3-demo-video) |
| 20 | Final Project Report (this document) | Completed | [`Final Project Report`](https://github.com/umutsevdi/hive1/wiki/17-Final-Project-Report) |
| 21 | AI Usage Disclosure | Completed | [`AI Usage Disclosure`](https://github.com/umutsevdi/hive1/wiki/19-AI-Usage-Disclosure) |
| 21 | API Endpoints and Documentation Report| Completed | [`API Endpoints and Documentation`](https://github.com/umutsevdi/hive1/wiki/18-API-Endpoints-and-Documentation) |
| 21 | User Interface ‐ User Experience | Completed | [`User Interface ‐ User Experience`](https://github.com/umutsevdi/hive1/wiki/21-User-Interface-%E2%80%90-User-Experience) |

---

## 2. References / Citations

- **IEEE Std 830-1998** – *Recommended Practice for Software Requirements Specifications.* Used as the structural reference for the SRS document.
- **Wikidata (Q-IDs).** Used as the external semantic source for tags. https://www.wikidata.org
- **OpenStreetMap / Leaflet.** Used for map rendering on the web client. https://www.openstreetmap.org · https://leafletjs.com
- **Nominatim Geocoding API.** Used for forward/reverse geocoding on event and service creation flows.
- **Geohash.** Niemeyer, G. (2008). Used as the spatial encoding for approximate locations.
- **STOMP over WebSocket.** Used as the messaging protocol for the real-time chat layer (`spring-boot-starter-websocket`).
- **Spring Boot 4.0.3, Spring Security, Spring Data JPA.** https://spring.io/projects/spring-boot
- **PostgreSQL 18.** https://www.postgresql.org
- **JJWT (io.jsonwebtoken) 0.13.** Used for JWT issuance / validation.
- **Springdoc OpenAPI 2.8.13.** Used to auto generate the Swagger UI / OpenAPI specification.
- **MapStruct 1.6.3, Caffeine cache, Lombok.** Used as backend code generation, in-memory caching and boilerplate libraries.
- **React 19, Vite 7, React Router 7, MUI 7, react-leaflet, Recharts, dayjs.** Used for the web client.
- **React Native 0.81 / Expo SDK 54, React Navigation 7, react-native-maps, react-native-paper.** Used for the mobile client.
- **JUnit 5, Mockito, JaCoCo, Vitest, React Testing Library, Playwright.** Used as the testing tool chain.
- **GitHub Actions, Docker, Docker Hub, Expo EAS.** Used as the CI/CD and delivery infrastructure.

---

## 3. Demo Video

- **Final Demo Video**
  - https://cdn.umutsevdi.com/hive1-final/Software-Development-as-Team.mp4  

---

## 4. Demo User Credentials

Use any of the following demo accounts at https://hive1.umutsevdi.com (or in the mobile APK).

| Role | Email | Nickname | Password | Notes |
|------|-------|----------|----------|-------|
| Community member | `suzan@hive.local` | `suzan` | `hive1suzan` | New Account |
| Community member | `umut@hive.local` | `umut` | `hive1umut` | Has an active forum thread, offers services, has events and prior handshakes |
| Admin / Moderator | `root@hive1.test` | `root` | `hive1rootuser` | Access to the Admin Panel |


---

## 5. Project Overview

**The Hive (Hive1)** is an open-source, community-oriented **service-exchange platform** built around a **TimeBank** economy: one hour of contribution equals one credit and *no money ever changes hands*. Members create **Offers** (services they can provide) or **Requests** (help they need), discover one another through a **proximity-aware feed** and an **interactive map** and formalize agreements through a structured **handshake** workflow.

---

## 6. Software Requirements Specification (SRS)

SRS is maintained in the wiki: **[04-SRS](https://github.com/umutsevdi/hive1/wiki/04-SRS)**.

---

## 7. System Design Documentation

### 7.1 UML / ER Diagram

The Entity Relationship diagram (and the Deployment diagram) is maintained on the wiki:
**[10-UML-Diagrams](https://github.com/umutsevdi/hive1/wiki/10-UML-Diagrams)**

### 7.2 Mockups

Full mobile and web mockup catalog (Figma) is documented at **[11-UI-Scenario-&-Mockup-Screens](https://github.com/umutsevdi/hive1/wiki/11-UI-Scenario-&-Mockup-Screens)**:

- Mobile Figma: https://best-spice-50438328.figma.site
- Web Figma: https://crab-fly-52558996.figma.site

---

## 8. Requirement Completion Status

**A. Community Scope & Roles**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-A1 | System owner can assign/revoke admin privileges | High | Completed |
| FR-A2 | Visitors must authenticate to participate | High | Completed |

**B. User Registration, Identity & Account Lifecycle**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-B1 | Register with a valid email address and password | High | Completed |
| FR-B2 | Identity verification via email during sign-up | High | Not implemented |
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
| FR-D4 | Automatically archive expired Offers/Requests | Medium | Completed |
| FR-D5 | Individual post pages with full details, participants, and Q&A | High | Completed |

**E. Semantic Tagging**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-E1 | At least one semantic tag required when creating Offer/Request | High | Completed |
| FR-E2 | Tags shown as filterable elements in search and on the Service Map | High | Completed |
| FR-E3 | Tag selection via an external semantic source (Wikidata) | Medium | Partially Implemented|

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
| FR-G2 | Map supports clustering of posts for readability | Medium | Not implemented |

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
| FR-I5 | Users can report messages; admins can remove violating content | High | Completed |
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
| FR-J9 | Admins can view global TimeBank transactions | Low | Completed |

**K. Completion Confirmation, Ratings, Reviews, Reputation & Badges**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-K1 | Both parties confirm completion after agreed date; triggers TimeBank transfer | High | Completed |
| FR-K2 | After completion, both parties rate, review, and leave comments | High | Completed |
| FR-K3 | Review scale supports delivery outcomes (Not Delivered / Delivered) | High | Completed |
| FR-K4 | Ratings/reviews stored and displayed publicly on user profiles | Medium | Completed |
| FR-K5 | Badges awarded for milestones (newcomer, 10 exchanges, community helper) | Medium | Completed |
| FR-K6 | Users can filter Offers/Requests by badge category | Medium | Not implemented |

**L. Reporting, Moderation & Admin Panel**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-L1 | Users can report inappropriate content or behavior | High | Completed |
| FR-L2 | Reports logged with resolution status for audit | Medium | Completed |
| FR-L3 | Admin Panel: user statistics, active Offers/Requests, moderation threads | High | Completed |
| FR-L4 | Admins can issue warnings, suspend accounts, remove content | High | Completed |
| FR-L5 | Users must digitally acknowledge system warnings about community guidelines | Medium | Not implemented |

**M. Community Forum "The Commons"**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-M1 | Dedicated community forum for general discussion | High | Completed |
| FR-M2 | Create threads with title, description, tags; post comments and replies | Medium | Completed |
| FR-M3 | Admins can remove posts and close threads | High | Completed |

**N. Onboarding Module**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-N1 | Short preference-identification screen during onboarding | High | Completed |
| FR-N2 | Onboarding creates perception of value immediately after registration | High | Completed |
| FR-N3 | New users promoted within the community through visibility features | Medium | Completed |
| FR-N4 | Popular/trending services highlighted during first login | Medium | Partially Implemented|

**O. Recommendation Module**

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-O1 | Personalized service recommendations based on user preferences and behavior | High | Completed |
| FR-O2 | Use badges, location, and tags from TimeBank transactions in recommendation score | Medium | Completed |
| FR-O3 | Semantic similarity-based recommendations using tags and contextual matching | Medium | Completed |
| FR-O4 | Display popular tags during first login to guide new users | Medium | Not implemented |
| FR-O5 | Geolocation-based filtering | Medium | Completed |


---

## 9. System Manual

### 9.1 Runtime Requirements

| Component | Requirement |
|---|---|
| **Host OS** | Linux / macOS / Windows 10+ |
| **Docker** | Docker Engine ≥ 24 with Docker Compose v2 |
| **(Dev) Java** | JDK **21** (Temurin recommended) – only if building backend outside Docker |
| **(Dev) Node.js** | **v22+** with **Yarn 1.22.x** – only if running web/mobile outside Docker |
| **(Mobile) Expo** | Expo SDK **54**, Android Studio or Xcode for native builds; Expo Go for fast iteration |
| **Database** | PostgreSQL **18** (provided as a Docker container) |
| **RAM** | 4 GB minimum for the full Docker stack |
| **Ports** | `3000` (web), `8080` (backend), `5432` (Postgres) — adjustable in `docker-compose.yaml` |

### 9.2 Docker Setup (Recommended)

This is the supported one-shot setup.

**1. Install** [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (or Docker Engine + Compose) and start it.

**2. Clone the repository:**
```bash
git clone https://github.com/umutsevdi/hive1.git
cd hive1
```

**3. Create a `test.env` file in the repository root:**
```env
POSTGRES_HOST=db
POSTGRES_USER=hive1
POSTGRES_PASSWORD=123
POSTGRES_DB=hive1

JWT_SECRET=change-this-secret
JWT_ISSUER=com.hive1

HIVE_PASSWORD=123
ALLOWED_ORIGINS=http://localhost:3000
```

**4. Build and start the stack:**
```bash
docker compose up --build
```

This brings up three services from `docker-compose.yaml`:
- `db` – PostgreSQL 18 on `localhost:5432`
- `backend` – Spring Boot API on `localhost:8080`
- `frontend` – React web app on `localhost:3000` (served via nginx)

**5. Access the running system:**
- Web app: http://localhost:3000
- Backend API: http://localhost:8080
- Swagger UI: http://localhost:8080/docs/swagger-ui.html
- OpenAPI JSON: http://localhost:8080/docs/openapi

**6. Stop / clean up:**
```bash
docker compose down       # stop containers
docker compose down -v    # also wipe database volume
```

**CI / Pre-built images.** Merges into `master` automatically build and publish to Docker Hub via [`.github/workflows/docker-push.yml`](https://github.com/umutsevdi/hive1/blob/master/.github/workflows/docker-push.yml):
- `docker pull sevdiumut/hive:latest` (backend)
- `docker pull sevdiumut/hive-web:latest` (web, baked against the production API)

### 9.3 Manual / Developer Setup

For contributors who want hot reload on a specific layer.

**Backend (Spring Boot, Java 21):**
```bash
# Start only the database
docker compose up -d db

cd backend/Hive1
# Loads test.env vars then runs the app
./mvnw spring-boot:run
```

**Web (Vite, React 19):**
```bash
cd apps
yarn install            # one-time
yarn workspace @hive1/shared build
yarn web                # vite dev server on http://localhost:5173 (or as configured)
```

### 9.4 Mobile Build

### EAS Build

EAS Build can create an APK without Android Studio.

### Prerequisites

- [Expo account](https://expo.dev/signup) (free)
- [EAS CLI](https://docs.expo.dev/build-reference/eas-cli/):  
  `npm install -g eas-cli`  
  then log in:  
  `eas login`

### Build APK

From the repo root or `apps`:

```bash
cd apps/mobile
yarn workspace @hive1/shared build
eas build --platform android --profile preview
```

preview profile: builds an APK for internal/testing.
production profile: builds an AAB for Play Store.
development profile: for dev-client builds.

When the build finishes, Expo gives you a link to download the APK.

### Build APK locally (no cloud)

Same as above but with `--local` (requires Android SDK and Java on your machine):

```bash
cd apps/mobile
eas build --platform android --profile preview --local
```

Production APKs were produced via **Expo EAS** using the configuration in `apps/eas.json` and `apps/mobile/eas.json`. Only in the first milestone we used "development" APK. See [Wiki – Using the Hive1 First Milestone APK](https://github.com/umutsevdi/hive1/wiki/12-Using-the-Hive1-First-Milestone-APK) for milestone 1 APK configuration.

---

## 10. User Manual

### 10.1 Getting Started
1. Open https://hive1.umutsevdi.com (web) **or** install the Hive1 APK and launch it (mobile).
2. **Register** with name, surname, nickname, email, and password - or **Log in** with an existing demo account ([Section 4](#4-demo-user-credentials)).
3. On first login the **onboarding** flow asks you to pick interest tags (Wikidata-backed). These seed your recommendations.
4. You are credited **3 initial TimeBank hours** automatically.

### 10.2 Discovering Services
- **Home / Feed.** Displays active services personalised by your tags, location and TimeBank history.
- **Search bar.** Free-text search by title/description.
- **Filters.** Filter by type (Offer / Request), tags, distance from your location, availability window.
- **Map view.** Browse pins on an interactive map. Pan and zoom to other regions, the map respects approximate (geohash-based) locations only.

### 10.3 Creating an Offer or Request
1. Click **“+ Create”** (web) or the floating action button (mobile).
2. Choose **Offer** (you provide) or **Request** (you receive help).
3. Fill in: title, description, **duration in hours**, max participants, availability window, optional image(s), pick a location on the map, and select at least **one Wikidata tag**.
4. Save. Your post immediately appears on the home feed and the map for nearby users.
   - If you already store **> 10 TimeBank hours**, the system will not let you create another Offer until you spend some.
   - If your balance is **0**, you cannot create new Requests until you earn hours.

### 10.4 The Handshake Flow
1. As a Seeker, open a service and tap **Request to Join / Send Handshake**.
2. **Propose a date** (or skip if the service has a non-negotiable date).
3. The Provider receives a notification and can **accept** or **counter-propose** a date.
4. Either side can keep proposing until both agree, at which point the handshake is **CONFIRMED**, the Seeker’s hours are **frozen**, and a private chat opens.
5. After the agreed date passes, both parties press **Confirm Completion**. On mutual confirmation, the frozen hours are transferred from Seeker to Provider.
6. Each party can then leave a **review** (1–5 stars for 3 categories, comment, optional photos).

### 10.5 Messaging
- **Public Q&A** is available on every service page. The owner can answer publicly.
- **Private chat** is enabled automatically once a handshake exists. Real-time delivery uses STOMP/WebSocket, messages sync between web and mobile.
- **Reporting.** Any message can be reported via the kebab menu → *Report*. Reports go to the admin panel.

### 10.6 TimeBank, Reviews & Badges
- The **TimeBank widget** on your profile / sidebar shows **Available** vs **Frozen** balance.
- Full transaction history (received / given) lives on your profile.
- Aggregated **rating** and any earned **badges** appear publicly on your profile.

### 10.7 The Commons (Forum) & Events
- **Commons** - open community discussions. Create threads with tags, reply, follow updates via notifications.
- **Events** - community gatherings on a map. RSVP, ask questions, attach photos. Same tag system as services.

### 10.8 Admin (Moderator) Tools
Logged-in admins see an extra **Admin** entry. From there:
- View platform statistics (active Offers, Requests, open Reports).
- Manage users (warn, suspend, deactivate).
- Resolve reports.
- Remove violating content from chat, Q&A, forum or events.
- View global TimeBank transactions.

### 10.9 Notifications
A bell icon (web) / inbox tab (mobile) collects:
- Handshake state changes
- Forum replies
- Service completion reminders
- System warnings

Messages are shown only as toast notifications.

---

## 11. API Documentation

The API is documented live via **Springdoc-OpenAPI**.

## 11.1. API Endpoints (Routes & Operations)

| Controller | Method | Path | Operation ID / Functional Scope | Parameters / Body | Response (200) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Authentication** | `POST` | `/auth/register` | `register` (User registration) | `RegisterRequest` (Body) | `string` (Token) |
| | `POST` | `/auth/login` | `login` (User authentication) | `AuthRequest` (Body) | `AuthResponse` |
| | `GET` | `/auth/renew` | `login_1` (Renew JWT token) | `Authorization` (Header) | `AuthResponse` |
| | `POST` | `/auth/onboarding/complete` | `completeOnboarding` | `Authorization` (Header) | `OK` |
| **User Profile** | `PUT` | `/user` | `updateUser` | `UpdateUserRequest` (Body) | `UserProfileResponse` |
| | `DELETE` | `/user` | `deleteUser` | None | `OK` |
| | `GET` | `/user/{id}` | `getUserById` | `id` (Path, int64) | `UserProfileResponse` |
| | `GET` | `/user/{id}/preview` | `getUserPreviewById` | `id` (Path, int64) | `UserPreviewResponse` |
| | `POST` | `/user/avatars` | `getAvatarsOf` | `array<int64>` (Body) | `Map<string, AvatarResponse>` |
| | `GET` | `/user/warnings` | `getMyWarnings` | None | `array<AdminWarningRecord>` |
| **TimeBank** | `GET` | `/user/timebank` | `getRecentTransactions` | None | `array<TimebankResponse>` |
| | `GET` | `/user/timebank/summary` | `getTimeBankReport` | None | `TimebankReport` |
| **Services** | `POST` | `/service` | `newService` (Create Offer/Request) | `CreateServiceRequest` (Body) | `ServiceResponse` |
| | `GET` | `/service/{id}` | `getService` | `id` (Path, int64) | `ServiceResponse` |
| | `PUT` | `/service/{id}` | `update` | `id` (Path), `UpdateServiceRequest` | `ServiceResponse` |
| | `DELETE` | `/service/{id}` | `cancel` | `id` (Path), `cancelled` (Query, bool) | `OK` |
| | `POST` | `/service/search` | `getAllServicesBy` | `ServiceQuery` (Body) | `PageResponseServiceListResponse` |
| | `GET` | `/service/owner/{id}` | `getUserServices` | `id` (Path), `all` (Query, bool) | `array<ServiceListResponse>` |
| | `GET` | `/service/map` | `getMapServices` | None | `array<ServiceMapResponse>` |
| | `GET` | `/service/feed` | `getFeed` (Personalized discovery) | `offset`, `limit`, `userGeohash` (Query) | `PageResponseServiceListResponse` |
| | `GET` | `/service/feed/{serviceId}` | `getFeed_1` (Recommendation Reason) | `serviceId` (Path), `userGeohash` (Query) | `RecommendationReasonResponse` |
| **Service Q&A** | `POST` | `/service/{id}/question` | `askQuestion` | `id` (Path), `QuestionRequest` | `Object {key, value}` |
| | `PUT` | `/service/{id}/question` | `answer` | `id` (Path), `AnswerRequest` | `OK` |
| **Handshake Flow** | `POST` | `/handshake/{serviceId}` | `sendHandshakeRequest` | `serviceId` (Path, int64) | `HandshakeResponse` |
| | `POST` | `/handshake/start/{handshakeId}`| `startHandshake` | `handshakeId` (Path, int64) | `OK` |
| | `PUT` | `/handshake/{handshakeId}` | `suggestDate` (Negotiation) | `handshakeId` (Path), `date` (Query) | `OK` |
| | `PUT` | `/handshake/{handshakeId}/respond`| `respondToDateRequest` | `handshakeId` (Path), `decision` (Query) | `OK` |
| | `DELETE`| `/handshake/{handshakeId}` | `withdrawHandshake` | `handshakeId` (Path, int64) | `OK` |
| | `DELETE`| `/handshake/{handshakeId}/reject` | `rejectHandshake` | `handshakeId` (Path, int64) | `OK` |
| | `GET` | `/handshake` | `getUserHandshakes` | None | `array<HandshakeResponse>` |
| **Reviews** | `POST` | `/handshake/review` | `sendReview` | `ReviewRequest` (Body) | `ReviewResponse` |
| | `GET` | `/handshake/review/user/{id}` | `getUserReviews` | `id` (Path, int64) | `array<ReviewResponse>` |
| | `GET` | `/handshake/review/service/{id}`| `getServiceReviews` | `id` (Path, int64) | `array<ReviewResponse>` |
| **The Commons Forum**| `GET` | `/forum` | `getAllForums` | `offset`, `limit` (Query) | `PageResponseForumResponse` |
| | `POST` | `/forum` | `newForum` | `ForumRequest` (Body) | `ForumDTO` |
| | `GET` | `/forum/{id}` | `getForum` | `id` (Path, int64) | `ForumDTO` |
| | `PUT` | `/forum/{id}` | `updateForum` | `id` (Path), `ForumRequest` | `ForumDTO` |
| | `PUT` | `/forum/{id}/close` | `closeForum` | `id` (Path, int64) | `OK` |
| | `POST` | `/forum/{id}/reply` | `reply` | `id` (Path), `ReplyRequest` | `ForumMessageResponse` |
| **Community Events**| `GET` | `/event` | `getEvents` | `offset`, `limit` (Query) | `PageResponseEventListResponse` |
| | `POST` | `/event` | `createEvent` | `CreateEventRequest` (Body) | `EventResponse` |
| | `GET` | `/event/{eventId}` | `getEventById` | `eventId` (Path, int64) | `EventResponse` |
| | `PUT` | `/event/{eventId}` | `updateEvent` | `eventId` (Path), `UpdateEventRequest` | `EventResponse` |
| | `DELETE`| `/event/{eventId}` | `cancelEvent` | `eventId` (Path, int64) | `OK` |
| | `POST` | `/event/{id}/comment` | `comment` | `id` (Path), `EventCommentRequest` | `EventCommentResponse` |
| | `POST` | `/event/{eventId}/attend` | `joinEvent` | `eventId` (Path, int64) | `OK` |
| | `DELETE`| `/event/{eventId}/leave` | `leaveEvent` | `eventId` (Path, int64) | `OK` |
| | `POST` | `/event/{id}/question` | `askQuestion_1` | `id` (Path), `QuestionRequest` | `Object {key, value}` |
| | `PUT` | `/event/{id}/question` | `answer_1` | `id` (Path), `AnswerRequest` | `OK` |
| **Chat System** | `GET` | `/chat/handshake/{handshakeId}`| `getChatByHandshake` | `handshakeId` (Path, int64) | `ChatResponse` |
| | `POST` | `/chat/{chatId}/message` | `sendMessage` | `chatId` (Path), `ChatMessageRequest` | `ChatMessageResponse` |
| | `GET` | `/chat/{chatId}/messages` | `getMessages` | `chatId` (Path, int64) | `array<ChatMessageResponse>` |
| | `PUT` | `/chat/{chatId}/read` | `markAsRead_1` | `chatId` (Path, int64) | `OK` |
| | `GET` | `/chat/unread` | `getUnreadCount_1` | None | `int64` (Count) |
| **Semantic Tags** | `GET` | `/tag/{id}` | `getEntityById` | `id` (Path, string/QID) | `TagDTO` |
| | `GET` | `/tag/search` | `search` (Wikidata autocomplete)| `q` (Query), `limit` (Query) | `array<TagDTO>` |
| **Notifications** | `GET` | `/inbox` | `getUserNotifications` | None | `array<NotificationResponse>` |
| | `GET` | `/inbox/count` | `getUnreadCount` | None | `int64` (Count) |
| | `PUT` | `/inbox/{notificationId}/read`| `markAsRead` | `notificationId` (Path, int64)| `OK` |
| | `PUT` | `/inbox/read-all` | `markAllAsRead` | None | `OK` |
| **Reporting** | `POST` | `/report` | `send` (Report content/user) | `SendReportRequest` (Body) | `OK` |
| **Gamification** | `GET` | `/badges` | `getBadgesSince` | None | `array<int32>` |
| | `POST` | `/badges` | `sendBadges` | `BadgeRequest` (Body) | `OK` |
| | `GET` | `/badges/user/{id}` | `getUserBadges` | `id` (Path, int64) | `Map<string, int64>` |
| **Admin Operations**| `GET` | `/admin/user` | `getAllUsers` | None | `array<AdminUserRecord>` |
| | `GET` | `/admin/user/{userId}` | `setUser` (Update Role/Active status)| `userId` (Path), `active`, `role` | `OK` |
| | `GET` | `/admin/user/{userId}/warnings`| `getUserWarnings` | `userId` (Path, int64) | `array<AdminWarningRecord>` |
| | `POST` | `/admin/user/{userId}/warn` | `warnUser` | `userId` (Path), `WarnUserRequest`| `OK` |
| | `GET` | `/admin/service` | `getActiveServices` | None | `array<AdminServiceRecord>` |
| | `GET` | `/admin/service/{serviceId}`| `closeService` (Force close) | `serviceId` (Path), `cancelled` | `OK` |
| | `GET` | `/admin/handshake` | `getActiveHandshakes` | None | `array<AdminHandshakeRecord>` |
| | `GET` | `/admin/forum-post/{id}` | `getForumPostInfo` | `id` (Path, int64) | `Map<string, int64>` |
| | `GET` | `/admin/timebank` | `getCompletedTransactions` | None | `array<AdminTimebankRecord>`|
| | `GET` | `/admin/report` | `getReports` (View open reports) | None | `array<AdminReportRecord>` |
| | `PUT` | `/admin/report/{reportId}` | `resolveReport` (Take action) | `reportId` (Path), `status`, `resolution` | `OK` |
| | `DELETE`| `/admin/content` | `deleteContent` (Moderation) | `targetId` (Query), `targetType` | `OK` |
| **Geocoding** | `GET` | `/geo/reverse` | `reverse` (OSM Nominatim bridge)| `lat` (Query), `lon` (Query) | `Map<string, string>` |

---

## 12. Test Results

The codebase follows the test plan defined in the [Milestone 2 review](https://github.com/umutsevdi/hive1/wiki/13-Milestone-2-Review#testing), extended in Sprint 9–10 with new service classes (admin, reporting, recommendation, warning) and Playwright end-to-end tests.


### General Test Plan

| Layer | Strategy | Tools |
|-------|----------|-------|
| **Back-end** | Unit tests per service class with mocked repositories; state machine logic tested independently | JUnit 5, Mockito, Spring Boot Test, JaCoCo |
| **Front-end (web)** | Unit tests for key page components | Vitest, React Testing Library |
| **Front-end (web) e2e** | End-to-end browser tests for critical user journeys: register/login, service search and filtering, full handshake lifecycle (request → negotiate → accept → review), and admin moderation actions | Playwright |
| **Shared utilities** | Unit tests for geohash, date formatting, and handshake state helpers | Vitest |
| **Mobile** | Manual testing on physical device and Android emulator | Expo Go, Android Emulator |

### 12.1 Backend Unit Tests & Coverage

**Tooling:** JUnit 5 · Mockito · Spring Boot Test · H2 (in-memory) for repository slices · **JaCoCo** for coverage. Coverage excludes `controller/`, `mapper/`, `model/` and `repository/` packages (configured in `pom.xml`) to focus on business logic only.

**How to reproduce locally:**
```bash
cd backend/Hive1
./mvnw clean test jacoco:report
# HTML coverage report:
#   backend/Hive1/target/site/jacoco/index.html
```

**CI integration**

Every PR against `development` or `master` triggers [`.github/workflows/tests.yml`](https://github.com/umutsevdi/hive1/blob/master/.github/workflows/tests.yml), which:
1. Sets up JDK 21 and Maven cache.
2. Sources `test.env`.
3. Runs `mvn clean test jacoco:report`.
4. Parses `target/site/jacoco/jacoco.xml` and **posts a per-package coverage table as a PR comment**.
5. Publishes the JaCoCo HTML report and the Surefire `*.txt` results as workflow artifacts.

**Backend Test Results:** 

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/3caec006-5d3d-4d8e-85e3-cdba5a7fcb9a" />

### 12.2 Frontend & Shared Unit Tests

### Web Test Run Summary

Command: `yarn workspace @hive1/web test`

| Metric | Result |
|---|---:|
| Test runner | Vitest v4.0.18 |
| Coverage provider | v8 |
| Workspace | `@hive1/web` |
| Test files | 13 |
| Passed test files | 11 |
| Failed test files | 2 |
| Total tests | 32 |
| Passed tests | 30 |
| Failed tests | 2 |

### Test Suites

| Status | Test file | Tests | Failed | Duration |
|---|---|---:|---:|---:|
| ✅ Passed | `CreateThreadDialog.test.tsx` | 2 | 0 | 449ms |
| ✅ Passed | `LoginPage.test.tsx` | 2 | 0 | 385ms |
| ✅ Passed | `ReviewPage.test.tsx` | 2 | 0 | 470ms |
| ✅ Passed | `EventsPage.test.tsx` | 2 | 0 | 448ms |
| ✅ Passed | `RegisterPage.test.tsx` | 2 | 0 | 597ms |
| ✅ Passed | `CreateServicePage.test.tsx` | 2 | 0 | 1227ms |
| ❌ Failed | `HomePage.test.tsx` | 2 | 1 | 1507ms |
| ✅ Passed | `CreateEventPage.test.tsx` | 2 | 0 | 884ms |
| ❌ Failed | `ServiceDetailPage.test.tsx` | 2 | 1 | 445ms |
| ✅ Passed | `EventDetailPage.test.tsx` | 3 | 0 | 853ms |
| ✅ Passed | `ProfilePage.test.tsx` | 1 | 0 | 355ms |
| ✅ Passed | `CommonsPage.test.tsx` | 2 | 0 | 464ms |
| ✅ Passed | `HandshakesPage.test.tsx` | 8 | 0 | 1323ms |

## Failed Tests

| Test file | Failed test | Duration |
|---|---|---:|
| `HomePage.test.tsx` | `hits search and prints at least one card title` | 1327ms |
| `ServiceDetailPage.test.tsx` | `renders title + blurb from the payload` | 153ms |

## Slowest Test Files

| Rank | Test file | Duration |
|---:|---|---:|
| 1 | `HomePage.test.tsx` | 1507ms |
| 2 | `HandshakesPage.test.tsx` | 1323ms |
| 3 | `CreateServicePage.test.tsx` | 1227ms |
| 4 | `CreateEventPage.test.tsx` | 884ms |
| 5 | `EventDetailPage.test.tsx` | 853ms |

### Utils Test Summary

Command: `yarn workspace @hive1/shared test`

| Metric | Result |
|---|---:|
| Test file | `src/utils.test.ts` |
| Test files | 1 passed / 1 total |
| Tests | 10 passed / 10 total |
| Test duration | 4ms |
| Total duration | 409ms |
| Start time | 14:30:37 |


## Frontend / UI tests (Playwright)

Command: `yarn workspace @hive1/web test:ui`

### Summary

- **Passed:** 21 ✅
- **Failed:** 0 ❌
- **Skipped:** 0 ⏭️
- **Flaky:** 0
- **Duration:** 33.7 s

### UI tests by file

#### AdminDashboard.test.tsx

- ✅ `Admin dashboard loads and all tabs list mocked data` (3386 ms)

#### EventCreateFlow.test.tsx

- ✅ `Create an event via Add Event button and return to list and check if the event is created` (4263 ms)

#### EventDetailAttendance.test.tsx

- ✅ `Joining an event increases attendee count, leave decreases it` (2151 ms)

#### EventDetailQuestion.test.tsx

- ✅ `Post a question and see it listed` (1828 ms)

#### EventPage.test.tsx

- ✅ `Events page renders community events list and Add Event button` (1674 ms)

#### CreateForum.test.tsx

- ✅ `Thread + post a reply (question) and see it in the thread` (2289 ms)

#### ForumPage.test.tsx

- ✅ `Forums page (The Commons) displays thread actions` (1616 ms)

#### HandshakeFlows.test.tsx

- ✅ `Handshakes: single scenario covers accept, date, reject, confirm, withdraw and completed` (3616 ms)

#### ReviewFlow.test.tsx

- ✅ `Review flow: both provider and seeker review, then handshake becomes REVIEWED` (11517 ms)

#### StartHandshake.test.tsx

- ✅ `Home: open a listed service and start a handshake` (4610 ms)

#### CreateServiceValidation.test.tsx

- ✅ `Create Service: Create Offer stays disabled until schedule + all required fields` (2463 ms)

#### HomePage.test.tsx

- ✅ `Home page lists services in the grid and sidebar` (1845 ms)

#### HomePageCreateService.test.tsx

- ✅ `Home: Add Service creates an offer and the new card appears on Discover` (4054 ms)

#### LoginPage.test.tsx

- ✅ `Login page displays the sign-in form` (1737 ms)

#### OtherUserView.test.tsx

- ✅ `Other user profile shows profile content but hides edit profile button` (2037 ms)

#### ProfileView.test.tsx

- ✅ `Profile view shows badges, bio, edit dialog, reviews and services` (2361 ms)

#### EventQuestions.test.tsx

- ✅ `User posts a question on event detail` (1914 ms)

#### ForumQuestions.test.tsx

- ✅ `User posts a reply question in thread` (2017 ms)

#### ServiceQuestions.test.tsx

- ✅ `User posts a question on service detail` (2091 ms)

#### RegisterPage.test.tsx

- ✅ `Register flow creates account, signs in, and lands on home` (2196 ms)
- ✅ `Register shows error for invalid email input` (2035 ms)


## 13. Known Limitations

### 1. Semantic Tag Coverage - Narrow Tag Pool

The semantic tag system is backed by a **local mirror of Wikidata**, populated at application boot rather than queried live per request. The pipeline has three pieces:

1. **Hard-coded root categories.** On boot, `CreateWikidataEntries` feeds `TagService.saveWikidataMirror(...)` a hard-coded list of **24 root Wikidata QIDs** representing the **broad ** domains we expect users to use (`Q21198` *computer science*, `Q735` *art*, etc.)
2. **Parametric fetch per root.** For each root QID (broad category), `WikidataClient.getEntitiesInCategory` calls the Wikidata MediaWiki API with the filter `haswbstatement:P279=<root>|P31=<root>` (subclass-of OR instance-of), then resolves labels and descriptions via `wbgetentities`. The response is capped by the **parametric limit `hive.wikidata.limit`** (default `100`, configured in `application-base.yaml`). List articles, Wikimedia categories, templates and labels containing a year are filtered out before persistence.
3. **One-shot seed + cached lookups.** `saveWikidataMirror` short-circuits if `tagRepository.count() > 0`, so the network fetch only happens on a cold database. At runtime, tag autocomplete, recommendation matching, and search filters all read from the local mirror through `TagService.search` / `TagService.getEntityById`, with Spring `@Cacheable` on the hot paths.

**Known limitation - narrow tag pool.** The 24 hard-coded root categories turned out to be a smaller seed than the user-facing variety of interests we wanted to support. As a result, the available tag pool is bounded and a few niche interests cannot be tagged with their most precise Wikidata QID. Users currently fall back to the closest available parent label. We believe that the semantic logic itself is sound: every persisted tag is a valid Wikidata entity, parent-child relationships (`parentId`) are preserved, and search/recommendation behave consistently across the mirror. Broadening coverage is a configuration change rather than an architectural one. However, we could not add more categories before the deadline

### 2. Reviewing a Service With Multiple Takers

**Symptom.** When a service has had more than one completed handshake (multiple seekers have taken the same Offer), the **second taker's** attempt to submit a review via `POST /api/handshake/review` fails with HTTP 500.

**Root cause.** `HandshakeRepository.findByServiceAndUser` (lines 32–38) is declared to return `Optional<HandshakeEntity>`, but its JPQL filter is:

```jpql
WHERE h.service.id = :serviceId
  AND (h.sender.id = :userId OR h.owner.id = :userId)
```

**Status.** Known bug, not fixed before the deadline. The single-taker review path is unaffected; only services with two or more completed handshakes for the same provider trigger the failure.

---

*Prepared by Group 1 - Umut Can Sevdi · Eylül Erdinç · Rumeysa Akgün İleri · Selman Esat Doğan - for SWE574 (Spring 2026).*
