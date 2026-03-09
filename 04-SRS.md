# Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Purpose
The purpose of this SRS is to define the requirements for The Hive, a community-oriented, open-source service exchange platform. It specifies the system’s functionality, user roles, constraints, and interfaces to guide design, development, and validation. This document is intended for developers and community moderators.

### 1.2 Scope
The Hive provides a digital platform where community members can exchange non-commercial services and support one another. Users can post and browse offers and requests organized by location and category, discovering opportunities nearby through semantic tags. The system operates on a TimeBank model, where one hour of contribution equals one credit. The platform emphasizes equality, reciprocity, and accessibility, without involving monetary transactions, paid promotions or commercial integrations.

### 1.3 Definitions, Acronyms and Abbreviations

| Term | Definition |
|------|-------------|
| Provider | A user who creates and offers a service to others within the community. |
| Seeker | A user who searches for and requests available services offered by providers. |
| Offer | A service listing created by a provider, describing the type of activity they are willing to provide. |
| Request | A service post created by a seeker, describing the type of assistance or experience they would like to receive. |
| TimeBank | Virtual credit system where 1 hour of service equals 1 credit. |
| Handshake | The mutual acceptance process between provider and seeker. |
| Admin Panel | Moderation interface for community oversight. |
| Semantic Tag | Keyword describing a service. |
| Service Map | The interactive map interface within The Hive that visualizes available offers and requests based on users’ approximate locations. |
| Badge | A symbolic recognition displayed on user profiles to represent milestones or participation. |
| The Commons | A shared community forum within The Hive where members can engage in open discussions, share ideas, organize activities, and build connections beyond individual Offers and Requests. |

### 1.4 References
- IEEE 830-1998 / Recommended Practice for Software Requirements Specifications  

### 1.5 Overview
This document proceeds with Section 2, which provides a general overview of the system and its environment. Section 3 specifies the functional, non-functional, and interface requirements. Section 4 includes the glossary and additional materials.

---

## 2. Overall Description

### 2.1 Product Perspective
The Hive is a web-based standalone application designed as an open community platform. It connects individuals through an interactive Service Map where users post their offers and requests. It integrates with Wikidata for semantic tagging and includes an Admin Panel for moderation. The system depends on internet connectivity and web browsers.

### 2.2 Product Functions
- Post, search, and filter offers and requests using semantic tags  
- Interactive map visualization of services  
- Handshake mechanism (mutual acceptance between Provider and Seeker)  
- Messaging (synchronous and asynchronous)  
- TimeBank credit management (earn, spend, and track hours)  
- User dashboard with active offers, requests, and transaction history  
- User profiles with bios, transaction history, and feedback  
- Admin Panel for community oversight, incident reporting, and user moderation  
- Rating and comment system for completed exchanges  
- Badge system recognizing engagement levels  
- Community forum (The Commons) for open discussions, idea sharing, and collaboration beyond individual Offers and Requests.

### 2.3 User Characteristics
- **Community Members:** General users, non-technical people. They can offer or request services.  
- **Admins:** Responsible for managing reports, user bans, and service validation.  
- **Developers:** Technically skilled contributors maintaining the open-source platform.  

### 2.4 Constraints
- **Privacy:** Users’ exact locations are not shared publicly. Only province and district information are visible until the handshake occurs.  
- **Technology:** The system is a web-based platform with a responsive user interface, designed to function seamlessly across desktop and mobile browsers.  
- **Regulation:** The platform must comply with data protection and digital community standards including KVKK.  
- **Timing:** Core user interactions should respond within 3 seconds.  
- **Hardware:** Access requires an internet-connected device equipped with a modern web browser. No specialized hardware is needed.  
- **Design:** The system architecture must remain open-source, modular, and accessible to support transparency and maintainability.  

### 2.5 Assumptions and Dependencies

**Assumptions**
- Users have reliable internet access and use compatible web browsers.  
- Participants are expected to behave responsibly and respectfully in alignment with community guidelines.  
- Administrators remain active in ensuring community safety and platform oversight.  
- Users possess basic digital literacy to navigate and use the system.  

**External Dependencies**
- **Wikidata API:** Required for retrieving and managing semantic tags that classify offers and requests.  
- **TimeBank Module/API:** Required for handling credit transactions, balances, and exchange records.  
- **Third-Party Hosting Services:** Dependence on web hosting providers for uptime and performance.  
- **Map Data Provider:** Required for rendering the Service Map and geolocating offers and requests.  

---

## 3. Specific Requirements 

### 3.1 Functional Requirements

### A. Community Scope & Roles
| ID | Requirement | Priority |
|---|---|---|
| FR-A1 | The system owner shall be able to assign and revoke **admin privileges** for community members. | High |
| FR-A2 | Visitors must create an account and authenticate to participate (participation requires login). | High |

### B. User Registration, Identity & Account Lifecycle
| ID | Requirement | Priority |
|---|---|---|
| FR-B1 | The system shall allow new users to register using a **valid email address** and password. | High |
| FR-B2 | The system shall require identity verification via **email** during sign-up. | High |
| FR-B3 | The system shall allow users to deactivate their accounts. | Low |

### C. Profiles & User Dashboard
| ID | Requirement | Priority |
|---|---|---|
| FR-C1 | Users shall have a profile page including: full name, photo, short biography, interests (tags), and location. | High |
| FR-C2 | Users shall be able to edit their profile including name, bio, location, and interested tags. | High |
| FR-C3 | Users shall be able to view other users’ profiles including contributions and public reputation indicators (ratings/badges). | Medium |
| FR-C4 | The system shall display a user’s TimeBank balance on their profile/dashboard. | High |
| FR-C5 | The system shall provide a user notification center showing recent changes, and actions to take. | Medium |

### D. Offers / Requests Posting & Management
| ID | Requirement | Priority |
|---|---|---|
| FR-D1 | Users shall be able to create posts as either **Offer** (provide service) or **Request** (receive service). | High |
| FR-D2 | Users shall be able to edit and delete **only their own** Offers and Requests. | High |
| FR-D3 | Offers and Requests shall include at minimum: title, description, type (offer/request), location, number of participants, **duration in hours**, availability window, and tags. | High |
| FR-D4 | The system shall automatically archive expired Offers and Requests. | Medium |
| FR-D5 | Individual post pages shall be viewable with full details, participants, and discussions. | High |

### E. Semantic Tagging
| ID | Requirement | Priority |
|---|---|---|
| FR-E1 | The system shall require at least **one semantic tag** when creating an Offer/Request. | High |
| FR-E2 | Tags shall be shown as filterable elements in search and on the Service Map. | High |
| FR-E3 | Tag selection shall be supported via an external semantic source. | Medium |

### F. Search, Filter, Sort & Discovery
| ID | Requirement | Priority |
|---|---|---|
| FR-F1 | The home page shall display active Offers/Requests. | High |
| FR-F2 | Users shall be able to search, filter, and sort Offers/Requests by: tags, location, distance, type (offer/request), date and text description.| High |
| FR-F3 | Search results shall display: title, image, type, location, tags. | Medium |

### G. Interactive Service Map
| ID | Requirement | Priority |
|---|---|---|
| FR-G1 | The system shall display Offers/Requests on an interactive map using users’ **approximate** locations. | High |
| FR-G2 | The map shall support clustering of posts for readability. | Medium |

### H. Participation Requests, Handshake & Exchange Lifecycle
| ID | Requirement | Priority |
|---|---|---|
| FR-H1 | Seekers shall be able to initiate handshakes with a Provider for a specific Offer. | High |
| FR-H2 | Providers shall be able to accept or decline incoming participation requests. | High |
| FR-H3 | When both parties accept, the system shall create a **confirmed handshake** linking the Offer and the Seeker. | High |
| FR-H4 | The system shall support a negotiation mechanism (a time-boxed deal proposal) to formalize terms. | Medium |

### I. Messaging & Notifications
| ID | Requirement | Priority |
|---|---|---|
| FR-I1 | The system shall support two messaging modes: **public asynchronous threads** under Offers/Requests and **private direct messages** between matched users. | High |
| FR-I2 | Services shall have a publicly available Q&A where users can post questions and OP can answer them. | High |
| FR-I3 | Private messaging (“negotiation chat”) shall be available between the Provider and accepted participant(s) once a handshake is established. | High |
| FR-I4 | Users shall receive notifications for new messages. | Medium |
| FR-I5 | Users shall be able to report messages; admins shall be able to remove content that violates guidelines. | High |
| FR-I6 | Users shall receive notifications when an opened forum thread receives a reply. | Medium |
| FR-I7 | Users shall receive notifications when a forum thread they participated receives a reply. | Medium |
| FR-I8 | Users shall receive notifications upon completion of Offers and Requests they are attending. | Medium |


### J. TimeBank Rules, Balance Limits & Transactions
| ID | Requirement | Priority |
|---|---|---|
| FR-J1 | Each newly registered user shall be credited with **3 initial TimeBank hours** upon successful registration. | High |
| FR-J2 | The system shall record completed exchanges in **hours** and store the agreed duration for each exchange. | High |
| FR-J3 | TimeBank transactions shall be processed in **whole-hour units only** (no fractional hours). | High |
| FR-J4 | When a service request is accepted, the system shall **reserve/freeze** the corresponding hours from the Seeker as “Pending Credit” until completion or cancellation. | High |
| FR-J5 | Upon mutual confirmation of completion, the system shall deduct the agreed hours from the Seeker and add the same hours to the Provider. | High |
| FR-J6 | The system shall prevent users with **zero available balance** from making new requests unless they earn additional hours. | Medium |
| FR-J7 | Users with **over 10 hours stored** shall not be able to create new Offers, while still being able to participate per policy. | Medium | 
| FR-J8 | The system shall display each user’s transaction history on their profile. | High |
| FR-J9 | Admins shall be able to view global TimeBank transactions across the system. | Low |

### K. Completion Confirmation, Ratings, Reviews, Reputation & Badges
| ID | Requirement | Priority |
|---|---|---|
| FR-K1 | Both Provider and Seeker shall be able to confirm a service as completed after the agreed date has passed (mutual confirmation triggers the TimeBank transfer). | High |
| FR-K2 | After completion, both parties shall be able to rate and review the exchange and leave comments. | High |
| FR-K3 | The review scale shall support delivery outcomes (Not Delivered / Delivered). | High |
| FR-K4 | Ratings/reviews shall be stored and displayed publicly on user profiles. | Medium |
| FR-K5 | The system shall award badges for milestones (e.g., newcomer, 10 completed exchanges, community helper). | Medium |
| FR-K6 | Users shall be able to filter Offers/Requests by badge category. | Medium |

### L. Reporting, Moderation & Admin Panel
| ID | Requirement | Priority |
|---|---|---|
| FR-L1 | Users shall be able to report inappropriate content or behavior. | High |
| FR-L2 | The system shall log all reports with resolution status for audit purposes. | Medium |
| FR-L3 | Admins shall access an Admin Panel to view user statistics, active Offers/Requests, and relevant threads needed for moderation. | High |
| FR-L4 | Admins shall be able to issue warnings, suspend/deactivate accounts, and remove content that violates guidelines. | High |
| FR-L5 | Users shall be required to digitally acknowledge system warnings detailing community guidelines. | Medium |

### M. Community Forum “The Commons”
| ID | Requirement | Priority |
|---|---|---|
| FR-M1 | The system shall provide a dedicated community forum (“The Commons”) for general discussion beyond specific Offers/Requests. | High |
| FR-M2 | Users shall be able to create threads with title, description, and tags; post comments; reply in threads.| Medium |
| FR-M3 | Admins shall oversee The Commons and be able to remove posts and close threads to maintain respectful communication. | High |

### N. Onboarding Module
| ID | Requirement | Priority |
|---|---|---|
| FR-N1 | The system shall display a short preference-identification screen during onboarding (e.g., single-question interaction). | High |
| FR-N2 | The system shall provide an onboarding experience that creates a perception of value immediately after registration. | High |
| FR-N3 | The system shall promote new users within the community through visibility features. | Medium |
| FR-N4 | The system shall highlight popular or trending services during the first login session. | Medium |

### O. Recommendation Module
| ID | Requirement | Priority |
|---|---|---|
| FR-O1 | The system shall provide personalized recommendations for services based on user preferences and behavior. | High |
| FR-O2 | The system shall use badges, location proximity, and tags derived from TimeBank transactions in calculating the recommendation score. | Medium |
| FR-O3 | The system shall support semantic similarity-based recommendations using tags and contextual matching. | Medium |
| FR-O4 | The system shall display popular tags during the first login to guide new users. | Medium |
| FR-O5 | The system shall support geolocation-based filtering. | Medium |

### 3.3 Non-Functional Requirements

| Category | Requirement |
|---|---|
| Performance | Core user interactions (loading offers/requests, posting services, sending messages) shall respond within **3 seconds under normal load**. |
| Security | All client–server communication shall be transmitted using **HTTPS**. User passwords shall be stored using **secure hashing with salting**. |
| Usability | A new user shall be able to **create their first Offer or Request within 5 minutes of registration** without external documentation. |
| Reliability | The system shall ensure **consistent TimeBank transaction integrity**, preventing loss or duplication of credits. |
| Data Integrity | All TimeBank transactions shall be **logged and auditable**, allowing administrators to review exchange history. |
| Maintainability | The system shall use **modular architecture and documented APIs** to support open-source contributions and independent module updates. |
| Compatibility | The platform shall function correctly on **modern web browsers on desktop and mobile devices** without requiring additional software installation. |


### 3.4 Database Requirements
Database Schema -> https://github.com/umutsevdi/hive1/wiki/10-UML-Diagrams

### 3.5 Design Constraints
- **Backend:** The backend implementation must use Java (Spring Boot).  
- **Database:** The system must use a relational database, specifically PostgreSQL.  
- **Deployment:** The application must be containerized using Docker to enable consistent deployment environments.  
- **Architecture:** The system shall follow a modular architecture separating backend services, frontend clients (web and mobile), shared frontend logic, and data storage layers to support maintainability and code reuse.
- **Version Control:** Source code must be maintained in a Git-based repository to support collaborative development and version tracking.  

---

## 4. Appendices

### 4.1 Glossary

| Term | Definition |
|------|-------------|
| Admin | A user with elevated privileges responsible for monitoring platform activity, reviewing reports and enforcing community guidelines. |
| Badge | A visual marker displayed on a user’s profile that represents milestones, participation, or engagement level. |
| The Commons | A shared forum space within The Hive where members can hold open discussions, share ideas, organize activities and strengthen community bonds. |
| Handshake | The mutual confirmation between a Provider and a Seeker that establishes an agreed-upon service exchange. |
| Offer | A post created by a Provider describing a service, activity, or support they are willing to provide to others. |
| Provider | A user who creates and offers services to others within the community. |
| Request | A post created by a Seeker describing the kind of service or collaboration they wish to receive. |
| Seeker | A user who searches for and requests available services offered by Providers. |
| Semantic Tag | A keyword (sourced from Wikidata) that classifies an Offer or Request, enabling search, filtering and discovery of related services. |
| Service Map | The interactive map interface that displays Offers and Requests based on approximate user locations, allowing geographic filtering and exploration. |
| TimeBank | A virtual credit system where the value of exchanges is measured in time rather than money. One hour of service equals one TimeBank hour. |
| User Dashboard | A personalized interface that shows a member’s active Offers, Requests, TimeBank balance, and transaction history. |

### 4.2 Supporting Information
UI Scenerio and Mockup Screens -> https://github.com/umutsevdi/hive1/wiki/11-UI-Scenario-&-Mockup-Screens