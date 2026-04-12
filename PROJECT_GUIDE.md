# DrawGuess — Project Guide

A walk-through of every moving part of the draw-and-guess multiplayer web app. Written for a code-review setting: it explains **what** each layer does, **why** it's shaped that way, and **how** the layers connect end-to-end.

---

## 1. Stack at a glance

| Layer         | Tech                                                                 |
|---------------|----------------------------------------------------------------------|
| Frontend      | React (Vite), React Router, Tailwind CSS, Axios, `@stomp/stompjs`, SockJS, `@microsoft/fetch-event-source` |
| Backend       | Spring Boot 3 on Java 21, Spring Security, Spring Data JPA, STOMP/WebSocket, Server-Sent Events |
| Persistence   | MySQL (users, rooms, room_players, sessions, user_sessions, refresh_tokens) |
| Realtime      | STOMP over SockJS for game state + chat; raw binary WebSocket for canvas strokes; SSE for lobby and dashboard feeds |
| Auth          | JWT access token (15 min) + rotating refresh token (7 d) in `HttpOnly` cookie; BCrypt password hashing |

---

## 2. Repo layout

```
sketch-app/
├─ backend/DrawGuess/
│  └─ src/main/java/com/project/drawguess/
│     ├─ config/             Spring / Security / WebSocket config
│     ├─ controller/         REST + STOMP endpoints
│     ├─ dto/                Records: request / response payloads
│     ├─ enums/              RoomStatus, SessionStatus
│     ├─ events/             Spring ApplicationEvents
│     ├─ exception/          Custom exceptions + JSON ErrorResponse
│     ├─ game/               Round state machine, word provider
│     ├─ globalexceptionhandler/  @RestControllerAdvice
│     ├─ jwtfilter/          JwtUtil + JwtRequestFilter
│     ├─ model/              JPA entities
│     ├─ repository/         Spring Data interfaces
│     ├─ scheduled/          @Scheduled cleanup tasks
│     ├─ service/            Interfaces + impl package
│     └─ websocket/          Auth interceptor, binary codec, handlers
└─ frontend/
   └─ src/
      ├─ components/         Reusable UI pieces
      ├─ pages/              Route-level screens (Home, Room, Dashboard, …)
      ├─ services/           Api, RoomService, WebSocketService, CanvasWebSocketService
      ├─ hooks/              useToast, etc.
      └─ utils/
```

---

## 3. Authentication flow

### 3.1 Two-token scheme (access + refresh)

**Why two tokens?** Access tokens are short-lived so that a leaked header can't be abused for long. Refresh tokens live longer but sit in an `HttpOnly; Secure; SameSite` cookie, unreachable from JS, so an XSS payload cannot steal them. Rotation on every refresh turns any replay of a stolen refresh token into a detectable anomaly.

```
┌──────────┐         POST /user/login              ┌──────────┐
│ Frontend │ ─────────────────────────────────────▶│ Backend  │
└──────────┘   email + password                    └──────────┘
      │                                                  │
      │         200 { accessToken, expiresIn, ... }      │
      │        + Set-Cookie: refresh_token=...; HttpOnly │
      │◀─────────────────────────────────────────────────┤
      │                                                  │
      │  Subsequent API calls:                           │
      │  Authorization: Bearer <accessToken>             │
      │  Cookie: refresh_token=...                       │
```

1. **Login** (`UserController#login`) authenticates via `AuthenticationManager` (which ultimately calls `UserServiceImpl#loadUserByUsername` + BCrypt compare).
2. On success, issues an access JWT (`JwtUtil#generateAccessToken`) and a fresh opaque refresh token (`RefreshTokenService#createRefreshToken`). The refresh token's SHA-256 hash is stored in the `refresh_tokens` table; the raw value is returned only in the cookie.
3. **Every API call** passes through `JwtRequestFilter`, which extracts the `Bearer` token, verifies its signature + expiry via `JwtUtil#isAccessTokenValid`, and populates the Spring `SecurityContext`.
4. **When the access token expires**, the Axios interceptor (`ApiService.jsx`) catches a 401, hits `/user/refresh` with the cookie, swaps in the new access token, and retries the original request. A single in-flight refresh is shared by all queued calls (classic "refresh queue" pattern) to avoid stampedes.
5. **Logout** revokes the DB row for the refresh token and clears the cookie.

### 3.2 Exception handling in the JWT layer

`JwtUtil` distinguishes `ExpiredJwtException`, `SignatureException`, `MalformedJwtException`, and `UnsupportedJwtException`. `JwtRequestFilter` catches these in that order and stashes `request.setAttribute("jwt_expired", true)` when the failure is specifically an expiry, so downstream handlers can differentiate "you need to refresh" from "your token is bogus". `CustomAuthenticationEntryPoint` produces the final JSON `ErrorResponse` body the frontend reads.

### 3.3 WebSocket auth (STOMP CONNECT)

`WebSocketAuthInterceptor#preSend` runs on every inbound STOMP frame. On `CONNECT`, it pulls the `Authorization` header from the STOMP headers (the frontend attaches `Bearer <accessToken>` at `client.activate()` time) and validates it through the same `JwtUtil`. If the token is missing, expired, or invalid, it **throws `IllegalArgumentException`** — Spring wraps that into a STOMP `ERROR` frame, the client library auto-disconnects, and the frontend surfaces a toast via `onStompError`.

Once connected, the interceptor also enforces the marked-for-disconnect set (see §8) on every subsequent message.

---

## 4. Exception handling — end-to-end

### 4.1 Backend: three layers

```
Application code
       │ throws
       ▼
 @RestControllerAdvice  ──────────▶  GlobalExceptionHandler
 (REST path)                         → JSON ErrorResponse + HTTP status

 @MessageExceptionHandler  ───────▶  WebSocketController.handleWebSocketException
 (STOMP path)                        → /user/queue/errors frame

 Servlet filter errors    ─────────▶ CustomAuthenticationEntryPoint
 (pre-Spring-MVC)                    CustomAccessDeniedHandler
                                     → JSON ErrorResponse
```

Every branch converges on the same `ErrorResponse` record (`statusCode`, `error`, `message`, `timestamp`). The frontend only ever has to know how to read `.message`.

### 4.2 Frontend: `showErrorToast` as the sink

- **Axios**: the interceptor in `ApiService.jsx` wraps failures in an `ApiError` with a normalized `.message`, distinguishes timeouts (`ECONNABORTED`) from network drops, and dispatches a global `app:logout` event on 401s that can't be refreshed.
- **SSE**: `Dashboard.jsx` and `Home.jsx` use `@microsoft/fetch-event-source` (not native `EventSource`) so they can attach the JWT as a header. A `FatalStreamError` class short-circuits retries on 401/403, calls `showErrorToast`, and dispatches `app:logout`.
- **STOMP**: `WebSocketService.jsx` intercepts `onStompError` / `onWebSocketError` / `onWebSocketClose`, extracts `frame.headers.message`, and fires a toast plus (for "expired"/"unauthori[sz]ed") a logout event.
- **Binary canvas WS**: `CanvasWebSocketService.jsx` fails fast if the token is missing and surfaces synthetic `{type, message}` events to the UI.

Result: no silent swallowed exception anywhere in the stack — every backend failure can reach a user-visible toast.

---

## 5. WebSocket (STOMP) flow — game messaging

```
Frontend                                 Backend
────────                                 ───────
client.activate()
  CONNECT + Bearer header  ─────────▶  WebSocketAuthInterceptor (validates JWT)
                                            │
  subscribe /topic/room/ABC123   ◀────────  ok
  subscribe /user/queue/errors   ◀────────  ok

  SEND /app/room/ABC123/join     ─────▶  WebSocketController#joinRoom
                                           └─ RoomServiceImpl#joinRoomViaWebSocket
                                                 · rejects new players in PLAYING rooms
                                                 · reactivates disconnecting players
                                                 · upserts RoomPlayer
                                           └─ broadcasts PLAYER_JOINED

  SEND /app/room/ABC123/start    ─────▶  WebSocketController#startGame
                                           └─ SessionServiceImpl#startSession
                                                 · creates Session + UserSession rows
                                                 · GameRoundManager#startSession
                                           └─ broadcasts GAME_STARTED + ROUND_STARTED

  SEND /app/room/ABC123/guess    ─────▶  WebSocketController#sendGuess
                                           └─ GameRoundManager#processGuess
                                                 · if correct: award points, advance
                                                 · else: rebroadcast as CHAT_MESSAGE
```

### 5.1 Disconnect grace period

Two timers — one for the lobby, one for in-game — both 30 s:

1. `SessionDisconnectEvent` fires on raw socket close.
2. `RoomServiceImpl#handlePlayerDisconnect` finds the `RoomPlayer` by `websocketSessionId`, parks it in `disconnectingPlayers`, broadcasts `PLAYER_DISCONNECTED[_SESSION]`, and schedules a delayed cleanup task.
3. If the player reconnects within 30 s, the scheduled task is cancelled and `PLAYER_RECONNECTED[_SESSION]` is broadcast.
4. Otherwise `handleDelayedPlayerDisconnect` flips `isActive=false` and broadcasts `PLAYER_LEFT`.

The frontend mirrors this with a visible countdown timer in `Room.jsx`.

---

## 6. Binary canvas WebSocket

Drawing strokes are latency-sensitive enough that JSON framing was measurable overhead, so they run over a **dedicated** raw WebSocket (`/ws-canvas-binary`) with a tiny custom codec in `BinaryCanvasCodec`.

Message layout (first byte is opcode):

| Byte 0              | Meaning            | Payload                                    |
|---------------------|--------------------|--------------------------------------------|
| `0x01 MSG_STROKE`   | One stroke segment | packed (x1,y1,x2,y2,color,width) bytes     |
| `0x02 MSG_CLEAR`    | Clear canvas       | (empty)                                    |
| `0x03 MSG_REQUEST_STATE` | Client asks for full buffer | (empty)                        |
| `0x10 MSG_STATE`    | Server → client full state | length-prefixed stroke list          |

`BinaryCanvasHandler`:
- Validates the sender is the current drawer via `GameRoundManager#isDrawerForRoom`.
- Persists strokes in `CanvasStrokeServiceImpl` (an in-memory per-room buffer) so late joiners can request the whole frame.
- Broadcasts each stroke to every peer in the room except the sender.

---

## 7. Server-Sent Events (SSE)

Two read-only feeds use SSE rather than STOMP because they are (a) server-push only and (b) consumable by non-game pages:

| Endpoint                          | Service                | Clients                                       |
|-----------------------------------|------------------------|-----------------------------------------------|
| `GET /api/rooms/public/stream`    | `OpenRoomSseService`   | `Home.jsx` lobby list                         |
| `GET /dashboard/user-stats/stream`| `DashboardSseService`  | `Dashboard.jsx` leaderboard (admin-only)      |

Both services:
1. Hold a `CopyOnWriteArrayList<SseEmitter>` so add/remove can race with broadcast safely.
2. Remove emitters on `onCompletion`, `onTimeout`, and `onError` (each now logs).
3. Push updates from either a `@Scheduled` task (dashboard, 2 s cadence) or an `ApplicationEvent` listener (`RoomListChanged` → open rooms).

Because native `EventSource` cannot send an `Authorization` header, the frontend uses `@microsoft/fetch-event-source`, which lets it attach the JWT.

---

## 8. Hard-disconnect enforcement

The "block new player from PLAYING room" check is trivially bypassable if the client simply ignores the error and keeps sending frames. The fix: the backend tracks a `Set<String> markedForDisconnection` inside `WebSocketDisconnectService`. On any subsequent inbound frame from a marked user, `DisconnectionEnforcementInterceptor` rejects the message and sends a STOMP `ERROR` frame, which by spec forces any compliant client (including the frontend's `@stomp/stompjs`) to close the connection.

Attack resistance:

| Attack vector                               | Defense layer                                 |
|---------------------------------------------|-----------------------------------------------|
| Typing a room URL during a PLAYING game     | `RoomServiceImpl` RoomPlayer-exists check     |
| Modifying frontend to ignore disconnect msg | Server-side marker + interceptor rejection    |
| Custom WebSocket client                     | STOMP `ERROR` frame per protocol spec         |

---

## 9. Database schema

```
users_table                rooms_table                sessions_table
───────────                ───────────                ──────────────
user_id (PK)               room_id (PK)               session_id (PK)
username                   room_code (unique, 6)      room_id (FK)
email (unique)        ┌──▶ host_user_id (FK) ◀───┐   status
password_hash         │    status                │   started_at
is_admin              │    created_at            │   ended_at
                      │    closed_at             │   total_rounds
                      │                          │   current_round
                      │                          │
                      │    room_player_table     │   user_sessions_table
                      │    ─────────────────     │   ─────────────────
                      │    room_player_id (PK)   │   user_session_id (PK)
                      └──  room_id (FK)          │   session_id (FK) ─────┐
                           user_id (FK) ─────────┘   user_id (FK) ────────┤
                           is_active                 score                │
                           websocket_session_id      is_host               │
                           joined_at                 is_active             │
                           left_at                   joined_at / left_at   │
                                                                           │
                     refresh_tokens                                        │
                     ──────────────                                        │
                     id (PK)                                               │
                     user_id (FK) ─────────────────────────────────────────┘
                     token_hash (SHA-256, unique)
                     expires_at
                     revoked
                     created_at
```

**Indexes that matter:**

- `room_players(room_id, is_active)` — lobby queries
- `room_players(websocket_session_id)` — disconnect lookup
- `room_players(room_id, user_id)` — "does this player already exist here?" (the security check)
- `sessions(room_id, status)` — "find the active session for this room"
- `user_sessions(session_id, is_active)` — active players in a game
- `refresh_tokens(user_id, revoked)` / `(expires_at, revoked)` — rotation + cleanup

**Improvement candidates:**
- Unique partial index on `sessions(room_id)` where `status = 'ACTIVE'` (MySQL 8 generated column trick) to hard-enforce the invariant the app currently guards in code.
- Hash index on `users.email` if Hibernate hash-aware joins are ever enabled.

---

## 10. Queries cheat-sheet

| Query                                                   | Where                              | Notes |
|---------------------------------------------------------|------------------------------------|-------|
| `findByEmail` / `existsByEmail`                         | `UserRepository` (derived)         | Hits the unique index |
| Dashboard aggregate (games, high score, totals)         | `UserRepository.getUserDashboardStats` (native, text block) | Groups over `users_table LEFT JOIN user_sessions_table` |
| Active session by room                                  | `SessionRepository.findActiveSessionByRoomId` (JPQL)       | Filters on `status='ACTIVE'` |
| Active players by session (join-fetch user)             | `UserSessionRepository.findActiveUsersBySessionId` (JPQL)  | Avoids N+1 |
| Count active players by session                         | `UserSessionRepository.countActivePlayersBySessionId`      | |
| Delete expired / revoked refresh tokens                 | `RefreshTokenRepository.deleteExpiredAndRevoked` (JPQL)    | Called from `RefreshTokenCleanupScheduler` |
| Find RoomPlayer by room + active flag                   | `RoomPlayerRepository.findByRoomAndIsActive` (derived)     | Index-backed |

### Why only one native query?

The dashboard aggregation joins on columns that are never individually mapped as JPA fields, and projects into an interface. Expressing it in JPQL would fight the type system for no payoff. Every other query either (a) is a derived method name that Spring Data translates to parameterized SQL with no runtime overhead, or (b) is a JPQL `@Query` that participates in second-level caching and stays portable across DB vendors — those should not be converted.

---

## 11. Game round state machine

`GameRoundManager` is the authoritative source of round state. Key points:

- Uses a **virtual-thread-per-task** executor (`Executors.newVirtualThreadPerTaskExecutor()`) because round-scheduling is I/O-heavy and Java 21 virtual threads make it cheap to have one thread per active room.
- Round state (`RoundState`) holds `drawerUserId`, `wordToGuess`, `startedAt`, and per-player `correctGuessers`.
- Drawer selection: an `originalOrder` list is cached per session at start; on each round, intersected with the currently active players and advanced.
- Retry: if no active players match the stored drawer order (everyone disconnected at once), the start is retried up to `MAX_START_RETRIES` times at `RETRY_INTERVAL_SECONDS` intervals before the session is ended.
- Scoring: `processGuess` awards `BASE_POINTS - elapsedSeconds * PENALTY_PER_SECOND` (clamped), persisted via `UserSession#addScore`.

---

## 12. Scheduled / background jobs

| Job                                  | Cadence | Purpose                                             |
|--------------------------------------|---------|-----------------------------------------------------|
| `RefreshTokenCleanupScheduler`       | Hourly  | Purges expired or revoked refresh-token rows        |
| `DashboardSseService#broadcastStats` | 2 s     | Pushes fresh user-stats snapshots to SSE clients    |
| Room disconnect grace tasks          | ad-hoc  | Scheduled per-disconnect via virtual-thread executor |

---

## 13. Frontend architecture notes

- **Services** (`src/services/*`) are singletons — one `WebSocketService` instance per tab, not per component, so multiple pages can observe the same STOMP client without reconnecting.
- **Event model**: services expose `on(event, cb)` / `off(event, cb)`. Components wrap handlers in `useCallback` and clean them up in `useEffect` return — this is what prevents the duplicate-toast bug that used to occur on re-render.
- **Auth dispatch**: a global `window.addEventListener('app:logout', ...)` in `App.jsx` centralizes logout so any service (API, SSE, STOMP) can trigger it without holding a React ref.
- **Token storage**: access token lives in `localStorage` (acceptable because it's short-lived and the app has no XSS sinks in-tree); the refresh token never touches JS.

---

## 14. Improvement backlog

### Backend
- Extract an `AuthService` seam so `UserController` can shrink to controllers-only logic.
- Replace the in-memory `disconnectingPlayers` / `markedForDisconnection` maps with Redis so the app can scale horizontally (single-node today).
- Add a Flyway migration tree; the schema lives in JPA annotations which is fine for a solo project but awkward for reviews.
- Wire up Micrometer + `/actuator/prometheus` for the production checklist.

### Frontend
- Split `Room.jsx` — it's the tallest file and mixes lobby, canvas, chat, and timer concerns.
- Move the Axios client out of `ApiService.jsx` into a separate `apiClient.js` so services don't cyclically import the error type.
- Add React error boundaries around the three top-level routes so a rendering crash in one page doesn't blank the app.

---

## 15. Glossary

| Term                  | Meaning                                                                 |
|-----------------------|-------------------------------------------------------------------------|
| **STOMP**             | Simple Text Oriented Messaging Protocol — sits on top of WebSocket      |
| **SockJS**            | Fallback transport that picks long-polling when raw WS is blocked       |
| **SSE**               | Server-Sent Events — one-way server→client HTTP stream                  |
| **Grace period**      | 30 s window during which a disconnected player can rejoin and resume    |
| **Marker set**        | In-memory `Set<String>` of usernames scheduled for forced disconnect    |
| **Drawer**            | The player whose turn it is to draw the word this round                 |
| **RoundState**        | In-memory struct holding current drawer, word, and correct guessers     |
| **Refresh rotation**  | Issuing a brand-new refresh token on every successful `/user/refresh`   |
