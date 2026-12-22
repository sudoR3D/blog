---
title: "One Order, No Matter What"
date: "2026-12-22"
tags: ["Idempotency", "Postgres", "Next.js", "SSE"]
description: "A double click on a slow connection bought two pairs of shoes. Here is the four-layer defense that makes one checkout create exactly one order, how the same pattern became EzyForm's submission drafts, and how a live trace console made the whole thing verifiable."
---

I built a small order system around a very specific failure: a customer on a slow connection tapped **Buy now** twice and ended up with two pairs of shoes instead of one.

The interesting part is not the double click. The interesting part is that "the customer clicked twice" and "the customer made two purchases" are completely different statements, and the system has to know the difference.

## The button is not the bug

The first reaction is to disable the button while the request is in flight. That helps, but it is not a fix. It only covers the one path where the same rendered button is still on screen and the UI has had a chance to react.

It does not cover:

- a second tab with its own button state;
- a refresh while the first request is still in flight;
- a client-side timeout where the request actually succeeded on the server;
- anyone sending the request directly with `curl`;
- a retry from a proxy, a queue, or an impatient user on a 3G connection.

Every one of those is the *same purchase* arriving more than once. Disabling the button is UX. It is not a correctness boundary.

## Model the intent, not the click

The fix is to stop treating a request as the unit of truth and start treating a **checkout intent** as the unit of truth.

In RADBata that intent is a row called a draft. It carries:

- the cart snapshot and the computed amount;
- a fingerprint of the cart;
- a status: `open`, `processing`, `completed`, `cancelled`, `expired`;
- an expiry timestamp;
- the id of the order it produced, once it has one.

The browser keeps the draft id in `localStorage`, so it survives a refresh, and shares it across tabs. A second click, a retry, or a duplicated request all send the *same draft id*. That is what makes them retries instead of new purchases.

A completed draft is never deleted. Only expired ones are disposable. A late retry has to be able to find the completed draft and be told "this already happened, here is the order".

### Why not just an idempotency key?

An idempotency key alone dedupes identical requests, but it does not know anything about the purchase. The draft does. That extra state is what allows:

- a refresh to **resume** the same intent instead of starting a new one;
- a retry after a request that actually succeeded to **replay** the order;
- the UI to resolve "what happened to my checkout?" with a single `GET`.

## The path a request takes

```text
click
  └─ [web] one draft id per browser (localStorage), reused on refresh & tabs
      └─ [web] button disabled while submitting        (cosmetic, bypassable)
          └─ [api] POST /api/orders { draftId }
              └─ [db] BEGIN; SELECT draft FOR UPDATE     (serializes requests)
                  ├─ status=completed → replay existing order (200)
                  ├─ expired          → 410, mint a new draft
                  └─ open             → INSERT order (UNIQUE draft_id)
                                        UPDATE stock
                                        draft → completed
                                        COMMIT (201)
```

There are four layers, weakest to strongest:

| Layer | What it does | Can it be bypassed? |
|---|---|---|
| UI | disables the button, shows a spinner | yes: curl, another tab |
| Browser | one draft id per browser, persisted and shared | yes: cleared storage, another browser |
| Server | locks the draft row `FOR UPDATE` | no, while the transaction holds |
| Database | `UNIQUE(orders.draft_id)` | no |

The disabled button is UX. The unique constraint is the guarantee.

## The transaction is the interesting part

`POST /api/orders { draftId }` runs one transaction:

```text
BEGIN
  SELECT * FROM checkout_drafts WHERE id = $1 FOR UPDATE

  not found           → 404
  completed           → 200 { order, replayed: true }
  cancelled           → 409
  expires_at < now()  → mark expired, 410
  open / processing   → continue

  UPDATE draft SET status = 'processing'
  INSERT INTO orders (draft_id, order_number, amount_cents)
    ON CONFLICT (draft_id) DO NOTHING
  if no row inserted  → SELECT existing order, replay
  UPDATE products SET stock = stock - qty WHERE stock >= qty
  if no row updated   → rollback, 409 out of stock
  UPDATE draft SET status = 'completed', order_id = …
COMMIT
```

Three things are doing the real work here:

**The row lock serializes.** Two requests for the same draft cannot both be inside the "create an order" branch. The second one blocks on `FOR UPDATE`, and when it gets in, the draft is already `completed`, so it takes the replay path.

**The unique constraint is the second belt.** Even if the lock logic regresses, the database will not allow two orders for one draft. `ON CONFLICT DO NOTHING` turns that race into a replay instead of an error: insert nothing, re-select the existing order, return it.

**The stock update is conditional.** `WHERE stock >= qty` inside the same transaction means two different drafts racing for the last item cannot both succeed. One decrements, the other gets zero rows back, rolls back, and returns 409.

The console makes the queue visible. Under a burst you see lock waits like `5ms → 10ms → 22ms → 59ms → 95ms`, one `201`, and four `200 replayed`. That increasing wait is not a simulation. It is requests literally lining up on one row.

## What this covers, and what it honestly does not

The full matrix has twelve scenarios. Double click, click spam, slow retry, timeout after commit, refresh mid-flight, refresh after success, two tabs, `curl` replay and oversell are all covered. Two are deliberately different:

**Expiry is a new intent.** If the draft expires and the user clicks again, that is a new purchase and a second order is possible. Idempotency protects one intent; it cannot know that a new intent is "the same purchase". A best-effort recent-purchase window (two minutes, same cart) covers the common case, but it is a UX guard, not a lock.

**Two browsers are out of scope.** Separate storage means separate drafts. Solving that properly needs account-owned drafts, which is a different design.

The honest line is: idempotency dedupes **retries of the same intent**, not **new intents that look the same**.

## The same pattern, productized: EzyForm

This shape was not invented for the demo. EzyForm (the product built from the Potro repo) had the same double-submission problem: a form response could be delivered more than once, and the naive guard was again on the client.

The fix used the same idea, at product scale.

### One submission id that survives a reload

Each fill session gets a `clientSubmissionId`: a random token stored in `sessionStorage`, scoped per tab and per form.

```ts
// Per-tab, per-form idempotency token. Survives reloads (so a retry after a
// lost response resolves to the same submission) but not a new tab.
function getSubmissionToken(formId: string): string {
  const key = `${SUBMIT_TOKEN_PREFIX}${formId}`
  const existing = window.sessionStorage.getItem(key)
  if (existing) return existing
  const token = randomClientId()
  window.sessionStorage.setItem(key, token)
  return token
}
```

The server stores it on the submission with a unique index:

```prisma
model Submission {
  // Stable token sent by the respondent's fill session. Unique so a retried or
  // duplicated POST resolves to the same submission instead of creating a new one.
  clientSubmissionId String? @unique
}
```

If two requests race, one insert wins and the other hits the unique violation. Instead of returning an error, the handler catches it, looks up the existing row by token, deletes the draft, and returns success with `duplicate: true`:

```ts
if (!refillTokenId && (error as { code?: string })?.code === 'P2002') {
  const existing = await db.submission.findUnique({
    where: { clientSubmissionId },
    select: { id: true },
  })
  if (existing) {
    // ...delete the draft, return the existing submission
    return json({ success: true, data: { id: existing.id }, duplicate: true })
  }
}
```

That last part matters: the duplicate path does not re-run notifications, emails, or sheet sync. A retry gets the result of the original work, not a second copy of it.

After a successful submit, the token is cleared so the next response from the same tab is a genuinely new intent.

### The draft is a real object

The second half is the feature that grew out of the guard. EzyForm autosaves an unfinished response as a `FormDraft` row:

```prisma
model FormDraft {
  sessionId          String
  formId             String
  response           Json
  formHash           String
  currentIndex       Int?
  clientSubmissionId String @unique
  expiresAt          DateTime

  @@unique([sessionId, formId])
}
```

One draft per (browser session, form). The session is a signed, `httpOnly` cookie carrying an opaque 256-bit id, valid for seven days and refreshed on writes. The cookie is only created on the first write (a draft save, an upload, an OTP), never on a plain page view.

Autosave fires whenever the respondent moves to another slide, with `keepalive: true` so an in-flight save is not lost on navigation. The endpoint is deliberately paranoid:

- it checks the request origin;
- it keeps only field ids that exist in the currently published form, so a republish cannot smuggle stale data through;
- it caps the payload at 200 KB;
- it skips drafts for unpublished or suspended forms;
- and it refuses to resurrect a draft if a submission with the same token already exists.

That last rule closes the race between "the response was submitted" and "a late autosave arrived". The save is fire-and-forget, so the server, not the client, decides that the draft is over.

### Auto resume

When the form loads, the server reads the draft, checks expiry, reconciles it against the form's current hash, and clamps the saved slide index to the current field count. If the form changed since the draft was written, it is marked stale rather than silently trusted.

The respondent gets a resume banner: continue where you left off, or start over. Starting over deletes the draft and rotates the token, so the next attempt is a new intent.

So the four layers are still there, just adapted:

| Layer | RADBata | EzyForm |
|---|---|---|
| UI | disabled button | disabled submit + validation |
| Browser | draft id in `localStorage` | session cookie + `sessionStorage` token |
| Server | `FOR UPDATE` on the draft row | draft upsert, token checked in the submit transaction |
| Database | `UNIQUE(orders.draft_id)` | `UNIQUE(Submission.clientSubmissionId)` |

The defense and the product improvement are the same mechanism. That is usually a sign the model is right: you stopped thinking about "how do I block a second request" and started thinking about "what is the user actually trying to do".

## Why the console exists

This project started as a challenge, and I wanted a way to *verify* the work rather than argue that it should work.

So the app has a second half: a live console that streams what both sides of the stack are doing, plus controls that simulate the realistic ways an order can be duplicated: slow network, a double click, a burst of concurrent requests, a replay, an expired draft, a cancelled draft, two tabs, and switching between browser-scoped and tab-scoped storage.

The simulation is deliberately honest. The "slow network" button is a real `await sleep()` on the server, so the race it creates is a real race. The double click fires real requests. The burst fires real concurrent requests. Nothing in the trace is staged for a recording.

What is real: HTTP requests, transactions, row locks, unique constraints, stock decrements, storage APIs, cross-tab broadcast, SSE.

What is simulated on purpose: the storefront (one fictional shoe) and the artificial latency. That is it.

## Sending server logs to the client

The console shows three kinds of lines:

- `[web]`: generated in the browser;
- `[api]`: emitted by route handlers and the order transaction;
- `[db]`: emitted from inside the transaction, including the lock wait, the insert, the stock change and the order count.

The server lines are written to an `order_events` table in Postgres. The browser opens an `EventSource` against `/api/logs`, and the route polls the table every 500 ms and pushes new rows as SSE frames.

Why the database and not memory? Because on Vercel the SSE connection and the order request can run in different serverless instances. An in-memory buffer would show a trace that misses half the story. The database is the only shared truth, so the log bus lives there too.

A few details that matter in practice:

- **Fresh connections start from "now"**, so old scenario runs do not flood the terminal. Reconnects resume from `Last-Event-ID`.
- **The stream ends after ~55 seconds**, because of the serverless limit, and `EventSource` reconnects automatically. The client dedupes by event id, so a reconnect never repeats a line.
- **The client keeps the last 500 events** and adds its own `[web]` lines locally.
- **`reset-demo` uses `DELETE`, not `TRUNCATE ... RESTART IDENTITY`**, because restarting the event sequence would silently break the live stream.

The terminal commands map to the same actions as the buttons, and the demo endpoints are guarded by `DEMO_ENABLED`. The console is not a mock-up of observability; it is a small, real one.

## How long it took

Two sittings, roughly two hours of active work in total.

The first pass was the hard part: schema, draft model, the order transaction, the API routes, the concurrency test and seed script. That was about forty minutes of writing. The console and checkout UI came next, another forty minutes or so. The second sitting was styling, the storefront, the docs and the README, roughly forty more minutes.

That estimate comes from file timestamps and the shape of the work, not a stopwatch, and it does not count thinking or debugging time. The honest version is "an evening and a bit", and most of it went into deciding that the draft, not the request, was the unit of truth.

## What I would take from this

- Put the guarantee where it cannot be bypassed. Everything above the database is convenience.
- Make retries **replay**, not error. A duplicate request is usually a success that the client did not hear about.
- If a guard can become a feature, let it. Submission drafts and auto-resume came from the same idea as the double-order fix.
- Show the work. A live trace turns "trust me, the lock works" into a queue of timestamps anyone can read.
- State the boundary out loud. "This is not solved" is part of a correct design.
