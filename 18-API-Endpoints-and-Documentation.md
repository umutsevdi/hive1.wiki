# API Documentation

The Hive backend is deployed and reachable at **`https://hive1.umutsevdi.com/api`**, but the **interactive Swagger / OpenAPI documentation is not exposed on the public deployment**.
The Swagger UI and the raw OpenAPI specification are therefore served **locally only**, by the same Spring Boot application that runs in production. They are produced automatically by the `springdoc-openapi-starter-webmvc-ui` dependency (see `backend/Hive1/pom.xml`) and configured in `backend/Hive1/src/main/resources/application.yaml`:

```yaml
springdoc:
  api-docs:
    path: /docs/openapi
  swagger-ui:
    path: /docs/swagger-ui.html
```

### How to view the live API documentation locally

1. Clone the repository and start the backend (and its Postgres database) with the provided Docker Compose file:
   ```bash
   cd backend/Hive1
   docker compose up -d        # starts Postgres + Adminer
   ./mvnw spring-boot:run      # starts the Hive API on :8080
   ```
2. Open one of the following URLs in a browser on the same machine:
   - **Swagger UI:** <http://localhost:8080/docs/swagger-ui.html>
   - **OpenAPI JSON:** <http://localhost:8080/docs/openapi>

Both URLs are generated from the same `@RestController` annotations that drive the live deployment, so the local documentation is byte-for-byte consistent with the endpoints served at `https://hive1.umutsevdi.com/api`.

---

# Sample Usage Scenarios

> All examples assume the caller already authenticated and holds a JWT in the variable `$TOKEN`.

---

## 1. Personalized Service Feed with Recommendation Reasons

**Endpoint**
- **Method:** `GET`
- **URL:** `/api/service/feed?userGeohash={geohash}&limit={n}`

**Scenario Description.** Nubia opens the home tab while standing in
İstanbul; the client asks the recommendation engine for the top services
near her location and renders each card with a human-readable reason
(*“matches your tags”*, *“near you”*, *“popular”*).

**Request**
```bash
curl -X GET \
  "https://hive1.umutsevdi.com/api/service/feed?userGeohash=sxk9m&limit=5" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json"
```

**Response**
```json
[
  {
    "id": 42,
    "title": "Ney maintenance and care",
    "ownerId": 7,
    "type": "OFFER",
    "duration": 60,
    "geohash": "sxk9m",
    "tags": [
      { "qid": "Q11401", "label": "music" },
      { "qid": "Q186506", "label": "ney" }
    ],
    "score": 0.92,
    "recommendationReason": "TAG_MATCH",
    "recommendationDetail": "Matches 2 of your interests (music, ney)"
  },
  {
    "id": 55,
    "title": "Beginner Web Design Workshop",
    "ownerId": 12,
    "type": "OFFER",
    "duration": 120,
    "geohash": "sxk9v",
    "tags": [{ "qid": "Q11661", "label": "design" }],
    "score": 0.71,
    "recommendationReason": "PROXIMITY",
    "recommendationDetail": "About 1.2 km from your location"
  },
  "... 2 more services omitted for brevity ...",
  {
    "id": 88,
    "title": "Community Yoga Hour",
    "ownerId": 21,
    "type": "OFFER",
    "duration": 60,
    "geohash": "sxk9q",
    "tags": [{ "qid": "Q9095", "label": "yoga" }],
    "score": 0.48,
    "recommendationReason": "POPULAR",
    "recommendationDetail": "Trending this week in your area"
  }
]
```

---

## 2. Report a Chat Message → Admin Resolution with Warning *(post-M2)*

**Endpoint(s).** This scenario chains three calls so the response below
shows the final admin step. The full sequence is:
1. `POST /api/report` — a user flags a chat message.
2. `GET /api/admin/report?status=OPEN` — moderator reviews the queue.
3. `PUT /api/admin/report/{reportId}/resolve` — moderator confirms the
   violation, removes the content, and issues a warning that increases the
   offender’s warning score.

- **Method:** `PUT`
- **URL:** `/api/admin/report/{reportId}/resolve`

**Scenario Description.** A moderator reviews an open report about an
abusive chat message, removes the offending message, and issues a formal
warning to the user, raising their warning score so that future reports are
weighted automatically.

**Request**
```bash
curl -X PUT \
  "https://hive1.umutsevdi.com/api/admin/report/77/resolve" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "resolution": "CONTENT_REMOVED",
        "removeContent": true,
        "issueWarning": true,
        "warningLevel": "MAJOR",
        "moderatorNote": "Personal attack against another member; auto-removed."
      }'
```

**Response**
```json
{
  "report": {
    "id": 77,
    "status": "RESOLVED",
    "resolution": "CONTENT_REMOVED",
    "targetType": "CHAT_MESSAGE",
    "targetId": 9421,
    "reporterId": 15,
    "reportedUserId": 33,
    "resolvedBy": 1,
    "resolvedAt": "2026-05-16T13:42:11Z",
    "moderatorNote": "Personal attack against another member; auto-removed."
  },
  "warning": {
    "id": 412,
    "userId": 33,
    "level": "MAJOR",
    "reason": "REPORT-77",
    "acknowledged": false,
    "createdAt": "2026-05-16T13:42:11Z"
  },
  "user": {
    "id": 33,
    "nickname": "user33",
    "warningScore": 7,
    "suspended": false,
    "suspensionUntil": null
  },
  "content": {
    "type": "CHAT_MESSAGE",
    "id": 9421,
    "removed": true,
    "removedAt": "2026-05-16T13:42:11Z"
  }
}
```

---

## 3. Media Upload Workflow: Create an Event with Photos

**Endpoint(s).** This scenario chains two calls; the response shown below is
the final event-creation step.
1. `POST /api/asset/upload` — `multipart/form-data` upload returns a stable
   image UUID.
2. `POST /api/event` — the event references the UUIDs in `imageUuids`; the
   backend permanently associates them so the asset garbage collector will
   not reclaim them (this association was the post-M2 fix in
   PR&nbsp;#408 “persist photos on event create and edit”).

- **Method:** `POST`
- **URL:** `/api/event`

**Scenario Description.** A community member uploads two photos for an
upcoming repair-café event and creates the event in one workflow, attaching
the photos via their returned UUIDs.

**Request — Step 1 (upload one of the two photos)**
```bash
curl -X POST \
  "https://hive1.umutsevdi.com/api/asset/upload" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@repair-cafe-cover.jpg;type=image/jpeg"
```
*(Step 1 response — for context, not the main response of this scenario)*
```json
{ "uuid": "f0a1c2d3-e4b5-6789-abcd-ef0123456789", "size": 234112, "contentType": "image/jpeg" }
```

**Request — Step 2 (create the event referencing both UUIDs)**
```bash
curl -X POST \
  "https://hive1.umutsevdi.com/api/event" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "title": "Neighbourhood Repair Café",
        "description": "Bring broken items and fix them together!",
        "geohash": "sxk9m",
        "eventStart": "2026-05-25T10:00:00Z",
        "eventEnd":   "2026-05-25T14:00:00Z",
        "tags": ["Q11523", "Q28877"],
        "imageUuids": [
          "f0a1c2d3-e4b5-6789-abcd-ef0123456789",
          "11112222-3333-4444-5555-666677778888"
        ]
      }'
```

**Response**
```json
{
  "id": 17,
  "title": "Neighbourhood Repair Café",
  "description": "Bring broken items and fix them together!",
  "geohash": "sxk9m",
  "eventStart": "2026-05-25T10:00:00Z",
  "eventEnd":   "2026-05-25T14:00:00Z",
  "cancelled": false,
  "tags": [
    { "qid": "Q11523", "label": "repair" },
    { "qid": "Q28877", "label": "community" }
  ],
  "ownerId": 5,
  "participantIds": [],
  "questions": [],
  "imageUrls": [
    "/asset/f0a1c2d3-e4b5-6789-abcd-ef0123456789",
    "/asset/11112222-3333-4444-5555-666677778888"
  ],
  "createdAt": "2026-05-16T13:50:00Z",
  "updatedAt": "2026-05-16T13:50:00Z"
}
```

---

## 4. Handshake Completion → Two-Way Review *(post-M2)*

**Endpoint(s).** This scenario chains four calls plus a server-side
scheduler tick; the response below shows the final review-submission step.
The full sequence is:
1. `POST /api/handshake/{serviceId}` — seeker requests participation in an
   Offer (handshake enters state `SENT`).
2. `POST /api/handshake/start/{handshakeId}` — service owner opens the
   negotiation (state → `NEGOTIATING`; a 1-to-1 chat room is auto-created
   between owner and seeker).
3. `PUT /api/handshake/{handshakeId}?date={iso8601}` — one side proposes a
   meeting time; `PUT /api/handshake/{handshakeId}/respond?decision=true`
   accepts it (state → `ACCEPTED`).
4. Background job `HandshakeTaskExecutor.completeHandshakesJob` (fixed rate
   90 s) sweeps `ACCEPTED` handshakes whose `settleDate` has passed,
   transitions them to `COMPLETED`, settles the TimeBank transaction, and
   sends a `HANDSHAKE_REVIEW_REQUIRED` notification to the seeker.
5. `POST /api/handshake/review` — either party (seeker **or** provider)
   submits a review with three sub-scores plus an optional badge and the
   no-show flag. *Two-way reviewing, the no-show checkbox, and the
   `reviewedByMe` hint on the handshake DTO were added after Customer
   Milestone 2.*

- **Method:** `POST`
- **URL:** `/api/handshake/review`

**Scenario Description.** After a completed repair-café session, the
seeker rates the provider on punctuality, friendliness and competence,
leaves a short message, and awards a badge. The same endpoint also lets
the provider review the seeker, so reputation is built in both directions.

**Request**
```bash
curl -X POST \
  "https://hive1.umutsevdi.com/api/handshake/review" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "serviceId": 42,
        "punctuality": 5,
        "friendliness": 5,
        "competence": 4,
        "message": "Showed up on time and fixed my radio in twenty minutes. Thanks!",
        "noShow": false,
        "badge": 3
      }'
```

**Response**
```json
{
  "id": 1187,
  "handshakeId": 904,
  "fromId": 15,
  "toId": 7,
  "punctuality": 5,
  "friendliness": 5,
  "competence": 4,
  "noShow": false,
  "message": "Showed up on time and fixed my radio in twenty minutes. Thanks!",
  "createdAt": "2026-05-16T14:05:32Z"
}
```
