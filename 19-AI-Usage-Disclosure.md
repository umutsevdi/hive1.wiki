# AI Usage Disclosure

All use of AI-assisted tools in this project is documented below.

This requirement applies to:

- Source code
- Documentation
- Test cases
- Test data
- Synthetic or mock data
- UI/UX designs
- Prototypes

For each use of AI, the following is specified:

- **Tool used** 
- **Task performed**
- **Level of reliance** - Suggestion only / Partial generation / Major generation
- **How the generated output was validated or modified**

---

## Tools Used Across the Project

| Tool | Purpose |
|------|---------|
| **Figma Make** | UI/UX design generation and visual prototyping |
| **Claude Code** | AI coding assistant used inside the terminal for code generation, refactoring and debugging |
| **OpenCode** | AI coding assistant used as an alternative agent during development |
| **Cursor** | AI-enabled IDE used by team members for inline code suggestions and chat-based edits |

No AI tool was given autonomous write access to the production environment. All AI generated artifacts were reviewed by a human author before being committed.

---

## Disclosure Log

### 1. UI / UX Design and Visual Prototyping (Figma Make)

- **Tool used:** Figma Make
- **Task performed:** Generating initial UI mockups, page layouts, color palettes (yellow theme) and visual styles for the web app ( Home page service cards, Admin Dashboard, Onboarding flow, Profile, Handshake chat layout, TimeBank page, Commons forum).
- **Level of reliance:** Major generation (visual designs), Partial generation (layout structure of screens)
- **Validation / modification:** The team started from the code that Figma Make generated for each screen and modified it manually. We ported it into the project's React structure for web and React Native for mobile. Components were further reworked during implementation to fit real data, edge cases and platform constraints (mobile constraints, MUI theme). Frequently repeated UI patterns (suchb as avatars, service cards, sticky gradient headers, image pickers, guide flow steps, report buttons, tab panels) were factored out by hand into reusable components.

### 2. Web Frontend Styling and Components (Claude Code / Cursor / OpenCode)

- **Tool used:** Claude Code, Cursor, OpenCode
- **Task performed:** Refining MUI-based React components under `apps/web/src/components` and `apps/web/src/features` including `ServiceCard`, `ServiceMap`, `ServiceFilter`, `AdminDashboardPage`, `AppLayout`, `Sidebar`, `NotificationsPanel`, `OnboardingFlow`, `HandshakeMessageList`, `EarnedBadgesModal`, `GuideFlow` walkthroughs, and the `StickyGradientHeader`. AI was used heavily for MUI styling, `sx` prop usage, gradient backgrounds, responsive `Stack`/`Grid` layouts, hover/active states, dialog transitions, and skeleton loaders.
- **Level of reliance:** Partial generation (most styling heavy components were AI-drafted, then edited), Suggestion only (human writing- AI cleanup)
- **Validation / modification:** Every generated component was reviewed by the assigned developer. Styling was tweaked manually for theme consistency and to match Figma Make references. Components were verified in the browser against the running backend before merging.

### 3. Mobile App Screens and Styling (Claude Code / Cursor)

- **Tool used:** Claude Code, Cursor
- **Task performed:** Building React Native screens and components under `apps/mobile/src` including navigation stack, screens for services, handshakes, profile, events, and the Commons forum, plus theme tokens in `apps/mobile/src/theme`. Heavy AI assistance on `StyleSheet` definitions, `SafeAreaView` usage and platform specific tweaks (creating the android build guide for ourselves `apps/mobile/BUILD_ANDROID.md`).
- **Level of reliance:** Partial generation (UI layout and styling), Suggestion only (navigation flow, native module wiring)
- **Validation / modification:** All screens were run on physical and emulated devices (Android APK build). Issues such as the image upload bug in APK builds (commit `90b7f31`) and event form image persistence (commit `ed7dc66`) were caught during manual QA and fixed.

### 4. Backend (Spring Boot / Java) Code

- **Tool used:** Claude Code, Cursor, OpenCode
- **Task performed:** Drafting controllers, services, repositories, and JPA entities under `backend/Hive1/src/main/java/com/hive1/app/**`. AI assisted with JPQL queries, entity index annotations, and DTO/mapper boilerplate.
- **Level of reliance:** Minor generation (boilerplate, repository queries, mappers), Suggestion only (chatted with AI about the general ideas such as badge awarding system)
- **Validation / modification:** Each module was reviewed for correctness against the SRS and tested locally. Business critical logic (TimeBank balance limits, scoring formula in `UserScoreUtils` / `RecommendationService`) was written by team members to match the agreed design. This is the least AI-reliant part of the project.

### 5. Unit and UI Tests

- **Tool used:** Claude Code, Cursor
- **Task performed:** Generating Vitest + React Testing Library tests under `apps/web/test/unit-test` and `apps/web/test/ui-test`, covering `HomePage`, `LoginPage`, `ProfilePage`, `CreateServicePage`, `CreateEventPage`, `CreateThreadDialog`, `HandshakesPage`, `EventDetailPage`, `CommonsPage`, and admin dashboard flows.
- **Level of reliance:** Partial generation
- **Validation / modification:** AI generated test scaffolds  were edited to use the real `@hive1/shared` API mocks and to assert against actual UI behavior. Results are tracked in `apps/web/test/TEST_RESULTS.md`.

### 6. Synthetic / Seed Data

- **Tool used:** Claude Code, ChatGPT
- **Task performed:** Producing the dev dataset in `docs/fake_data.sql`. This was only a development dataset. It was not used during the final demo, and it does not currently work. It was used solely during development.
- **Level of reliance:** Major generation (narrative content, names, bios, service titles, descriptions)

### 7. Documentation and Reports

- **Tool used:** Claude Code, ChatGPT
- **Task performed:** Drafting and reformatting wiki pages, milestone reports (`reports/m2_group1.md`, `reports/final_requirements.md`), the requirements traceability table, the build setup docs (`apps/mobile/BUILD_ANDROID.md`).
- **Level of reliance:** Partial generation
- **Validation / modification:** Every document was reviewed against the actual codebase.
---

## Summary of Reliance

| Area | Primary level of reliance |
|------|---------------------------|
| Web frontend styling and layout | Partial generation (heavy) |
| Mobile app screens and styling | Partial generation (heavy) |
| Backend controllers / repositories / DTOs | Partial generation (minimal) |
| Business logic (TimeBank, handshake, scoring) | Suggestion only |
| Database schema | Suggestion only |
| UI/UX visual design | Major generation (Figma Make) |
| Synthetic seed data | Major generation |
| Unit and UI tests | Partial generation (heavy) |
| Documentation and reports | Partial generation (minimal) |

