# Publishing a Usion app + live deployed references

**External agents:** start with [external-agent-release.md](external-agent-release.md).
The private download's personal token now supports static hosting directly:
`POST https://agents.usions.com/v1/games/uploads` (raw ZIP or HTML), then
`POST https://agents.usions.com/v1/games` using its returned iframe_url. No separate
hosting account is needed. The bundled helper performs both steps and can verify
the served asset hashes. Path A below describes the internal builder; its paths
are not upload instructions for an external agent.

## Path A — Static bundle (AI-Creator pipeline)

Bundle = self-contained `index.html` (CSS/JS inlined, no CDNs, no build step).
Do NOT include the SDK script tag — `host.py` injects
`<script src="https://usions.com/usion-sdk.js"></script>` into `<head>` at
deploy time (`backend/services/miniapp_builder/host.py`).

Hosting (S3, bucket `mongolgpt-messenger`, ap-southeast-1; served via the
custom domain when `AWS_S3_CUSTOM_DOMAIN` is set; `CacheControl: no-cache`):

- Preview: `miniapps/preview/{project_id}/{session_id}/index.html`
- Release: `miniapps/apps/{project_id}/v{version}/index.html`

Publish flow (`orchestrator.publish_app`):
1. Tier-1 moderation/quality gate (fails → 422 with issues).
2. `_detect_kind` reads the BUILT code: `multiplayer = true` iff it contains
   `Usion.game.join` / `realtime` / `action` / `connect` /
   `.onPlayerJoined` / `.onRealtime`. It is a **game** when the entry HTML
   declares `<meta name="usion:kind" content="game">`, or (no marker) the code
   touches `Usion.game.*` or calls `Usion.leaderboard.submit`; multiplayer code
   is always a game; `content="app"` keeps a non-game an app. **Every game must
   carry the marker** — a canvas game with no `Usion.game` call was otherwise
   registered as an app and missed Explore's game rows, GameTok and Game Center.
3. Service upserted in the registry: tags `[game|app, "ai-generated",
   "iframe"]` (+ `"multiplayer"`), `iframe_url` = live URL. Multiplayer games
   get `realtime: {connection_mode: "platform", connection_transport:
   "websocket"}` → rooms, matchmaking, and `game_invite` chat flow work
   automatically.
4. Each publish bumps `current_version` and writes a `MiniAppVersion` doc.
   Visibility: public (default, searchable) or private.

Quality flags that trigger auto-repair / rejection: `mp_missing_join`,
`mp_missing_sync`, `mp_missing_peer_events`, `fictional_sdk_call`, `no_script`.
Avoid all five by construction.

## Path B — Hand-built microservice

1. Create `microservices/<name>/` (Next.js is the house pattern; see existing
   services). Load the SDK yourself in the page:
   `<script src="https://usions.com/usion-sdk.js"></script>`
   (local dev: `http://localhost:3100/usion-sdk.js` from the shared design
   system service).
2. Deploy: **Vercel** for client-only apps; **Railway** when the game needs its
   own server (direct mode). Note from project memory: Vercel deploys from this
   monorepo can get stuck — rsync the service to /tmp and deploy from a non-git
   dir if needed.
3. Register the service in the registry with a seed script — copy the pattern
   in `backend/scripts/seed_example_games.py` (sets name, description,
   `iframe_url`, `service_type`, tags, `game_config`/`realtime`). ⚠️ Seed
   scripts run against the PRODUCTION MongoDB (see CLAUDE.md) — read before
   writing, prefix test entities.
4. Local dev ports are assigned in CLAUDE.md's Service Ports table; add yours.

## Path C — Direct Usions game hosting with a restricted API token

Private downloads use **https://agents.usions.com**, with a revocable personal
`usion_sk_` token valid for at most 30 days. Load it privately from credentials.env.
Only uploads, registering a game or a service, status and updates of your own
games and services, and reading the creator's own stats are allowed. The backend enforces scopes even if callers use another hostname.
Existing non-skill integrations with older credentials are separate; do not use
their service-management APIs with a game-agent download token.

```
POST /v1/games/uploads          # raw ZIP/HTML → hosted URL + manifest
GET  /v1/games/uploads/{id}     # owner-only upload status
POST /v1/games                 # register a game or service from your own upload
GET  /v1/games                 # list owned games
GET  /v1/games/{id}            # owned-game status
PUT  /v1/games/{id}            # update metadata/URL/publish state
POST /v1/games/{id}/room       # the game's official room (create or get)
GET  /v1/stats                 # the creator's dashboard numbers (see stats.md)
```

Use `scripts/registry.py`; see external-agent-release.md for the full sequence.
No delete, secret rotation, token creation, bot/skill/app management or player
login is available. New iframe_url values must match your own hosting receipt.
Register body: `{name, description, service_type: "game" | "app", iframe_url, image,
cost, tags, is_published, realtime?, multiplayer?, max_players?, genre?, sdk?,
leaderboard?, visibility?, allowed_usernames?, header_theme?, kid_safe?,
allow_screen_capture?}`. Platform
multiplayer is supported; custom servers/webhooks and unknown fields are rejected.
Decide the kind from what you built: something people play → `"game"`; a tool,
page or anything else people use → `"app"` (a service; game settings and game
tags are dropped). No `service_type` = a game. An update never changes the kind.

**Safe for under 16 (`kid_safe`):** every new service answers one yes/no:
is it suitable for people under 16? People under 16 see and open only
`kid_safe: true` services (lists, search, GameTok, detail, iframe token, rooms,
matchmaking, voice and the daily game push); for them anything else is "not
found" / *"This game isn't available for your age."* The general registry
(`POST /registry/services/register`) requires it (422 without it); the game
token API above treats an omitted answer as `false`. Change it later with an
update (`PUT`, `"kid_safe": true|false`).
What counts as not safe, and the other rules a game is removed for breaking
(copies, wrong category, outside payments, gambling, unfair contests), are in
[Rules every game must follow](sdk-reference.md#rules-every-game-must-follow).

**Screenshots (`allow_screen_capture`):** players can screenshot and
record your app by default. To turn that off in the phone app (captures come out
black, with the Usions icon on iPhone), send `"allow_screen_capture": false` on
register or `PUT`; `true` turns it back on. A player's Go Live always shows the game.
See "Screenshots and screen recordings" in `sdk-reference.md`.

**Official room (the game's own chat room):** a game **played more than 10,000
times** can have ONE official room in Usions Rooms — a public chat room for its players, shown with
a verified check. Its name and picture are always the game's (they follow a
rename or a new icon; nobody can edit them on the room) and you, the game's
creator, are its admin. **A listed game gets it automatically within about 6
hours of passing 10,000 plays** (once — if you delete it, it doesn't come
back); send `"create_room": false` (or `"auto_room": false`, also on `PUT`) to
say no. You can also make it yourself once the game has the plays, with
`POST /v1/games/{id}/room` (`python3 scripts/registry.py room GAME_ID`), which
creates it the first time and returns the same room after that (`{room_id,
created, name, avatar, listed}`). Before that the answer is 403
`GAME_NEEDS_PLAYS`, so don't promise players a room in a new game, and hide a
room button when `Usion.openRoom()` answers `NO_ROOM`. The game needs
an icon (`image`) first (422 `GAME_HAS_NO_ICON`). While the game is private
the room exists but stays out of the room list (`listed: false`); it appears
once the game is public. In the app, the creator can also make it on Create
room by picking the game. Inside the game, `Usion.openRoom()` takes the player
there (SDK ≥ 2.48). A service registered through the general registry
(`usion_sk_` with `services:write`) uses `POST /registry/services/my/{id}/room`.

**Explore category (games):** `genre` is `strategy` (think: puzzle, cards,
board, turn-based, quiz) or `action` (react: shooters, racing, arcade, sports,
reflex). It picks the game's category row on Explore; the other rows — Most
played, Trending, New games, Best multiplayer games — are computed from usage,
live players, publish date and the `multiplayer` tag. Omit it and the platform
infers one from the tags and name when it can; set it explicitly to be sure.

**Landscape games (phones):** add the tag `"landscape"` to a game that plays
best sideways (wide 3D worlds, racing, shooters). In the Usions mobile app the
game then always opens sideways: the game's WebView is turned 90° and gets a
wide viewport (width > height), while the Usions header and controls stay
upright. It is fixed per game — it does not follow the phone's rotation, and
there is no SDK call to switch at runtime (`Usion.screen.orientation()` /
`onOrientationChange` only tell you how the phone is held, SDK ≥ 2.51). Without the tag a game is shown
upright, and turning the phone does nothing. On web the tag changes nothing:
the game runs in the browser window at whatever size it has. So lay out from
the real viewport size (`resize` events), never from the tag. Set it in `tags`
when registering, or add it later by updating the service's `tags`.

> The general service features below describe host behavior and separately
> authorized service integrations. They do not expand the game-token allowlist.

**Guest access (web):** logged-out visitors can open free services from shared
links by default and are asked to log in only when they try to save or send
something (see "Guest visitors" in `sdk-reference.md`). If your app truly has
no logged-out surface, register with `"guest_access": "none"` — the web then
shows a login screen at the door instead of a half-working app. Omit the field
(or `"full"`) to stay open; paid services are door-gated automatically.

**Platform-set flags (not in the registration body):** the Usion team sets
these on the service doc on request — `background_audio: true` keeps the app's
audio playing while the mobile app is backgrounded (radio/podcasts; see
"Background audio" in `sdk-reference.md`), and `capabilities.friends_check:
true` enables the signed friendship check below. Clients see
`background_audio`; `capabilities` is never returned to clients.

**Public | Private:** `"visibility": "private"` (with
`"allowed_usernames": ["bat", ...]`, up to 50) makes a service visible only to
you and those people. For them it shows up first in every Explore row, in the
GameTok feed and in search; everyone else never sees it (nor on leaderboards),
and for them the detail read, iframe token, bot chat, game rooms, matchmaking
and world joins all refuse with *"This app is private. Ask its creator to add
you."* That makes it the way to playtest multiplayer with a closed group before
launch: you and the people you added can invite each other and get matched
together. Switch it to `"public"` (on `PUT /services/my/{id}`) to list it; an
unknown username fails the save with a 422 that names it. Omit both fields to
stay public. The owner's own reads (`/services/my`) return `allowed_users`
({id, username, name, avatar}).

Token management endpoints (`POST/GET/DELETE /registry/api-tokens`) require a
real login session — an API token cannot mint more API tokens (no escalation).

E2E test: `cd backend && python -m scripts.test_api_tokens`.

### Hybrid tabbed services (`tabs` — native chat + your app's tabs, SDK ≥ 2.25)

A **bot** service that also serves a web app can register `tabs`: the host
renders ONE screen with the platform's native bot chat as one tab and your
app's pages (one persistent iframe/WebView) as the others. Requirements:
`"bot"` in tags (chat rides your webhook + Bot API) **and** `iframe_url`
(where the non-chat tabs load). SDK v2 only for now.

```jsonc
{
  "name": "My Studio", "tags": ["bot"], "service_type": "bot",
  "iframe_url": "https://studio.example.com",
  "webhook_url": "https://studio.example.com/api/usion-bot",
  "tabs": [
    { "key": "chat",    "label": "Assistant" },                       // no path = the native chat tab (exactly one required)
    { "key": "explore", "label": "Explore", "path": "/explore" },
    { "key": "create",  "label": "Create",  "path": "/create" },
    { "key": "results", "label": "Results", "path": "/results" }
  ],
  "default_tab": "chat"   // optional; must match a tab key
}
```

Rules enforced at registration (422 otherwise): ≤ 5 tabs, unique
`key`s (`[a-z0-9_-]{1,32}`), labels ≤ 24 chars, exactly one chat tab (no
`path`), other paths are **relative** (`"/x"`, never absolute URLs or `//`).
Update via `PUT /registry/services/my/{id}` — send a new `tabs` array to
replace, `"tabs": []` to remove. In-app contract (`Usion.onHostNavigate`,
`Usion.openChat({prefill})`, `Usion.reportPath`) is in
`references/sdk-reference.md` → "Hybrid tabbed services".
E2E test: `cd backend && python -m scripts.test_service_tabs`.

## Hosted game servers (`connection_mode: "hosted"` — platform runs your server)

Instead of operating direct-mode infrastructure yourself (Path B on Railway),
ship ONE server bundle file and let the platform rooms runtime execute it —
bundle contract and runtime guarantees in `references/multiplayer.md` "Hosted
rooms". This requires a separately authorized internal/creator path. The restricted
Path C game-agent token supports platform relay only, not custom hosted server code:

- `realtime: { connection_mode: "hosted", server_bundle_url: "https://…/server.js" }`.
  `server_bundle_url` is REQUIRED: https with a publicly reachable host
  (localhost/private IPs rejected outside dev). The runtime fetches it (512 KB
  cap) and runs it sandboxed.
- **Do NOT set `realtime.ws_url`** — hosted services get their ws endpoint
  from the platform, and a developer-supplied `ws_url` is rejected with 422.
  Clients receive the platform-assigned endpoint through the room access API
  automatically when they call `Usion.game.connectDirect()` (503 until ops has
  pointed `ROOMS_RUNTIME_WS_URL` at the runtime fleet).
- **World rooms:** add tag `world` (alongside `game`, `multiplayer`) for
  drop-in/drop-out rooms with backfill instead of fixed match rosters.
  `max_players` is clamped per transport at registration: ≤ 200 for
  direct/hosted, ≤ 32 for platform relay (relay fan-out is O(N²)); default 100
  with the `world` tag.

## Server-triggered notifications (your backend → a Usion user)

When a job finishes while the app is closed (e.g. a video render), your own
backend notifies the user via the signed REST endpoint — the in-app
`Usion.notify` only works while the app is open.

```
POST {API_URL}/services/{service_id}/notify
Header  X-Usion-Signature: <hex HMAC-SHA256 of the raw body>
Body    {"user_id": "...", "title": "...", "body": "...", "path": "/optional/in-app/path"}
```

- **Auth:** HMAC-SHA256 over the exact raw request body, keyed by the service's
  `realtime.signing.shared_secret` (≥ 16 chars). `403` if no secret is
  configured, `401` on signature mismatch.
- **Where the secret comes from** — it is **revealed exactly once** and is
  write-only thereafter (every read excludes it), so store it in your backend's
  env (e.g. `USION_NOTIFY_SECRET`) when you get it. Three ways to obtain one:
  - **Creator path** (`usk_live_…` key): auto-minted when you register via
    `POST /services` (returned once as `signing_secret`); the Mini App Creator publish
    flow mints one too. Lost it? Rotate (owner-only):
    `POST /services/{id}/signing-secret/rotate` → fresh `signing_secret`, old one
    dies immediately.
  - **Mobile-user path** (Service Creator UI with a real login, or a legacy
    non-skill service integration token): mint/rotate via
    `POST /registry/services/my/{id}/notify-secret`, or the **Server notification
    key** row when editing a saved service in Service Creator (web + mobile).
  - **Game-agent token** (`games:*` scopes, the default Service Creator token):
    `POST https://agents.usions.com/v1/games/{id}/notify-secret` on a game you
    own, or `scripts/registry.py notify-secret GAME_ID --output FILE`.
  - **Seed script** (`KLING_NOTIFY_SECRET` → `seed_*.py`) for first-party
    services that set it explicitly.
- **Scope/limits:** identical to `Usion.notify` — only that service's user,
  ≤ 20/hour per user, title/body/path sanitized + capped, muted users dropped.
- Online users get an in-app banner; offline users get an OS push that reopens
  the app at `path`. Response: `{"success": true, "delivered": "banner"|"push"|"muted"}`.

Node example:

```javascript
const body = JSON.stringify({ user_id, title: 'Render complete', body: 'Tap to view', path: `/render/${id}` });
const sig = crypto.createHmac('sha256', SHARED_SECRET).update(body).digest('hex');
await fetch(`${API_URL}/services/${SERVICE_ID}/notify`, {
  method: 'POST', headers: { 'Content-Type': 'application/json', 'X-Usion-Signature': sig }, body });
```

E2E test: `cd backend && python -m scripts.test_notifications`.

## Server-verified friendships (your backend → "are these my viewer's friends?")

For server-side friends-only gates (a `Usion.cloud.friends` value is only a
hint). Opt-in per service (`capabilities.friends_check: true`, set by the Usion
team); same signing secret and header as `/notify`.

```
POST {API_URL}/services/{service_id}/friendships
Header  X-Usion-Signature: sha256=<hex HMAC-SHA256 of the raw body>
Body    {"iframe_token": "<the viewer's CURRENT iframe token>", "candidate_ids": ["uuid", ...], "ts": <unix seconds>}
→ 200   {"user_id": "<viewer>", "friend_ids": ["uuid", ...]}
```

- The iframe token must be valid **for this service** and not a guest's — a
  service can only ask about a user signed into it right now, and only about
  that user's own friendships.
- Answer = accepted (mutual-consent) friends among the candidates, blocks in
  either direction removed, in candidate order, deduped.
- Errors: `400` bad body / >100 candidates / `ts` outside ±300 s, `401` bad
  signature or token, `403` not opted in or no secret, `404` unknown service,
  `429` over 120 requests/min per service. Cache answers a few minutes.
- Tests: `cd backend && python -m pytest tests/test_service_friendships.py`.

## Releasing an SDK change (only if the app needs a new SDK API)

Follow CLAUDE.md "How to release an SDK change" exactly: edit
`packages/sdk/src/modules/*.js` (never the build artifacts), update
`packages/sdk/types/index.d.ts`, `npm run build:copy` + `npm test`, bump
version, commit source + artifacts together. Web deploy ships the injected
bundle to all iframes; npm publish is automated by
`.github/workflows/publish-sdk.yml`.

## Live deployed exemplar apps (verified in seed scripts / repo)

**Start here — «13» (Mongol Poker) is the reference game.** Live:
https://13-phi-ten.vercel.app · Source (MIT):
https://github.com/nelsuh/13 — three files, no build step
(`index.html` + `script.js` + `style.css`), Path A style. It is the working
implementation of every rule in
[multiplayer.md](multiplayer.md): the `launchedSolo(config)` launch-mode split
(GameTok → instant 4-player bots round; chat invite → waiting hall), the
waiting hall with per-player READY + host start + seat order locked into the
deal action, solo→host promotion via `onRoomAssigned`, the turn grace clock
(wall-clock deadline, frozen while disconnected, elected proxy auto-move for a
sleeping phone), 20 s forfeit grace, checkpoint-written-by-the-last-actor plus
replay recovery, the resume/net watchdogs, leaderboard submit + Game Center,
`reportResult` standings, and mn/en i18n. Read it before writing a
multiplayer game; copy its structure rather than inventing one.

Official reference games (seeded by `backend/scripts/seed_example_games.py`):

| App | Live URL | Git repo | What it demonstrates |
|-----|----------|----------|----------------------|
| Space Invaders Duel (turn-based reference) | https://usion-example-turnbased.vercel.app | https://github.com/ugshanyu/usion-example-turnbased | `action()`/`onAction` turn-based pattern |
| Tag Arena (real-time reference) | https://usion-example-realtime.vercel.app | https://github.com/ugshanyu/usion-example-realtime | host-authoritative realtime loop; direct server at https://tag-arena-server-production.up.railway.app |

Other production deployments:

| App | Live URL | Source |
|-----|----------|--------|
| XO 8×8 | https://usion-xo-platform.vercel.app | https://github.com/ugshanyu/usion-xo-platform · seed `backend/scripts/seed_xo8x8.py` |
| Pong (WebRTC) | https://pong-webrtc-production.up.railway.app | https://github.com/ugshanyu/usion-pong-webrtc · `microservices/pong/` — DataChannel + WS fallback |
| Space Craft v2 | https://space-craft-v2-production.up.railway.app | https://github.com/ugshanyu/space-craft-v2 — 4-player server-authoritative |
| **Tilt Royale** (direct-mode reference) | https://tilt-royale-production.up.railway.app | https://github.com/ugshanyu/tilt-royale · seed `backend/scripts/seed_tilt_royale.py` — 2–4p server-authoritative tilt battle royale on Railway Singapore; the most complete example of the SDK netcode helpers (`createPredictor` + `createInterpolation`) + server-side lag compensation, with a shared pure-physics module so client prediction stays bit-identical to the server sim. Read its README as a direct-mode tutorial. |
| **Tank 2D** (direct-mode, binary protocol; service id `tank2d`) | https://tank2d-production.up.railway.app | https://github.com/ugshanyu/tank-2d · seed `backend/scripts/seed_tank.py` — 2v2 tower-destruction arena, joystick-to-drive (tilt opt-in) / touch-to-shoot, bots fill empty seats. Direct-mode reference that does NOT use the SDK's JSON realtime channel: it mints the access token via `Usion.game._fetchDirectAccess` then opens its OWN **binary** WebSocket (11-byte inputs, quantized snapshots) to the Railway server, which validates the RS256 token against the platform JWKS (`server/auth.js`). Shared deterministic sim → client prediction + reconciliation + entity interpolation. The Railway server also serves the static client (one host for iframe + WS). Use this pattern when you want maximum wire efficiency and your own transport instead of `Usion.game.realtime`. |
| **Tank 3D** (direct-mode, binary protocol; service id `tank-3d`) | https://tank-3d-production.up.railway.app | https://github.com/ugshanyu/tank-3d · seed `backend/scripts/seed_tank3d.py` — the FIRST-PERSON build of the Tank arena: Three.js commander sight, tilt to drive / drag to traverse the turret, power-ups, destructible cover and a 5-shell magazine. Same direct-mode binary-WebSocket pattern as Tank 2D, on its OWN Railway service — the 2D and 3D protocols are not wire-compatible, so they must keep separate service ids and servers (client `SERVICE_ID`, the seeded service id, and the server's `SERVICE_ID` env var must all agree or joins fail auth). Bots only fill an ODD human count, so matches stay even. |
| Contra P2P | https://contra-p2p-production.up.railway.app | https://github.com/ugshanyu/usion-contra-p2p — browser-to-browser WebRTC |
| Voiceify TTS | https://voiceify-tts.vercel.app | `microservices/voiceify-tts/` (monorepo) |
| Kling/MongolGPT Studio | https://kling-studio.vercel.app | https://github.com/ugshanyu/mongolgpt-studio (private) · `microservices/kling-studio/` |
| Video Editor | https://video-editor-bay.vercel.app | `microservices/video-editor/` |
| Random Chat | https://random-chat-production-31c3.up.railway.app | `microservices/random-chat/` |
| UsionFlow mini-app | https://app.mongolgpt.mn/miniapp | `backend/scripts/seed_usionflow_miniapp.py` |
| **Flappy** (friends leaderboard reference) | https://usion-flappy.vercel.app | https://github.com/ugshanyu/usion-flappy · seed `backend/scripts/seed_flappy_bird.py` — single-player arcade game and the reference for `Usion.leaderboard`: submits on game over, shows accepted-friends records via `leaderboard.friends()`, and its seed sets `leaderboard: {enabled: true, order: "desc"}` on the service doc (the gate for the `lb:*` channel). Static single file on Vercel (Path B, loads the SDK itself). |
| **Beat Steps** (rhythm / DDR-style, solo + 2–8p versus race, leaderboard) | https://usion-beat-steps.vercel.app | https://github.com/ugshanyu/usion-beat-steps · seed `backend/scripts/seed_beat_steps.py` — four-lane arrow rhythm game built from written scores: `chart.js` turns a score's melody line into arrows (lane from pitch contour, three difficulties by beat grid + minimum gap), `judge.js` implements DDR A rules — Marvelous…Miss windows, freeze arrows (hold / release grace / O.K. / N.G.), the 1,000,000-max money score, combo, life, AAA…E grades (both pure and unit-tested), and `audio.js` is a Web Audio synth whose clock IS the game clock (output latency subtracted, song rebased after a frozen-WebView pause). `versus.js` is a compact platform-relay race: waiting hall (READY / host start / `invite()` / play-solo escape), `onRoomAssigned` promotion, host `start` action with settings + locked players, 4 Hz `progress` realtime race bar, `finished` actions ranked by the pure `standings.js`, `results` action + one `reportResult`, straggler + host-vanished fallbacks, quick chat bubbles. Per-song records in `Usion.storage`. Seven public-domain classical pieces generated from MIDI, no recordings. Vanilla ES modules, no build step, en/mn. |
| **Quiz Party** | https://quiz-party-production.up.railway.app | https://github.com/ugshanyu/usion-quiz-party · seed `backend/scripts/seed_quiz_party.py` — quiz platform registered as a SERVICE (no game tags) that still runs live multiplayer over the platform relay: rooms/lobby work because the seed persists `game_config` + `realtime` directly (room APIs never re-check tags). Kahoot-style host-authoritative sessions via sequenced `action()`s + `realtime()` answers, `Usion.lobby` join codes, scoped-token auth via `/iframe/verify-token`, and service-scoped iframe tokens on the room REST APIs. |

SDK + design system:

- SDK bundle (injected/loaded by every app): https://usions.com/usion-sdk.js
- Design tokens: https://usions.com/usion-design-system.css

In-repo source exemplars: `microservices/tic-tac-toe/app/page.tsx`
(platform-mode lifecycle), `microservices/pong/` (direct mode + WebRTC),
`microservices/block-stack/server.js` (`RoomRuntime` authoritative loop),
`microservices/tilt-arena/` (device-orientation input, 10 players).
