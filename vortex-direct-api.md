# Vortex Direct API — Public Specification

**Version**: `1.2.0` (unreleased Free Bets draft)
**Last updated**: 2026-12-03
**Audience**: backend engineering teams on the operator/wallet side integrating with the Vortex Direct API.
**Changelog**: see [`CHANGELOG.md`](./CHANGELOG.md) for version history.

---

## Table of contents

1. **Overview** — launch-URL flow, key concepts
2. **Authentication** — HMAC-SHA256, `X-REQUEST-SIGN`, worked example
3. **Endpoints** — inventory + request/response shapes
4. **Errors** — closed-set catalog with HTTP status + retry class
5. **Envelope schema** — DTO sketches
6. **SLA & versioning** — timeouts, retry schedule, throttle, `X-Vortex-Version`

---

## Section 1 — Overview

Vortex Direct is the Direct-API contract operator wallets use to integrate Vortex games. The contract is a small set of HTTP+JSON endpoints with mutual HMAC-SHA256 authentication, decimal-string money on the wire, and an explicit retry taxonomy on every error response.

The audience is the operator-partner engineering team integrating against the contract — typically backend engineers building (a) endpoints we call (`/v2/provider.*`) on the wallet side, and (b) clients that call our endpoints (`/v2/operator.*`) to create sessions and fetch round history. The spec assumes generic web-platform fluency (HTTP, JSON, HMAC) and is language- and framework-agnostic.

**Launch-URL flow** (high-level):

```
+----------------+      1. POST /v2/operator.Launcher/Real         +-----------------+
|                | ----------------------------------------------> |                 |
|  Operator      |      { account_id, currency, game_id, ... }     |  Vortex API     |
|  Wallet        |                                                 |  (Vortex)       |
|  (partner)     | <---------------------------------------------- |                 |
|                |      2. { launch_url, session_id }              |                 |
+----------------+                                                 +-----------------+
        |                                                                    ^
        | 3. redirect player browser to launch_url                           |
        v                                                                    |
+----------------+                                                           |
|  Player        |  4. browser loads game (WebSocket + REST)                 |
|  Browser       | --------------------------------------------------------> |
+----------------+                                                           |
        ^                                                                    |
        |                                                                    |
        |                  5. POST /v2/provider.Round/Transaction (bet)      |
        |                  6. POST /v2/provider.Round/Transaction (win)      |
        |                  7. POST /v2/provider.Player/Balance (any time)    |
        |                  8. POST /v2/provider.Round/Rollback (refund)      |
        |              <-------------------------------------------------    |
+----------------+                                                           |
|  Operator      | <------------------------------------------------------- /
|  Wallet        |
+----------------+
```

Key concepts:

- **Mutual HMAC**: every request (in both directions) carries an `X-REQUEST-SIGN` header with `hex(HMAC-SHA256(rawBody, shared_secret))`. Responses are also signed. See Section 2.
- **Dual UUID**: `request_uuid` is the per-HTTP-attempt correlation id (regenerated on retry); `transaction_uuid` is the per-money-movement idempotency key (sticky across retries). See Section 5.
- **Decimal-string amounts**: wallet amounts and campaign stakes use decimal strings at the currency's wire scale, e.g. `"100.00"` (USD/EUR), `"100"` (JPY), `"1.500"` (BHD). See [Currency precision](#currency-precision-must-read--money-corruption-risk). Free Bets reports identify internal minor-unit amounts with the `_minor` suffix.
- **Retry taxonomy**: every error response carries `meta.retry_class ∈ {KNOWN_ERROR, UNKNOWN_ERROR, TIMEOUT}` driving the caller's retry decision.
- **One transaction handler** accepts exactly one of `bet` (debit) or `win` (credit) per call. A paid win links to its debit through `win.reference_transaction_uuid`. A free-round win is a standalone credit with `free_bet` on the same endpoint. See [Free-round win](#free-round-win).

### Currency precision (MUST read — money-corruption risk)

Wallet amounts (`bet.amount`, `win.amount`, `balance` and `free_bet.stake`) are decimal strings at the wire scale of `currency`. For ISO-4217 currencies, the partner MUST decode and encode using the corresponding minor-unit exponent. Use the agreed wire scale for any operator-specific denomination.

| ISO-4217 minor units | Fraction digits | Wire example | Examples (non-exhaustive) |
|---|---|---|---|
| 0 | none (`"100"`) | `"1500"` | JPY, KRW, VND, CLP, ISK, UGX, PYG, XOF, XAF, RWF, BIF, DJF, GNF, KMF, MGA*, VUV, XPF |
| 2 (default) | `"100.00"` | `"1500.00"` | USD, EUR, GBP, BRL, INR, CNY, TRY, PLN, ZAR, MXN, and the large majority of currencies |
| 3 | `"100.000"` | `"1500.000"` | BHD, IQD, JOD, KWD, OMR, TND, LYD |

\* MGA/MRU are technically base-5 minor units; treat as exponent 2 on the wire.

**Hard rules:**

1. **Use the ISO-4217 table as the source of truth**, not a hardcoded short list. A partner wallet that knows only the common 2-decimal currencies and falls back to "2" for everything will under-credit every 3-decimal player by 10× and over-/under-scale every 0-decimal player by 100×. Maintain the full ISO-4217 minor-unit map (it is small and stable — the official list rarely changes).
2. **A currency you do not have a precision for MUST be hard-rejected** with `CURRENCY_NOT_ALLOWED` (Section 4), never silently defaulted to 2. Silent default is money corruption; an explicit reject is a safe, observable failure. Vortex applies this rule symmetrically — an unknown `currency` is rejected with `CURRENCY_NOT_ALLOWED` before any amount is parsed.
3. **Round-trip identity**: `decode(encode(minorUnits, currency), currency) === minorUnits` for every currency you accept. Test this per currency before going live.
4. Vortex emits canonical amounts padded to the currency's exponent (`"100.00"` for USD, `"100"` for JPY). Partners SHOULD use the same form. The ordinary decimal parser truncates excess fractional digits toward zero. `FreeBets/CreateCampaign.total_bet` requires an exact stake from `GetBetLevels` and rejects excess nonzero fractional digits.

---

## Environments

Vortex maintains two environments:

| Environment | Purpose |
|---|---|
| **Sandbox** | End-to-end integration testing. Fully isolated from production — separate database, no real-money flows, partner can request a state reset from the Vortex integration manager. |
| **Production** | Live real-money traffic. |

Base URLs, `partner_id`, and `api_secret` are issued out-of-band by the Vortex integration manager — sandbox credentials at onboarding, production credentials at go-live sign-off. The spec deliberately does not bake URLs in; each deployment cluster receives its own.

**Recommended integration order:**

1. Implement HMAC sign/verify and reproduce the worked example in Section 2 against your own implementation before any wire traffic.
2. Implement inbound endpoints in this order: `POST /v2/provider.Player/Balance` → `POST /v2/provider.Round/Transaction` → `POST /v2/provider.Round/Rollback`.
3. Implement outbound calls to Vortex (`/v2/operator.Launcher/*`, `/v2/operator.Catalog/List`, `/v2/operator.Round/Details`).
4. Run the Vortex sandbox integration suite (provided at onboarding) end-to-end against sandbox credentials.
5. Production credential issuance and go-live sign-off.

---

## Section 2 — Authentication

Sign requests and responses with HMAC-SHA256 over the **raw body bytes**, keyed by the shared API secret. Send the hex digest in `X-REQUEST-SIGN`. Vortex signs successful responses and errors after partner authentication. See the pre-authentication exceptions below. Vortex verifies partner wallet responses and rejects missing or mismatched signatures with `INVALID_SIGNATURE` (KNOWN_ERROR).

**Request headers**

```
X-REQUEST-SIGN: <hex HMAC-SHA256(rawBody, shared_api_secret)>
X-Vortex-Version: 1.0.0
Content-Type: application/json
```

`X-Vortex-Version` is optional on inbound calls to Vortex. Omission selects the current wire version, `1.0.0`.

**Byte-preservation rule** (inline MUST):

> The HMAC is computed over the **raw bytes received on the wire**, NOT over a re-serialized form of the parsed JSON object. Frameworks that auto-parse JSON before middleware sees the body MUST be configured to retain the raw body buffer for HMAC verification. Re-serializing (e.g. `JSON.stringify(req.body)`) before verifying WILL cause signature mismatches on any request whose original encoding differs from your serializer's output (key ordering, whitespace, number formatting, unicode escapes). This is the single most common integration bug.

**Worked example** — self-verify your HMAC implementation against this concrete vector before integrating:

```
Secret (32-byte hex):
  f3a9b2c4d6e8f0a2b4c6d8e0f2a4b6c8d0e2f4a6b8c0d2e4f6a8b0c2d4e6f8a0

Raw body (163 UTF-8 bytes — note exact key order, no whitespace, no trailing newline):
  {"request_uuid":"550e8400-e29b-41d4-a716-446655440000","partner_id":"vortex-direct-001","account_id":"player-abc-123","session_id":"sess-xyz-789","currency":"EUR"}

Expected X-REQUEST-SIGN (hex HMAC-SHA256):
  d4cd1dc7dfb56f04fed2cce2d7ba2fc7db88fec57e427559c1dfcb0a56fa990b
```

Reproduce in Node.js:

```js
const crypto = require('crypto');
const secret = 'f3a9b2c4d6e8f0a2b4c6d8e0f2a4b6c8d0e2f4a6b8c0d2e4f6a8b0c2d4e6f8a0';
const body = '{"request_uuid":"550e8400-e29b-41d4-a716-446655440000","partner_id":"vortex-direct-001","account_id":"player-abc-123","session_id":"sess-xyz-789","currency":"EUR"}';
crypto.createHmac('sha256', secret).update(body).digest('hex');
// → 'd4cd1dc7dfb56f04fed2cce2d7ba2fc7db88fec57e427559c1dfcb0a56fa990b'
```

The HMAC key is the secret string as-is (UTF-8 bytes), NOT hex-decoded. Both Node's `createHmac('sha256', secret)` and the OpenSSL `openssl dgst -sha256 -hmac <secret>` CLI accept the secret as a text string and use its raw bytes; if you hex-decode the secret first you will get a different digest. Verify by reproducing the digest above before sending real traffic.

If your client produces a different digest:

1. **Check byte preservation** — see the byte-preservation MUST above; the #1 cause is `JSON.stringify(req.body)` (or any re-serialization of the parsed object) before computing the HMAC.
2. **Check the secret encoding** — pass the secret string directly to your HMAC routine. Hex-decoding it changes the result.
3. **Check the digest encoding** — output must be lowercase hex (64 chars), not base64.

**Nonce / replay protection**: Vortex deduplicates inbound `request_uuid` values within a 5-minute window. A replayed `request_uuid` within the window yields `INVALID_NONCE` (HTTP 401). Partners SHOULD implement equivalent dedup on inbound calls from us.

**Pre-authentication errors from Vortex can be unsigned.** These include HTTP 401 `INVALID_SIGNATURE` or `INVALID_NONCE` and HTTP 400 `WRONG_PARAMETERS` for a missing signature or partner ID or an unsupported wire version. Treat these as request failures. Verify the signature on successful responses and on business errors returned after authentication.

---

## Section 3 — Endpoints inventory

The contract is two-directional. Endpoints starting with `/v2/operator.*` are exposed BY Vortex and called BY the partner. Endpoints starting with `/v2/provider.*` are exposed BY the partner and called BY Vortex.

| Endpoint | Direction | Method | Purpose |
|---|---|---|---|
| `/v2/operator.Launcher/Real` | partner → Vortex | POST | Create real-money game session, return launch URL |
| `/v2/operator.Launcher/Demo` | partner → Vortex | POST | Create demo (play-money) session — test-flagged partners only |
| `/v2/operator.Catalog/List` | partner → Vortex | POST | Get available games (for partner catalog UI) |
| `/v2/operator.Round/Details` | partner → Vortex | POST | Get round outcome (player dispute resolution / regulatory bet-history) |
| `/v2/operator.FreeBets/GetBetLevels` | partner → Vortex | POST | Get available free stakes for a game and currency |
| `/v2/operator.FreeBets/CreateCampaign` | partner → Vortex | POST | Issue free rounds to selected players |
| `/v2/operator.FreeBets/GetCampaign` | partner → Vortex | POST | Read campaign and player grant status |
| `/v2/operator.FreeBets/CancelCampaign` | partner → Vortex | POST | Cancel the campaign or selected player grants |
| `/v2/operator.FreeBets/GetReport` | partner → Vortex | POST | Get a paginated campaign-grant report in JSON or CSV |
| `/v2/operator.FreeBets/GetReportRounds` | partner → Vortex | POST | Get a paginated list of rounds for one grant |
| `/v2/provider.Player/Balance` | Vortex → partner | POST | Read player balance / authenticate by `token` (primary credential; `session_id` is a technical correlation id) |
| `/v2/provider.Round/Transaction` | Vortex → partner | POST | Bet only OR win only (one per call; atomic bet+win is not supported) |
| `/v2/provider.Round/Rollback` | Vortex → partner | POST | Refund a previously processed bet |

### 3.1 Partner → Vortex (partner calls these)

#### `POST /v2/operator.Launcher/Real`
Create a real-money game session and return a launch URL the partner redirects the player browser to.

Request:
```json
{
  "request_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "partner_id": "vortex-direct-001",
  "game_id": "cricket_crash",
  "currency": "EUR",
  "token": "<operator-issued session token>",
  "account_id": "player-abc-123",
  "balance": "1500.00",
  "username": "JohnDoe",
  "locale": "en",
  "platform": "desktop",
  "exit_url": "https://operator.example/lobby",
  "deposit_url": "https://operator.example/cashier"
}
```

Required: `request_uuid`, `partner_id`, `game_id`, `currency`, `token`, `account_id`, `balance` (decimal string, in major units per ISO-4217 precision — `"1500.00"` for EUR, `"1500"` for JPY). Optional: `username`, `locale`, `platform`, `exit_url`, `deposit_url`.

Success response:
```json
{
  "session_id": "sess-xyz-789",
  "launch_url": "https://game.example/?gameId=cricket_crash&sessionId=sess-xyz-789"
}
```

Errors (per Section 4 envelope): `GAME_NOT_AVAILABLE` (400), `CURRENCY_NOT_ALLOWED` (400), `WRONG_PARAMETERS` (400), `INVALID_SIGNATURE` (401), `INVALID_NONCE` (401), `PARTNER_UNAVAILABLE` (503), `INTERNAL_ERROR` (500). **Launch performs no Vortex→partner `/Player/Balance` round-trip** (as of v1.1.0): Vortex trusts the HMAC-signed `balance` in this request and seeds it as the provisional balance, reconciling against your wallet on the first in-game `/Player/Balance`. Consequently token / account-state errors (`INVALID_TOKEN`, `EXPIRED_TOKEN`, `USER_DISABLED`, `USER_NOT_FOUND`) are **no longer surfaced at launch time** — they surface on the first in-game `/Player/Balance` or `/Round/Transaction` call (authenticated by `token`) and propagate per Section 4 there.

#### `POST /v2/operator.Launcher/Demo`
Create a demo (play-money) session — same request shape and same response shape as `Launcher/Real`. Only partners flagged as test on our side can use this endpoint; production partners hitting `/Demo` receive `WRONG_PARAMETERS`. Whether you have a test-flagged or production partner record is communicated out-of-band at onboarding.

As of v1.1.0 launch (Real and Demo) trusts the HMAC-signed `balance` in the `Launcher/*` request and does **not** call your `POST /v2/provider.Player/Balance` before returning a `launch_url` — your `/Player/Balance` need not be reachable at launch time. Vortex seeds the signed `balance` as provisional and reconciles against your wallet on the first in-game `/Player/Balance` call, which authenticates by `token`. Implement `/Player/Balance` to accept the same `token` your partner-side launcher passed to `/Launcher/Demo` (Vortex sends that `token` on the envelope — see "Session identity" below). How you tie the `token` to a session is your choice: Vortex's reference wallet binds `token`→`session_id` lazily on first contact, but a stateless `token` check is equally valid. Either way, **no session pre-registration is required**.

#### `POST /v2/operator.Catalog/List`
Returns the catalog of games available to this partner.

Request:
```json
{
  "request_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "partner_id": "vortex-direct-001"
}
```

Response:
```json
{
  "games": [
    {"game_id": "cricket_crash", "name": "Cricket Crash", "currency_codes": ["EUR", "USD"], "min_bet": "0.10", "max_bet": "500.00", "freebet_support": false}
  ]
}
```
`min_bet` / `max_bet` are decimal strings, matching wire convention everywhere else. **Limits are quoted in the game's primary currency** (the first entry in `currency_codes`); partners are responsible for converting to other currencies if displayed in a multi-currency UI.

`freebet_support` is an optional boolean for Free Bets campaign support on this partner and game. It can be `false` when the feature is disabled or the game is ineligible. Missing support information gives no eligibility guarantee. Call `GetBetLevels` for the intended currency before selecting a stake.

#### `POST /v2/operator.Round/Details`
Given `{request_uuid, partner_id, account_id, round_id}` returns round outcome with **plural transaction arrays** (a round may contain N transactions historically).

> **Scope (read carefully):** Round/Details is scoped to **partner + round**, not to a single account. A multiplayer round (e.g. `cricket_crash`) contains bets from many players of the same partner; the response returns **all bets on that round that belong to the requesting partner**, regardless of the `account_id` in the request. Other partners' bets are excluded (`WRONG_PARAMETERS` if the round contains no bet for the requesting partner). `account_id` is accepted on the request for forward compatibility and correlation; it does NOT narrow the result. If a partner needs per-account history it should filter the returned arrays client-side by joining against its own ledger.
```json
{
  "round_id": "round-12345",
  "game_id": "cricket_crash",
  "status": "FINISHED",
  "bet_transactions":  [{"transaction_uuid": "...", "amount": "100.00", "type": "bet", "created_at": "..."}],
  "win_transactions":  [{"transaction_uuid": "...", "reference_transaction_uuid": "...", "amount": "250.00", "type": "win", "created_at": "..."}],
  "crash_point": 2.50,
  "duration_ms": 8721,
  "started_at": "...",
  "finished_at": "..."
}
```
Plural naming makes the distinction explicit vs the singular `bet`/`win` on `/Round/Transaction` (which represents a SINGLE call).

`status` is one of:

| Value | Meaning |
|---|---|
| `STARTED` | Round created, betting not yet open. |
| `BETS_OPEN` | Round accepts new bets. |
| `BETS_CLOSED` | Bets closed; round is computing/playing out. |
| `RESULT` | Result resolved; payouts being applied. |
| `FINISHED` | Round fully closed; all transactions settled. `finished_at` is populated. |

For not-yet-finished rounds the `duration_ms` field is computed against the current time and `finished_at` is omitted. For non-crash games `crash_point` is omitted. If the round exists but has zero bets yet, both transaction arrays are returned empty — not an error.

For a free round, `bet_transactions` has no debit entry. After a positive free win settles, the corresponding entry in `win_transactions` includes [`free_bet`](#freebetreference) and omits `reference_transaction_uuid`. A zero-win free round or a pending free credit has no completed win entry. Use the wallet's callback `round_id` to look up its outcome.

#### Free Bets campaign API

Vortex exposes these methods to Native v2 partners who issue and manage their own campaigns. For grants issued through Vortex Backoffice or CSV, the partner wallet implements the [free-round win](#free-round-win) contract. The operator does not need to call these campaign methods for that flow.

Every request includes `partner_id` (nonempty string, up to 64 characters) and a fresh `request_uuid` (nonempty string, up to 128 characters). Use the existing Section 2 HMAC signing and response verification. The examples below add fields to this common request envelope. Successful calls return HTTP 200.

Campaign methods are available for sandbox testing during this rollout. Confirm production availability and operator activation with Vortex before use. Use games and currencies allowed for that operator. The current campaign path covers eligible Pushers. Dragon Pusher campaigns require a test partner or the game in Test Mode. Wallet support is required before activation.

##### `POST /v2/operator.FreeBets/GetBetLevels`

Request fields are `game_id` and `currency`, both strings. The response echoes both and returns `bet_levels` as decimal strings at the wire currency scale.

```json
{
  "game_id": "candy_pusher",
  "currency": "EUR",
  "bet_levels": ["0.50", "1.00"]
}
```

##### `POST /v2/operator.FreeBets/CreateCampaign`

Example request using illustrative UTC dates and a three-round grant.

```json
{
  "request_uuid": "26b110d9-6bf8-4f20-a367-d3ee3a12cfca",
  "partner_id": "vortex-direct-001",
  "bonus_code": "welcome-3-202701",
  "name": "Three free drops",
  "rounds": 3,
  "start_date": "2027-01-12T10:00:00Z",
  "end_date": "2027-01-19T10:00:00Z",
  "validity_days": 2,
  "games": [
    {"game_id": "candy_pusher", "currency": "EUR", "total_bet": "0.50"},
    {"game_id": "zeus_pusher", "currency": "EUR", "total_bet": "0.50"}
  ],
  "players": [
    {"external_player_id": "player-abc-123", "currency": "EUR"},
    {"external_player_id": "player-def-456", "currency": "USD"}
  ]
}
```

| Field | Rule |
|---|---|
| `bonus_code`, `name` | Required nonempty strings, up to 255 characters each. `bonus_code` identifies the campaign within the operator. |
| `rounds` | Required positive integer. Each accepted player and currency shares this count across the campaign's eligible games in that currency. |
| `start_date`, `end_date` | Required UTC timestamps ending in `Z`. The start must be in the future and the end must follow it. Maximum campaign duration is configured per operator and defaults to 30 days. |
| `validity_days` | Optional integer from 1 to 30. The player must accept before the campaign ends. If provided, play expires this many days after acceptance and can extend beyond `end_date`. If omitted, play expires at `end_date`. |
| `games` | Required array of 1 to 250 unique game and currency pairs. Set each `total_bet` to a decimal-string stake from `GetBetLevels` for that pair. Excess nonzero fractional digits for the currency are rejected. |
| `players` | Required array of 1 to 1,000 entries with `external_player_id` and `currency`. The external ID is the player's `account_id` in the operator wallet. A player currency needs a matching game entry. |

The response returns `bonus_code`, `accepted` and `rejected`. Accepted entries contain `external_player_id` and `currency`. Rejected entries add `reason`. Process both arrays even on HTTP 200. To retry creation, keep the original `bonus_code` and send a new signed `request_uuid`. An existing code returns the existing campaign result and keeps the original terms.

```json
{
  "bonus_code": "welcome-3-202701",
  "accepted": [{"external_player_id": "player-abc-123", "currency": "EUR"}],
  "rejected": [{"external_player_id": "player-def-456", "currency": "USD", "reason": "CURRENCY_NOT_INCLUDED"}]
}
```

##### `POST /v2/operator.FreeBets/GetCampaign`

Send `bonus_code`. The response includes `bonus_code`, `name`, `status`, `starts_at`, `ends_at`, `validity_days` and `players`. `validity_days` is null if it was omitted during creation. Campaign status is `scheduled`, `active`, `ended` or `cancelled`. A campaign can stay `active` after `ends_at` while an active player grant remains.

Each player entry includes `external_player_id`, `currency`, `status`, `rounds_awarded`, `rounds_played` and `expires_at`. An issued grant is reported as `pending`. `expires_at` can be null before acceptance.

##### `POST /v2/operator.FreeBets/CancelCampaign`

Send `bonus_code` and optionally `players` with 1 to 1,000 `external_player_id` and `currency` pairs. Omit `players` to cancel the campaign and its remaining pending or active grants. Include it to cancel only the specified grants. Cancellation prevents new free rounds on those grants. Previously accepted rounds can still settle.

The response includes `bonus_code`, `cancelled_at` and `cancelled`. `cancelled_at` is the full campaign's cancellation time and can be null after selective cancellation. `cancelled` lists cancelled player and currency pairs for the campaign, including earlier cancellations.

##### `POST /v2/operator.FreeBets/GetReport`

Send ISO-8601 `from` and `to` timestamps covering up to three calendar months. This filters campaign creation time from `from` inclusive to `to` exclusive. Optional filters are `bonus_code`, `external_player_id`, `game_id`, `status` and `before_id`. Use `status: "pending"` for an issued grant. `format` defaults to `json`.

JSON returns `{items, next_before_id}` with up to 100 grants per page. Each item contains `grant_id`, `bonus_code`, `external_player_id`, `currency`, `status`, `rounds_awarded`, `rounds_played`, `bets` (pairs of `game_id` and `stake_minor`), `win_minor`, `first_played_at` and `valid_until`. `win_minor` is the amount settled so far. `first_played_at` is null before the first round. `format: "csv"` returns a signed JSON object `{csv, next_before_id}` with the CSV in a string. Use the JSON result to obtain `grant_id` for the round report.

##### `POST /v2/operator.FreeBets/GetReportRounds`

Send the numeric `grant_id` from `GetReport` and an optional `before_id`. The response is `{rounds, next_before_id}` with up to 100 rounds per page. Each round includes `round_id`, `ordinal`, `game_id`, `stake_minor`, `win_minor` and `status`. The report can include a zero result or an unsettled round. A calculated round amount alone does not confirm a wallet credit.

Both reports return monetary amounts as strings in internal minor units. Use the currency on the grant and its configured accounting precision when displaying them. In wallet callbacks and bet levels, amounts are decimal strings in wire units. Continue paging with the same method and filters, putting its `next_before_id` in the next request's `before_id`. A null cursor ends the list.

The round report returns the internal `round_id`. For reconciliation, match `grant_id` and `ordinal` to `free_bet.grantId` and `free_bet.roundIndex` on the wallet callback.

### 3.2 Vortex → partner (partner implements these)

These are the endpoints the partner MUST implement on their wallet.

#### `POST /v2/provider.Player/Balance`
Read-only balance check **and authentication by `token`**. Retry semantics follow the standard `retry_class` taxonomy described in Section 6.

> **Session identity (read carefully — changed in v1.1.0):** The `BalanceEnvelope` (and `TransactionEnvelope` / `RollbackEnvelope`) now carries `token` **as the authentication source of truth**, alongside `account_id` + `session_id`. The partner SHOULD authenticate the `token` (the same operator-issued credential passed to `operator.Launcher/*`) and MAY bind `token`→`session_id` lazily on first contact — **no session pre-registration is required**. `session_id` is retained as a **technical correlation id** for every `/v2/provider.*` call. The previous directive ("there is no token field; validate the session, not the token") is **reversed**: `token` is now present and is the credential you SHOULD validate. The change is **backward-compatible** — `session_id` is still sent on every call, so a partner that continues to validate by `session_id` keeps working; new integrations SHOULD prefer validating `token`. On a token/account problem reject with the appropriate code (`INVALID_TOKEN` / `EXPIRED_TOKEN` / `SESSION_NOT_FOUND` / `USER_DISABLED` / `USER_NOT_FOUND`, see Section 4).

Request envelope: `BalanceEnvelope` (see Section 5).
```json
{
  "request_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "partner_id":  "vortex-direct-001",
  "account_id":  "player-abc-123",
  "session_id":  "sess-xyz-789",
  "token":       "<operator-issued session token>",
  "currency":    "EUR"
}
```
Response: `BalanceResponse` — `{"balance": "1500.00"}`.

#### `POST /v2/provider.Round/Transaction`

A single endpoint accepts exactly one of `bet` or `win` per call. Sending both is rejected with `WRONG_PARAMETERS`. A free-round win uses the common envelope with the additional root `free_bet` object.

Common fields (sent on every call). Add the relevant transaction object below. Use `finished: false` for a debit and `finished: true` for a credit.
```json
{
  "request_uuid": "<uuid>",
  "partner_id":   "vortex-direct-001",
  "account_id":   "player-abc-123",
  "session_id":   "sess-xyz-789",
  "token":        "<operator-issued session token>",
  "currency":     "EUR",
  "game_id":      "cricket_crash",
  "round_id":     "round-12345",
  "finished":     false
}
```

> **Why `token`, `account_id` AND `session_id` (and `currency`) on every call?** `token` is the **primary auth credential** (as of v1.1.0) — the partner authenticates it and binds it to `session_id` on first contact; `session_id` is the technical correlation id for the active session; `account_id` is the player on the partner side; `currency` is the active account currency. They are sent together so the partner can authenticate the `token` AND cross-check that the `session_id`/`account_id`/`currency` match its records — defense-in-depth against a stolen/replayed session being misused on the wrong account, or a money-movement arriving in the wrong currency. The partner SHOULD reject a request whose `token` is invalid (`INVALID_TOKEN` / `EXPIRED_TOKEN`) or whose `(session_id, account_id, currency)` triple does not match its records (`SESSION_NOT_FOUND` / `USER_NOT_FOUND` / `CURRENCY_NOT_ALLOWED` as appropriate).

**Bet fragment** (round start, `finished: false`):
```json
{
  "bet": {"transaction_uuid": "bet-tx-uuid-001", "amount": "100.00"}
}
```

**Paid win fragment** (round close, `finished: true`):
```json
{
  "win": {
    "transaction_uuid": "win-tx-uuid-002",
    "reference_transaction_uuid": "bet-tx-uuid-001",
    "amount": "250.00"
  }
}
```

For a paid win, `reference_transaction_uuid` MUST equal the `bet.transaction_uuid` of the originating debit. The partner SHOULD reject a paid `win` whose reference does not match a previously accepted bet on the same `(account_id, round_id)`.

##### Free-round win

The signed `POST /v2/provider.Round/Transaction` credits a positive free win for an enabled Native v2 operator. The request has `finished: true`, `win` and root `free_bet`. Both `bet` and `win.reference_transaction_uuid` are omitted.

```json
{
  "request_uuid": "195ed98c-ee32-4bd6-bbec-f2d42f9a8d77",
  "partner_id": "vortex-direct-001",
  "account_id": "player-abc-123",
  "session_id": "sess-xyz-789",
  "token": "<operator-issued session token>",
  "currency": "EUR",
  "game_id": "candy_pusher",
  "round_id": "b12345",
  "finished": true,
  "win": {"transaction_uuid": "free-win-uuid-002", "amount": "0.30"},
  "free_bet": {
    "grantId": 12,
    "roundIndex": 3,
    "stake": "0.50",
    "bonus_code": "welcome-3-202701",
    "external_player_id": "player-abc-123"
  }
}
```

`free_bet.stake` is the positive stake used to calculate the outcome. It uses the same currency scale as `win.amount` and is never debited. `bonus_code` and `external_player_id` are present for campaign wins. Accept them as optional fields so earlier free grants remain compatible. A Backoffice grant can carry a Vortex-generated `bonus_code`. See [FreeBetReference](#freebetreference).

Vortex submits a credit for each positive settled round. A zero-win round produces no wallet transaction. Free rounds have no wallet debit or rollback. A grant expiry or cancellation leaves previously accepted winnings payable.

Authenticate the request as usual and credit the stated wallet and currency. A free win settles its own wallet round. Treat `round_id` as an opaque string that can use the `b<id>` form. Return the normal signed `TransactionResponse` with `balance` and the `win` entry containing the wallet ledger `id` and echoed `transaction_uuid`.

Use `win.transaction_uuid` for durable idempotency. A replay must match the wallet, currency, game, wallet round, amount and the original `grantId`, `roundIndex` and `stake`. Return the original success for a matching replay. Reject changed financial fields or a paid/free collision. Each HTTP attempt has a fresh `request_uuid`. A retry can carry a refreshed `token` and `session_id`.

For an accepted held round with a calculated win and an expired wallet session, Vortex can keep the credit pending and send the same signed Win flow after the player launches that game with a fresh session. The wallet's session authentication still applies.

Accept `free_bet` only on a positive standalone Win. A paid Win requires its original debit reference.

**Transaction response.** Return the standard `TransactionResponse` with the entry for the processed transaction. See Section 5.

Retry policy:
- `{bet}` — **single attempt, no retry** (we never double-debit).
- `{win}` — long-tail retry (`1m → 3m → 5m → 1h → 6h → 12h`, ~24 h) when `retry_class != KNOWN_ERROR`.

#### `POST /v2/provider.Round/Rollback`
Refund of a previously processed bet. Separate endpoint to make the operational intent obvious. Long-tail retry schedule.

```json
{
  "request_uuid": "...",
  "partner_id": "vortex-direct-001",
  "account_id": "player-abc-123",
  "session_id": "sess-xyz-789",
  "token": "<operator-issued session token>",
  "currency": "EUR",
  "game_id": "cricket_crash",
  "round_id": "round-12345",
  "transaction_uuid": "rollback-uuid-001",
  "reference_transaction_uuid": "bet-tx-uuid-001"
}
```
Rolling back a `bet` also rolls back any `win` that referenced it (cascade is the partner's responsibility — we only target the bet).

---

## Section 4 — Error catalog

Every error response (HTTP 4xx or 5xx) follows the shape:

```json
{
  "code": "invalid_argument",
  "msg": "Player has not enough funds",
  "meta": {
    "api_code": "INSUFFICIENT_FUNDS",
    "retry_class": "KNOWN_ERROR",
    "balance": "50.00"
  }
}
```

- `code` is the top-level wire class: `"invalid_argument"` for business errors (HTTP 4xx) or `"internal"` for transport/server errors (HTTP 5xx).
- `meta.api_code` is a closed string enum (the full set is enumerated in the catalog below). Partners MUST treat any unknown `api_code` value as `INTERNAL_ERROR` for forward-compat.
- `meta.retry_class` drives the caller's retry decision: `KNOWN_ERROR` → abort, no retry; `UNKNOWN_ERROR` → retry per schedule; `TIMEOUT` → retry per schedule (see Section 6 for the per-endpoint timing rules).
- `meta.balance` is optional decimal string — partner SHOULD include for `INSUFFICIENT_FUNDS` so we can show accurate value to player.

### Full catalog

| api_code | http_status | retry_class | suspend_player | When to use |
|---|---|---|---|---|
| `INVALID_TOKEN` | 401 | KNOWN_ERROR | true | `token` is malformed, unknown, or tampered. Primary auth-failure code as of v1.1.0 (token is the auth credential on Balance/Transaction/Rollback). |
| `EXPIRED_TOKEN` | 401 | KNOWN_ERROR | true | `token` has expired; player must re-authenticate. |
| `SESSION_NOT_FOUND` | 404 | KNOWN_ERROR | true | `session_id` is not recognized (revoked, never existed). Note: operators receive `session_id` in the `Launcher/*` response, so a normal first in-game call is never an unknown session. As of v1.1.0 the partner MAY also bind `token`→`session_id` lazily, so a not-yet-seen `session_id` is not by itself an error when the `token` authenticates — return this code only when the `token` is valid but the `session_id` is genuinely revoked/wrong (it carries `suspend_player: true`, forcing a re-launch). |
| `USER_DISABLED` | 403 | KNOWN_ERROR | true | Player account is disabled by partner (self-exclusion, fraud hold). |
| `USER_NOT_FOUND` | 404 | KNOWN_ERROR | true | `account_id` does not exist on partner side. |
| `INSUFFICIENT_FUNDS` | 402 | KNOWN_ERROR | false | Player balance below requested bet amount. Include `meta.balance`. |
| `BET_EXCEEDED_LIMIT` | 400 | KNOWN_ERROR | false | Bet amount exceeds per-bet limit configured for this player. |
| `LOSS_EXCEEDED_LIMIT` | 400 | KNOWN_ERROR | false | Cumulative losses exceed responsible-gaming limit. |
| `PARTNER_LIMIT_REACHED` | 400 | KNOWN_ERROR | false | Partner-level aggregate cap reached (e.g. daily payout ceiling). |
| `GAME_NOT_AVAILABLE` | 400 | KNOWN_ERROR | false | Game is unknown, deactivated, in maintenance, or suspended. |
| `GAME_NOT_AVAILABLE_IN_COUNTRY` | 400 | KNOWN_ERROR | false | Geo-restriction: player's country is not in the game's allowed list. |
| `CURRENCY_NOT_ALLOWED` | 400 | KNOWN_ERROR | false | `currency` is not supported by this game/partner combination. |
| `ROUND_ALREADY_CLOSED` | 409 | KNOWN_ERROR | false | Operating on a round whose state forbids the requested transition. |
| `TRANSACTION_NOT_FOUND` | 404 | KNOWN_ERROR | false | `reference_transaction_uuid` on a rollback or paid win points to no known bet. |
| `DUPLICATE_TRANSACTION` | 409 | KNOWN_ERROR | false | A retried `transaction_uuid` whose original result the partner cannot replay. **Terminal on the Vortex side** — a 409 on a legitimate retry strands the player payout (Vortex cannot auto-recover). Partners MUST instead return the original success (HTTP 200 echo) — see "Idempotent replay" below. |
| `TRANSACTION_ALREADY_REFUNDED` | 409 | KNOWN_ERROR | false | Returned by the partner on `/Round/Rollback` for a `reference_transaction_uuid` that has already been rolled back. Vortex treats this as a successful idempotent replay (no-op) — see "Considered-successful on idempotent replay" below. |
| `INVALID_SIGNATURE` | 401 | KNOWN_ERROR | false | `X-REQUEST-SIGN` did not match HMAC of raw body. |
| `INVALID_NONCE` | 401 | KNOWN_ERROR | false | `request_uuid` was seen in the last 5 minutes (replay). |
| `WRONG_PARAMETERS` | 400 | KNOWN_ERROR | false | Schema validation failure, missing required field, unknown enum value, or version mismatch. |
| `PARTNER_UNAVAILABLE` | 503 | UNKNOWN_ERROR | false | Partner side is unhealthy / downstream wallet failure. Triggers retry per the Section 6 schedule; sustained failures cause Vortex to back off until your endpoint recovers. |
| `INTERNAL_ERROR` | 500 | UNKNOWN_ERROR | false | Opaque server-side failure on either side. Retry per schedule. |
| `REQUEST_TIMED_OUT` | 504 | TIMEOUT | false | Request did not complete within the call budget. Retry per TIMEOUT schedule. |

**Note on suspend_player**: when Vortex receives an error with `suspend_player: true` (the 5 player/session codes), the player's session is invalidated; the partner must issue a new launch URL before that player can play again.

**Note on launch-time errors (changed in v1.1.0)**: launch no longer performs a Vortex→partner `/Player/Balance` round-trip, so the player/session/account codes above (`INVALID_TOKEN`, `EXPIRED_TOKEN`, `SESSION_NOT_FOUND`, `USER_DISABLED`, `USER_NOT_FOUND`) and balance-rejection conditions are **no longer surfaced at `operator.Launcher/*` launch time**. They surface on the first in-game `/Player/Balance` or `/Round/Transaction` call (authenticated by `token`). `Launcher/*` (Real and Demo) itself only emits the launch-validation codes enumerated on `operator.Launcher/Real` in Section 3.1 (`GAME_NOT_AVAILABLE`, `CURRENCY_NOT_ALLOWED`, `WRONG_PARAMETERS`, `INVALID_SIGNATURE`, `INVALID_NONCE`, `PARTNER_UNAVAILABLE`, `INTERNAL_ERROR`).

### Idempotent replay on duplicate `transaction_uuid`

When the partner receives a `/Round/Transaction` or `/Round/Rollback` request whose `transaction_uuid` was already processed in the dedup window (≥ 25h retention), the partner **MUST return the original success response** — `HTTP 200` with the same `TransactionResponse` body it returned the first time (same `balance`, same `bet.id` / `win.id` ledger identifiers).

This is the standard idempotency contract: same `transaction_uuid` → same response, regardless of network retries.

> **Do NOT respond with `DUPLICATE_TRANSACTION` (HTTP 409) for a retried `transaction_uuid`.** The wire-level error envelope (`ErrorResponse`) does not carry ledger identifiers, so a 409 cannot convey the original result. Vortex treats `DUPLICATE_TRANSACTION` as **terminal**: a 409 on a legitimate retry strands a real player payout — Vortex cannot auto-recover it. This is why the dedup record MUST retain the **original response body** (see "Idempotency window" → durability requirement), not merely an "already-seen" flag.

### Considered-successful on idempotent replay

A small number of error codes are treated by Vortex as a successful no-op when they arrive on the retry path of a money-moving call. This avoids stranding a transaction whose underlying state change has already happened on the partner side.

| Endpoint | Code | Vortex behavior on this code |
|---|---|---|
| `POST /v2/provider.Round/Rollback` | `TRANSACTION_ALREADY_REFUNDED` (409) | Treated as success — the referenced bet was already refunded, no further action needed. Vortex does NOT alert ops or stage manual intervention; the long-tail rollback retry loop exits cleanly. |

Partners SHOULD return this code on `/Round/Rollback` when the `reference_transaction_uuid` points to a bet that is already in a refunded state in the partner ledger. Do NOT return it on `/Round/Transaction` — for retried bets/wins follow the standard idempotent-replay contract (HTTP 200 echo of the original response).

**Performance hint — include `meta.balance` in the error envelope.** When the partner returns `TRANSACTION_ALREADY_REFUNDED`, it SHOULD include the player's current balance (decimal-string, currency-scaled per Section 1 → "Currency precision") in `error.meta.balance`. The response body is HMAC-verified before parsing, so the value is trusted: Vortex consumes it directly and skips the otherwise-required follow-up `/Player/Balance` call. This shortens rollback round-trip latency. If `meta.balance` is absent Vortex falls back to an explicit `/Player/Balance` read — correct but slower.

---

## Section 5 — Envelope schema (DTO sketch)

Field types use the convention `field: type [required|optional] // description`. Decimal regex: `^[0-9]+(\.[0-9]+)?$` (no exponent, no thousands separator, no leading sign). The regex only constrains *syntax* — the **fraction length is governed by the currency's ISO-4217 exponent**, see Section 1 → "Currency precision". The regex passing does NOT mean the scale is correct.

> **`request_uuid` validation.** Vortex emits a strict RFC 4122 UUID for outbound `provider.*` calls. Inbound `operator.*` endpoints, including `FreeBets/*`, accept an opaque string of up to 128 characters. Partners SHOULD emit RFC 4122 UUIDs for HTTP correlation.

> **`transaction_uuid` / `reference_transaction_uuid`.** These are opaque strings, not enforced UUIDs. Any partner-stable identifier scheme works (e.g. `"bet-tx-uuid-001"` or a database row id). Stickiness across retries is the invariant — see Section 4 → "Idempotent replay on duplicate `transaction_uuid`".

### `TransactionEnvelope` (request body for `POST /v2/provider.Round/Transaction`)

```
TransactionEnvelope:
  request_uuid:   uuid     [required] // HTTP correlation; regenerated per attempt
  partner_id:     string   [required] // partner identifier
  account_id:     string   [required] // player on partner side
  session_id:     string   [required] // technical session correlation id
  token:          string   [required] // auth credential (source of truth as of v1.1.0); always sent by Vortex and non-empty for every real-money operation; partner authenticates it and binds token→session_id
  currency:       string   [required] // ISO-4217 3-letter code (e.g. "EUR", "USD", "JPY", "BHD")
  game_id:        string   [required] // game identifier (e.g. "cricket_crash")
  round_id:       string   [required] // round identifier on Vortex side
  finished:       boolean  [required] // true when this call closes the round
  bet:            BetTransaction  [optional] // present for {bet} only
  win:            WinTransaction  [optional] // present for {win} only
  free_bet:       FreeBetReference [optional] // present on positive free-round wins
  // class-level invariant: EXACTLY ONE of (bet, win) MUST be present (XOR — never both, never neither)
```

### `BetTransaction`

```
BetTransaction:
  transaction_uuid: string  [required] // idempotency key (sticky across retries)
  amount:           string  [required, matches decimal regex] // e.g. "100.00"
```

### `WinTransaction`

```
WinTransaction:
  transaction_uuid:           string  [required] // idempotency key for the win
  reference_transaction_uuid: string  [required for a paid win, absent for a free win]
  amount:                     string  [required, matches decimal regex]
```

### `FreeBetReference`

```
FreeBetReference:
  grantId:            integer [required, 1–2147483647] // Vortex grant ID
  roundIndex:         integer [required, 1–2147483647] // one-based round index within the grant
  stake:              string  [required, positive decimal] // free stake in the wallet's currency scale
  bonus_code:         string  [optional, up to 255 characters] // campaign identifier
  external_player_id: string  [optional, up to 255 characters] // player ID on the operator side
```

### `RollbackEnvelope` (request body for `POST /v2/provider.Round/Rollback`)

```
RollbackEnvelope:
  request_uuid:               uuid    [required]
  partner_id:                 string  [required]
  account_id:                 string  [required]
  session_id:                 string  [required] // technical session correlation id
  token:                      string  [required] // auth credential (source of truth as of v1.1.0); always sent by Vortex, non-empty for every real-money operation
  currency:                   string  [required] // ISO-4217 3-letter code
  game_id:                    string  [required]
  round_id:                   string  [required]
  transaction_uuid:           string  [required] // idempotency key for the rollback itself
  reference_transaction_uuid: string  [required] // bet being rolled back
```

### `BalanceEnvelope` (request body for `POST /v2/provider.Player/Balance`)

```
BalanceEnvelope:
  request_uuid: uuid    [required]
  partner_id:   string  [required]
  account_id:   string  [required]
  session_id:   string  [required] // technical session correlation id
  token:        string  [required] // auth credential (source of truth as of v1.1.0); always sent by Vortex, non-empty for every real-money operation
  currency:     string  [required] // ISO-4217 3-letter code
```

### `TransactionResponse` (success response for `/Round/Transaction` and `/Round/Rollback`)

```
TransactionResponse:
  balance: string                    [required, matches decimal regex] // post-tx balance
  bet:     TransactionResponseEntry  [optional] // returned when request carried `bet`
  win:     TransactionResponseEntry  [optional] // returned when request carried `win`

TransactionResponseEntry:
  id:               string [required] // partner-side wallet ledger id
  transaction_uuid: string [required] // echo of request transaction_uuid
```

### `BalanceResponse` (success response for `/Player/Balance`)

```
BalanceResponse:
  balance: string [required, matches decimal regex]
```

### `ErrorResponse` (4xx/5xx — shared by all endpoints)

```
ErrorResponse:
  code: string [required, enum: "invalid_argument" | "internal"]
  msg:  string [required] // human-readable, for logs only (do NOT show to player)
  meta: ErrorResponseMeta [required]

ErrorResponseMeta:
  api_code:    string [required] // closed enum — see catalog in Section 4
  retry_class: string [required, enum: "KNOWN_ERROR" | "UNKNOWN_ERROR" | "TIMEOUT"]
  balance:     string [optional, matches decimal regex] // SHOULD include for INSUFFICIENT_FUNDS
```

---

## Section 6 — SLA & versioning

### Timeouts

| Direction | Endpoint | Timeout |
|---|---|---|
| Vortex → partner | all `/v2/provider.*` | 5 s |
| Partner → Vortex | all `/v2/operator.*` | 5 s |

Partners should treat 5 s as the hard upper bound — slower responses are abandoned and re-driven per the retry schedule below.

### Retry schedule

Driven by `meta.retry_class` in the error envelope (Section 4).

| Class | Behavior |
|---|---|
| `KNOWN_ERROR` | Abort. The error is final (insufficient funds, wrong params, already-finished round, etc.). |
| `UNKNOWN_ERROR` | Retry per the long-tail schedule: `1m → 3m → 5m → 1h → 6h → 12h` (≈ 24 h total budget). After the budget Vortex stops auto-retrying and the money movement is flagged Vortex-side for reconciliation. |
| `TIMEOUT` | On `/Player/Balance` (read-only, low-latency): first three retries are sent without delay so a momentarily-slow partner can recover; subsequent attempts fall back to the long-tail schedule. On `/Round/Transaction` (win) and `/Round/Rollback` (money-moving): the full long-tail schedule applies from attempt 1 — sub-minute settlement on transient timeouts is not guaranteed. |

Single-attempt rule: any envelope that contains a `bet` field is sent **once** — we never double-debit. Only `{win}` envelopes and rollback envelopes are eligible for retries.

### Throttle

Vortex applies a rate limit of **≈50 requests/s short window (1 s bucket)** to inbound `/v2/operator.*`, keyed by **source IP** (not per `partner_id`). A partner calling from a single egress IP shares the bucket across all its traffic; partners behind multiple egress IPs effectively get higher throughput per IP. Bursts above the limit yield HTTP 429 with `meta.api_code = INTERNAL_ERROR` and `retry_class = UNKNOWN_ERROR`. Back off per the `UNKNOWN_ERROR` schedule (see "Retry schedule" above).

### Idempotency window

Partners MUST retain the `transaction_uuid` dedup record and original response for **at least 25 hours** for the standard retry window. A free win can be retried after a later player launch with the same `win.transaction_uuid`. Keep posted free-win identifiers and their original responses in durable storage beyond the standard retry window so a delayed replay cannot credit the wallet twice.

**Durability requirement (critical — read carefully):**

The dedup record MUST be **durable for the full 25 h window**, not stored only in an in-memory or volatile cache (e.g. an in-memory store with no persistence, or one that may evict entries under memory pressure). The window is wall-clock, not best-effort:

- Vortex's win/rollback retry schedule spans **up to ~24 h** (`1m → 3m → 5m → 1h → 6h → 12h`). A money-movement that fails transiently can legitimately be retried with the **same** `transaction_uuid` many hours after the first attempt.
- Vortex-side reconciliation may re-drive the same `transaction_uuid` near the **upper edge** of the 25 h window.

If the dedup record is lost before 25 h elapses (cache flushed, instance restarted without persistence, key evicted), the partner will treat a legitimate retry as a **brand-new** money movement and **double-credit / double-debit the player**. This is the single highest-severity contract violation in the protocol — there is no Vortex-side guard that can detect a partner that silently forgot a `transaction_uuid`.

Recommended implementation: persist the dedup record (request `transaction_uuid` → response body) in the same durable store as the wallet ledger (the DB row that recorded the money movement is itself a sufficient idempotency key — look it up by `transaction_uuid` before applying). A separate volatile cache MAY front it for latency but MUST NOT be the system of record.

### `X-Vortex-Version` header

The current **wire** version is `1.0.0` in `X-Vortex-Version`. The v1.1.0 token update and the v1.2.0 Free Bets additions use the same wire header. The version at the top of the specification is the document revision.

Semantic rules (SemVer-aligned):

- Header is OPTIONAL on inbound (missing → assume `1.0.0`).
- If a value IS present, it MUST be in the supported set; an unsupported version yields `WRONG_PARAMETERS`.
- **PATCH** (e.g. `1.0.0` → `1.0.1`): clarifications, documentation fixes, no wire-level change — partners require no action.
- **MINOR** (e.g. `1.0.x` → `1.1.0`): backwards-compatible additions (new optional fields, new error codes added to the closed set, new endpoints) — partners are notified out-of-band, but existing integrations continue to work unchanged.
- **MAJOR** (e.g. `1.x.x` → `2.0.0`): breaking changes (field removed or semantically changed, endpoint URL changed, error code semantics changed). Partners receive a minimum 6-month deprecation notice; Vortex runs both versions in parallel during the migration window.

Repeated header (HTTP/2 field repetition, misconfigured proxy) is rejected with `WRONG_PARAMETERS` rather than silently bypassed — defense in depth against version-pinning attacks.

### TLS

All endpoints in both directions MUST be served over TLS 1.2 or newer. Plaintext HTTP is rejected at the load-balancer layer.

---

## Support

- **Integration & technical questions** during onboarding and live operation — your dedicated Vortex integration manager. Contact details are issued in the welcome packet at the start of onboarding.
- **Production incidents** — the 24/7 partner-support channel established at go-live sign-off.
- **Spec corrections / clarifications** — file a request via your integration manager; substantive corrections land in the next patch release (see Versioning above).

## License

This specification is provided to existing and prospective Vortex partners for the sole purpose of implementing the Vortex Direct API integration. Redistribution, public republication, or use outside of an active or prospective partnership requires prior written consent from Vortex Games.

Vortex® and the Vortex Games logo are trademarks of Vortex Games. All other trademarks are the property of their respective owners.

---

*Vortex Direct API Specification — © Vortex Games. All rights reserved.*
