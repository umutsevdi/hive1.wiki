## Eylül

Current database:
<img width="100%" src="https://github.com/user-attachments/assets/8f042675-0e14-4319-b4ba-83d0b62b7b55" />


https://dbdiagram.io/d/573-recap-699ab6f4bd82f5fce269908c

### 3rd-party real time chat (Stream Chat)
- On **registration** the app **upserts the user** into Stream Chat so they exist in the chat system.
- On **login or register** the backend generates and returns a **Stream Chat user token** so the frontend can connect as that user.
- On backend startup, a loader can **clear Stream data** and **sync all DB users** to Stream. This keeps Stream users consistent with the database.

### Recommendation system
  - Learns preferences from the user’s **timebank transaction history** (tags from previously interacted services), then **scores active services** by tag match (highest weight) plus a **proximity bonus** (lokasyon olarak), returning top results.
- If the user has no history, it falls back to “popular” active services. (bunu implement etmemiştim, şu an en son yaratılan servisleri gösteriyor, "popular" hesabı yok.)

### Moderation
- Admin endpoints support **platform statistics** (çok basit istatistikler: aktif offer, aktif request, open report sayısı falan), **user management**, **report resolution**, and tracking **user actions** (daha önce bu kullanıcıya atanan warningler, user için alınan bütün aksiyonlar).

## Umut

<img width="100%" alt="ER_Diagram" src="https://github.com/user-attachments/assets/5c1d5812-3dcc-418d-9c71-3e940082b915" />

## Rumeysa

<img width="100%" alt="db-scheme" src="https://github.com/user-attachments/assets/cc3064ee-f584-44ba-94e2-2d87fc300057" />

## Selman
 
<img width="1146" height="1384" alt="hivedb_Selman" src="https://github.com/user-attachments/assets/325c8841-4722-4a16-b7f3-91fbb52d3e5b" />
 
**Hive Explanations: Selman**  
**Register:**

- The mandatory fields during registration are: Name, Surname, Nickname, Email and Password.  
- After registration the user is automatically logged in and directed to main page

**Login:**

- User can use both email and username for login  
- They can access to the registration page from here  
- Unauthorized access leads back here

**Main Page:**

- The available offers and wants are displayed here clicking on them gets the user to their own page  
- Other functions could be accessed from here: Logout, My Profile, My Chats, Make Offer, Make Want

**Profile:**

- User could add or change information about themselves like: Name, Surname, Email, Birth Year, Description, General Location, Anonymity, Profile Image(didn’t work)  
- User could view their posts

**Make Offer/Want:**

- User could add: Title, Description, Time Frame, Duration, Minimum and Maximum amount for participants, Address which could be marked using a map and would automatically appear in the related space or it could be entered manually.  
- When the page first opens the browser first asks the user for their location if the user agrees the map opens near their location if not it opens in Istanbul.  
- Tags could be added to the post  
- The posts table holds the tags under the post\_tags column. I think springboot creates a table for it automatically. I used ManyToMany and JoinTable annotations to make this

**Post:**

- Shows the details of the post including the map location for the activity if present  
- Message Author button can be pressed if the user is interested in the post  

**Chat:**

- Not real time  
- The interested party could send messages or start the handshake. The owner of the post could also send messages and accept or refuse the handshakes. If the handshake is accepted the post owner could send a finalized offer which includes Starting Time, Duration and Location which would be chosen from the map. If the finalized offer is accepted the deal is set and can’t be changed anymore. Both rejected and accepted final offer proposals stay in the chat window for further perusal.  
- All chats are tied to a ParticipationRequest object even if a handshake hasn’t been started yet. request\_status column holds the enum values determining the status of the negotiation the available statuses are: REQUESTED meaning chat has been opened, NEGOTIATING meaning first handshake has been accepted, FINAL\_OFFER\_SENT meaning final offer has been sent,  ACCEPTED meaning final offer has been accepted, DECLINED isn’t used because I wanted renegotiating to be possible even if a handshake was rejected, COMPLETED meaning event is finished and should be open for review.  
- There are also system messages determined by the message\_type column. These give information on when a handshake is accepted or rejected since handshakes don’t need to be accepted as soon as they are sent they could be discussed further. System messages are there to notify and mark when a handshake is accepted or rejected.

**My Chats:**

- Allows the user to see all their chats including which Post they are from along with the most recent message that was sent and whom it was sent by.