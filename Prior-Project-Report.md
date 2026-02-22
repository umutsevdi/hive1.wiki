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
[Hive Explanations_ Selman.md](https://github.com/user-attachments/files/25466572/Hive.Explanations_.Selman.md)

# Buraya kendi isimlerinizle eklersiniz.


