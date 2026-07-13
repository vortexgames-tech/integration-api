# Vortex Direct API — Changelog

Version history for the Vortex Direct API public specification.

This changelog covers wire-visible changes only — endpoint shapes, field names, error codes, retry policy, authentication, and other contract-level behavior. Documentation-only edits (typo fixes, clarifying prose, new examples) are bundled into PATCH releases without individual entries.

The spec follows [Semantic Versioning](https://semver.org/):

- **PATCH** (`1.0.0` → `1.0.1`) — clarifications, no wire change. Partners require no action.
- **MINOR** (`1.0.x` → `1.1.0`) — backwards-compatible additions (new optional fields, new error codes added to the closed set, new endpoints). Partners are notified out-of-band; existing integrations continue unchanged.
- **MAJOR** (`1.x.x` → `2.0.0`) — breaking changes. Minimum 6-month deprecation notice; Vortex runs both versions in parallel during the migration window.

---

## v1.2.0 — 2026-07-13

Backwards-compatible MINOR release: denominated crypto currencies.

### Currency

- **Denominated crypto currency codes** (`uBTC`, `mBTC`, `mETH`, …) are now supported as per-integration configuration — see Section 1 → "Denominated crypto currencies". Activation is by allowlist; integrations without a configured denomination are unaffected. Canonical wire casing is ASCII (`uBTC` — lowercase metric prefix `u`/`m`, NOT the µ sign).
- **Currency precision section extended with crypto rows**: base coins at 8 fraction digits (BTC, ETH, LTC, BCH, DOGE, SOL — aggregator wire precision, not chain-native), XLM 7, XRP/ADA/TRX/USDT/USDC 6. Field-schema `currency` comments updated accordingly (no longer ISO-4217-only).
- **Currency cross-check clarified** (Section 5 note): with a configured denomination, money-op traffic always carries the denomination — the partner's `(session_id, account_id, currency)` cross-check MUST accept the configured denomination of the launch currency's base.

### Idempotency

- **Dedup keying made explicit**: idempotent-replay dedup MUST be keyed on `transaction_uuid` alone, never on a composite with body fields (a legitimate retry may carry a value-identical but differently-denominated amount representation after a re-configuration).

---

## v1.1.0 — 2026-06-07

Backwards-compatible MINOR release: `token`-based authentication and unified launch.

### Authentication / envelopes

- **Additive `token` field on `BalanceEnvelope`, `TransactionEnvelope`, and `RollbackEnvelope`.** `token` is now the **authentication source of truth** for in-game money/balance ops — the partner authenticates it and MAY bind `token`→`session_id` lazily on first contact, so **no session pre-registration is required**. `session_id` is retained as a technical correlation id and is still sent on every call, so existing integrations that validate by `session_id` continue to work unchanged; new integrations SHOULD prefer validating `token`. This **reverses** the prior v1.0.0 directive ("there is no token field; validate the session, not the token").

### Launch

- **Launch-time balance verification removed.** `operator.Launcher/Real` and `operator.Launcher/Demo` no longer trigger a Vortex→partner `/Player/Balance` round-trip. Vortex trusts the HMAC-signed `balance` in the launch request, seeds it as the provisional balance, and reconciles against the partner wallet on the first in-game `/Player/Balance` call. The partner's `/Player/Balance` need not be reachable at launch time. Player/session/account errors (`INVALID_TOKEN`, `EXPIRED_TOKEN`, `SESSION_NOT_FOUND`, `USER_DISABLED`, `USER_NOT_FOUND`) are no longer surfaced at launch — they surface on the first in-game call.

### Deprecations

- **Session pre-register (`POST /api/v2/session`) is deprecated.** With lazy `token`→`session_id` binding it is no longer needed; it remains accepted during rollout for backward compatibility and will be removed in a later release.

### Compatibility

- Fully backward-compatible: `token` is additive (covered by the existing body HMAC), `session_id` is still sent everywhere, and the pre-register endpoint still works. No partner action is required; partners SHOULD migrate to validating `token` at their convenience.

---

## v1.0.0 — 2026-05-20

Initial public release of the Vortex Direct API.

### Endpoints

Two-directional wire contract over HTTP+JSON with mutual HMAC-SHA256 authentication:

- **`/v2/operator.Launcher/Real`** — operator → Vortex; create real-money session and obtain launch URL.
- **`/v2/operator.Launcher/Demo`** — operator → Vortex; create demo (play-money) session. Test-flagged partners only.
- **`/v2/operator.Catalog/List`** — operator → Vortex; discovery of games available to the partner.
- **`/v2/operator.Round/Details`** — operator → Vortex; regulatory bet-history lookup.
- **`/v2/provider.Player/Balance`** — Vortex → operator; balance read and session validation.
- **`/v2/provider.Round/Transaction`** — Vortex → operator; bet (debit) or win (credit) — exactly one per call.
- **`/v2/provider.Round/Rollback`** — Vortex → operator; refund of a previously processed bet.

### Authentication

- HMAC-SHA256 over raw request body bytes; hex digest in `X-REQUEST-SIGN`.
- Mutual signing: both requests and responses are signed and verified — partners MUST sign every response (auth-stage 401 envelopes excepted, see Section 2).
- 5-minute nonce-replay protection on inbound `request_uuid`.
- `X-Vortex-Version: 1.0.0` advertised on every request and response.

### Idempotency

- `transaction_uuid` is the per-money-movement idempotency key, sticky across retries.
- `request_uuid` regenerates per attempt for HTTP correlation and nonce dedup.
- Partners MUST retain the dedup record (request `transaction_uuid` → response body) durably for ≥ 25 hours.

### Retry policy

- `{bet}` envelope: single attempt, no retry.
- `{win}` and `{rollback}` envelopes: long-tail schedule `1m → 3m → 5m → 1h → 6h → 12h` (≈ 24 h budget) when `retry_class != KNOWN_ERROR`.
- `/Player/Balance`: TIMEOUT class triggers three immediate retries before falling back to the long-tail schedule.

### Error catalog

Closed string-enum of error codes with HTTP status, retry class, and suspend-player flag. See Section 4 for the full catalog. Notable invariants:

- `DUPLICATE_TRANSACTION` (HTTP 409) is **terminal** on Vortex side — partners MUST replay the original success response on retried `transaction_uuid` rather than returning 409.
- `TRANSACTION_ALREADY_REFUNDED` (HTTP 409) on `/Round/Rollback` is treated as successful no-op (idempotent replay).

### Out of scope for v1.0.0

- Atomic `{bet, win}` envelope on `/Round/Transaction` — not supported. Bet and win MUST arrive as separate HTTP calls linked by `win.reference_transaction_uuid === bet.transaction_uuid`.

---
