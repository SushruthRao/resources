# DrawGuess — 1:1 Walk-through Notes

> Personal crib sheet for a 1:1 meeting with my team lead.
> Not a slide deck — this is what I want to *say*, in the order I want to say it, plus the answers to questions I'm likely to get asked.
> Goal: sound like I actually built this and understand *why* I made each choice, not like I'm reading off a features list.

---

## How to use this doc in the meeting

- It's a **1:1**, so it'll feel like a conversation, not a presentation. I should pause after each section and let them ask.
- I **don't** need to cover everything. If they get interested in one area, I follow them there — the sections below are just so I never get stuck for something to say.
- The **bold lines** at the top of each section are the one-sentence version — if I only get 30 seconds on a topic, I say the bold line and stop.
- "Memory hooks" at the bottom of each section are little phrases I can anchor to if I blank out.
- Section 12 ("Likely questions") is the most important part — I should **read it twice before the meeting** because those are the things I might get wrong under pressure.

---

## 1. Opening — what the project is (30 seconds)

**Bold version:** *DrawGuess is a real-time multiplayer draw-and-guess web game. Spring Boot backend, React frontend, and the interesting parts are the real-time layer and the resilience — surviving page refreshes, flaky wifi, and people trying to bypass the frontend.*

What I want them to take away from the opening:
- It's a **product-shaped** thing, not a CRUD tutorial.
- The hard work was in the **real-time + recovery** layer, not the game rules.
- I made **deliberate** technology choices and can explain each one.

---

## 2. Why I think it's technically interesting (1 minute)

Three things that set it apart from a beginner project, and I want to state these plainly:

1. **Three different real-time protocols, each chosen for a reason**
   - STOMP over WebSocket → game state (structured, pub/sub)
   - Raw binary WebSocket → drawing strokes (high-frequency, latency-sensitive)
   - Server-Sent Events → lobby and dashboard (pure server-push, read-only)
2. **A 30-second grace period** that lets players refresh or briefly lose wifi without the game falling apart. This is where most of the hard bugs lived.
3. **Security that assumes the client is hostile.** Every meaningful rule is re-checked on the server, because I went in assuming the frontend can be modified.

**Memory hook:** *"3 protocols, 30-second grace, 0 trust in the client."*

---

## 3. What a user actually does — features (2 minutes)

If they ask "walk me through what it does," this is the order I'd go in:

- **Register / login** — JWT authentication, access + refresh token pair.
- **Create a room** — I get a 6-digit code to share.
- **Public lobby** — live list of joinable rooms pushed via SSE, no polling.
- **Drawing canvas** — color picker, brush width, eraser, clear. Every stroke shows up live for everyone in the room.
- **Guess in chat** — correct guesses score points, faster = more points.
- **Round system** — each player gets a turn to draw, then a winner is announced.
- **Disconnect & rejoin** — F5 or wifi drop → 30 seconds to come back. Other players see an orange "disconnecting…" badge with a countdown.
- **Admin dashboard** — leaderboard that streams user stats over SSE.

**Memory hook:** *"Register → create → draw → guess → score → survive disconnects."*

---

## 4. High-level architecture (2 minutes)

**Bold version:** *React on the front, Spring Boot on the back, MySQL for persistence, three realtime channels between them.*

```
┌─────────────────────┐                ┌──────────────────────────┐
│ React + Vite        │   JWT (HTTP)   │ Spring Boot 3 / Java 21  │
│ Tailwind, Router    │ ◀────────────▶ │                          │
│ Axios + refresh Q   │                │  REST controllers        │
│                     │   SSE (HTTP)   │  STOMP controllers       │
│ fetch-event-source  │ ◀───────────── │  Binary WS handler       │
│                     │                │  Spring Security + JPA   │
│ @stomp/stompjs      │  STOMP over WS │                          │
│ SockJS fallback     │ ◀────────────▶ │  Hibernate               │
│                     │                │  └── MySQL (6 tables)    │
│ Raw WebSocket       │  Binary WS     │                          │
│ (canvas strokes)    │ ◀────────────▶ │  Virtual-thread executor │
└─────────────────────┘                └──────────────────────────┘
```

Things I want to say out loud about this diagram:
- **Why Spring Boot 3 + Java 21?** Virtual threads. Round-scheduler and disconnect timers run on `Executors.newVirtualThreadPerTaskExecutor()`, so each active room's timers cost almost nothing.
- **Why three channels?** Different traffic shapes. Structured bidirectional → STOMP. High-frequency strokes → raw binary. One-way push feeds → SSE.
- **Why React + Vite?** Fast dev loop, React 19, mature ecosystem around `@stomp/stompjs`.

---

## 5. Technology choices — one-liner per thing (2 minutes)

If they ask "why did you pick *X*?" I want a one-sentence answer ready for each:

| Tech | Why |
|------|-----|
| **Spring Boot 3** | Mature, opinionated, first-class WebSocket + Security + JPA integration. |
| **Java 21** | Virtual threads (timers!), records for DTOs, text blocks for SQL, `.toList()` everywhere. |
| **MySQL** | Team familiarity, relational model fits the domain (users/rooms/players/sessions). |
| **JPA / Hibernate** | Removes boilerplate CRUD; `@EntityGraph` avoids N+1 on hot reads. |
| **STOMP over WebSocket** | Free pub/sub topics and user-specific queues — I didn't have to build routing. |
| **SockJS fallback** | Corporate networks that block raw WS still work via long-polling. |
| **Raw binary WebSocket** | Drawing is 30–60 frames/sec per drawer — JSON was ~4× larger per stroke. |
| **SSE for lobby / dashboard** | Pure server-push, HTTP-native, trivial to debug with curl, no heavy broker. |
| **`@microsoft/fetch-event-source`** | Native `EventSource` can't send headers → can't attach JWT. This one can. |
| **React 19 + Vite** | Fast HMR, modern React features, tiny config. |
| **Tailwind** | Stopped me from reinventing a CSS system. |
| **Axios (with a refresh queue)** | Interceptor hooks make the silent-refresh pattern clean. |
| **JWT (access + refresh)** | Stateless API auth, easy to scale horizontally later. |
| **BCrypt** | Password hashing with a tunable work factor — the boring-correct choice. |

**Memory hook:** *Every piece has one reason. If it didn't earn its place, it isn't in there.*

---

## 6. Authentication flow (3 minutes)

This is the first part of the project that feels "grown-up," and I want to spend real time here because it shows I think about security in layers.

### 6.1 Two-token scheme

- **Access token** — short-lived (15 minutes), attached as `Authorization: Bearer …` on every API call.
- **Refresh token** — long-lived (7 days), stored in an **`HttpOnly` cookie** so JavaScript can't read it. Even if XSS happened, the refresh token isn't exfiltratable from `document.cookie`.

### 6.2 Rotation

On every `/user/refresh` call, I issue a **brand new refresh token** and invalidate the old one. The database only stores the **SHA-256 hash**, not the raw token — so a DB leak alone doesn't give an attacker usable tokens.

### 6.3 Refresh queue on the frontend

When the access token expires, the Axios interceptor catches the 401, fires **one** refresh call, and **queues** every other request that hits 401 in the meantime. They all get retried with the new token once the refresh lands. Without the queue, N parallel requests at expiry would cause N parallel refresh calls — and the second one would fail because the first already rotated the token.

### 6.4 WebSocket authentication

The STOMP client attaches the JWT at connect time. A **`ChannelInterceptor`** on the server validates the token on **every inbound frame**, not just at CONNECT. If the token is missing, expired, or tampered, the interceptor throws, Spring emits a STOMP `ERROR` frame, and the client library disconnects automatically — by the protocol spec. There's no code path where I can "forget" to validate, because it runs on every frame by construction.

**Memory hook:** *"15 minutes, 7 days, rotated every refresh, validated on every frame."*

---

## 7. The real-time layer (4 minutes — the biggest section)

This is the part I want to linger on. If they stop me here and we spend the rest of the meeting on it, that's a win.

### 7.1 STOMP over WebSocket — game state

- Client **publishes** to `/app/room/{code}/join`, `/start`, `/guess`.
- Server **broadcasts** to `/topic/room/{code}` so everyone sees the same events.
- Server sends **personal** errors on `/user/queue/errors`.
- SockJS fallback so locked-down networks still work.

### 7.2 Raw binary WebSocket — drawing

- Dedicated endpoint `/ws-canvas-binary`.
- I wrote a tiny **binary codec** (`BinaryCanvasCodec.java`) — 1-byte opcode + packed stroke data (tool, RGB, line width, uint16 point array).
- **Why:** JSON framing was ~180 bytes per stroke. Binary is ~45. At 30–60 strokes/sec per drawer, that adds up fast on a room with 5 viewers.
- **Server-side check:** before rebroadcasting a stroke, I verify the sender is the current drawer. You can't spoof strokes by forging a frame, because the server checks "whose turn is it" first.

### 7.3 Server-Sent Events — lobby and dashboard

- `/api/rooms/public/stream` and `/dashboard/user-stats/stream`.
- **Why not STOMP here?** These feeds are **pure server-push** consumed by pages that don't need a broker. SSE over HTTP is simpler to debug (literally `curl` the endpoint), no broker, no frame protocol.
- **Gotcha:** the native browser `EventSource` can't send custom headers, so it can't attach the JWT. I use `@microsoft/fetch-event-source` instead, which is a fetch-based SSE client that *does* support headers.
- **Gotcha I actually hit:** I was calling `emitter.completeWithError(e)` inside the initial-send, which runs *before* Spring has attached its async handler. That left the emitter in a completed state when the controller returned, and Spring logged "ResponseBodyEmitter has already completed." Fix: don't call `completeWithError` from the create-path — just log and remove from the list.

### 7.4 The 30-second grace period — my favourite part

This is the bug fountain of the project, and the thing I most want to talk about.

**Scenario:** player B closes their browser mid-game.

1. Spring fires a `SessionDisconnectEvent`.
2. `RoomServiceImpl#handlePlayerDisconnect` finds the `RoomPlayer` row, stashes it in a `disconnectingPlayers` concurrent map, broadcasts `PLAYER_DISCONNECTED_SESSION` to the room (which lights up a red countdown on the other clients), and **schedules** a cleanup task 30 seconds out.
3. If B comes back in 30s → I look them up in the map, **cancel the scheduled task**, mark them active, broadcast `PLAYER_RECONNECTED_SESSION`.
4. If B doesn't come back → the cleanup task runs, flips `isActive = false`, broadcasts `PLAYER_LEFT`, and ends the session if the room is now empty.

**The key design call:** *the server is the source of truth for presence, not the WebSocket state.* If I trusted "socket closed = player gone", every page refresh would look like a rage-quit.

**Memory hook:** *"Disconnect → park → 30s → either cancel or cleanup. Server decides, not the socket."*

---

## 8. Database design (2 minutes)

Six tables, all relational, no document store.

```
users ──┬─▶ rooms (as host)
        ├─▶ room_players ◀── rooms
        ├─▶ user_sessions ◀── sessions ◀── rooms
        └─▶ refresh_tokens
```

Design choices I want to call out:

1. **`RoomPlayer` is a persisted join row, not a transient in-memory set.** This is what makes "rejoin a game in progress" possible — on reconnect I check the DB for an existing `RoomPlayer` record, and if one exists I *know* the player is legitimately part of the room even if their WebSocket is brand new.
2. **`websocket_session_id` on `RoomPlayer`.** Lets me map a raw disconnect event back to a specific player in O(1) via an index, without needing a separate in-memory lookup.
3. **Composite indexes on the hot paths:** `(room_id, is_active)` for lobby queries, `(session_id, is_active)` for in-game player lookups, `(user_id, revoked)` on refresh tokens for fast cleanup.
4. **`refresh_tokens` stores SHA-256 hashes**, not raw tokens — so a DB leak alone can't be replayed.
5. **`session` to `room` is many-to-one**, but the app guarantees only one `ACTIVE` session per room at a time. If I did this again in Postgres, I'd enforce that with a partial unique index on `(room_id) WHERE status = 'ACTIVE'`.

**Memory hook:** *"6 tables, one row per presence, one row per token, indexes on the hot paths."*

---

## 9. LLD concepts and design patterns I actually used (2–3 minutes)

This is where I want to signal that I know what a design pattern is *without* throwing buzzwords at them. Short, honest, with *where* I used each.

1. **Layered architecture** — `controller → service → repository → entity`. Controllers never touch JPA directly, services never touch HTTP. If I had to swap the transport (say, add GraphQL), only controllers would change.
2. **DTO pattern using Java records** — request and response payloads are **immutable records**, validated by `jakarta.validation` annotations. No Lombok `@Data`, no setters, no accidental mutation. Records gave me `equals`/`hashCode`/`toString` for free.
3. **Global exception handling (`@RestControllerAdvice`)** — **one** class converts every exception type into a consistent JSON `ErrorResponse` record. Handlers are ordered most-specific to least-specific, there's a catch-all that logs the stack trace server-side but returns a generic message so we never leak internals. JWT validation distinguishes `ExpiredJwtException`, `MalformedJwtException`, and `SignatureException` — each gets its own response.
4. **Interceptor / filter chain pattern for auth** — JWT is validated both as an **HTTP filter** (for REST calls) and as a **`ChannelInterceptor`** (for STOMP frames). Same concept, two transports. Same idea again with the "marked for disconnect" interceptor — it rejects any frame from a marked user at the protocol layer.
5. **Observer pattern on the frontend** — `WebSocketService` exposes `on(event, cb)` / `off(event, cb)`. Components subscribe on mount and unsubscribe on unmount. This is what fixed a nasty duplicate-toast bug where re-renders were stacking listeners.
6. **Refresh-queue pattern** in the Axios interceptor — one in-flight refresh shared by all 401s, instead of N parallel refreshes racing.
7. **Event-driven SSE broadcast** — `OpenRoomSseService` pushes an update whenever something emits a `RoomListChanged` Spring application event. The publisher doesn't know *who* is listening, only *that* something changed. Classic pub/sub decoupling inside the monolith.
8. **Scheduled-task + cancellation pattern** — the 30-second grace period is a `ScheduledFuture` parked in a `ConcurrentHashMap`. Reconnect → `future.cancel(false)`. Expiry → the future runs and does cleanup. This is a textbook "cancellable timer" pattern and it's the backbone of the resilience story.
9. **Virtual-thread-per-task executor** — timers are blocking I/O workloads, which is exactly where virtual threads shine. One thread per active room is fine; with platform threads I'd have needed a pool and reasoning about saturation.
10. **Strategy-ish split of protocols** — the decision "which transport for which kind of traffic" isn't a textbook pattern, but it's the same *thinking*: pick the right tool for the shape of the data instead of forcing one protocol to do everything.

**Memory hook:** *"Layered. Records for DTOs. One exception advice. Observer on the client. Interceptors on auth. Events for broadcast. Cancellable futures for grace. Virtual threads for timers."*

---

## 10. Security hardening — two short stories (1.5 minutes)

If they ask about security, I want to tell two concrete stories, not a checklist.

### Story 1 — "A user bypassed the frontend check"

- **Original bug:** new players could type a room URL and join a game already in progress.
- **First fix:** backend check that the user had an existing `RoomPlayer` record.
- **Realisation:** a motivated attacker could modify the frontend JS to ignore the "you've been kicked" event and keep sending frames.
- **Final fix:** server-side disconnect enforcement. I keep a `Set<String> markedForDisconnection`. On **every** inbound STOMP frame, the interceptor checks that set — if the sender is marked, the frame is rejected and the server sends a STOMP `ERROR` frame, which by the protocol spec forces any compliant client to close the connection. There's no "ignore this in JS" workaround because the disconnect happens at the **protocol** layer, not the application layer.

### Story 2 — "Silent exceptions are worse than loud ones"

- Early on, half the failure paths in the app were swallowed `catch (Exception e) {}` blocks. No toast, no log, no nothing.
- I did a pass across the whole codebase — backend and frontend — and turned every silent catch into either a proper log-and-rethrow or a user-visible toast.
- JWT validation now distinguishes `ExpiredJwtException` from `MalformedJwtException` from `SignatureException`, and each produces a different, diagnosable response.

**Memory hook:** *"Defence in depth on auth, loud failures everywhere else."*

---

## 11. What I'd improve with more time (1 minute)

Team leads genuinely appreciate hearing this — it signals self-awareness without being self-flagellating.

- **Horizontal scaling** — `disconnectingPlayers` and the `markedForDisconnection` set live in in-memory maps. To run more than one backend node I'd move them to Redis.
- **Flyway migrations** — schema is currently JPA-annotation-driven, which is fine solo but awkward for a team. I'd add a migrations tree before the next person touches the DB.
- **More tests** — I have unit tests for the JWT layer, the binary codec, the exception handler, and the Axios interceptor. The next step is integration tests for the full STOMP join → play → disconnect → rejoin flow.
- **Split `Room.jsx`** — it mixes lobby, canvas, chat, and timer logic. It's the first thing I'd refactor.
- **Observability** — Micrometer + `/actuator/prometheus` before going anywhere near production.
- **Known paused fix**: room codes don't get freed up when a room closes without a session, and a host refreshing the page can cause the room to close. I scoped a minimal-change fix (grace-period the lobby disconnect path; allow code reuse for `CLOSED` rooms) and paused to get approval before touching it.

---

## 12. Likely questions and the answers I want to give

This is the part I should re-read right before the meeting. For each question I've written the **short answer** and a **longer version** so I can stretch if they push.

### Q1. "Why Spring Boot and not something lighter?"
- **Short:** I already knew it, and it gives me WebSocket + Security + JPA in one coherent stack.
- **Longer:** The alternatives I considered were Node/Express with `socket.io` or Go with `gorilla/websocket`. Both are fine, but I'd have had to build auth, the message broker, and JPA-equivalents separately. Spring collapses all of those into one framework, and Spring's STOMP support specifically is battle-tested — I'd rather stand on that than reinvent routing.

### Q2. "Why MySQL and not Postgres?"
- **Short:** Team familiarity, and the queries are simple enough that either would work.
- **Longer:** Postgres has a few features I'd actually use (partial unique indexes for the "one active session per room" rule, JSONB if I ever persisted stroke history). If I were starting again on a team that already knew Postgres, I'd pick it. For this project, nothing I'm doing requires it.

### Q3. "Why STOMP instead of plain WebSocket for game state?"
- **Short:** I wanted topic-based pub/sub and user-specific destinations without writing my own router.
- **Longer:** Plain WebSocket is just a byte pipe — I'd have had to invent message types, subscription logic, and per-user routing myself. STOMP gives me `/topic/*` for broadcasts and `/user/queue/*` for personal messages out of the box, plus `ChannelInterceptor` as a clean place to enforce auth on every frame.

### Q4. "Then why raw binary WebSocket for drawing? Why not STOMP there too?"
- **Short:** Bandwidth. JSON-over-STOMP adds ~4× overhead per stroke, and strokes fire 30–60 times a second.
- **Longer:** I measured it. JSON frames were ~180 bytes per stroke, binary is ~45. At 30–60 strokes/sec per drawer across 5 viewers, that's the difference between "smooth" and "laggy" on a slow connection. STOMP's framing overhead is fine for the ~1 message/sec game-state stream, but it's wasteful per stroke.

### Q5. "How do you know the 30-second grace period is the right number?"
- **Short:** I don't — it's a guess, but it's **configurable** via `app.room.grace-period-seconds`, and I'd tune it with real user data.
- **Longer:** 30s is long enough to cover a page refresh, a brief tunnel/elevator wifi drop, and a network handover on mobile. It's short enough that the rest of the room isn't stuck staring at a disconnected player forever. If I had real telemetry, I'd look at the distribution of reconnect times and pick a number that covers the 95th percentile.

### Q6. "Is your binary canvas codec really necessary? Couldn't you just gzip JSON?"
- **Short:** Compression helps per-frame size, but doesn't help latency or per-message framing overhead as much.
- **Longer:** Gzip would shrink the payload, but (a) it adds CPU cost on both ends, (b) browsers don't gzip WebSocket frames by default — you'd need per-message-deflate, which has its own quirks, and (c) the **framing structure** itself is what lets the server quickly reject forged frames. With a 1-byte opcode I can route a message in one switch; with JSON I'd be parsing every frame just to find out what it is.

### Q7. "What happens if the server restarts mid-game?"
- **Short:** In-flight games are lost. Room state and player history are in MySQL, but the grace-period maps and the round scheduler are in-memory.
- **Longer:** This is the main thing I'd fix for production. The fix is to move `disconnectingPlayers`, `markedForDisconnection`, and the pending-disconnect tasks into Redis. Persistent state (users, rooms, past sessions) already survives because it's in MySQL.

### Q8. "How do you prevent someone from forging a stroke as another player?"
- **Short:** The server checks "is this sender the current drawer?" before rebroadcasting anything.
- **Longer:** The binary handler knows which user is authenticated on the socket (from the JWT validated at connect), and it knows which user is the current drawer (from the round state). If those don't match, the stroke is dropped and not rebroadcast. Same idea for STOMP game actions — validation happens on the server, not on the client.

### Q9. "Why store the refresh token in a cookie instead of localStorage?"
- **Short:** XSS. Anything in `localStorage` is readable by any script on the page. An `HttpOnly` cookie is not.
- **Longer:** If an attacker injects a script via XSS, localStorage-stored tokens get exfiltrated immediately. `HttpOnly` cookies can't be read from JS at all — the browser attaches them automatically on same-origin requests but JS never sees the value. It's not a silver bullet (XSS can still *use* the token to make requests as the user), but it stops the tokens themselves from leaving the browser.

### Q10. "Why rotate the refresh token on every refresh?"
- **Short:** So I can detect replay. If an old refresh token ever shows up again, I know something's wrong.
- **Longer:** Without rotation, a stolen refresh token is usable for its full lifetime and I'd never know. With rotation, the legitimate client always has the newest one; if the old one is ever presented again, either a replay attack is happening or there's a bug. Either way, I can revoke the whole family and force re-login.

### Q11. "What's the worst bug you hit and how did you fix it?"
- **Short:** Duplicate toast notifications from stacked WebSocket listeners, and the SSE "emitter already completed" error.
- **Longer (toasts):** Every re-render was registering a new WebSocket event listener without removing the old one. The fix was the observer pattern with an explicit `off` method, called from the `useEffect` cleanup, plus `useCallback` on the handler so the reference was stable across renders.
- **Longer (SSE):** I was calling `emitter.completeWithError(e)` inside the initial send, which runs *before* Spring has attached its async handler. That left the emitter in a completed state when the controller returned it, and Spring then logged "ResponseBodyEmitter has already completed" when it tried to write the response. Fix: in the create-path, never call `completeWithError` — just log and remove the emitter from the list. Treat that code path as "Spring hasn't taken ownership yet."

### Q12. "Is this production-ready?"
- **Short:** Single-node, yes. Multi-node, not yet — the in-memory maps would need to move to Redis first.
- **Longer:** I'd also want Flyway migrations, a proper observability stack (Micrometer + Prometheus + some log aggregation), rate limiting on room creation and join, and integration tests for the full STOMP flow. Security-wise, I think the critical paths are actually in decent shape — the interceptor-based enforcement is the thing I'm most confident about.

### Q13. "If you had to add one more feature, what would it be?"
- **Short:** Persisted stroke history, so you can replay a round or recover the canvas after a reconnect.
- **Longer:** Right now if you reconnect mid-draw you see a blank canvas until the next stroke. Storing strokes on the server (even just in memory per active round) would let me send the current canvas state on reconnect. It's also the foundation for a "replay" feature.

### Q14. "What design patterns did you use? Name a few."
- **Short:** Layered architecture, observer (on the frontend event bus), interceptor (auth filters + channel interceptors), pub/sub (Spring events), DTO (records), and a cancellable scheduled-task pattern for the grace period.
- **Longer:** See section 9 — I can walk through any of them with a concrete place I used it. The one I'm proudest of is the interceptor pattern because it shows up in three places (JWT HTTP filter, JWT channel interceptor, marked-for-disconnect interceptor) and each one is the same idea applied at a different layer.

### Q15. "What did you learn from building this?"
- **Short:** Most of the work is the unhappy path. Maybe 30% of the effort was "make the feature work," 70% was "make it not break when something goes wrong."
- **Longer:** I came in thinking the game logic would be the interesting part. It wasn't. The interesting part was authentication refresh, disconnect grace periods, error surfacing, and protocol-level enforcement — all of that came out of asking "what happens when something goes wrong?" over and over. That shift in mindset is what I think I most want to take into my next project.

---

## 13. Closing line I want to end on

> *"The thing I didn't expect going in is how much of the project turned out to be about recovering from failure rather than the happy path. Auth refresh, disconnect grace periods, loud error surfacing, protocol-level enforcement — all of that came out of 'what happens when something goes wrong'. The happy path was maybe 30% of the work. The other 70% was making sure nothing gets stuck or silent when reality deviates."*

That's the line I want to leave them with. It signals I've moved past "does it work on my machine" into "does it work when users do weird things."

---

## 14. Things I should NOT say

A few traps I want to avoid under pressure:

- **Don't** say "I used *X* because it's the best." I picked *X* because it fit *this* problem.
- **Don't** oversell the security. I did the right things, but I haven't had it audited and I'm sure there are gaps.
- **Don't** name-drop patterns I can't explain. If I say "observer pattern" I need to be ready to point at `on`/`off` in `WebSocketService`.
- **Don't** claim "production-ready" without the qualifiers. Single-node yes, multi-node no.
- **Don't** get defensive about the known issues (room code reuse, host refresh). Lead with "I already scoped a fix, I paused to get sign-off."
- **If I don't know something**, say so and offer to look it up. Guessing is worse than not knowing.
