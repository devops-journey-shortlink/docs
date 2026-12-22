# Sprint 1 — Short Link

**Duration:** Day 10 – Day 13 (4 days)
**Team:** Tho Chau (solo — no partner, no trainer)
**Scope:** `link-api` only, plus the minimum local infrastructure needed to run and test it.
**Explicitly NOT in this sprint:** `link-web`, CORS wiring, statistics UI, manage tokens, Kubernetes.

**Goal:** a creator can mint a labelled short code and a visitor can be redirected by it,
with every click recorded, all running from one `docker compose up` against a real PostgreSQL.

**Governing documents:** DOP-001 (acceptance criteria) · IRD-001 (`link-api`) · IRD-003 (infrastructure)

> **Solo adaptation.** The Day 9 brief assigns each task to Person A or Person B. Working alone,
> every task is owned by Tho, so the assignment column is replaced by a **size** estimate. The rule the
> assignment was protecting still holds: each task is small enough to finish in under a day, and no task
> is left with ambiguous ownership.

---

## Epic: Local Infrastructure

Nothing below can be verified without a database and a way to run the service. This epic exists only to
unblock the `link-api` epic — it stops at what Sprint 1 needs.

**US-00:** As the developer, I want the stack to start with one command so that every acceptance
criterion can be checked against a real database rather than a mock.

| # | Task | Size | Done when |
|---|---|---|---|
| T-01 | Compose file with `db` (postgres:15-alpine), named volume, health check via `pg_isready` | 0.5 d | `docker compose up db` reports healthy; data survives a restart |
| T-02 | `.env.example` with every key from IRD-001 §2; `.env` added to `.gitignore` | 0.25 d | No credential is tracked by git; a fresh clone documents what it needs |
| T-03 | Multi-stage Dockerfile for `link-api` — Maven build stage, JRE runtime stage, non-root user, pinned base tags | 0.5 d | Image builds; `docker image inspect` shows a non-root user; no JDK in the runtime layer |
| T-04 | Add `link-api` to Compose with `depends_on: db` using `condition: service_healthy` | 0.25 d | Starting from cold, `link-api` never crashes on a not-yet-ready database |

---

## Epic: link-api

**US-01:** As an online seller, I want to turn a long product URL into a short labelled code so that I
can post a different code to each channel.
*(covers DOP AC-1, AC-3)*

| # | Task | Size | Done when |
|---|---|---|---|
| T-05 | Flyway migration V1: tables `link` and `click`, UNIQUE on `code`, `idx_click_link_time`, all timestamps `TIMESTAMPTZ` | 0.5 d | Migration applies to an empty database and is a no-op on the second run |
| T-06 | Base62 code generator using `SecureRandom`, length from `APP_CODE_LENGTH` | 0.25 d | Unit test: 10 000 generated codes are all 7 chars, Base62, and distinct |
| T-07 | `POST /links` — generation, persistence, 201 response with full `shortUrl`. Accepts `originalUrl` and `label` only; `expiresAt` is Sprint 2 | 0.5 d | AC-1 passes; `shortUrl` is built from `APP_SHORT_DOMAIN`, never hardcoded |
| T-08 | Collision handling: catch the unique-constraint violation, regenerate, retry up to `APP_CODE_MAX_RETRIES` | 0.5 d | Test with a stubbed generator that always collides: 500 after the retry budget, never a 409 |
| T-09 | Validation rules from IRD-001 §8 that apply to the fields accepted in T-07 — scheme, length, self-reference, `label` length | 0.5 d | 400 `VALIDATION_FAILED` returns the correct envelope for each rule |

**US-02:** As a buyer, I want a short link to take me straight to the product so that I never see the
shortener at all.
*(covers DOP AC-4, AC-7, AC-8, AC-9)*

| # | Task | Size | Done when |
|---|---|---|---|
| T-10 | `GET /r/{code}` — lookup, 302 with `Location` and `Cache-Control: no-store` | 0.5 d | AC-4 passes; a browser follows the redirect and the response carries no body |
| T-11 | Failure branches: unknown → 404 `LINK_NOT_FOUND`, expired → 410 `LINK_EXPIRED`, disabled → 410 `LINK_DISABLED` | 0.5 d | Three integration tests, one per branch, asserting both status and `code` |

**US-03:** As an online seller, I want every click recorded so that I can compare channels later.
*(covers DOP AC-5, AC-6)*

| # | Task | Size | Done when |
|---|---|---|---|
| T-12 | Asynchronous click recording on a bounded executor; `ip_hash` = SHA-256 over IP + `APP_IP_HASH_SALT` | 1 d | AC-5 passes; no raw IP appears in the database or in any log line |
| T-13 | **Failure isolation test:** force the click write to throw and assert the redirect still returns 302 | 0.25 d | AC-6 passes — this is the sprint's most important test |
| T-14 | Drain the executor on shutdown within a bounded grace period; log whatever is dropped | 0.5 d | `docker compose stop` does not silently discard pending clicks |

---

## Capacity check

The first draft of this backlog held 17 tasks totalling 8.25 days and claimed to fit in 3. That is the
most common failure in sprint planning, and it is worth recording rather than quietly fixing, because
an over-committed sprint does not merely run late — it fails in a specific order. Tests are cut first,
which here would have removed T-13, the single test that proves the product's central design decision.
Then seventeen things end up half-done instead of eight things finished, so there is no working
increment at all. And once an estimate is known to be fiction, it stops being useful for planning
anything.

What was cut and why:

| Change | Effect |
|---|---|
| US-04 (manage tokens) moved to Sprint 2 | −1.25 d. It protects the statistics endpoint, which Sprint 2 builds. Guarding something that does not exist yet is work with no reader. |
| `expiresAt` dropped from T-07 and T-09 | −0.5 d. The expiry *read* path (410 `LINK_EXPIRED`) stays in T-11 and can be tested by seeding a row directly. |
| Sprint extended from 3 days to 4 | Day 10 – Day 13 |

Remaining: **6.5 days of tasks in 4 days**, against days that also carry course content. Still tight, and
deliberately left visible rather than smoothed over. If Day 12 arrives with US-03 unstarted, the sprint
is re-scoped — not extended by working nights. The estimate exists to give that warning early.

---

## Deferred to Sprint 2

Listed here so the boundary is explicit rather than forgotten:

- **US-04 — manage tokens** (`manageToken` issuance, `X-Manage-Token` checks, `DELETE /links/{id}`).
  Moves with the statistics endpoint it protects.
- `GET /links/{id}/stats` with the per-day breakdown and timezone conversion — the largest remaining
  piece of `link-api`, and not needed to prove the redirect path works.
- `expiresAt` on the write path: accepting the field, validating it is in the future, 422 `EXPIRES_IN_PAST`.
- The 90-day retention job and its advisory lock.
- Everything in `link-web`, including CORS and the runtime config injection.

### Outcome (added 2026-12-22)

The list above was **not** deferred in practice. `link-api` commit `13ae060` ("Day 12 — T-03 ... plus the
application code from Sprint 1") already contains the manage-token flow, `GET /links/{id}`,
`GET /links/{id}/stats`, `DELETE /links/{id}`, the `expiresAt` write path with 422 `EXPIRES_IN_PAST`, and
the retention job with its advisory lock, together with the integration tests for them. `link-web` was
built separately in the `link-web` repository.

Consequence: there is no `sprint-02.md`, so nothing tracks this work, and the acceptance criteria it
covers (DOP-001 AC-2, AC-3, AC-6 and AC-8 to AC-12) stay ACTIVE until `mvn verify` runs those integration tests in CI
(Days 23-24). Sprint 2 therefore starts from "prove it", not "build it".

---

## Definition of Done

Sprint 1 is complete when a clean checkout of `link-api` builds an image that runs under Compose against
a healthy PostgreSQL started by the same command, with no manual step in between; when the create and
redirect paths satisfy their acceptance criteria in DOP-001, including the failure-isolation test that
proves a broken analytics write cannot turn a working redirect into an error; when every unit and
integration test named above passes in a single `mvn verify` run against a Testcontainers database; and
when no credential, host or port appears anywhere except in an environment variable.

Anything not on that list is Sprint 2. A task that turns out to be larger than a day is split, not
stretched — the estimate is the early warning, not the deadline.
