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
| 11 | Pre-release v0.1 (Customer Milestone 1) | Completed | [Release: customer-milestone-1](https://github.com/umutsevdi/hive1/releases/tag/customer-milestone-1) |
| 12 | Pre-release v0.2-alpha (Customer Milestone 2) | Completed | [Release: customer-milestone-2](https://github.com/umutsevdi/hive1/releases/tag/customer-milestone-2) |
| 13 | Final Release | Completed | [Release: v0.9](https://github.com/umutsevdi/hive1/releases/tag/v0.9), deployed at https://hive1.umutsevdi.com |
| 14 | Source Code (monorepo: web, mobile, shared, backend) | Completed | https://github.com/umutsevdi/hive1 |
| 15 | API Documentation (OpenAPI / Swagger) | Completed | `/docs/swagger-ui.html` on the running backend |
| 16 | Deployed Web Application | Completed | https://hive1.umutsevdi.com |
| 17 | Android Mobile Application (Expo / EAS APK) | Completed | EAS build, Final APK Located in: [Release: v0.9](https://github.com/umutsevdi/hive1/releases/tag/v0.9) |
| 18 | Demo Video | Completed | See [Section 3](#3-demo-video) |
| 19 | Final Project Report (this document) | Completed | [`Final Project Report`](https://github.com/umutsevdi/hive1/wiki/17-Final-Project-Report) |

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
  - YouTube (unlisted): *eklenecek*

---

## 4. Demo User Credentials

Use any of the following demo accounts at https://hive1.umutsevdi.com (or in the mobile APK).

| Role | Email | Nickname | Password | Notes |
|------|-------|----------|----------|-------|
| Community member | `community@hive1.test` | `community` | `Hive1Demo!` | Active on The Commons forum |
| Admin / Moderator | `admin@hive1.test` | `admin` | `Hive1Demo!` | Access to the Admin Panel |

> TO-DO: Değişecek.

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

Status as of the **final release**, building on the [Milestone 2 status table](https://github.com/umutsevdi/hive1/wiki/13-Milestone-2-Review#requirements) plus Sprint 9–10 work (admin panel, recommendation engine, reporting, warnings, etc.).
BURASI DEĞİŞECEK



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
4. Either side can keep proposing until both agree — at which point the handshake is **CONFIRMED**, the Seeker’s hours are **frozen**, and a private chat opens.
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

The API is documented live via **Springdoc-OpenAPI**. When the backend is running:

DEĞİŞECEK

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

**Service classes under test (`backend/Hive1/src/test/java/com/hive1/app`):**

| Service area | Test file |
|---|---|
| Account | `account/service/UserServiceTest.java` |
| Analytics | `analytics/UserScoreUtilsTest.java` |
| Chat | `chat/ChatServiceTest.java` |
| Events | `events/EventServiceTest.java` |
| Forum | `forum/service/ForumServiceTest.java` |
| Notifications | `notification/service/NotificationServiceTest.java` |
| Reporting | `reporting/ReportServiceTest.java` |
| Services / Badge | `services/badge/service/BadgeServiceTest.java` |
| Services / Handshake (state machine) | `services/handshake/HandshakeServiceTest.java`, `HandshakeTaskExecutorTest.java`, `model/HandshakeStateTest.java` |
| Services / Review | `services/review/service/ReviewServiceTest.java` |
| Services / Recommendation | `services/service/service/RecommendationServiceTest.java` |
| Services / Search | `services/service/service/SearchServiceTest.java` |
| Services / Core | `services/service/service/ServiceServiceTest.java` |
| Tags | `tag/TagServiceTest.java` |
| TimeBank | `timebank/service/TimebankServiceTest.java` |
| Warnings | `warning/WarningServiceTest.java` |

**How to reproduce locally:**
```bash
cd backend/Hive1
./mvnw clean test jacoco:report
# HTML coverage report:
#   backend/Hive1/target/site/jacoco/index.html
```

**CI integration.** 

Every PR against `development` or `master` triggers [`.github/workflows/tests.yml`](https://github.com/umutsevdi/hive1/blob/master/.github/workflows/tests.yml), which:
1. Sets up JDK 21 and Maven cache.
2. Sources `test.env`.
3. Runs `mvn clean test jacoco:report`.
4. Parses `target/site/jacoco/jacoco.xml` and **posts a per-package coverage table as a PR comment**.
5. Publishes the JaCoCo HTML report and the Surefire `*.txt` results as workflow artifacts.

Latest measured coverage on the `customer-final` branch (from the JaCoCo report posted by CI):


### 12.2 Frontend & Shared Unit Tests

**Web (`apps/web`):** Vitest + React Testing Library, with **V8 coverage** wired into `yarn test` (which also invokes `node test/scripts/generate-test-report.mjs`). The directory `apps/web/src/features/*` is the primary target; current coverage is concentrated on:

- `CommonsPage` – forum browse / create.
- `HandshakesPage` – handshake list and state transitions.

**Shared (`apps/shared`):** Vitest covering platform-independent logic:
- Geohash encode/decode and proximity radius math.
- Date formatting / range comparison helpers.
- Handshake state transition helpers (mirror of the backend state machine).

**End-to-end (`apps/web`):** Playwright is configured (`playwright.config.ts`, `test/` directory and `test-results/` output) and exposes scripts:
- `yarn test:ui` — headless run with HTML report.
- `yarn test:ui:headed`, `:debug`, `:browser` — interactive variants.
- `yarn test:all` — runs Vitest + Playwright and emits a combined report.

**How to reproduce:**
```bash
cd apps
yarn install
yarn workspace @hive1/shared build
yarn workspace @hive1/shared test               # shared unit tests
yarn workspace @hive1/web test                  # vitest + coverage
yarn workspace @hive1/web test:ui               # playwright (headless)
```

**Coverage caveat**

 As documented in the M2 review and tracked in **[issue #298](https://github.com/umutsevdi/hive1/issues/298)**, frontend test coverage is the weakest leg of the test pyramid. It improved during Sprints 9–10 (Playwright suites added for the auth, handshake and admin flows) but remains lower than the backend. Mobile tests remain manual.

---

*Prepared by Group 1 - Umut Can Sevdi · Eylül Erdinç · Rumeysa Akgün İleri · Selman Esat Doğan - for SWE574 (Spring 2026).*
