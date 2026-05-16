# API Endpoints and Documentation

## API Documentation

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

## Sample Usage Scenarios

> Base URL used below: `https://hive1.umutsevdi.com/api`. All examples assume
> the caller already authenticated and holds a JWT in the variable `$TOKEN`.

---

## 1. Personalized Service Feed with Recommendation Reasons

**Endpoint**
- **Method:** `GET`
- **URL:** `/api/service/feed?userGeohash={geohash}&limit={n}`

**Scenario Description.** A user opens the home tab while standing in
İstanbul (geohash prefix `sxk9m`) and asks the recommendation engine for
the top five services near their location. The endpoint returns a paginated
slice (`items`, `total`, `offset`, `limit`) of nearby offers and requests;
each item carries its `id`, `title`, `description`, `type`
(`OFFER` / `REQUEST`), `duration`, `geohash`, `ownerId`,
`nonNegotiableDate`, `cancelled` flag, plus empty `availableDates` and
`tags` arrays.

**Request**
```bash
curl -X GET \
  "https://hive1.umutsevdi.com/api/service/feed?userGeohash=sxk9m&limit=5" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json"
```

**Response**
```json
{
  "items": [
    {
      "availableDates": [],
      "cancelled": false,
      "description": "I eat well but cook badly. Looking for someone to teach me 3–4 simple, healthy Turkish recipes I can make during a work week.",
      "duration": 2,
      "geohash": "sxk4tb7",
      "id": 12,
      "nonNegotiableDate": "2026-09-06T14:49:08.950844Z",
      "ownerId": 3,
      "tags": [],
      "title": "Looking for Cooking Lessons",
      "type": "REQUEST"
    },
    {
      "availableDates": [],
      "cancelled": false,
      "description": "Wobbling chair? IKEA flat-pack nightmare? Scratched table top? I bring my own tools and can handle most wooden furniture repairs and assemblies.",
      "duration": 3,
      "geohash": "sxk4tb7",
      "id": 3,
      "nonNegotiableDate": "2026-09-06T14:49:08.950844Z",
      "ownerId": 3,
      "tags": [],
      "title": "Furniture Repair & Assembly",
      "type": "OFFER"
    },
    {
      "availableDates": [],
      "cancelled": false,
      "description": "Planning a neighbourhood fair and need an extra pair of hands to hang banners, arrange tables and set up lighting the morning of the event.",
      "duration": 2,
      "geohash": "sxk5m4j",
      "id": 21,
      "nonNegotiableDate": "2026-09-06T14:49:08.950844Z",
      "ownerId": 10,
      "tags": [],
      "title": "Venue Decoration Help for Community Fair",
      "type": "REQUEST"
    },
    {
      "availableDates": [],
      "cancelled": false,
      "description": "Learn to make authentic Turkish dishes from scratch: mercimek çorbası, şakşuka, pilav, baklava. I teach in my kitchen — you leave with a full belly.",
      "duration": 2,
      "geohash": "sxk4tb7",
      "id": 4,
      "nonNegotiableDate": "2026-09-06T14:49:08.950844Z",
      "ownerId": 4,
      "tags": [],
      "title": "Turkish Home Cooking Lesson",
      "type": "OFFER"
    },
    {
      "availableDates": [],
      "cancelled": false,
      "description": "One-hour outdoor portrait session in your neighbourhood. Natural light, candid style, 20 edited digital photos delivered within 3 days.",
      "duration": 2,
      "geohash": "sxk5q4k",
      "id": 7,
      "nonNegotiableDate": "2026-09-06T14:49:08.950844Z",
      "ownerId": 7,
      "tags": [],
      "title": "Portrait Photography Session",
      "type": "OFFER"
    }
  ],
  "total": 20,
  "offset": 0,
  "limit": 5
}
```

---

## 2. Report a Chat Message → Admin Resolution with Warning

**Endpoint(s).** This scenario chains three calls so the response below
shows the final admin step. The full sequence is:
1. `POST /api/report` — a user flags a chat message.
2. `GET /api/admin/report?status=OPEN` — moderator reviews the queue.
3. `PUT /api/admin/report/{reportId}/resolve` — moderator confirms the
   violation, removes the content, and issues a warning that increases the
   offender’s warning score.

- **Method:** `PUT`
- **URL:** `/api/admin/report/{reportId}/resolve`

**Scenario Description.** A moderator resolves report `402` by submitting
the new `status` and `resolution` outcome (here `CONTENT_DELETED`) as
query parameters. The endpoint takes no request body; on success the
server returns an empty `200 OK` to confirm the report has been updated.

**Request**
```bash
curl -X PUT \
  "https://hive1.umutsevdi.com/api/admin/report/402?status=PENDING&resolution=CONTENT_DELETED" \
  -H "Authorization: Bearer $TOKEN" \
  -H "accept: */*"
```

**Response**
`200 OK` (empty body)


---

## 3. Create an Event

- **Method:** `POST`
- **URL:** `/api/event`

**Scenario Description.** A community member schedules an upcoming
neighbourhood jam session by submitting its title, description, location
(as a geohash), start/end times, and a list of tag IDs (Wikidata-style
identifiers such as `Q638` for *music*). The server persists the event,
assigns it an `id`, enrols the caller as both `ownerId` and the sole entry
in `participantIds`, resolves each tag ID into a full object
(`id`, `label`, `description`, `parentId`), and returns the new event
with empty `comments` and `questions` arrays plus `null` `createdAt` /
`updatedAt` timestamps and `cancelled: false`.

**Request**
```bash
curl -X POST \
  "https://hive1.umutsevdi.com/api/event" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "title": "Neighbourhood Jam Session",
        "description": "Bring an instrument (or just your voice) and join an afternoon of acoustic jamming in the park.",
        "geohash": "sxk9m",
        "eventStart": "2026-05-25T10:00:00.000Z",
        "eventEnd": "2026-05-25T14:00:00.000Z",
        "tags": ["Q638"]
      }'
```

**Response**
```json
{
  "cancelled": false,
  "comments": [],
  "createdAt": null,
  "description": "Bring an instrument (or just your voice) and join an afternoon of acoustic jamming in the park.",
  "eventEnd": "2026-05-25T14:00:00Z",
  "eventStart": "2026-05-25T10:00:00Z",
  "geohash": "sxk9m",
  "id": 64,
  "ownerId": 657,
  "participantIds": [
    657
  ],
  "questions": [],
  "tags": [
    {
      "description": "art using sound",
      "id": "Q638",
      "label": "music",
      "parentId": "Q11862829"
    }
  ],
  "title": "Neighbourhood Jam Session",
  "updatedAt": null
}
```

---

## 4. Handshake Completion → Two-Way Review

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
flags whether the other side was a no-show, leaves a short message and
optionally awards a badge. The server persists the review and returns it
with the generated `id`, the resolved `fromId` / `toId` participants and
a `createdAt` timestamp; the chosen `badge` is stored but not echoed in
the response payload. The same endpoint also lets the provider review
the seeker, so reputation is built in both directions.

**Request**
```bash
curl -X POST \
  "https://hive1.umutsevdi.com/api/handshake/review" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "serviceId": 1559,
        "handshakeId": 111,
        "punctuality": 5,
        "friendliness": 4,
        "competence": 3,
        "noShow": false,
        "message": "on time and was very helpful throughout the event",
        "badge": 108
      }'
```

**Response**
```json
{
  "competence":3,
"createdAt":"2026-05-16T19:45:08.260921+03:00",
"friendliness":4,
"fromId":657,
"handshakeId":111,
"id":109,
"message":"on time and was very helpful throughout the event",
"noShow":false,"punctuality":5,"toId":658
}
```
