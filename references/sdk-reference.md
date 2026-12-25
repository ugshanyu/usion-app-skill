# Usion SDK — full API reference

Source of truth: `packages/sdk/src/modules/*.js` and `packages/sdk/types/index.d.ts`
(browser SDK `2.34.0`). The browser bundle is served at
`https://usions.com/usion-sdk.js`; the immutable version is
`https://usions.com/sdk/v2/2.34.0/usion-sdk.js`. The npm registry may
lag the browser release; verify the published package version before relying on it.
If anything here disagrees with the source, the source wins.

> **Chat-list surfacing is automatic (SDK ≥ 2.15).** Your app appears in the
> user's chat list only after they *actually interact* with it — the first real
> tap/click/key/touch — not when it merely opens. The SDK detects this for you
> (an internal one-time `USER_INTERACTION` beacon); you don't need to call
> anything, and automatic load-time SDK calls never count as engagement.

## Contents

1. [Lifecycle & config](#lifecycle--config)
2. [User](#user) · [Wallet](#wallet) · [Session](#session)
3. [Storage (durable)](#storage-durable) · [File storage](#file-storage) · [Cloud KV](#cloud-kv-server-persisted)
4. [Game (multiplayer)](#game-multiplayer)
5. [Lobby](#lobby) · [Matchmaking](#matchmaking) · [Leaderboard](#leaderboard)
   · [Achievements](#achievements-sdk--245)
   · [Voice](#voice-usioncall-sdk--235)
6. [Chat](#chat) · [Bot](#bot)
7. [Results, sharing, misc root methods](#results-sharing-misc)
8. [Hybrid tabbed services](#hybrid-tabbed-services-sdk--225)
9. [UI utilities](#ui-utilities) · [Screenshots and screen recordings](#screenshots-and-screen-recordings-sdk--252)
10. [Backend channel & allowlist](#backend-channel)
11. [Error model](#error-model-sdk--222)
12. [APIs that DO NOT exist](#apis-that-do-not-exist)
13. [Rules every game must follow](#rules-every-game-must-follow) · [Prize contests](#prize-contests-real-money-or-credits)

## Lifecycle & config

```javascript
Usion.init(callback)   // callback(config) — fires once config arrives from host
Usion.init()           // ALSO returns Promise<config> (SDK ≥ 2.22): await Usion.init()
Usion.init({timeout: 8000})  // rejects UsionError(INIT_TIMEOUT) if the host never
                             // sends INIT (embedded but host silent) — no more
                             // hanging forever; a late INIT still fires the callback
Usion.version          // SDK version string
Usion.config           // read-only current config
Usion.getLaunchParams() // {path, ref, roomId, mode} — how the host opened this app
```

**Never decide "I'm not inside Usions" from `window.parent === window`.** The
mobile app runs your app in a React Native WebView, where there is no parent
window — that check makes every signed-in phone user a logged-out guest (and
skips their language). Wait for INIT; if you add a standalone fallback timer,
let a late INIT still upgrade to the signed-in user. `window.ReactNativeWebView`
exists inside the mobile app if you need a hint.

`config` fields: `userId, userName, userAvatar, authToken, sessionId,
sessionData, balance, results, theme ('light'|'dark'), language, socketUrl,
webTransportUrl, roomId, playerIds, serviceId, serviceName, apiUrl,
connectionMode ('platform'|'direct'), launchPath, ref, mode`.

### The auth token: scoped, late, and refreshed (read it LIVE)

`config.authToken` is a **scoped iframe token** (JWT with `purpose: "iframe"`,
bound to YOUR service id, ~60-min TTL) — never the user's full JWT. Three
contracts every app with its own backend must follow:

- **It can be absent at first INIT.** The host sends INIT immediately and mints
  the token in parallel, so the first seconds of a session are legitimately
  tokenless; the token arrives via a follow-up INIT (the SDK ≥ 2.24.1 merges it
  into `Usion.config.authToken` / `Usion.user.getToken()` without re-firing your
  init callback). Don't fire authenticated requests the instant init fires —
  wait/spinner until the token exists, and on a 401 wait briefly for a fresh
  token and retry once before showing an error.
- **Read it per request, never cache the boot value.** The host re-mints and
  re-INITs before the 60-min expiry; `Usion.config.authToken` and
  `Usion.user.getToken()` always hold the current token. A copy taken at init
  goes stale and turns into 401s an hour in.
- **Your server verifies it with `POST {apiUrl}/iframe/verify-token`**, body
  `{"token": "...", "expected_service_id": "<your service id>"}` →
  `{user_id, name, avatar, is_guest}`. Do NOT send it to `/auth/me` — user-facing
  endpoints reject iframe-scoped tokens by design. Never trust a client-claimed
  user id; verify server-side and cache briefly. Game-room REST endpoints
  (`POST /games/rooms`, `/games/rooms/{id}/join`, `GET /games/rooms/{id}`,
  matchmake) DO accept the scoped token — but only for rooms of your own
  service.

### Guest visitors (web) — design for them, they're your funnel

On the web, a **logged-out visitor can open your app from a shared link** and
should get a real taste of it before being asked to sign up. What that means
for your code:

- **Identity:** guests appear as `userId` starting with `guest_` (e.g.
  `guest_5f0c…`), name "Guest". The id is stable per browser, so per-user
  device storage keys keep working. It is NOT an account.
- **Their token is real.** Guests receive a scoped iframe token too; your
  backend verifies it through the same `/iframe/verify-token` call and gets
  `{user_id: "guest_…", name: "Guest", is_guest: true}`. So don't blanket-401
  tokenless-looking visitors — verify, branch on `is_guest`, and serve your
  **read-only / anonymous tier**: browse content, daily puzzle, solo play.
  Progress keyed by the `guest_` id is fine (anonymous, per-device); don't
  attach anything you'd regret to it (payments, cross-device state).
- **Platform writes fail with `AUTH_REQUIRED` for guests** — `lb:submit`,
  `cloud.set/incr`, multiplayer (`game.connect/join`, lobby, matchmaking),
  payments, share, invites. The host shows the visitor a login prompt at that
  moment and, for `leaderboard.submit`, replays the score after they sign in.
  Your job is only to not crash: wrap these in try/catch (you should already)
  and let solo/local modes carry the experience. Reads keep working: `lb.top`
  serves the real board, `cloud.get` returns empty, local `storage.*` works.
- **Opting out:** if your app genuinely has no guest surface, set
  `guest_access: "none"` on your service registration — logged-out visitors
  then get a login screen instead of a half-working app (paid apps and SDK v3
  apps are gated like this automatically). Default is open; prefer it — a
  playable teaser converts far better than a wall.

**Single vs multiplayer (SDK ≥ 2.18):** `Usion.getLaunchParams().mode` is
`'single'` (opened from Explore / the Game hub, played solo) or `'multiplayer'`
(opened from a game invite in a chat). The host declares it authoritatively —
branch on it to skip lobby/matchmaking UI in single-player or wire up netcode in
multiplayer. `Usion.game.isMultiplayer()` is the boolean shortcut. Don't infer
mode from `roomId` yourself: a single-player game may still get an auto-created
room, so trust `mode`. A `'single'` launch can be PROMOTED into a multiplayer
room after launch when the user taps the host's Share button — see
`Usion.game.onRoomAssigned` (SDK ≥ 2.20): `roomId`/`mode` update and the SDK
auto-joins. So register multiplayer handlers up front even in `'single'`.

**Deep-linking:** when the user taps a notification carrying a `path`, the app
reopens and `Usion.getLaunchParams().path` returns that path. Read it in your
`init` callback and route to the right screen (the host never drives your
internal router — it just hands you the path). Example:

```javascript
Usion.init(() => {
  const { path } = Usion.getLaunchParams();
  if (path) router.go(path);   // your app's own routing
});
```

Contexts: **embedded** (iframe/WebView — everything relayed via postMessage to
the host's authenticated socket), **standalone** (own Socket.IO socket; needs
`socketUrl` + token), **direct** (game-server WebSocket). The SDK auto-detects;
you normally just call `Usion.game.connect()`.

## User

```javascript
Usion.user.getId()      // string|null  (sync)
Usion.user.getName()    // string|null
Usion.user.getAvatar()  // string|null
Usion.user.isAdult()    // true | false | null   (sync, SDK >=2.29)
Usion.user.getToken()   // JWT for socket connections (used internally)
Usion.user.getProfile() // Promise<{id, name, avatar, isAdult}>
Usion.user.openProfile(userId) // SDK >=2.33 — open ANOTHER player's Usion profile (void)
```

`openProfile(userId)` shows that player's profile over your app (their
records, a Message button); your app keeps running underneath and back returns
to it exactly where it was. Use it wherever you show other real players — above
all on leaderboard rows (see "Leaderboard + records"). Pass a real user id
(`entry.user_id`, `room.player_ids[i]`); it is a no-op for bot/AI seats you
made up, `guest_` ids, outside the Usion host, and on hosts that predate it, so
never gate gameplay on it.

### Age gating (`isAdult`)

The platform tells you **whether** the user is 18+ and nothing else — you never
receive a birth date or an exact age, and there is no `isOver(n)`. Age-gate on
this one bit.

`null` means unknown: a logged-out guest, or an account with no birth date on
file. `null` is falsy, so the natural gate already fails closed:

```javascript
if (!Usion.user.isAdult()) {
  showAgeGate();   // blocks minors AND unknown visitors
  return;
}
```

Do not treat `null` as "probably fine". If your app has an 18+ mode, an unknown
user gets the safe version of it.

**This check is client-side.** Anyone can edit the page. If the gate protects
something that actually matters (paid adult content, a legal requirement), your
own server must verify it: send the iframe token to
`POST /iframe/verify-token`, whose response carries the same `is_adult` flag
alongside `user_id`. Trust that, not the browser.

Nothing is asked of the user for this — it is derived from the birth date they
gave at sign-up, so there is no prompt and no permission to request.

## Wallet

Credits only — never move money any other way.

```javascript
Usion.wallet.getBalance()                       // Promise<number> (cached, refreshed on BALANCE_UPDATE)
Usion.wallet.getBalance({fresh: true})          // bypass the cache — after server-side settles/refunds
Usion.wallet.hasCredits(amount)                 // Promise<boolean>
Usion.wallet.pay(amount, reason, opts?)         // final sale, creator paid now — no server (SDK ≥ 2.44)
// → Promise<{paid: true, amount, transactionId, newBalance?}>; check canPay() first
Usion.wallet.requestPayment(amount, reason, opts?)
// opts: { idempotencyKey?, autoSettle? }
// → Promise<{success, newBalance?, receiptToken?, transactionId?, settled?}>
// Host shows a confirmation dialog. Rejects on decline, or only after
// confirming no charge happened.
Usion.wallet.settle(receiptToken)               // SDK ≥ 2.44 — finish a held charge (idempotent)
Usion.wallet.refund(receiptToken)               // SDK ≥ 2.44 — give a held charge back (idempotent)
Usion.wallet.onBalanceChange(cb)                // cb(balance)
Usion.wallet.canDonate()                        // boolean — show a "Support" button only when true (SDK ≥ 2.44)
Usion.wallet.donate({ amount? })                // Promise<{donated: true, amount, transactionId, newBalance?}>
```

### Which way to charge — pick ONE

| What you sell | Use |
|---|---|
| Something used up, delivered instantly in the app (hint, extra life, coins, paid reading/report, power-up) and you have **no server** | `Usion.wallet.pay(amount, reason)` when `Usion.wallet.canPay()` (a final sale, below); otherwise `requestPayment(amount, reason, { idempotencyKey, autoSettle: true })` — SDK ≥ 2.44 |
| Any-amount support / tips | `Usion.wallet.donate()` (below) |
| Something kept forever (skin, level pack, remove ads) or a pass for N days | `Usion.commerce.purchase(productId)` (needs an uploaded catalog, below) |
| Work your **server** does that can fail (AI generation, long jobs) | `requestPayment` without `autoSettle`; your server settles on success, refunds on failure |

A plain `requestPayment` is only a **hold**. If nothing settles it, the player
is refunded after 72 hours and you earn nothing — the single most common
payment bug in Usion apps. With `autoSettle: true` the SDK settles for you the
moment the charge succeeds:

```javascript
// Instant delivery, no server (SDK ≥ 2.44):
const key = `hint-${puzzleId}-${crypto.randomUUID()}`;   // new key per purchase intent
try {
  await Usion.wallet.requestPayment(100, 'Hint', { idempotencyKey: key, autoSettle: true });
  giveHint();                     // resolved = the player paid → ALWAYS deliver
} catch (e) {
  // declined or not enough credits — nothing was charged
}
```

- Resolved means the player paid: deliver, even if `settled` is `false` (the
  platform was briefly unreachable — the SDK retries that settle on the next
  `autoSettle` payment).
- Never check `result.success` to decide whether to deliver; a resolved promise
  is the success signal, a rejection is the failure.
- If delivery itself can fail after the charge, call
  `Usion.wallet.refund(receiptToken)` instead of keeping the money.

### Selling without a game server: `Usion.wallet.pay` (SDK ≥ 2.44)

`Usion.wallet.pay(amount, reason)` sells something for a fixed price. The
player confirms in the usual payment window and the money goes **straight to
the creator's wallet** (the platform keeps 10%): no server, no receipt, nothing
to settle, nothing refunded later. It works for anything — bought once (an
unlock) or again and again (coins, hints, lives). Usions does not remember what
was bought: give the item when `pay` resolves and save it yourself
(`Usion.cloud` keeps it across phones).

```javascript
if (Usion.wallet.canPay()) showShop();                // false outside a host and on older app builds
buyHints.onclick = async () => {
  try {
    await Usion.wallet.pay(100, '3 hints');            // whole credits, 1–1,000,000; reason ≤ 200 chars
    hints += 3;
    await Usion.cloud.set('hints', hints);             // keep it on every phone
  } catch (e) {
    if (e.code !== 'CANCELLED') showError(e.message);  // PAYMENT_FAILED: e.g. not enough credits
  }
};
```

Resolves `{paid: true, amount, transactionId, newBalance?}`. Rejects with
`UNSUPPORTED` (`canPay()` is false), `CANCELLED` (the player closed the
window), `INVALID_INPUT` (bad amount or empty reason) or `PAYMENT_FAILED` (see
`message`). Pass `{ idempotencyKey }` to make a retry charge at most once. A
sale is final — there is no automatic refund — so give the item right away.
On a host where `canPay()` is false, sell the same thing with
`requestPayment(..., { autoSettle: true })` instead.

### Donations without a game server (SDK ≥ 2.44)

`Usion.wallet.donate()` opens the Usions Donate window — the same one as the
❤️ in the game header. The player picks the amount (`amount` only pre-fills
it, a whole number 1–10,000,000), may add a note, and confirms. The money goes
**straight to the creator's wallet** (the platform keeps 10%): no server, no
receipt, nothing to settle, nothing refunded later. Use it for tips / "support
the developer"; use `Usion.commerce` when the player buys something.

```javascript
if (Usion.wallet.canDonate()) showSupportButton();   // false on old hosts and for the app's creator
supportButton.onclick = async () => {
  try {
    const { amount } = await Usion.wallet.donate({ amount: 1000 });
    showThanks(amount);                              // what the player actually gave
  } catch (e) {
    if (e.code !== 'CANCELLED') console.warn(e.code); // closed the window = CANCELLED
  }
};
```

Rejects with `UNSUPPORTED` (`canDonate()` is false), `CANCELLED`,
`NOT_AUTHENTICATED` (a web guest who did not log in), `PERMISSION_DENIED` (the
creator's own app), `INVALID_INPUT` (bad `amount`) or `REQUEST_TIMEOUT` (10
min). One call opens one window and donates at most once; calling again while
it is open returns the same promise. The result comes from the host, so a
"supporter" badge you show from it is a thank-you, not proof — anything worth
protecting belongs in a `Usion.commerce` product.

### In-game purchases without a game server

With SDK 2.43 or later, use `Usion.commerce` with a Usions commerce catalog. The shop has two steps, and both are required:

The creator can also set items and prices without code in the service editor (edit the saved game or app → More settings → **Shop**); it uploads the same catalog.

⚠️ **The id in your code must exist in the shop, character for character.** `gerch.day3` and `gerch-day3` are different products, and a mismatch makes every purchase fail. The editor has no id field: it makes the id from the item's name on first save (`4 дахь өдөр` → `4-dakh-odor`) and never changes it. So never invent ids in the code and leave the creator to "register" them. Do one of these:

- **Upload the catalog yourself** (step 1) with exactly the ids the code uses. Best when you have a creator token.
- **Editor first, code second:** the creator adds the items, copies each id shown beside it in the Shop list, and you paste those into the code.

Uploading replaces the whole catalog, so `GET` the same URL first and keep the products already there. Never remove or rename an id players may have bought: the code would stop recognising what they own.

**1. Upload the catalog (once, and again whenever products change).** Only the service owner can do this, with their creator token (a `usion_sk_…` token with `services:write`, from Service Creator → Agent API Access):

```bash
curl -X PUT https://mobile.mongolai.mn/commerce/<service_id>/catalog \
  -H "Authorization: Bearer usion_sk_..." -H "Content-Type: application/json" \
  -d '{"version": "v1", "products": [
        {"id": "coins_big", "name": "Big coin pack", "amount": 500, "grants": ["coins:big"]},
        {"id": "vip_30d", "name": "VIP for 30 days", "amount": 2000, "grants": ["vip"], "duration_days": 30}
      ]}'
```

- `id` and each `grants` entry are lowercase (`a-z 0-9 _ . : / -`). `amount` is the price in credits (1 to 1,000,000), set ONLY here. The client never sends a price.
- `grants` are what the buyer owns after paying. A bundle lists several grants. A product whose grants the buyer already owns can't be bought again (`ALREADY_OWNED`).
- `duration_days` (1–365) makes it a time-limited pass instead of a permanent item.
- Changing products needs a NEW `version`. Re-sending the same version with different contents is refused (`CATALOG_VERSION_CONFLICT`).

**2. Sell in the app.** Show `getState().catalog.products` only when `ready` is true. On a purchase button click, call `Usion.commerce.purchase(productId)`. The host shows a wallet confirmation with the catalog price. When the debit commits, the platform records the buyer's ownership and credits the service owner. Render `purchase.owned`, and read `getState().owned` on app launch.

**Who can buy.** Anyone can buy from a published (public) service. A private service sells only to its creator and the people they added, so you can test the shop before publishing. Test purchases spend real wallet credits.

**`SHOP_UNAVAILABLE` means setup, not a code bug:**
- 404 `This shop is not available`: the service isn't published, or it's private and this player wasn't added.
- 503 `The shop is not available yet`: no catalog has been uploaded (step 1).

**`PRODUCT_NOT_FOUND`** (404 `This item is not available`) means the shop is open but has no product with that id: compare the id in the code with the catalog.

**Before publishing**, `GET https://mobile.mongolai.mn/commerce/<service_id>/catalog` (same creator token) and check that every id the code can pass to `purchase()` is in it. Without a token, ask the creator for the ids in the Shop list. Then buy one item for real and check that it unlocks.

`ready: false` in `getState()` has the same two causes as `SHOP_UNAVAILABLE`. Hide the shop UI then; don't show a broken buy button.

An unpaid order can be resumed by buying the same product or cancelled through `Usion.commerce.cancel(orderId)`. `Usion.commerce.resume()` completes an older charged order without another payment prompt. For a time-limited pass, read the active grant's `expiresAt` in `timedAccess`. A new player-confirmed purchase extends access. Things that get used up (hints, lives, coins) are NOT catalog products — sell them with `requestPayment(..., { autoSettle: true })` (above), or settle from your server.

### Charging safely (idempotency + recovery)

The charge is debited the moment the user confirms; you get a `receiptToken`
your server settles (work succeeded) or refunds (work failed).

- **Reliability is built in.** If the confirmation message is lost (flaky
  network, backgrounded tab), the SDK re-queries the host and recovers the
  `receiptToken` instead of failing — so a paid charge is never stranded. You
  don't have to do anything for this.
- **Make retries safe with an idempotency key.** If your app might call
  `requestPayment` twice for the same thing (a retry button, an auto-retry on
  error), pass a stable `idempotencyKey`. The platform dedupes on it: the user
  is charged **at most once** and both calls return the **same** `receiptToken` —
  no second dialog.

```javascript
// One purchase "intent" → one stable key (reuse it across retries).
const key = `buy-pack-${userId}-${packId}`;
const { receiptToken } = await Usion.wallet.requestPayment(100, 'Pack of 100', { idempotencyKey: key });
// Hand receiptToken to YOUR server; settle/refund it after the work runs.
```

Omit `opts` (or `idempotencyKey`) for the simple one-shot behavior.

### ⚠️ Settling is MANDATORY — an unsettled charge is auto-refunded

`requestPayment` is an **escrow hold**, not a completed sale. The user is
debited immediately, but the money is NOT paid to you (the creator) until your
server **settles** the receipt. If you never settle, the platform assumes the
user paid and got nothing, and **automatically refunds the full amount after
72 hours**. A mini-app that charges but never settles earns exactly zero — every
charge silently bounces back to the user three days later.

So every `receiptToken` must end in exactly one of two calls to the platform
backend (`https://mobile.mongolai.mn`). Both are unauthenticated-but-signed:
the receipt token itself is the credential (an HS256 JWT only the wallet can
mint), and both are idempotent — safe to retry:

```
POST https://mobile.mongolai.mn/wallet/receipt/settle
Content-Type: application/json
{ "receipt_token": "<receiptToken>" }
→ 200 { "outcome": "settled", "tx_id": "…", "status": "completed" }
// Work succeeded → capture the charge. ~90% is credited to the service
// creator's wallet, the platform keeps the fee. outcome may also be
// "already_settled" (retry no-op) or "already_refunded" (you were too late —
// the 72h sweeper or your own refund got there first).

POST https://mobile.mongolai.mn/wallet/receipt/refund
Content-Type: application/json
{ "receipt_token": "<receiptToken>" }
→ 200 { "outcome": "refunded", "tx_id": "…", "status": "refunded" }
// Work failed → release the hold back to the user. Never keep money for
// work you didn't deliver.
```

Optional pre-flight before spending your own provider credits (read-only, no
mutation — if this fails you owe nothing and need no refund):

```
POST https://mobile.mongolai.mn/wallet/receipt/verify-pending
{ "receipt_token": "…", "expected_service_id": "<your service id>",
  "expected_amount": 100 }
→ 200 { "valid": true, "tx_id": "…", "user_id": "…", "amount": 100, "status": "pending" }
// The expected_* fields stop a token minted for another app/amount from being
// replayed against yours. 409 = already settled/refunded.
```

**Which pattern to use:**

- **Instant delivery** (hint, unlock, power-up, extra life — anything you hand
  over the moment the promise resolves): settle **immediately**, in the same
  flow as the charge. Client passes the token to your server (or your server
  receives it however you like) and the server calls `/settle` right away.
  There is no reason to wait — waiting is how charges fall into the 72h
  refund trap.
- **Deferred/failable work** (AI generation, long jobs): charge → do the work →
  `/settle` on success, `/refund` on failure. Persist the `receiptToken` with
  the job so a crash between "work done" and "settle" can be retried — the
  endpoints are idempotent, so replaying is always safe.
- **No server at all?** Sell with `Usion.wallet.pay()` when `canPay()`, or pass
  `autoSettle: true` (SDK ≥ 2.44) — the SDK settles right after the charge.
  Take any-amount support with `Usion.wallet.donate()`, or use `Usion.commerce`
  when Usions should keep track of what each player owns. Never call
  `requestPayment` without either `autoSettle` or a server that settles: every
  such charge auto-refunds.

```javascript
// Client (instant-delivery pattern):
const { receiptToken } = await Usion.wallet.requestPayment(100, 'Hint', { idempotencyKey: key });
await fetch('https://YOUR-SERVER/api/purchase-hint', {
  method: 'POST', headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ receiptToken }),
});

// YOUR server:
app.post('/api/purchase-hint', async (req, res) => {
  const r = await fetch('https://mobile.mongolai.mn/wallet/receipt/settle', {
    method: 'POST', headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ receipt_token: req.body.receiptToken }),
  });
  const out = await r.json();
  if (out.outcome === 'settled' || out.outcome === 'already_settled') {
    return res.json({ ok: true, hint: computeHint() });   // deliver ONLY once settled
  }
  return res.status(409).json({ ok: false });             // refunded/invalid → don't deliver
});
```

Never mark the purchase delivered before `/settle` succeeds, and never settle
before you're sure you can deliver.

## Session

Ephemeral per-open state, synced to the host.

```javascript
Usion.session.getId()
Usion.session.getData(key?)              // all data or one key
Usion.session.setData(key, value)        // or setData({k1: v1, k2: v2})
Usion.session.clear()
```

## Storage (durable)

Per-user, per-service KV in the platform's non-TTL database. It survives
logout/login, reinstall, and device changes. The host keeps a best-effort
localStorage/AsyncStorage cache for offline reads and migrates pre-2.27 local
values once. A write/delete resolves only after the database acknowledges it.
Quota: 512 KB/value, 200 keys, 5 MB per user/service storage bucket.

```javascript
Usion.storage.get(key)     // Promise<any|null>
Usion.storage.set(key, value)
Usion.storage.remove(key)
Usion.storage.clear()
Usion.storage.keys()       // Promise<string[]>
```

## File storage

Binary blobs (IndexedDB / filesystem), per-user per-service.

```javascript
Usion.fileStorage.set(key, base64Data, mimeType)  // base64 WITHOUT data: prefix
Usion.fileStorage.get(key)    // Promise<{base64Data, mimeType}|null>
Usion.fileStorage.remove(key)
```

## Cloud KV (server-persisted)

SDK ≥ 2.11, enabled for every service. Cross-device. Backend:
`backend/realtime/kv_handlers.py`, Mongo collection `service_kv`.

**Quotas:** 64 KB/value · 200 keys/bucket · 1 MB total/bucket · 60 ops/min per
user per service. Keys 1–128 chars, charset `A-Za-z0-9_.-:/`.

```javascript
// Per-user bucket (cross-device saves)
Usion.cloud.get(key)            // Promise<any|null>
Usion.cloud.set(key, value)     // Promise<{success, size}>
Usion.cloud.remove(key)         // Promise<{success, removed}>
Usion.cloud.keys()              // Promise<string[]>

// Shared per-app bucket (all users)
Usion.cloud.shared.get/set/remove/keys(...)
Usion.cloud.shared.incr(key, delta?)   // Promise<number> — atomic counter

// Friends-visible values (SDK ≥ 2.33.0-dev.2): you own them, your accepted
// friends read them in this app. 4 KB/value, 200 keys (one per item is fine).
Usion.cloud.friends.set/get/remove/keys(...)   // your own values
Usion.cloud.friends.list(key)  // Promise<[{userId, name, avatar, value, updatedAt}]>
```

**Friends scope** is how an app shows "what my friends picked" — answers,
statuses, a favourite, a daily pick — without a server of your own.
`list(key)` returns only the caller's accepted friends (mutual consent,
blocked users excluded), newest first, max 200; it never includes the caller,
strangers, or another app's values. Guests get `[]`. Keep values compact
(a short string or small object): every friend downloads them.

- Only write here what the user expects friends to see. For anything
  personal or sensitive (opinions, answers, health), tell the user plainly
  that friends see it and give them a way to stop sharing —
  `Usion.cloud.friends.remove(key)` takes it back immediately.
- Keep the private copy in `Usion.storage` / `Usion.cloud`; the friends value
  is a mirror, not the source of truth.
- `shared.*` is writable by every user of the app — treat shared counters as
  cosmetic, never as a trusted tally.

**Server-verified friendships (opt-in, your own backend):** a friends value is
a hint, never an access key. When your server gates something on friendship
(e.g. friends-only content), it asks the platform with the signed
`POST /services/{id}/friendships` — the viewer's current iframe token plus up
to 100 candidate user ids → the viewer's accepted, non-blocked friends among
them. Enabled per service by the Usion team (`capabilities.friends_check`);
see `references/publishing.md`.

## Game (multiplayer)

### Connection & rooms

```javascript
await Usion.game.connect()            // REQUIRED before join; auto-picks transport
await Usion.game.join(config.roomId)  // → {room_id, player_id, sequence?}
Usion.game.leave()
Usion.game.disconnect()
Usion.game.isConnected()              // boolean
Usion.game.isMultiplayer()            // boolean — launched from a chat invite vs solo from Explore (SDK ≥ 2.18)
Usion.game.connectDirect({roomId?, serviceId?, apiUrl?, token?, liveness?, backpressureBytes?})  // force direct-mode WS
//   Direct sockets self-heal (SDK ≥ 2.24): a liveness watchdog probes after 4 s of inbound
//   silence and declares the connection dead at 12 s (reason 'liveness_timeout') so
//   auto-reconnect starts in seconds, not at TCP timeout; reconnects reuse the cached access
//   token while it has >30 s validity (single WS dial); realtime input frames are held
//   latest-only when the send buffer backs up past 8 KB (control frames always send).
//   Tune via liveness: {probeAfterMs?, deadAfterMs?} | false and backpressureBytes (0 = off).
Usion.game.getNetworkStats()          // {transport, connectionState, quality, rtt, jitter, lastInboundAgeMs, bufferedAmount} (SDK ≥ 2.24)
Usion.game.onNetworkQuality(cb)       // fires on quality TRANSITIONS: {quality: 'good'|'fair'|'poor'|'dead', prev, stats} — returns unsubscribe (SDK ≥ 2.24)
await Usion.game.joinWorld({serviceId?})  // → {roomId, playerIds} — drop-in/drop-out WORLD placement (SDK ≥ 2.23)
//   Services tagged `world`. Rides the mm channel (embedded AND standalone): returns the world
//   you're already in, else backfills a world with space, else creates a fresh one. Sets
//   game.roomId, so the usual connect()+join() (relay) or connectDirect() (direct/hosted) flow
//   is unchanged afterwards. Rejects MATCH_TIMEOUT after 15 s; join() on a full world rejects
//   WORLD_FULL (seats free on leave/prune — see references/multiplayer.md "World rooms").
```

### Sending

```javascript
Usion.game.action(type, data?, opts?)  // Promise<{success, sequence?}> — sequenced + stored; turn-based moves
//   opts.nextTurn:     player ID whose turn is next — server remembers it and hands it to
//                      (re)joining clients as current_turn, so turn state survives reconnects
//   opts.queueOffline: hold the move while disconnected and send it (in order) on reconnect
//                      (turn-based only — never for realtime, which would replay stale inputs)
Usion.game.realtime(type, data?)  // fire-and-forget, CAN DROP — per-frame state, positions, effects only (never game over / presses)
Usion.game.requestSync(lastSeq?)  // ask server for full state → onSync (auto-called on reconnect)
Usion.game.requestRematch()
Usion.game.forfeit()              // Promise<{success}>
Usion.game.reportResult(result)   // 2–8 player match end → result cards (SDK ≥ 2.26)
//   result = {winnerId | draw, standings?, scores?, displayScore?, metric?}. Host-auth, call once.
//   Started in a GROUP CHAT → one ranked card in that group; otherwise → DM cards.
//   standings = finishing order, best first (SDK ≥ 2.27). See "Match result cards" under Leaderboard.
Usion.game.setReady(ready = true)  // Promise<{ok, ready, ready_ids}> — ready flag on the room (SDK ≥ 2.46)
Usion.game.getReady()             // Promise<{ok, ready, ready_ids}> — restore your Ready button on reopen
Usion.game.invite(opts?)          // open host friend/group picker → fill your room (SDK ≥ 2.19)
//   Promise<{success, roomId, invited[]}>. Recent chats + username search + your groups,
//   multi-select; each pick gets a game-invite card; tappers join THIS room → onPlayerJoined.
//   Works even if launched solo: the host makes a room with you as host and joins you to it.
//   opts.maxPlayers caps the room; selection is capped at remaining seats. Embedded-only.
Usion.game.getLastSequence()        // highest action sequence seen (SDK ≥ 2.21)
Usion.game.getLastAppliedSequence() // highest applied locally; trails while catching up (≥ 2.21)
Usion.game.setState(state)          // checkpoint authoritative state server-side (≤ 64 KB)
//   Sequence-versioned (SDK ≥ 2.22): the SDK sends the action sequence the state
//   reflects; the server REJECTS older checkpoints → resolves
//   {success:false, code:'STALE_STATE'}. Recover by resyncing, don't retry blindly.
```

**Self-healing sends (SDK ≥ 2.22):** if the server reports the socket isn't in
the room (`NOT_IN_ROOM` — a reconnected-but-detached socket), the SDK
auto-rejoins + resyncs and retries the action once. `realtime()` failures are
no longer silent either — they ack a coded error surfaced via `onError`
(`{code, message, source: 'realtime'}`).

### Reconnect-safe shared state (SDK ≥ 2.21)

```javascript
// Authoritative state that SURVIVES a disconnect — built on action()+setState().
// Host (player_ids[0]) auto-checkpoints; (re)joining clients recover automatically.
const s = Usion.game.syncedState(initial, {
  reduce: (state, a) => nextState,  // a = {playerId, type, data, sequence}; default shallow-merges data
  checkpointEvery: 1,               // host setState() cadence (1 = exact recovery); 'authority': 'host'|'all'
});
s.get();                  // current state      s.onChange(cb)        s.isAuthority()
s.commit(data) / s.commit(type, data, opts);    // sequenced + applied once; recovers on rejoin
s.checkpoint();           // force a server checkpoint (authority only; no-op in direct mode)
s.getSequence();          // sequence of the last action applied      s.destroy() // detach
```

### Handlers

```javascript
Usion.game.onJoined(d)         // local join confirmed — d.player_ids = everyone in the room NOW, in seat
                               // order (you may not be first: onPlayerJoined only fires for LATER joiners),
                               // plus d.host_id, d.game_state, d.current_turn, d.sequence
Usion.game.onPlayerJoined(d)   // d.player_id, d.player_ids (full updated roster)
Usion.game.onPlayerLeft(d)     // d.player_id
Usion.game.onRoomAssigned(d)   // d.roomId — host promoted a SOLO launch into a room (SDK ≥ 2.20)
Usion.game.onStateUpdate(d)    // d.game_state, d.current_turn, d.sequence
Usion.game.onSync(d)           // d.actions[], d.game_state, d.sequence
Usion.game.onAction(m)         // m.player_id, m.action_type, m.action_data, m.sequence
Usion.game.onRealtime(m)       // m.player_id, m.action_type, m.action_data
Usion.game.onGameFinished(d)   // d.winner_ids[], d.reason?, d.forfeiter?
Usion.game.onGameRestarted(d)  // rematch; sequence resets to 0
Usion.game.onRematchRequest(d)
Usion.game.onError(d)          // d.message, d.code (stable ERROR_CODES value), d.source?
Usion.game.onDisconnect(reason) / onReconnect(attempt) / onConnectionError(err)
Usion.game.onPlayerConnection(d)  // a peer's connection state changed (transient drop/recover)
// SDK ≥ 2.21 — unified reconnection lifecycle (use these for the "Reconnecting…" UX):
Usion.game.onConnectionState(s)   // 'connected'|'disconnected'|'rejoining'|'reconnected'; same on all transports
Usion.game.getConnectionState()   // current state, synchronously
Usion.game.onReconnected(info)    // once after a reconnect's re-sync: info.{state, lastSequence, viaSync}
```

Each `onX(cb)` keeps a SINGLE handler (last registration wins) but returns an
unsubscribe function. For multiple listeners on the same event use
`Usion.game.on(event, cb)` — it supports any number of listeners, can be called
BEFORE `connect()`, works in every transport, and returns an unsubscribe
function. It accepts the internal name (`'action'`), the wire name
(`'game:action'`), or snake_case (`'player_joined'`).

### Solo → host promotion (SDK ≥ 2.20)

A game opened SOLO (launch `mode: 'single'`, from Explore / the Game hub) can be
promoted into a live multiplayer room AFTER launch — when the user taps the
host's top-bar **Share** button and sends an invite. The host posts the new room
into the iframe and the SDK handles the rest:

```javascript
Usion.game.onRoomAssigned((d) => {
  // d.roomId — the SDK has ALREADY set getLaunchParams().roomId + .mode = 'multiplayer'
  // and is connect()+join()ing this room for you. onJoined fires right after.
  flipToMultiplayerView();   // swap the solo view for the hosting/multiplayer view
});
```

When this fires, the caller becomes the host (`playerIds[0]`) and invitees join
the SAME room. Because any multiplayer-capable game can be promoted mid-session,
register your multiplayer handlers (`onPlayerJoined`, `onAction`/`onRealtime`,
`onJoined`) UP FRONT — don't gate them behind `isMultiplayer()`/`mode` at launch.
`getLaunchParams().mode` stays `'single'` as the LAUNCH value, but `roomId`
becomes set once promoted. Don't build your own Share/invite UI — the host owns
it (see `Usion.game.invite()` and the multiplayer reference).

### State persistence (iframe remount recovery)

```javascript
Usion.game.saveState(state)  // localStorage keyed by player+room → boolean (device-local)
Usion.game.loadState()       // T|null
Usion.game.clearState()
Usion.game.debug(payload)    // host overlay when page has ?debug=1

// Server-side authoritative checkpoint (any participant may call, not host-only, ≤64 KB).
// Distinct from saveState (which is device-local localStorage): the checkpoint
// is sent to every client that joins/rejoins as `game_state` in the join ack
// and in game:sync, so reconnect recovery becomes "load checkpoint + replay the
// tail" instead of replaying every action from zero.
Usion.game.setState(state)   // Promise<{success, error?, code?}>; no-op in direct mode
```

### Netcode helpers (also under `Usion.netcode.*`)

Transport-agnostic, zero-dependency. See `references/multiplayer.md` for usage.

```javascript
Usion.game.diff(prev, next) / patch(base, delta) / quantize(value, precision)
Usion.game.encode(value) / decode(buf)                  // compact binary
Usion.game.createInterpolation({serverFps?, bufferMs?, adaptive?, ...})
Usion.game.createPredictor({apply, initialState?, smooth?})
Usion.game.createSnapshotSender({hz?, channel?, delta?, keyframeEvery?, precision?, encode?, source?})
Usion.game.createSnapshotReceiver({decode?})
Usion.game.createSender({hz?})            // coalescer: queue()/append()/flush()
Usion.game.createLockstep({playerId, players, step, inputDelay?})
Usion.game.createLagCompensator({historyMs?})   // server-side rewind
Usion.game.createMesh({role: 'host'|'guest', iceServers?})        // 2-peer WebRTC
Usion.game.createMeshNetwork({...})       // N-player full mesh
Usion.game.createWebTransport({url?})     // HTTP/3 datagrams
Usion.game.replicate(obj, {hz?, channel?, precision?})  // host: mutate, auto-sync
Usion.game.replica({channel?, interpolate?})            // client: receive + view()
Usion.game.simulateNetwork({latencyMs?, jitterMs?, lossPct?, dupPct?} | null)
Usion.game.ping()    // Promise<number|null> RTT ms
Usion.game.getRtt()  // smoothed RTT
Usion.game.createInterestGrid({cellSize?})  // spatial-hash AOI for world rooms (SDK ≥ 2.23) — below
```

**Interest grid (SDK ≥ 2.23)** — the area-of-interest building block for world
rooms: buckets entities into fixed-size cells so "who is near (x, y)?" costs a
few cell lookups instead of an O(N) scan. Pure JS with no DOM/window
references — the same helper runs in the browser and in a Node game server
producing per-player snapshots.

```javascript
const grid = Usion.netcode.createInterestGrid({ cellSize: 256 });
//   cellSize (world units) defaults to 256 — pick roughly the typical query
//   radius so lookups touch ~4–9 cells. Ids: non-empty string | finite number.
grid.upsert(id, x, y)     // insert or move an entity
grid.remove(id)           // unknown ids are a no-op
grid.query(x, y, radius)  // → ids within radius (true circle test, not just cell membership)
grid.observe(observerId, x, y, radius)  // → {entered, left, visible} — like query(), but
//   diffed against this observer's previous observe(): drive spawn/despawn from
//   entered/left and per-tick snapshots from visible
grid.dropObserver(observerId)  // free the observer's tracking state (call when a player leaves)
grid.size()               // number of entities in the grid
```

Allocation notes: `observe()` swaps two persistent per-observer sets instead of
reallocating (it runs per tick per observer); a query scans only the cells the
circle's bounding box overlaps, then applies a per-entity circle test.

## Lobby

Parties with invite codes. Rides the backend channel (`lobby:*`).

```javascript
Usion.lobby.state            // {code, host, status, members: [{id, name?, ready}]}
Usion.lobby.create({maxPlayers?, public?})  // Promise<{code}> — you become host
Usion.lobby.join(code)       // Promise<{code}>
Usion.lobby.leave()
Usion.lobby.setReady(ready?) // default true
Usion.lobby.allReady()       // boolean (sync)
Usion.lobby.isHost()         // boolean
Usion.lobby.start(roomId)    // host only
Usion.lobby.queue(serviceId, {conversationId?})  // create/find a room via REST
Usion.lobby.onUpdate(cb) / onStarted(cb)  // cb({room_id, by, player_ids?})
```

## Voice (`Usion.call`, SDK ≥ 2.35)

Players talk to each other through the platform's voice calls. **Your game draws
its own mic button; turning it on puts the player in a voice channel, and
everyone in the same channel hears each other.** Channels are names YOU pick —
one per table, team, lobby, whatever your game needs. The host app does the
audio, asks for the microphone once per game, enforces access, blocks and
limits — and **draws nothing over your game**: no pill, no sheet, no call
screen. Every voice control the player sees is yours. You never get audio
streams or tokens.

```javascript
Usion.call.isAvailable()           // false on old app versions → hide the mic button
await Usion.call.micOn({ channel: 'table' })        // join with mic on (call from a TAP)
await Usion.call.micOn({ channel: 'lobby', scope: 'game' })  // shared across the whole game
await Usion.call.micOn({ channel: 'stands', listen: true })  // hear others, mic off
await Usion.call.micOff()          // leave the channel
await Usion.call.setMic(false)     // stay in, stop talking (true = talk again)
await Usion.call.mutePeer(userId)  // only I stop hearing them (mutePeer(id, false) undoes)
await Usion.call.state()           // VoiceState (idle when not in a channel)
Usion.call.onChange(state => …)    // joins, leaves, mic, connection
Usion.call.onSpeaking(userIds => …) // who is talking now (≤ 4 updates/s)
// VoiceState: { on, channel, scope, status: 'idle'|'connecting'|'connected'|'reconnecting',
//               micOn, peers: [{ userId, name, isMe, micOn, speaking }] }

// SDK ≥ 2.37 — how many people are in a channel, joined or not:
const off = Usion.call.onCount({ channel: 'table' }, n => badge.textContent = n ? `${n} talking` : '',
                               err => badge.hidden = true)   // live; off() stops it
await Usion.call.count({ channel: 'lobby', scope: 'game' })  // one-shot number
```

**Head count — your call to show it.** The host shows no voice UI at all;
if your game wants a "3 talking" badge (on the mic button, on each table in a
lobby list), use `onCount`. It works before the player joins, includes the
player once they're in, and gives only the number — never who. Same access as
joining: a `scope: 'room'` channel needs a seat in the room (`VOICE_NO_ROOM` /
`VOICE_NOT_IN_ROOM` otherwise). Up to 16 channels watched at once; app versions
without it (`Usion.config.hostFeatures.voiceCount` false) fail with
`VOICE_UNSUPPORTED` — hide the badge. Once joined, `state.peers.length` is the
same number for your own channel (minus anyone you blocked).

**Scopes.** `scope: 'room'` (default) ties the channel to the current game room —
only players seated in that room can join, so invite games stay private. It
needs a room (`Usion.config.roomId` / after `game.join`); a solo launch without
one rejects `VOICE_NO_ROOM`. `scope: 'game'` is shared by every player of your
game who uses the same name — use it for lobbies and open tables, knowing
strangers will be there. Names: 1–48 of `a-z 0-9 - _` (lowercase), default `'main'`.
One channel at a time: calling `micOn` with another name moves the player.

**The one-button pattern (start here):**

```javascript
const micBtn = document.getElementById('mic');
micBtn.hidden = !Usion.call.isAvailable();
micBtn.onclick = async () => {
  try {
    const s = await Usion.call.state();
    if (s.on) await Usion.call.micOff();
    else await Usion.call.micOn({ channel: 'table' });
  } catch (err) {
    if (err.code === 'VOICE_DECLINED' || err.code === 'VOICE_MIC_DENIED') return; // user said no
    showToast(t('voiceFailed'));
  }
};
Usion.call.onChange(s => micBtn.classList.toggle('live', s.on && s.micOn));
Usion.call.onSpeaking(ids => seats.forEach(seat => seat.el.classList.toggle('talking', ids.includes(seat.userId))));
```

Rules:
- **Only call `micOn` from a user tap.** Never turn the mic on at load or on a
  timer — the host refuses while the game isn't on screen, and auto-joining
  voice is a privacy bug.
- Show who is talking on your own UI (seat glow, name tag) from `onSpeaking`;
  show `micOn === false` peers with a muted icon. Bots are never in `peers`.
- Leaving the game screen ends voice; you don't need to clean up. Backgrounding
  the app keeps it (like a phone call).
- **You own the whole voice UI.** The host shows nothing while voice is on, so
  your game must make it obvious: a mic button whose look says on / off /
  connecting (`onChange`), who is talking (`onSpeaking`), and a way to leave
  (`micOff`). Offer "mute for me" per player (`mutePeer`) wherever you list
  people in voice. Blocks made anywhere in the app already apply in voice.
- Errors: `VOICE_UNSUPPORTED` (old app — hide the button), `VOICE_DECLINED`,
  `VOICE_MIC_DENIED`, `VOICE_NO_ROOM`, `VOICE_NOT_IN_ROOM`, `VOICE_FULL` (32 per
  channel — listeners count too — or the room's max players), `VOICE_DISABLED`, `VOICE_GUEST` (web
  visitor not logged in), `VOICE_BAD_CHANNEL`, `VOICE_FAILED` (network).
- The devkit emulates channels across tabs (`usion dev`, devkit ≥ 0.4; counts
  ≥ 0.5): two tabs in the same channel see each other in `peers` and in
  `onCount`; the chaos panel fakes talking and drops voice.

## Matchmaking

Queue with strangers (`mm:*`).

```javascript
Usion.matchmaking.find(serviceId?, {size?, timeout?})  // Promise<{roomId, players[]}> — size default 2
//   timeout (ms, SDK ≥ 2.22): bound the wait — on expiry the SDK leaves the
//   queue and rejects UsionError(MATCH_TIMEOUT). Without it, find() stays
//   pending until matched or cancel()led. A newer find() rejects the previous
//   one with SUPERSEDED; cancel() rejects with CANCELLED.
Usion.matchmaking.cancel()
Usion.matchmaking.onMatch(cb)
```

## Tournament support registration

Tournament support is explicit service metadata, shared by SDK v2 and v3:
`"tournament": { "enabled": true }`. The service must have the `game` tag.
It declares eligibility for tournament discovery, not an active tournament.
It does not create brackets, charge entry fees, pay prizes, or grant authority
to report trusted competitive results. Never infer eligibility merely from
multiplayer or a leaderboard, and do not add `tournament` to `sdk.capabilities`.

For a hand-built game, the creator's trusted tooling sends the following to the
creator REST API with `Authorization: Bearer <creator-token>`; never put that
credential inside mini-app JavaScript:

```http
POST /services
Content-Type: application/json

{
  "name": "My Game",
  "iframe_url": "https://game.example",
  "tags": ["game"],
  "is_published": true,
  "tournament": { "enabled": true }
}
```

For an existing game, `PUT /services/<service-id>` with
`{ "tournament": { "enabled": true } }` enables support. Send `enabled: false`
to disable. Omit `tournament` on unrelated updates to preserve it. Existing
games are not opted in automatically, and new games default to disabled.
Discover eligible games with
`GET /registry/explore/items?section=games&tournament=true`; normal publication,
visibility, and access rules still apply.
The new-game example publishes the registration. Setting tournament support on
an existing game preserves its publication status; unpublished games stay out
of public discovery.

For an AI Creator build, include this in the artifact's entry HTML only when
the creator requests tournament support and the game is designed for it:

```html
<meta name="usion:tournament" content="true">
```

The publish step registers the metadata. Use `content="false"` to disable.
Exactly one declaration is allowed, with the exact lowercase value `true` or
`false`; malformed values, duplicate declarations, and duplicate attributes
are rejected before release upload. Comments, scripts, templates, and non-entry
files do not opt in. An absent marker preserves a previous registration; a
game converted to an app must explicitly disable tournament support first.
The marker is a Builder publishing declaration, not a browser SDK call, and
does not update the registration of an independently hosted game.

## Leaderboard + records

**Every game on Usion ships a leaderboard — this is required, not optional.**
It is how a game reaches Game Center (the platform's records hub) and how it
gets its retention loop, and it costs almost nothing: opt in on the service
config and call `submit()` on game over. The platform does the rest.

If the game has no obvious number, give it one and submit that — total wins,
best time (`order: "asc"`), highest level reached (`metric: "level"`), longest
streak, highest round survived. A game with no leaderboard never appears in
Game Center, never sends a "friend beat your record" notification, and has no
reason for a player to come back.

Service config (set at registration / publish):

```json
"leaderboard": { "enabled": true, "order": "desc", "mode": "best", "metric": "score", "max_score": 100000 }
// order: "desc" = higher is better (default) · "asc" = lower is better (time trials, golf)
// mode (optional): "best" (default) — the player's best result is kept forever ·
//   "rating" — an ELO-style ladder: EVERY submission replaces the player's
//   number, so it goes down when they lose. Rating boards are always ranked
//   highest-first (`order` is ignored) and the hub labels them "rating", not
//   "record". See "Rating boards" below.
// metric (optional): "score" (default) · "level" — for a LEVEL-based game,
//   submit the player's CURRENT level (their last state, see below) and set
//   "level"; the Game Center hub then shows "Level 42" instead of a bare number.
//   · "floor" — for a game climbed floor by floor (towers, dungeons), submit
//   the highest floor cleared; the hub and the record/top-5 chat cards then
//   read "Floor 18" ("They reached floor 18 · you're on floor 15").
// max_score (optional): scores beyond this still record but never fire record
//   notifications — a plausibility guard against forged scores.
```

An **Mini App Creator build has no service config to edit** — publishing reads the
built code: calling `Usion.leaderboard.submit(...)` turns the leaderboard on,
and `<meta name="usion:leaderboard" content="asc">` in the entry HTML declares
that a lower score wins (times, strokes, moves), while
`<meta name="usion:leaderboard" content="rating">` declares an ELO-style ladder
(see "Rating boards"). Higher-wins is the default.
The config is set once at first publish and never overwritten afterwards, so a
board that is already live can't be reshuffled by a re-publish.

```javascript
Usion.leaderboard.submit(score, metadata?)  // Promise<{success, score, best, previous, rank, updated}>
Usion.leaderboard.top({limit?})             // Promise<entries[]> — global, default 20
Usion.leaderboard.friends({limit?})         // your accepted friends + you (powers Game Center)
Usion.leaderboard.me()                      // Promise<{score, rank, total}>
Usion.leaderboard.scores(userIds)           // SDK ≥2.28 — Promise<{userId: number|null}>, max 16 ids
// entry: {user_id, name?, avatar?, score, rank, is_me, metadata?}
// previous: what was on the board before this submit (null on a first submit)
```

**What you get for free once `leaderboard.enabled` + you `submit()`** — no extra
code:

- **Game Center**: your game shows up in the platform's records hub — every
  player sees their best, their rank among friends, and their friends' records
  for your game, with a tap-to-play button.
- **"Friend beat your record" notifications**: when a player's new best
  overtakes a friend's best, that friend automatically gets a
  "«Name» beat your record on «YourGame»" message + push that opens your game.
  This is the platform's virality loop — you write zero code for it; it's a
  direct consequence of calling `submit()`.
- **Global top-5 notifications**: entering the global top 5 pings the player
  ("You're now #3 on «YourGame» globally"), and the player they knocked out of
  the top 5 gets notified too — both open your game. Also free from `submit()`.

Show BOTH boards on your game-over screen — `friends()` (who the player knows)
and `top({limit:10})` (the worldwide board to chase). A Friends/Global toggle
is the clean pattern (see the Flappy reference). This is required after a solo
run ends, on death, loss, or victory. Keep the earned run result and retry action
visible while records load. Render rank, player name/avatar, and the record's
metric; highlight `is_me`. **Every other player's row opens their profile**:
make the row (avatar + name) a real `<button>` that calls
`Usion.user.openProfile(entry.user_id)` — players tap a friend's record or a
global top score to see who that is. Your own row (`is_me`) is not a button.
Fetch refreshed boards after score submission settles,
and handle loading, empty friends lists, and network errors with a compact retry
state. Never replace unavailable records with fabricated players or scores.

**Recommended pattern for a score-based game** (this is what the Flappy
reference app does — see publishing.md):

```javascript
// on game over
const r = await Usion.leaderboard.submit(score);   // best kept automatically
showBest(r.best);
const friends = await Usion.leaderboard.friends();  // render the friends board
const global = await Usion.leaderboard.top({limit: 10});
renderRecordTabs({friends, global}); // rank, name, avatar, score; highlight is_me

// each row: tapping another player opens their Usion profile over the game
function recordRow(entry) {
  const row = document.createElement(entry.is_me ? 'div' : 'button');
  row.className = 'record-row' + (entry.is_me ? ' me' : '');
  row.textContent = `${entry.rank}. ${entry.name || '—'}  ${entry.score}`;
  if (!entry.is_me) {
    row.type = 'button';
    row.setAttribute('aria-label', entry.name || '');
    row.addEventListener('click', () => Usion.user.openProfile(entry.user_id));
  }
  return row;
}
// Production UI should catch submission/board failures independently and keep retry usable.
```

Submit only real, earned scores (the server keeps the best per player, so
submitting every run is fine). `friends()`/`top()` are safe to call anytime
after `Usion.init`.

### Level-based games: submit the player's last state

If the game is a **progression** game — levels, stages, worlds, chapters — the
number on the board is not a per-run score: it is **where the player currently
is**, i.e. their last state. Register the board with `"metric": "level"` and
`submit()` the level they are now on **every time it changes** (level cleared,
run resumed, save loaded), not only on a game-over screen — a progression game
may never show one.

```javascript
// whenever the player advances — and once on load, after restoring the save
async function syncProgress(level) {
  await Usion.leaderboard.submit(level);   // the level they are ON, not a run score
}
```

Because progress only moves forward, the default `"best"` mode already stores
exactly that last state: replaying an easy level can never knock a player back
down the board, and the hub always reads "Level 42" for where they really are.
Do NOT submit a per-run score, points, or the level count of a single session
on a `"level"` board — friends compare progress, so the value has to mean the
same thing for everyone.

### Rating boards (`mode: "rating"`, SDK ≥ 2.28)

For a **competitive game where players climb and fall** — chess, a 1v1 duel, any
ladder — register the board with `"mode": "rating"`. The stored value is then the
player's CURRENT rating, not their best ever: every `submit()` replaces it, so a
loss actually takes them back down and past the friend who beat them.

Your game computes the number; the platform stores and ranks it. Each player
submits their OWN rating — you can never write someone else's, so both clients
in a duel must submit (host-authoritative games: have each side submit after the
host announces the result).

```javascript
const START = 1200, K = 32;
const [mine, theirs] = await Promise.all([
  Usion.leaderboard.me(),
  Usion.leaderboard.scores([opponentId]),      // read the opponent's rating
]);
const my = mine.score ?? START;
const their = theirs[opponentId] ?? START;
const expected = 1 / (1 + Math.pow(10, (their - my) / 400));
const actual = won ? 1 : (draw ? 0.5 : 0);
const r = await Usion.leaderboard.submit(Math.round(my + K * (actual - expected)));
showDelta(r.best - (r.previous ?? START));     // "+18" / "−14"
```

Rules that keep a ladder honest:

- **New players start at a fixed rating** (1200 is the convention). `me().score`
  is `null` until their first submit, and `scores()` reports `null` for anyone
  not on the board — treat both as the starting rating.
- **Submit once per match, from a settled result.** A rating board has no
  "best kept" safety net: a duplicate submit is a duplicate rating change.
- **Only a rating that goes UP notifies anyone.** A drop is stored silently — it
  beat nobody.
- Pair it with `Usion.game.reportResult(...)` (below) so the match itself also
  lands in the chat it started from.

### Match result cards (`Usion.game.reportResult`, SDK ≥ 2.26)

Report the final result of a **2–8 player match** when it ends and the platform
delivers a result card with a tap-to-play button. This is the per-match companion
to the leaderboard's record-beaten notifications: use `submit()` for "best score
ever" bragging, `reportResult()` for "here's how our game just went".

**Show results inside the game too.** At match end, every client must show a
compact result screen using the authoritative final state and the roster locked
at match start. Include all players who actually played: name/avatar, placement
or outcome, meaningful score/time/metric, and a clear winner or draw. Highlight
the local player and label forfeits/disconnections when they affect the result;
keep departed participants in the final roster. Follow the game's actual ranking
and tie rules, including lower-is-better games. Do not invent scores for scoreless
games. Offer rematch through a fresh waiting/ready phase and an exit action where
the host does not already provide one. A chat result card or a lifetime leaderboard
does not replace this match result screen. Report the same authoritative outcome
once from the host with `reportResult()`. Default to participant standings and
Restart in multiplayer; omit Friends/Global boards unless explicitly requested.

**Where the card lands follows where the game was launched from** (the room's
originating chat) — you don't choose it, and you don't pass a chat id:

| Launched from | Delivery |
|---|---|
| A **group chat** | ONE ranked standings card posted into that group. Includes 1-on-1, so the group sees who beat who. |
| **Anywhere else** (GameTok, invite, matchmaking) | Cards in the **DMs**, each written from that player's own perspective. 1-on-1 → "You beat Bob — 3 : 1" / "Bob beat you — 1 : 3". 3–8 players → a standings card across the host↔guest DMs. |

Group chats are server-visible, so the group card is posted directly. Personal
chats are zero-knowledge, so DM cards ride a `game:result` socket event that each
client renders into its own local DM history.

```javascript
// Call ONCE, from the authoritative client only (config.playerIds[0] / your
// host), the moment the match ends. Pass an EXPLICIT winnerId — the platform
// never guesses the winner from the scores, so lowest-score-wins games (golf,
// "13") and games with no numeric score (elimination, race) work identically.
Usion.game.reportResult({
  winnerId: players[winnerSeat],          // required (or draw: true)
  scores: { [players[0]]: 3, [players[1]]: 1 },  // optional, keyed by userId
  displayScore: '3 - 1',                   // optional, your own score text
  metric: 'goals',                         // optional label
});
// draw:  Usion.game.reportResult({ draw: true, scores: {...} });

// 3–8 players: declare the finishing ORDER, best first (SDK ≥ 2.27).
Usion.game.reportResult({
  winnerId: order[0],
  standings: order,                        // ['alice','bob','chi','dorj']
  scores: { alice: 6, bob: 5, chi: 3, dorj: 1 },
});
```

- **Authoritative client only, once.** Gate it exactly like your stat recording
  (`gamePhase === 'ended'` etc.) so a losing peer can't fire a fake result — the
  backend also re-checks that the players really shared this room and dedupes,
  but the game should still only call it from the host.
- **`winnerId` is explicit** and must be a real participant. Omit it only with
  `draw: true`. `scores`/`displayScore` are optional decoration for the card.
- **`standings` is how you express a ranking** for 3+ players — it can NEVER be
  derived from `scores`, because a high score wins in some games and a low one
  wins in others. Ids not in the room are ignored, anyone you omit is appended,
  and the winner is always pulled to the front. Without it the card still shows
  the right winner, just with the rest in roster order.
- **Scoreless games should omit `scores`** — sending zeros renders a "0 : 0"
  line. Send scores only when the number means something (mini golf points, not
  Connect Four).
- Bot/AI seats are dropped (only real users are messaged), so a "you vs 3 bots"
  game produces no card at all.
- **Reporting a result ENDS the room.** The platform marks it `finished`, clears
  everyone's "Playing X" presence and flips the invite card in the chat from
  "Rejoin" to "View results". Players already in the room keep relaying actions
  (a rematch inside the same room still works), but the room is no longer a
  matchmaking target and new players join it through the room's own invite. So
  call it at MATCH end, not at the end of every round of a best-of-three.
- Each card is stored for 30 days as well as emitted live, so a player who was
  offline (or reconnecting) when you reported still finds it in the DM.

### Ready-up (`Usion.game.setReady` / `getReady`, SDK ≥ 2.46)

A game with a pre-match "Ready" step should store it on the room instead of in
its own memory:

```js
readyButton.onclick = async () => {
  const { ready_ids } = await Usion.game.setReady(!iAmReady);  // gc:ready
  iAmReady = ready_ids.includes(Usion.user.getId());
};
// After joining (also when the player comes back from the chat):
const { ready } = await Usion.game.getReady();                // gc:ready_state
showReady(ready);
```

- The flag lives on the room seat: going back to the chat and reopening the
  game keeps the seat and the flag. The chat invite card shows every player who
  opened the game as an avatar, with a green check when ready.
- Only seated players can set it, only in a room of this game, never after the
  room finished (`NOT_PARTICIPANT`, `PERMISSION_DENIED`, `INVALID_STATE`).
- While the platform is still rolling it out, a room may answer
  `UNSUPPORTED`: keep your own Ready button working from game messages and
  treat the platform flag as a bonus (catch the rejection; never block on it).
- Works in platform and direct mode (it rides the backend channel). Tell your
  own peers about readiness through your game messages as before; the platform
  flag is what survives a reopen and what the card shows.
- Clear it (`setReady(false)`) when your match starts if your game reuses the
  room for another round.
- Players can join a room that is already `playing` while a seat is free (an
  invite tap seats them; `onPlayerJoined` fires for everyone). If your game
  can't take a late player, keep them watching until the next round.

## Achievements (SDK ≥ 2.45)

Badges your app awards **the current player**; they show on the player's
Usions profile (Achievements tab, with your app's icon and name). No
permission prompt, no server, no registry setup — any app can call it.

```javascript
// At the moment the player earns it (e.g. first win, level 10, 100 coins).
try {
  const { unlocked, achievement } = await Usion.achievements.unlock({
    id: 'first_win',                  // stable, 1-64 of a-z 0-9 _ . - (starts with a letter/digit)
    title: 'First win',               // ≤ 40 chars, shown on the profile
    description: 'Win your first match', // optional, ≤ 120 chars
    icon: '🏆',                        // optional: ONE emoji, or an https:// image URL
  });
  if (unlocked) showBadgeToast(achievement.title); // false = they already had it
} catch (err) {
  // INVALID_INPUT, LIMIT_REACHED, RATE_LIMITED, NOT_AUTHENTICATED, SERVICE_NOT_FOUND
}

// Draw your own trophy room from the platform's record (newest first).
const mine = await Usion.achievements.list();
// [{ id, title, description, icon, earned_at }]
```

Rules:
- **Idempotent.** Calling `unlock` again for a badge the player has resolves
  `{ unlocked: false, achievement }` with the FIRST award — safe to call on
  every win; show your "new badge" moment only when `unlocked` is true.
- **The first definition is kept forever.** The `title` / `description` /
  `icon` sent the first time anyone earns a badge id are what everyone sees;
  later calls can't rename it. Pick ids and titles you won't want to change —
  a renamed badge needs a NEW id.
- **Caps:** 50 different badges per app (`LIMIT_REACHED` after that) and 20
  NEW badges per person per app per UTC day (`RATE_LIMITED`). Design a small,
  meaningful set (5-20), not one per level.
- **Icons:** one short emoji (no letters/digits) or an `https://` image URL
  (≤ 500 chars, upload it to your own host or the platform first). Anything
  else is dropped and the badge shows without an icon.
- **Ids** are lower-cased; validate locally — bad ids/empty titles reject
  `INVALID_INPUT` before anything is sent.
- **Guests can't earn badges.** A logged-out web visitor's `unlock` rejects
  `NOT_AUTHENTICATED` (or the host asks them to log in) — keep playing, never
  block the game on it. Badges only ever land on the signed-in caller; you
  cannot award one to another player.
- Rides the backend channel (`gc:achievement_unlock` / `gc:achievements`); the
  host sets `service_id`. `@usions/devkit` emulates both with the same rules.

## Chat

Host shows confirmation dialogs — apps can't message silently.

```javascript
Usion.chat.sendMessage(recipientId, message)   // Promise<{success, reason?}>
Usion.chat.createPersonalChat(peerUserId)      // Promise<{chatId, peerName?, ...}>
```

## Bot

For inline bot iframes (widgets in chat bubbles).

```javascript
Usion.bot.callAction(action, data?)  // → iframe_action webhook, Promise<any>
Usion.bot.sendMessage(text)          // simulate user message
Usion.bot.updateContext(ctx)
Usion.bot.close(result?)
Usion.bot.onMessage(cb)              // cb({id, content, components?, sender_id})
```

### Push notifications

When a service/bot message reaches a user who is **offline**, the user now gets a
push notification showing the **service/bot name** + the **message preview** (text,
or `📷 Photo` / `🎵 Voice message` / `📍 Location` / `🎮 <game>` for media/components).
Tapping it opens the chat. No setup needed — it fires automatically on send.
Personal 1-on-1 messages stay end-to-end encrypted, so their pushes show the sender
name but a generic body ("Sent you a message"), never decrypted content.

## Permissions

Ask the user before using a capability — the same way you ask for money. The host
shows a modal; the user **allows or cancels**. The user can later change any grant
in the Usion app's settings for your app. SDK ≥ 2.17 supports `notifications`;
SDK ≥ 2.30 adds `profile_content` for native profile cards (see below).
Backend: per-user-per-service grants in `service_permissions`.

```javascript
Usion.permissions.request(['notifications'], { reason? })  // Promise<{granted, permissions}>
Usion.permissions.query(['notifications'])                 // Promise<{notifications:boolean}>  (no prompt)
Usion.permissions.has('notifications')                     // Promise<boolean>
```

- **Ask before you act.** Capabilities are enforced by the platform, not by your
  return value — e.g. `notify.send` is dropped (`delivered:'blocked'`) until the
  user grants `notifications`. Pattern: `request` first, then use the capability.
- **`granted`** is true only if EVERY requested permission ended granted;
  **`permissions`** is the per-key result map.
- **You can't grant yourself.** The trusted host writes the grant, never the
  iframe — `request` just shows the modal.
- **Embedded feature.** Standalone (outside the Usion app) there's no modal;
  `request`/`query` resolve "not granted" and the user manages grants in-app.

## Screenshots and screen recordings (SDK ≥ 2.52)

Players can **screenshot and record your app by default**. You can turn that off
in the Usions phone app: players still see your app normally; only the captured
picture is hidden.

| Platform | When captures are turned off |
|---|---|
| iPhone app | The capture shows the Usions icon on black where your app was (TV mirroring too) |
| Android app | The system refuses the screenshot, and a recording is black |
| Web browser | Nothing can be hidden: captures always work |

Leave them on unless your game needs them off; shared screenshots bring players.
Two ways to turn them off:

- **For the whole app**: `"allow_screen_capture": false` when registering or
  updating the service, or switch off "Allow screenshots" in the Service Creator.
- **For part of a session**: `Usion.screen.allowCapture(false)`, and
  `allowCapture(true)` to turn them back on, e.g. on a results screen. It wins
  over the setting until the page reloads.

Go Live works in every game: while a player is live, viewers see your app even if
captures are turned off (only a secret moment, below, stays hidden). Pictures your
own page draws (a share card from a canvas) are not affected.

### A secret moment in an app that allows captures (SDK ≥ 2.31)

Mark a short window as **secret**: the moment your app shows something a
screenshot would ruin (a memory game's pattern, a hidden hand of cards, a
one-time code). It is hidden even while captures are allowed.

```javascript
Usion.screen.allowCapture(true)     // captures may show the app (SDK ≥ 2.52)
Usion.screen.protect(true)          // this screen is secret
Usion.screen.protect(false)         // it isn't any more — ALWAYS pair this
Usion.screen.onCapture(cb)          // cb({ kind: 'screenshot' }) -> unsubscribe fn
Usion.screen.support()              // sync -> { block: boolean, detect: boolean }
```

`support()` answers `{ block: true, detect: true }` on iPhone (hidden, and
`onCapture` also tells you while `protect(true)` is on), `{ block: true, detect:
false }` on Android (nothing to report) and all-false on web. iPhone apps older
than this feature answer `{ block: false, detect: true }`: they only report.

### The rules that make this work

- **Protect the secret window, not your app.** Turn it on when the secret is on
  screen and off the instant it leaves. In an app that allows captures,
  protection that stays on hides the user's own scores, leaderboards and share
  cards, which they rightly expect to capture. Release it on every exit path
  (finished, failed, timed out, backgrounded, unmounted), not just the happy one.
- **Neutralize, never punish.** On `onCapture`, invalidate what leaked —
  re-shuffle the board, re-draw the pattern, rotate the code — and say something
  neutral ("pattern refreshed"). Do NOT end the turn, deduct points, or accuse
  the player: iOS reports AirPlay mirroring and screen recording as capture too,
  and people take accidental screenshots. An honest player must feel nothing
  worse than a small do-over.
- **Never a security control.** Web players can't be detected at all, and no
  platform can stop a second phone pointed at the screen. If your app is only
  fair *because* capture is blocked, it is already unfair on the web — fix that
  in the design (don't render the whole solution in one frame), not here.
- **Don't fake what the platform can't do.** Never substitute blur/visibility/
  keypress guessing for real detection; a false accusation is worse than a
  missed one. Use `support()` to decide your fallback design, and remember an
  older app binary correctly reports `{ block: false, detect: false }`.
- Both calls are safe no-ops standalone and on hosts that don't support them —
  guard nothing, but expect nothing either.

```javascript
// Memory game: the solution is only visible during the preview phase
function showPattern() {
  paintTargets();
  Usion.screen?.protect(true);
}
function hidePattern() {
  Usion.screen?.protect(false);   // recall board, results and leaderboard stay capturable
  clearTargets();
}
Usion.screen?.onCapture(() => {
  if (phase !== 'preview') return;     // a screenshot of the dark board is worthless
  startRoundAgain();                   // the captured pattern is now dead
  setStatus(t('patternRefreshed'));    // neutral wording, no accusation
});
```

## Screen orientation (SDK ≥ 2.51)

How the player is holding the phone, and when that changes. The Usions phone
app keeps its screens portrait, so a page inside it never sees the phone turn
by itself (no `resize`, no `screen.orientation` change). Ask the SDK instead:

```javascript
Usion.screen.orientation()            // sync -> { device, angle, upright, hostRotated }
Usion.screen.onOrientationChange(cb)  // cb(sameShape) on every change -> unsubscribe fn
```

- `device`: `'portrait'` | `'landscape'` | `'unknown'` (not known yet, or the
  phone has lain flat since the game opened).
- `angle`: `0` | `90` | `180` | `270` | `null` — how far the phone is turned
  counter-clockwise from upright. 90 = turned left (top edge on the left),
  270 = turned right.
- `upright`: `true` when the player sees your app the right way up, `false`
  when they see it sideways or upside down, `null` when unknown.
- `hostRotated`: `true` when the host draws your app sideways (`landscape`-tagged
  games on the phone app). Those are upright at `angle` 90.

The callback fires on change only — read `orientation()` once at start. On web
and older phone apps the SDK reads the browser, which turns the page with the
phone, so `upright` is `true` there whenever the device is known. Lay out from
the real viewport size as always; use orientation for hints and controls:

```javascript
function showTurnHint(o) {
  // A landscape game held upright: ask the player to turn the phone left.
  hint.hidden = o.upright !== false;
}
showTurnHint(Usion.screen.orientation());
Usion.screen.onOrientationChange(showTurnHint);
```

## Notify

Let your app notify ITS OWN user — even when they aren't looking at it. Delivery
is context-aware: an in-app banner when the user is online elsewhere in Usion, an
OS push when they're offline or the app is backgrounded. Tapping reopens your app
(at `path`, if given). SDK ≥ 2.13. Backend: `backend/realtime/notify_handlers.py`.

```javascript
// REQUIRED once before sending — without a grant, send() returns delivered:'blocked'.
await Usion.permissions.request(['notifications']);
Usion.notify.send({ title, body, path? })  // Promise<{success, delivered}>
Usion.notify.setMuted(muted)               // user opt-out for this app
Usion.notify.isMuted()                     // Promise<boolean>
```

- **The notification title is ALWAYS your mini-app's name** — so the user can
  tell which app pinged them (every mini-app shares the Usion app identity).
  Your `title` becomes the message headline and `body` the detail; both render in
  the notification body (banner and OS push alike). Don't put your app name in
  `title` — put the actual message there.
- `path` deep-links into your app — a safe **relative** path (`/render/abc`);
  read it back on launch via `Usion.getLaunchParams().path`.
- **Scope:** you can only notify the **current** user — never fan out to others.
- **Limits:** ≤ 20 notifications/hour per user per service; `title` ≤ 80 chars,
  `body` ≤ 200, `path` ≤ 512. Muted services are silently dropped.
- **Server-triggered** (job finishes while the app is closed): your own backend
  calls the signed `POST /services/{id}/notify` — see `references/publishing.md`.

### Daily reminders (REST, no new SDK method)

The platform can deliver one daily reminder while an opted-in app is closed.
The owner first configures `daily_reminder` on the service — with a game token
through `POST`/`PUT https://agents.usions.com/v1/games[/{id}]` (see
external-agent-release.md), otherwise through
`POST /registry/services/register` / `PUT /registry/services/my/{id}`:

```json
{"enabled":true,"hour_utc":0,"minute_utc":0,"default_locale":"en",
 "messages":{"en":{"title":"A new day","body":"Your daily challenge is ready."}},
 "path":"/daily"}
```

Hours/minutes are UTC (0–23 / 0–59). There are at most 16 locale keys, each
2–20 characters such as `en`, `mn`, or `en-US`; the default locale must have a
message when enabled. Title/body limits are 80/200 characters, both nonblank;
`path` is a safe relative in-app path, at most 512 characters. Explicit `null`
or `enabled:false` turns the service capability off. A valid enabled
configuration accepts new subscriptions on a published public service, and on a
private service only from its creator and the testers they added (so you can
try reminders before going public). Unknown keys are rejected with 422.

The mini-app uses its **current** `Usion.user.getToken()` and its own
`Usion.config.serviceId` / `apiUrl` for these authenticated REST calls:

```text
GET /services/{service_id}/reminders/daily
PUT /services/{service_id}/reminders/daily
Authorization: Bearer <service-scoped iframe token>
PUT body: {"enabled":true,"locale":"en"}
```

GET and PUT return `{service_id, enabled, decided, locale,
permission_granted, muted, configured, next_run_at, schedule}`. `schedule`
is `{hour_utc,minute_utc}` or null without valid configuration. `enabled`
is the saved choice, not an assurance that delivery is available;
`next_run_at` is an ISO UTC `Z` timestamp, or null when disabled, unconfigured,
revoked or muted. `decided` is false until a PUT persists a choice, including
`enabled:false` for “Later”. No subscriber directory is exposed.

Show clear daily-reminder consent. On the user's enable action, call
`Usion.permissions.request(['notifications'], {reason})` first, then PUT true
only if explicitly granted. An existing general notification grant is not a
reason to silently subscribe someone. Never grant permissions from iframe
code or automatically unmute. PUT false needs no permission and remains
available after revocation, muting or service unpublishing. Read the current
token for each request and discard a response if the user changed while it
was pending. Standalone guests cannot subscribe.

New opt-ins start strictly at the next future scheduled time; repeated true
updates or locale changes preserve an already enabled subscription's due time.
The minute-based sweep rechecks the saved choice, explicit permission, mute,
active account and service configuration. Durable atomic claims allow at most
one attempt per user/service/scheduled UTC date across replicas and restarts.
It catches up only within four hours, skips older reminders and never bursts
missed days. An interrupted or ambiguous send is not replayed. Index failure
disables this capability with 503 and retries initialization every five minutes.

Errors use `detail:{code,message}`: 401 `NOT_AUTHENTICATED`, 404 `NOT_FOUND`,
403 `PERMISSION_REQUIRED` or `NOT_CONFIGURED`, 422 `INVALID_INPUT` for an
unconfigured locale, 409 `CONFLICT` for concurrent setting changes, and 503
`UNAVAILABLE` before storage is ready. Malformed bodies use normal FastAPI 422.
App-level consent is separate from OS notification permission. Foreground
web/native clients receive in-app banners; offline OS push requires a registered
native device with notifications allowed. A send attempt is not proof of receipt.

## Background audio (platform flag)

By default the mobile host pauses every `<audio>`/`<video>` in your page when
the app is backgrounded or the phone locks (and fires `visibilitychange` —
pause your loop there). A service the Usion team flags `background_audio: true`
(radio, podcasts) keeps its media playing in the background; `visibilitychange`
/ `document.hidden` still report it, so stop animations but leave the audio
alone. Closing the app always stops playback. Web browsers never pause media on
blur, so nothing changes there. Not self-serve — ask for it when your app is
genuinely listen-in-the-background.

## Results, file export, and sharing

```javascript
Usion.saveResult(data, {thumbnail_url?, title?, type?})  // server-persisted, Promise<SavedResult>
Usion.deleteResult(resultId)
Usion.getResults()                   // SavedResult[] from init config

Usion.share(contentType, data)       // platform share UI; external action attaches its first media item
Usion.shareFile(url, {               // SDK >= 2.29; actual file attachment to another app
  filename?, mimeType?, title?, text?
})                                   // Promise<{success, destination, cancelled?, fallback?}>
Usion.shareToStory(url, {            // SDK >= 2.32; straight onto an IG story
  filename?, mimeType?, stickerUrl?,
  backgroundTopColor?, backgroundBottomColor?
})                                   // Promise<{success, destination, fallback?}>
Usion.canShareToFeed()               // SDK >= 2.33; true only on hosts that can confirm feed posts
Usion.canShareToFeed('image')        // SDK >= 2.33.0-dev.7; host also accepts `image`
Usion.canShareToFeed('video')        // legacy small MP4 data URL support
Usion.canShareToFeed('videoUpload')  // SDK >= 2.34.0; multipart video upload, up to 3 GiB
Usion.canShareToFeed('audio')        // SDK >= 2.42; host also accepts `audio`
Usion.uploadFeedVideo(file)           // Promise<{receipt}>; bounded multipart upload
Usion.shareToFeed('text', {          // SDK >= 2.33; News Feed post + link back into the app
  text, path?, requestId?, image? | video? | videoReceipt? | audio?   // one media at most; no cards
})                                   // Promise<{success: true, postId}>; host confirms every time
Usion.canShareToUsionsStory()        // SDK >= 2.40; true only on hosts that can confirm Usions Story shares
Usion.shareToUsionsStory({           // SDK >= 2.40; picture and/or text to the player's Usions Story + app chip
  image?, text?, path?, requestId?   // image or text required; text-only needs canShareToUsionsStory('text') (>= 2.49)
})                                   // Promise<{success: true, storyId}>; host confirms every time
Usion.openApp(serviceId, path?)      // SDK >= 2.33; open an app (or yourself) at an in-app path
Usion.openRoom()                     // SDK >= 2.48; call from a button tap; open this app's official room → {opened, roomId?} | {opened:false, reason: 'NO_ROOM'|'UNAVAILABLE'|'UNSUPPORTED'}; never rejects
Usion.createLink(path?)              // SDK >= 2.41; 'https://usions.com/s/<serviceId><path>' — opens THIS app at path for anyone
Usion.shareLink(path?, {text?, title?}) // SDK >= 2.41; share sheet with that link → {success, url, method?, cancelled?}
Usion.download(url, filename?, {     // SDK >= 2.29
  destination: 'auto'|'gallery'|'files',
  mimeType?, title?
})                                   // Promise<{success, destination, cancelled?}>

Usion.submit(data)                   // finish with results; host closes the app
Usion.exit({backCount?})             // close the mini-app
Usion.error(message)
Usion.log(msg)
Usion.on(type, cb)                   // custom postMessage events from host (NOT socket events); returns unsubscribe fn
Usion.diagnostics()                  // {version, transport, connected, joined, roomId, playerId, lastSequence, ...}
                                     //   live SDK snapshot — also auto-attached to game.debug payloads
Usion.getTheme()                     // 'light'|'dark'
Usion.getLanguage()                  // e.g. 'en', 'mn'
Usion.claimBackButton(cb) / Usion.releaseBackButton()
Usion.setHeaderTitle(title)          // name this page in the host header (SDK ≥ 2.39)
```

Use the host file APIs for exports—never rely on an iframe `<a download>`,
`window.open`, or direct `navigator.share`. Those bypass the native mobile host
and behave differently across browsers.

```javascript
// Attach a PDF to WhatsApp, Telegram, Mail, AirDrop, etc.
await Usion.shareFile(reportUrl, {
  filename: 'trip-report.pdf',
  mimeType: 'application/pdf',
  title: 'Share trip report'
});

// Images/videos go to the gallery in auto mode.
await Usion.download(posterUrl, 'poster.png', {
  destination: 'auto',
  mimeType: 'image/png'
});

// Documents, archives, audio, and other materials go to Files/Downloads.
const saved = await Usion.download(csvUrl, 'scores.csv', {
  destination: 'files',
  mimeType: 'text/csv'
});
if (!saved.success && saved.cancelled) return; // user closed the picker
```

File-transfer rules:

- Call `shareFile`/`download` directly from a visible user tap. OS and browser
  pickers may be blocked when opened automatically or after a long async chain.
- Pass a public `https://` URL whenever possible. Base64 `data:` URLs work up to
  10 MB for locally generated canvas/text exports. Mobile cannot read an iframe
  `blob:` URL; convert a small Blob to a data URL or upload it and pass HTTPS.
- Remote transfers are capped at 100 MB. Any file type goes through: the host
  recognizes common image, audio, video, document, archive, font, and text
  formats from the filename extension, and carries anything else as opaque
  bytes with its name intact. Still pass an explicit `filename` and `mimeType`
  when you know them — that is what decides which apps the share sheet offers.
- `destination: 'auto'` sends images/videos to the gallery and everything else
  to Files/Downloads. `gallery` rejects non-image/video MIME types. On iOS,
  arbitrary-file download opens the system sheet where the user chooses **Save
  to Files**. On Android it opens a directory picker. On web, unsupported binary
  Web Share falls back to sharing the URL or downloading the file; check
  `result.fallback` if the distinction matters.
- `Usion.shareToStory(imageUrl)` opens Instagram's story composer with your
  image already on the canvas, and carries the "Play on Usions" attribution chip
  back to the platform. It is safe to call anywhere: on the web, on an older app
  build, or when Instagram is not installed it falls back to the ordinary share
  sheet and sets `fallback: true`, so never branch on platform yourself. Images
  only — a 1080x1920 export is the right shape. The chip needs the platform's
  Facebook App ID to be configured; without it you still get the normal share.
- `Usion.share` remains the user-facing platform share flow (Usions contacts,
  service attribution, then an external action). Use `shareFile` when the button
  specifically means “send this file to another app.” Use `shareToFeed` only for
  a signed-in user's attributed Usions feed post (below), and
  `shareToUsionsStory` for a picture on the player's own Usions Story (below) —
  `shareToStory` is Instagram, not Usions.

### Share to the News Feed + open an app at a path (SDK ≥ 2.33)

An **app link** is two strings: a service id + a relative in-app path — the
same `path` `Usion.notify` uses (`/q/57`, starts with ONE `/`, ≤ 512 chars, no
`//`, `://`, spaces, backslashes or control characters). There are no URLs or
schemes to build.

```javascript
// Show the button ONLY when the host can confirm + post (older app builds can't).
shareButton.hidden = !Usion.canShareToFeed();

// User tapped "Share to feed" on something they made.
try {
  const { postId } = await Usion.shareToFeed('text', {
    text: comment,                         // required: only what the user says, ≤ 1000 chars
    path: `/q/${id}`,                      // optional: where a reader lands in your app
    // optional: ONE media — a picture of what is shared, only when the host can take it
    ...(Usion.canShareToFeed('image') ? { image: questionCanvas.toDataURL('image/png') } : {}),
  });
  showToast('Shared');
} catch (err) {
  if (err.code === 'CANCELLED') return;    // user said no — do nothing, no error UI
  if (err.code === 'RATE_LIMITED') return showToast('Try again later');
  // NOT_AUTHENTICATED (guest), PERMISSION_DENIED (app not public),
  // INVALID_INPUT (empty text / bad path), REQUEST_TIMEOUT, UNKNOWN
}

// An audio clip (e.g. a recorded take): a ≤ 5 MB data URL, alone.
if (Usion.canShareToFeed('audio')) {
  await Usion.shareToFeed('audio', { text: 'My take', audio: clipDataUrl, path: `/clip/${id}` });
}

// Upload the user's File directly, then ask the host to preview and confirm.
if (Usion.canShareToFeed('videoUpload')) {
  const { receipt } = await Usion.uploadFeedVideo(videoFile);
  await Usion.shareToFeed('video', { text: 'My clip', videoReceipt: receipt });
}

// Open another app — or this one — at a path (fire-and-forget).
Usion.openApp('hot-takes', '/q/57');
```

#### Copyable video example

For a hand-built app, load `<script src="https://usions.com/sdk/v2/2.34.0/usion-sdk.js"></script>` before this code. For an AI-Creator app, the platform injects the SDK; do not add another script. Register a public app, and when pinning SDK metadata use `{ "major": 2, "protocol": 2, "version": "2.34.0", "capabilities": ["share"] }`. Older hosts return false for the video capability.

```html
<input id="clip" type="file" accept="video/mp4,video/quicktime,video/webm,video/x-matroska" hidden>
<button id="share-clip" hidden>Share video to News Feed</button>
<p id="share-status" role="status"></p>
<script>
const button = document.getElementById('share-clip');
const input = document.getElementById('clip');
const status = document.getElementById('share-status');
Usion.init(() => { button.hidden = !Usion.canShareToFeed('videoUpload'); });
button.addEventListener('click', () => input.click());
input.addEventListener('change', async () => {
  const file = input.files?.[0];
  input.value = '';
  if (!file) return;
  if (!['video/mp4', 'video/quicktime', 'video/webm', 'video/x-matroska'].includes(file.type) || file.size > 3 * 1024 * 1024 * 1024) {
    status.textContent = 'Choose a supported video up to 3 GiB.';
    return;
  }
  button.disabled = true;
  try {
    const { receipt } = await Usion.uploadFeedVideo(file);
    const result = await Usion.shareToFeed('video', { text: 'My video', videoReceipt: receipt });
    status.textContent = result.postId ? 'Posted to News Feed.' : 'Posted.';
  } catch (error) {
    status.textContent = error?.code === 'CANCELLED' ? 'Not posted.' : 'Could not post; please try again.';
  } finally { button.disabled = false; }
});
</script>
```

Uploads use bounded parts; pass `{ requestId: crypto.randomUUID(), onProgress: ({loaded, total}) => ... }` to `uploadFeedVideo` to track progress. Keep the request ID and pass it again with the same file to resume an interrupted upload. Pass an `AbortSignal` as `signal` to cancel and discard the upload. Do not reuse an ID for a different file.

The SDK requires the user to be signed in and the app to be publicly listed. The host previews the video and asks the user to confirm. A successful result contains `postId`; errors reject, including `CANCELLED`, `UNSUPPORTED`, `RATE_LIMITED`, and `PERMISSION_DENIED`. A profile item links back to the News Feed post. Do not send URLs or a `media` array for this API.

- **Show your share button only when `Usion.canShareToFeed()` is true.** It
  reads `hostFeatures.feedShare` from the host's INIT config; outside a host and
  on older app builds it is `false` — hide the button there, don't show an error.
- **The host asks every time.** `shareToFeed` shows a confirm sheet (the text,
  your app's icon + name, Post / Cancel); nothing is ever posted silently, and
  there is no permission to request first. Call it from a visible user tap —
  never automatically. Cancel rejects with `CANCELLED`; treat it as normal.
- **A post is `text` + at most ONE media — there are no cards.** Your `text` is
  only what the user says; the media is the thing being shared. A `card` field
  is ignored since SDK 2.42 (old apps keep working; nothing is drawn).
- **`image`** is a picture of what is shared (e.g. your question rendered to a
  canvas): a `data:image/(png|jpeg|webp);base64,…` URL, ≤ 5 MB decoded (prefer
  a ~1080px-wide JPEG/WebP). Send it **only when
  `Usion.canShareToFeed('image')` is true** — older hosts drop it silently.
- **`audio`** (SDK ≥ 2.42) is a clip: a
  `data:audio/(mpeg|mp4|aac|x-m4a|wav|ogg|webm);base64,…` URL, ≤ 5 MB decoded,
  sent **only when `Usion.canShareToFeed('audio')` is true** (otherwise
  `UNSUPPORTED`). Image, video and audio are mutually exclusive
  (`INVALID_INPUT`); a bad data URL or an oversized clip is rejected locally.
- The post is **public**, appears in the News Feed and on the author's
  profile, and **names your app right beside the author** — your app's real
  icon and name (from the registry; the name you pass is ignored), like a
  badge: `author [icon] Your App · 5m`. Tapping it opens your app at `path`.
  So **never mention your app in `text`** — no `@Your App`, no "in Your App",
  no app name or link: write only what the user says ("I beat chapter 1! Can
  you?"). In the feed, tapping the shared picture/video opens the post; on the
  post page it opens your app at `path`.
- **Public (listed) apps only** — a private or unlisted app gets
  `PERMISSION_DENIED`, since readers couldn't open it. Guests get
  `NOT_AUTHENTICATED`. The legacy `media` array is ignored. For video, check `Usion.canShareToFeed('videoUpload')`, upload a File with `Usion.uploadFeedVideo(file)`, and pass its `receipt` as `videoReceipt` to `shareToFeed('video', ...)`. The limit is 3 GiB per video with SDK 2.34.0 or newer (older SDKs are limited to 100 MiB); MP4, QuickTime, WebM and Matroska MIME types are supported. The host resolves the user- and app-bound receipt, previews the video, and asks for confirmation before posting. MP4 with H.264/AAC offers broad playback compatibility. Older hosts do not support this path. The older `video` base64 path remains limited to 5 MiB.
- **Limits:** 5 posts per minute and 30 per day per user per app
  (`RATE_LIMITED`). One call = at most one post: the SDK generates a
  `requestId` when you don't pass one, so a retry never duplicates. Pass your
  own `requestId` (a UUID you keep per item) if a later "try again" for the same
  item must not post twice.
- Empty text, a bad path, card or image is rejected locally (`INVALID_INPUT`) before the
  host is asked. `openApp` throws `INVALID_INPUT` synchronously for an empty
  service id or a bad path; the host checks the app exists and the user may
  open it. `openApp` of your own service id navigates in place (`HOST_NAVIGATE`).

**Share links — let players invite anyone to a specific thing (SDK ≥ 2.41).**
`Usion.createLink(path)` returns `https://usions.com/s/<yourServiceId><path>`.
Whoever taps it lands in your app at `path`: in the Usions app when installed
(iOS universal link; Android offers the app), otherwise on usions.com, where
logged-out visitors can open it too. Use it for "my tree", "this challenge",
"join my room code" — never your own hosting domain, which opens your bare
bundle outside Usion. It is pure (works on every host); a bad path throws
`INVALID_INPUT`, before `init()` it throws `UNSUPPORTED`.
`Usion.shareLink(path, {text?, title?})` opens the share sheet with that link
and your message (text ≤ 500, title ≤ 100). It resolves
`{success: true, url, method: 'share'|'copy'}` — on desktop web the link is
copied, so show your own "Link copied" when `method === 'copy'` — or
`{success: false, url, cancelled: true}` if the player closed the sheet.

```javascript
const res = await Usion.shareLink('/t/' + tree.id, { text: 'Hang a letter on my tree!' });
if (res.method === 'copy') toast('Link copied');
```

Keep the whole address in the path (ids, codes, a query string): it is the only
thing the link carries, and your app reads it back like any other app link.

**Handling an incoming path** (from a share link, a feed chip, a notification, or `openApp`)
— do both:

```javascript
Usion.init(() => {
  route(Usion.getLaunchParams().path);          // cold start: opened at a path
  Usion.onHostNavigate(({ path }) => route(path)); // already open: navigate in place
});
function route(path) {
  const m = /^\/q\/(\d+)$/.exec(path || '');
  if (m) showQuestionFirst(Number(m[1]));         // unknown/stale paths → home
}
```

Subscribing with `onHostNavigate` tells the host you navigate in place; without
it the host may reload your app with the new path in `getLaunchParams().path`.
Always tolerate a path that no longer exists (deleted item, older link): fall
back to your home screen, never a blank page.

### Share a result to Usions Story (SDK ≥ 2.40)

Use it to share a **game result picture** (final score, win screen, a rendered
result card) to the player's **Usions Story**. Friends see the picture with a
chip under the player's name — your app's real icon and name — and tapping the
chip opens your game at `path` (handled exactly like a feed chip, above). This
is not `Usion.shareToStory`, which is Instagram.

```javascript
// Show the button ONLY when the host can confirm + post a story.
storyButton.hidden = !Usion.canShareToUsionsStory();

storyButton.onclick = async () => {
  try {
    const { storyId } = await Usion.shareToUsionsStory({
      image: resultCanvas.toDataURL('image/jpeg', 0.85), // png/jpeg/webp data URL, ≤ 5 MB
      text: 'Beat level 12 in 41s!',                     // optional caption, ≤ 250 chars
      path: '/level/12',                                 // optional; the chip opens this
    });
    toast('Shared to your story');
  } catch (e) {
    if (e.code === 'CANCELLED') return;                  // the player said no — normal
    toast(e.code === 'RATE_LIMITED' ? 'Try again later' : 'Could not share');
  }
};
```

- **Check `Usion.canShareToUsionsStory()` first** and hide the button when it
  is false (outside a host, older app builds). Calling anyway rejects
  `UNSUPPORTED` without asking the host.
- **The host shows a confirm sheet every time** — nothing is posted silently,
  and there is no permission to request first. Call it only from a visible tap.
- `image`: a `data:image/(png|jpeg|webp);base64,…` URL, ≤ 5 MB decoded; a
  portrait 1080×1920 picture fills the story best. `text` (trimmed, ≤ 250
  characters) is the caption on the picture. An image or text is required.
  `path` uses the app-link rules above. Bad input is rejected locally
  (`INVALID_INPUT`).
- **Text-only story (SDK ≥ 2.49):** leave `image` out —
  `Usion.shareToUsionsStory({ text: 'Can you beat 42?', path: '/level/12' })`
  posts the text big on a plain story background, like a typed story. Only
  when `Usion.canShareToUsionsStory('text')` is true (newer app builds);
  otherwise it rejects `UNSUPPORTED`, so fall back to drawing the text onto a
  picture.
- **Public (listed) apps only** — private/unlisted apps get
  `PERMISSION_DENIED`; guests get `NOT_AUTHENTICATED`.
- **Limits:** 5 per minute and 30 per day per user per app (`RATE_LIMITED`).
  One call = at most one story (a `requestId` is generated when you don't pass
  one); pass your own to make a later "try again" safe.
- Other rejections: `REQUEST_TIMEOUT`, `UNKNOWN`. Resolves
  `{ success: true, storyId }`.

### Back button: the claim is ONE-SHOT — re-claim per screen

`Usion.claimBackButton(cb)` routes the HOST header's back button to your app —
use it instead of drawing your own header. But the claim resets after a
single press (host and SDK both), so **claiming once at boot gives you exactly
one working back press**; after that the button silently closes your app. The
correct pattern: re-claim on **every screen change** while an in-app "back"
exists, and `releaseBackButton()` on your root screen so the host button
becomes a plain close there:

```javascript
function showScreen(render, onBack) {
  render();
  if (onBack) Usion.claimBackButton(function handle() {
    onBack();                       // navigates → next showScreen re-claims
    if (currentScreenHasBack()) Usion.claimBackButton(handle); // safety net
  });
  else Usion.releaseBackButton();   // root screen: host shows ✕ (close)
}
```

### Header title: one back button, the host names the page (SDK ≥ 2.39)

Inner pages work like a stack: opening a page pushes it, the host's back
button (or the left-edge swipe / hardware back) pops one. **Do not draw your
own title bar or back arrow** — on every page change claim the back button and
tell the host what the page is called:

```javascript
function showScreen(render, title, onBack) {
  render();
  Usion.setHeaderTitle(title || '');          // '' = your app's name (root)
  if (onBack) Usion.claimBackButton(onBack);  // one-shot: re-claimed on the next showScreen
  else Usion.releaseBackButton();             // root: back leaves the app
}
```

Rules the host enforces: the title is trimmed and capped at 60 characters; the
host hands an app at most **3 backs in a row** (within ~6 s of each other) and
the next one leaves the app whatever it claims, so keep the common path within
three levels. `setHeaderTitle` is fire-and-forget — where the host shows no
header (a full-screen app, an older host) it does nothing, so keep each page
understandable without it.

## Hybrid tabbed services (SDK ≥ 2.25)

A **bot** service that also registers `tabs` (see the publishing reference)
gets a hybrid host screen: the platform's **native bot chat** is one tab, and
your app's own pages are the other tabs — rendered in ONE persistent
iframe/WebView that stays mounted across tab switches. Chat traffic rides the
normal bot webhook + Bot API; these SDK methods are only the screen bridge:

```javascript
// Host → app: the user tapped one of your tabs (or a deep link targeted one).
Usion.onHostNavigate(({ path, tab }) => showSection(path)); // tab = key or null
Usion.offHostNavigate();

// App → chat: switch to the native chat tab with the composer PRE-FILLED.
// Never auto-sends — the user reviews the text and presses send.
Usion.openChat({ prefill: 'Remix this video with a sunset sky' });

// App → tab bar: keep the host's tab highlight in sync when the user
// navigates INSIDE your app (fire-and-forget; never echoed back to you).
Usion.reportPath('/results');
```

Rules:
- **Detect hosting via `Usion.config.hostTabs === true`** (set in the INIT
  config only when the hybrid screen hosts you). When true, hide your own
  in-app tab bar / chat UI — the host renders the tab bar and the chatbot
  lives in the native chat tab. When absent (legacy full-screen iframe opens,
  old app versions), keep your own chrome working.
- **Subscribe early.** Calling `onHostNavigate` signals the host that your app
  navigates in place. If you never subscribe, every tab switch **remounts**
  your app with the new path delivered as `Usion.getLaunchParams().path`
  (deterministic fallback — but a full reload, so subscribe if you're a SPA).
- `HOST_NAVIGATE` always updates `getLaunchParams().path`, subscriber or not —
  reading it stays truthful at any time.
- Tab `path`s are relative paths inside your app (`"/explore"`), declared at
  registration; the chat tab has no path. Notification deep links
  (`Usion.notify.send({ path })`) land on the matching tab.
- **Chat → tab buttons**: your bot may send a component button whose
  `action_id` is `"open_tab:<path>"` (e.g. `"open_tab:/results"`) — the hybrid
  screen intercepts it client-side and jumps to the matching tab. Buttons with
  any other `action_id` do NOT reach your webhook (interactions ride a legacy
  path) — use plain text replies for decisions.

## Rules every game must follow

**⚠️ Usions removes games that break these rules** (unlisted, contest stopped)
until they are fixed. Check them before you build and again before you publish.
If a request would break one, say so plainly and build the closest version that
is allowed.

1. **Make your own game; don't copy another creator's.** Never reuse another
   Usions creator's code, art, sounds, levels, questions, name or icon, and don't
   rebuild their game with small changes, unless that creator agreed. Don't use
   famous brands, characters or logos you have no right to. Common genres and
   classic rules (snake, chess, quiz, racing) are free for everyone: bring your
   own name, look and twist.
2. **Choose the right category.** `genre`, `tags` and the description must match
   what the game really is: `strategy` = think, `action` = react, and
   `multiplayer` only when real players truly play together. Never pick a
   category or tag just to be seen more.
3. **Respect the age limit.** Usions has a child policy: people under 16 see only
   games marked `kid_safe: true`. Answer it honestly. It is `false` for gore or
   realistic violence, sexual content, horror, drugs, alcohol or tobacco, strong
   language, or any casino or betting theme. When unsure, answer `false`. Put
   18+ parts behind `Usion.user.isAdult()` (see "Age gating"), and update the
   answer when the game changes.
4. **Take payments only through the Usions wallet** (`Usion.wallet` /
   `Usion.commerce`). No bank transfer details, QR codes, card forms, payment
   links or "send me money" in the game, its description or its chat room.
5. **No gambling, and no promoting it.** Nobody may stake credits or money on an
   outcome or win anything of real value by chance. No ads, links or invitations
   to betting or casino sites, and no betting words ("bet", "мөрий", "бооцоо").
   **Game credit is used only inside the game: no Usions credits, no real
   money.** The coins, chips or credit a game gives its players are not Usions
   credits and never turn into them: no cashing out, and no exchanging them for
   credits, money, gifts or anything of real value. In casino-style play (slots,
   roulette, dice, cards) players may stake only game credit they got by
   playing. Never sell or refill it, not even through the Usions wallet. These
   games are always `kid_safe: false`.
6. **Contests must follow the contest rules below.** Don't start or announce a
   contest that breaks them.

### Prize contests: real money or credits

A contest whose prize has real value (cash, Usions credits, anything bought with
money) must never let money buy a better chance at that prize. Under Mongolian
law (Criminal Code 20.17, and the 2025 ban on paid prediction, betting and
online gambling games) "pay → better chance → valuable prize" is treated as
gambling, and the platform that carries the payments is exposed too. Credits are
NOT a loophole: they are bought with money, so a credits prize counts as money.

A real-value prize contest is allowed only when ALL of these hold:

1. **Free to enter.** No entry fee, no paid ticket, and the prize is funded by
   the creator — never from players' payments.
2. **Purchases don't count.** Nothing a player pays for (`Usion.wallet.pay`,
   `requestPayment`, `donate` or `Usion.commerce`) affects the contest score: no
   paid money packs, boosts, multipliers, luck items, extra lives, revives or
   time skips. Either turn paid perks off inside the contest, or rank on a
   separate metric that only play can raise (e.g. "gold dug this week", not
   "total wealth").
3. **Skill decides.** The winner comes from score, time or levels — never a
   random draw, dice, spin or paid random box.
4. **Same start for everyone.** Contest characters start equal; a pre-contest
   save or bought perks don't carry in.
5. **The score is trusted.** Compute or verify it on a server you control (or
   from platform-validated data). A score the client simply reports can be
   forged by anyone with a login, and a real prize makes that worth doing.
6. **Written rules in the game:** start/end time with timezone, how the winner is
   picked, ties, who may enter (adults only for cash — use `isAdult`), how and
   when the prize is paid, and that a prize may be taxed.

Prizes of game money, badges, titles or cosmetics are fine even with pay-to-win
items, as long as they cannot be cashed out or traded.

**Okay ✅**

- A free contest where this week's highest score wins a cash prize and the
  creator pays it.
- Purchases are only for looks: outfits, skins, badges.
- Purchases exist, but the contest uses a separate score that ignores them, such
  as "gold dug by hand this week".
- Everyone starts the contest equal, with the same money and the same tools.
- The prize is a badge, title or cosmetic item, even if players can buy boosts.
- Clear written rules: start and end dates, how the winner is picked, and how the
  prize is paid.

An okay example doesn't replace the rules: a cash or credits prize still has to
meet all six.

**Not okay ❌**

- Paid packs that add to the contest score.
- An entry fee that goes into the prize pool.
- Paid random boxes or spins that can help win the prize.
- A slots, dice or card game where chips are bought with credits, or won chips
  turn into credits or money.
- A random draw where buying more gives more chances.
- Promoting it with betting words ("bet", "мөрий", "бооцоо").

## Minimal game UI inside Usions

Usions already provides the game identity and host header. Do not add a second
header, game name/logo, branding strip, back/share controls, or duplicate host
buttons inside the embedded game. Check which actions the host actually exposes;
keep any essential game-specific action that has no usable host equivalent.
Standalone games without a host header may provide their own compact navigation.

- Use a playful visual language suited to the mechanic: expressive colors,
  readable shapes, satisfying press/answer feedback, and restrained motion.
  Follow an existing Usions game reference when supplied. Keep contrast,
  accessible names, and reduced-motion support; decoration must not compete
  with the action. Do not apply utility-app monochrome styling to every game.
- Make the playable board/world the main use of the phone viewport. Fit it close
  and large in portrait and landscape, reserving only the space the controls need.
- A game whose service carries the `landscape` tag opens sideways in the
  mobile app (a wide WebView; the Usions header stays upright). It is fixed,
  not driven by the phone's rotation. Without the tag, phones show it upright.
  Always size from the real viewport, never from the tag (web ignores it).
  `Usion.screen.onOrientationChange` tells you how the phone is held (e.g. to
  show a "turn your phone" hint when `upright` is false).
- Default to minimal text: omit slogans, welcome copy, decorative section titles,
  persistent instructions, and labels that repeat what an icon or state shows.
  Show only indicators that help the next decision (for example health, remaining
  moves, timer, ammo or a relevant face preview), not a dashboard of statistics.
- Do not add auxiliary gameplay buttons by default. Reveal, Skip, hint counters,
  confirmation gates, and persistent instructions need a purpose in the requested
  mechanic. Remove their unused shortcuts and explanatory copy when removing the
  feature. Keep failure recovery available without bringing back routine clutter.
- Prefer direct touch or swipes when they fully express the controls. Do not add
  a directional pad as a duplicate of working swipes. Use a joystick/buttons when
  the mechanic needs continuous movement, simultaneous actions or precise control.
- Keep primary actions clear, visually prominent, and easy to tap. For simple
  round screens, make Lock in, Next, and Restart fill the available content width;
  use compact controls for settings and secondary actions. Put detailed help/settings and nonessential statistics behind deliberate
  access instead of permanently occupying the playfield.
- Minimal visible text must retain accessible names, essential warnings, outcomes,
  score persistence and usable start/resume/retry flows. Honor explicit user choices.
- Review the game inside the actual Usions shell on a phone: no duplicated header,
  no redundant labels or controls, no cropped board, and no control/playfield overlap.

## Game flow, scoring, and result persistence

### Minimal visible text

- Start solo play immediately. Omit welcome screens, slogans, explanatory
  paragraphs, repeated game titles, and an extra Start gate.
- Put optional round count, help, and settings behind a compact top control;
  reuse the host invite picker. Choose the round count for the requested game;
  do not add a round-count picker or impose one game's count on unrelated games.
- Prefer short labels (Ready, Start, Lock in, Next, Restart) and accessible
  names on icon buttons. Keep essential score, timer, outcome, and save failures.
- Solo finish: compact score/best, relevant result comparisons, Friends/Global
  toggle, and a prominent Restart. Fetch real records inside the game; do not
  replace them with “Open Usions to see records” copy.
- Multiplayer finish: all actual participants, meaningful points and placements,
  winner/draw, and Restart. Hide solo record boards by default. For color games,
  original/guess swatches should be small comparisons, not another large board.

### Start simple, increase the challenge

Choose a concrete difficulty axis that fits the mechanic: speed, precision,
pattern complexity, opponent behavior, or challenge similarity. Start with an
approachable first level and increase demand gradually as rounds/levels advance,
without expanding the controls or requiring more instruction text. Preserve an
achievable path and readable, answerable challenges; obscuring all useful visual
information is not a substitute for skill-based difficulty.

For recognition games, curate content for the intended audience and remove assets
that give away the answer. A famous-film or brand list is not evidence that this
audience recognizes every item. Inspect early, middle, and late play; verify the
actual difficulty parameters change and playtest that the progression feels fair.
An automated bot finishing proves reachability, not human difficulty calibration.

### Save progress; do not repeat completed content

- Save completed level IDs/checkpoints when completion becomes authoritative,
  before Next or navigation. Reopen at the next unfinished level, preserving
  earned unlocks. Retrying a failed, unfinished level is different from forcing
  the player through a level already passed.
- For finite quizzes/recognition collections, save the question/item ID as soon
  as an answer exposes its solution, including a wrong guess. Filter answered
  IDs before selecting new questions, across restarts, modes, and collections.
  Track stable content IDs, not a shuffled index or only the numeric high score.
- Use the documented per-user, per-app `Usion.storage` API for durable progress
  after SDK initialization. Handle its acknowledgment and offline behavior;
  merge progress without overwriting newer completions with a stale save. Keep
  standalone/local fallbacks namespaced and do not attach one user's progress to
  another account. If history is device-local only, state that limit; never claim
  cross-device persistence or invent history older versions did not record.
- When unseen content runs out, offer other unfinished content or a compact
  completion state. A final short session is preferable to silently recycling
  questions; use its actual count in UI and score metadata. Replay/reset must be
  an explicit player choice and must not erase unrelated records or collections.
- New runs in endless/competitive games may be fresh attempts; this rule protects
  completed finite content and campaign progress. Keep shared multiplayer rounds
  identical for all participants rather than filtering each client's match
  separately. Honor explicitly requested replay/training modes.

Verify completion → leave/reload → resume, new-session exclusion, overlapping
collections, a final partial session, exhaustion, and explicit replay/reset when
applicable. Test offline/retry and account isolation for platform-backed saves.

### One shared multiplayer match

An invite must lead to the same waiting room and match. Show joined players and
readiness; let the host choose round count before Start. Changing the rules clears
readiness. Start once the minimum player count is met and everyone present is
ready. Support the requested capacity in both registry settings and game logic;
for suitable round games, 2–8 people can play together. Do not hardcode two seats.

Lock the actual roster and shared seed/rules at start. Use the same challenges
for everyone, validate each player's input, and derive points from authoritative
state rather than accepting claimed scores. Show live points for every player.
Round barriers wait for all required participants, with disconnect/recovery rules;
Restart returns the room to readiness with a new match identity. See
[multiplayer.md](multiplayer.md) for transport and room lifecycle details.

### Scores that players can trust

Choose a metric that fits the mechanic and label it accurately. Check exact,
near, and clearly wrong answers plus boundaries and ties. An accuracy percentage
must give a perfect match 100% and clearly unrelated answers zero, without a
positive floor. Color matching should use perceptual distance (for example OKLab)
and a calibrated cutoff/curve rather than normalized RGB distance. A game score
is not a scientific similarity percentage. Keep formulas deterministic and shared
across clients; version changed scoring metadata so old records are distinguishable.

### Save the completed result, independently of navigation

Initialize the SDK in both browser iframes and top-level React Native WebViews.
`window.parent === window` does not imply standalone: the native bridge can be
`window.ReactNativeWebView`. Wait for `Usion.init` before platform writes.

Capture the final earned result as soon as the terminal state is authoritative.
For a simultaneous final round, this is when all final guesses are locked, not
when everyone taps Next/See results. Submit solo scores via
`Usion.leaderboard.submit`; report a shared outcome from the authoritative client
via `Usion.game.reportResult`, with explicit winner/draw and standings for 3+
players. Use the documented stable match identifier across retries.

Await the documented positive backend acknowledgment; a resolved promise alone
is not proof of success. Keep small Saving/Saved/Retry states. Preserve an unsent
completed result through Restart; a later worse run must not discard a higher
unsaved best. Retry the captured result without recomputing it or creating a new
match identity. Do not attach an old device-local best to a different account.
Refresh records after successful submission; local best and remote records are
separate until the server confirms. Keep play/restart usable if records fail.

### Verify the player journey before announcing

Play solo through completion and confirm the account record is stored. Test
failed acknowledgment and retry, restart before save, and native bridge init.
Use distinct clients to verify invite → waiting room → all ready → shared rounds
→ live points → final result saved → participant results → rematch, including
maximum requested capacity and reconnect. Simulated clients are useful evidence;
do not describe them as production accounts or physical-device tests.

Inspect portrait and landscape inside the Usions shell: no duplicate header,
page overflow, clipped controls, or crowded result rows. Keep comparisons in an
internal scroll area if needed and Restart reachable. Announce only when asked,
after release verification; use one deduplicated campaign, concise title/body,
and a game deep link. Provider acceptance is not proof that every user received
an OS notification.

## UI utilities

```javascript
Usion.setLoading(btnOrSelector, loading)   // usion-btn-loading class + disable
Usion.toggle(elOrSelector, show)
Usion.charCount(input, counter, max)
Usion.selectionGrid(containerSel, itemSel, onChange)  // → {getSelected(), clear()}
```

Design tokens: `https://usions.com/usion-design-system.css`.

### A game is not a web page: kill selection, zoom and rubber-band

Mini-apps run in an iframe on web and a **WebView on mobile**, where every
default browser gesture is still live. A tap-and-hold on a game piece pops the
text-selection handles and the copy/"Look up" callout, a fast double-tap zooms
the board, a swipe rubber-bands the whole surface, and every tap flashes a grey
highlight box. It reads as a broken web page instead of a game, and it breaks
drag controls outright — the selection gesture eats the drag.

Put this in the entry HTML of **every game** (and any app with drag/tap
controls). It costs four lines and there is no case where a game wants the
defaults:

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1, maximum-scale=1,
               user-scalable=no, viewport-fit=cover">
```

```css
html, body {
  height: 100%;
  overflow: hidden;                 /* no page scroll behind the game */
  overscroll-behavior: none;        /* no pull-to-refresh / rubber-band */
}
* {
  -webkit-user-select: none; user-select: none;   /* NOT selectable */
  -webkit-touch-callout: none;                    /* no long-press callout */
  -webkit-tap-highlight-color: transparent;       /* no grey tap flash */
  touch-action: manipulation;                     /* no double-tap zoom */
}
/* Text the player must be able to select or type into stays selectable. */
input, textarea, [contenteditable] { -webkit-user-select: text; user-select: text; }
```

- On the **play surface itself** (canvas or board container) use
  `touch-action: none` so a drag never turns into a scroll, and call
  `e.preventDefault()` in your `touchmove` handler (register it with
  `{passive: false}` — a passive listener cannot prevent the scroll).
- Mark images and canvases `draggable="false"`; a long-press otherwise offers
  "Save image".
- Keep it OFF for genuinely readable content — a rules screen, a chat log, a
  result the player may want to copy. Selection is a feature there.

## Backend channel

`Usion._backendEmit(event, data)` routes through the app's own socket
(standalone) or the host's authenticated socket (embedded). Standalone apps
don't need to call `Usion.game.connect()` first — the first cloud /
leaderboard / notify / lobby / matchmaking call connects automatically
(SDK ≥ 2.22). Embedded mode only
allows these prefixes: **`lobby:*`, `mm:*`, `lb:*`, `kv:*`, `notify:*`, `gc:*`**. A new prefix
requires editing `BACKEND_EMIT_ALLOWED` in BOTH
`web/app/(main)/chat/iframe/[id]/game-handlers.ts` and
`mobile/features/iframe/message-handler.ts`, plus a backend
`register_*_handlers()` in `backend/realtime/` — and the mobile allowlist only
ships with the next EAS app release. Don't add prefixes casually.

## Error model (SDK ≥ 2.22)

Every SDK rejection is a **`UsionError`** with a stable machine-readable
`err.code` — branch on the code, NEVER on message text (messages may change
between releases; codes may not). The backend sends the code in every failure
ack; old backends fall back to message matching automatically.

```javascript
try {
  await Usion.cloud.set('save', bigBlob);
} catch (err) {
  if (err.code === 'VALUE_TOO_LARGE') { /* shrink the payload */ }
  if (err.code === 'RATE_LIMITED') { setTimeout(retry, err.retryAfter * 1000); }
}
```

Codes: `NOT_CONNECTED, NO_ROOM, ROOM_NOT_FOUND, NOT_PARTICIPANT, NOT_IN_ROOM,
WORLD_FULL, NOT_AUTHORITY, NOT_AUTHENTICATED, JOIN_TIMEOUT, CONNECT_TIMEOUT, INIT_TIMEOUT,
MATCH_TIMEOUT, STATE_TOO_LARGE, INVALID_STATE, STALE_STATE, INVALID_NEXT_TURN,
INVALID_INPUT, NOT_FOUND, QUOTA_EXCEEDED, VALUE_TOO_LARGE, LOBBY_FULL,
LOBBY_CLOSED, CONFLICT, RATE_LIMITED, REQUEST_TIMEOUT, QUEUE_FULL, CANCELLED,
SUPERSEDED, UNSUPPORTED, LIMIT_REACHED, SERVICE_NOT_FOUND, UNKNOWN`, plus the voice codes (`VOICE_*`, see
[Voice](#voice-usioncall-sdk--235)). `RATE_LIMITED` carries `err.retryAfter`
(seconds until the window resets). You rarely need to HANDLE `NOT_IN_ROOM` —
the SDK auto-rejoins and retries the action for you.

## APIs that DO NOT exist

Common hallucinations the platform's quality checker flags as
`fictional_sdk_call`:

- `Usion.ready` → use `Usion.init(cb)`
- `Usion.user.info` → use `Usion.user.getId()/getName()/getAvatar()`
- `Usion.game.emit` → use `Usion.game.action()` or `Usion.game.realtime()`
- `Usion.on(...)` for socket events in embedded mode → it only receives host
  postMessages; use `Usion.game.on*` handlers instead.

## Profile content (SDK 2.30+)

Profile starts with **Record** (selected by default), then **Right now**, then
one category per app with content and an explicit `profile_content` grant.
The app category uses its registered name. Signed-in profile visitors can see
its cards, subject to blocking; Right now retains its existing audience rules.

Ask after a user taps a clearly labeled action such as “Show on my profile”:

```js
const consent = await Usion.permissions.request(['profile_content'], {
  reason: 'Show your artwork in this app’s category on your profile.',
});
if (consent.permissions.profile_content) {
  await Usion.profile.setContent({
    items: [{
      id: 'artwork-1',
      title: 'My latest artwork',
      description: 'Made with Drawing Studio',
      imageUrl: 'https://your-cdn.example/artwork-1.png',
    }],
  });
}
```

- `Usion.profile.getContent()` returns `{ items }` for this app and the current
  user only. Requires the grant.
- `Usion.profile.setContent({ items })` replaces this app’s complete list and
  returns the saved `{ items }`. It never requests permission automatically.
- `Usion.profile.clearContent()` removes the app’s content and resolves void.
  Cleanup is allowed after revocation too. Publishing `items: []` also hides
  the category but retains permission.
- Up to 50 cards: unique `id` (1–80 letters/digits/underscores/hyphens), `title`
  (1–120 characters), optional plain-text `description` (≤2,000), optional
  HTTPS `imageUrl` (≤2,048, no credentials). Upload images first. HTML,
  scripts, embedded frames, custom links and arbitrary extra fields are rejected.
  Card taps open the originating app in Usion.
- `PERMISSION_DENIED` means consent is missing or revoked. Check
  `Usion.permissions.has('profile_content')` without prompting, and handle
  denial gracefully. Cancellation never publishes content.
- Only a published app with a live grant and nonempty content appears on the
  profile. Revocation in Settings or “Remove from profile” hides it and prevents
  further publishing. Existing stored content can reappear if access is granted
  again; use `clearContent()` to delete it.
- This is the stable **v2** SDK API. It requires updated web/mobile hosts and
  backend. Older hosts reject after the 30-second request timeout; standalone
  pages reject with `UNSUPPORTED`. Never fall back to silently publishing.
- The host binds the signed-in user and current service. Mini-apps cannot select
  another owner or service, grant themselves access, or read Record/Right now
  data through this API. Existing leaderboard APIs continue to supply Record.

### Login-aware routing and tab control (SDK ≥ 2.36)

Support is declared by `Usion.config.hostFeatures.auth` and
`Usion.config.hostFeatures.tabControl`. New request methods reject with
`UNSUPPORTED` on older hosts; retain existing in-app navigation as a fallback.

```javascript
await Usion.init();
function updateAccess() {
  const signedIn = Usion.user.getAuthState().status === 'authenticated';
  return Usion.tabs.configure({
    landingTab: 'services',
    landingPath: signedIn ? '/services' : '/services/login',
    lockedTabs: signedIn ? [] : ['chat', 'schedule'],
    fallbackTab: 'services',
    fallbackPath: signedIn ? '/services' : '/services/login'
  });
}
Usion.user.onAuthChange(() => updateAccess().catch(showError));
await updateAccess();
Usion.tabs.onBlocked(({ tab }) => showLoginModal(tab));
loginButton.onclick = () => Usion.user.requestLogin({ returnPath: '/services' });
viewBookingButton.onclick = () => Usion.tabs.open('schedule', {
  path: '/schedule?date=2026-11-04#appointments'
});
```

- `user.getAuthState()` returns `{status: 'loading'|'authenticated'|'guest', userId}`.
  Guest/loading `userId` is null; `getId()` may still return a local guest label.
- `user.onAuthChange(callback)` returns an unsubscribe. It fires on state/account
  changes, not routine token refresh. Read the initial snapshot with `getAuthState()`.
  Logout and account changes clear cached identity, credentials and account snapshots.
- `user.requestLogin({returnPath?})` resolves when host login opens or the user
  is already signed in, not when login completes. Call from a user action and
  observe auth changes. Credentials stay in the host login flow.
- `tabs.configure({landingTab?,landingPath?,lockedTabs?,fallbackTab?,fallbackPath?})`
  replaces the lock list. Landing applies on first configuration and after setup
  unlocks access when no explicit navigation intent exists; valid explicit deep links take precedence. A locked current or deep-linked tab goes to the allowed fallback.
- `tabs.open(tab, {path?})` targets a tab and optional internal section. The host
  validates registered tab keys and safe relative paths for this service.
- `tabs.onBlocked(callback)` receives `{tab,path?}` and returns an unsubscribe.
  Show an app modal whose button navigates to an allowed tab.
- Locks are presentation controls, not authorization. Protected APIs must still
  verify the current account and business. Never fetch private data while logged out.
- The host can mount one persistent app pane in the background. Subscribe early
  to `onHostNavigate`, fetch shared data once after authentication, and retain
  page state to avoid repeating startup and network requests when switching sections.

Identity-bound pending SDK requests reject with `AUTH_CHANGED` after logout or an account transition; late old responses are ignored. Host login/navigation requests are not account data and remain pending normally.

Apps can combine the host auth snapshot with their own backend credential/access check before configuring tabs. Missing app credentials can select a setup/login path even when the user is already signed into Usions. Never put secret credentials in tab policy or path parameters.
