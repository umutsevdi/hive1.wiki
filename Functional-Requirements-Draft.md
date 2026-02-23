## 3.1 Functional Requirements (Merged)
to-do: seeker-provider terminolojisini düzelt, numaralandırmayı düzelt, offer-ned yerine offer-request!
to-do: new features.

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
| FR-F2 | Users shall be able to search, filter, and sort Offers/Requests by: tags, location, distance, type (offer/request), and text description. (to-do: date seçme özelliği) | High |
| FR-F3 | Search results shall display: title, image, type, location, tags. | Medium |

### G. Interactive Service Map
| ID | Requirement | Priority |
|---|---|---|
| FR-G1 | The system shall display Offers/Requests on an interactive map using users’ **approximate** locations. | High |
| FR-G2 | The map shall support clustering of posts for readability. | Medium |

### H. Participation Requests, Handshake & Exchange Lifecycle
| ID | Requirement | Priority |
|---|---|---|
| FR-H1 | Seekers shall be able to send interest requests to a Provider for a specific Offer. | High |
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
| FR-J8 | Users with **over 10 hours stored** shall not be able to create new Offers, while still being able to participate per policy. | Medium | 
(to-do: insufficient balance)
| FR-J9 | The system shall display each user’s transaction history on their profile. | High |
| FR-J10 | Admins shall be able to view global TimeBank transactions across the system. | Low |

### K. Completion Confirmation, Ratings, Reviews, Reputation & Badges
| ID | Requirement | Priority |
|---|---|---|
| FR-K1 | Both Provider and Seeker shall be able to confirm a service as completed after the agreed date has passed (mutual confirmation triggers the TimeBank transfer). | High |
(to-do: in case of disagreement, admins should decide)
| FR-K2 | After completion, both parties shall be able to rate and review the exchange and leave comments. | High |
| FR-K3 | The review scale shall support delivery outcomes (Not Delivered / Delivered). | High |
| FR-K4 | Ratings/reviews shall be stored and displayed publicly on user profiles. | Medium |
| FR-K5 | The system shall award badges for milestones (e.g., newcomer, 10 completed exchanges, community helper). | Medium |
| FR-K6 | Users shall be able to filter Offers/Needs by badge category. | Medium |

### L. Reporting, Moderation & Admin Panel
| ID | Requirement | Priority |
|---|---|---|
| FR-L1 | Users shall be able to report inappropriate content or behavior. | High |
| FR-L2 | The system shall log all reports with resolution status for audit purposes. | Medium |
| FR-L3 | Admins shall access an Admin Panel to view user statistics, active Offers/Requests, and relevant threads needed for moderation. | High |
| FR-L4 | Admins shall be able to issue warnings, suspend/deactivate accounts, and remove content that violates guidelines. | High |
| FR-L6 | Users shall be required to digitally acknowledge system warnings detailing community guidelines. | Medium |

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
| FR-O1 | The system shall provide personalized recommendations for services based on user preferences and behavior. | High |
| FR-O2 |  | Medium |
