# Day 10 Exercise 1: API Versioning

## Reflection Question

> Why might a company keep both `/api/tickets` and `/api/v1/tickets` temporarily?

### Answer

A company keeps both routes temporarily to maintain **backward compatibility** while
giving consumers time to migrate to the versioned endpoint.

- **No forced upgrades** — existing clients integrated with the old `/api/tickets`
  route keep working without any code changes, so nobody breaks on the day the new
  version ships.
- **Gradual migration** — new clients adopt `/api/v1/tickets`, while old clients are
  given a deprecation window (weeks or months) to switch over at their own pace.
- **Room for breaking changes** — once the versioned route is in place, the team can
  introduce breaking changes safely under a future `v2` without affecting clients that
  still depend on `v1` or the legacy route.
- **Clean deprecation cycle** — the old endpoint can be announced as deprecated,
  monitored for dropping traffic, and finally removed once usage reaches zero, rather
  than being deleted abruptly.

In short, running both routes side by side lets a team ship improvements without
disrupting anyone who already relies on the existing API.

---

# Day 10 Exercise 2: Ticket Report by Status

## Reflection Question

> Why is a grouped report endpoint better than asking the frontend to download all tickets and count them manually?

### Answer

A grouped report endpoint is better because it performs the counting **on the database
side**, where the data already lives, instead of shipping raw documents over the network
just to be re-processed in the browser.

- **Less network traffic** — MongoDB aggregation returns only a few `{label, count}`
  objects instead of potentially thousands of full ticket documents, dramatically
  reducing payload size and response time.
- **Lower frontend load** — the browser does not need to iterate, group, or reduce a
  large array in JavaScript; it simply renders the small summary that arrives from the
  server.
- **Single source of truth** — counting logic lives in one place (the backend), so
  every client — web, mobile, or third-party — sees identical numbers without
  duplicating grouping logic across different codebases.
- **Scalability** — as the ticket collection grows, downloading every document becomes
  slower and more memory-intensive; an aggregation pipeline stays efficient because
  MongoDB processes the grouping internally using indexes and optimised operators.
- **Security** — only the aggregated summary is exposed, so sensitive ticket details
  (titles, descriptions, assignees) are never sent to clients that only need a
  high-level overview.

In short, a grouped report endpoint keeps the API fast, lean, and consistent while
letting the database do what it was designed to do — aggregate data efficiently.

---

# Day 10 Exercise 3: Ticket Report by Priority

## Reflection Question

> How could this report help a support manager decide where to assign staff?

### Answer

A ticket-by-priority report gives a support manager an **instant workload snapshot**,
showing exactly how many HIGH, MEDIUM, and LOW priority tickets are in the system at
any given moment.

- **Triage and escalation** — if the HIGH count is rising, the manager knows urgent
  issues are piling up and can immediately reassign senior technicians or escalate
  resources to clear the backlog before SLAs are breached.
- **Balanced workload distribution** — by comparing all three priority levels side by
  side, the manager can shift staff from LOW-priority queues (where there may be spare
  capacity) to HIGH-priority queues that need more hands, rather than guessing where
  the pressure points are.
- **Capacity planning** — over time, consistent patterns in the priority breakdown
  reveal whether the team is chronically understaffed for high-severity incidents, and
  can justify hiring, training, or shift-schedule adjustments.
- **Performance visibility** — a dashboard fed by this endpoint makes it obvious when
  HIGH tickets drop and LOW tickets rise, signalling that the team is catching up and
  can rotate back to routine maintenance or improvement work.
- **Proactive communication** — knowing the exact priority mix lets the manager brief
  stakeholders with real numbers ("we currently have 4 HIGH and 12 MEDIUM tickets
  open") rather than vague impressions, leading to faster and better-informed decisions.

In short, this report transforms raw ticket data into a clear priority heatmap, giving
the support manager the evidence they need to put the right people on the right problems
at the right time.

---

# Day 10 Exercise 4: API Documentation Endpoint

## Reflection Question

> Why is API documentation useful before frontend integration?

### Answer

An API documentation endpoint acts as a **single source of truth** that frontend developers
can query at any time to discover exactly what the backend offers, without having to dig
through source code or rely on outdated wiki pages.

- **Faster onboarding** — new frontend developers hit `GET /api/docs` and immediately see
  every available route, its HTTP method, required access level, and a short description,
  eliminating guesswork and reducing the back-and-forth with the backend team.
- **Contract clarity** — the documentation defines the expected request method, path, and
  authorization requirements for each endpoint, so frontend engineers know precisely what
  headers, bodies, and tokens to send before writing a single line of fetch code.
- **Fewer integration bugs** — when the backend team adds, renames, or deprecates an
  endpoint, the documentation endpoint is updated in the same commit, so the frontend
  always sees the current state rather than a stale snapshot from a shared document.
- **Self-service exploration** — developers can test and prototype against the docs
  endpoint from a browser or HTTP client without needing Postman collections or Swagger
  UI installed, lowering the barrier to quick experiments and debugging.
- **Security awareness** — by listing the access level (Public, USER or ADMIN, ADMIN)
  next to each route, the frontend team immediately knows which pages require login,
  which buttons to hide for regular users, and which features are admin-only.

In short, an API documentation endpoint bridges the gap between backend and frontend
teams, turning integration from a coordination bottleneck into a self-service workflow.

---

# Day 10 Exercise 5: Backend Milestone Review

## Checklist

```text
[x] Project runs successfully
[x] MongoDB connection works
[x] Ticket model uses @Document and @Id
[x] TicketRepository extends MongoRepository
[x] Basic CRUD endpoints work
[x] Filtering works
[x] Pagination works
[x] Sorting works
[x] Duplicate or validation errors return clear responses
[x] Register endpoint works
[x] Login endpoint returns JWT
[x] Protected endpoints reject missing token
[x] Protected endpoints accept valid token
[x] Versioned /api/v1 routes exist
[x] Report endpoint works
[x] API documentation endpoint exists
[x] .http file contains test evidence
```

## Reflection Question

> What is one thing you would improve before connecting this backend to React?

### Answer

One thing I would improve is adding **CORS (Cross-Origin Resource Sharing) configuration**
so that the React frontend, running on a different port (e.g. `localhost:5173`), can
communicate with the Spring Boot backend on `localhost:9000` without being blocked by the
browser's same-origin policy.

Beyond CORS, a few additional improvements would make frontend integration smoother:

- **Global error response format** — standardise every error response into a consistent
  JSON shape (e.g. `{status, message, errors, timestamp}`) so the React error-handling
  logic can parse any failure uniformly, whether it comes from validation, authentication,
  or a 404.
- **Pagination on v1 ticket routes** — the versioned `TicketV1Controller` currently lacks
  the `/paged` endpoint that exists on the legacy route. Adding it ensures the React app
  only uses `v1` endpoints and does not accidentally fall back to legacy routes for paging.
- **Refresh token mechanism** — the current JWT expires after 60 minutes with no way to
  silently renew it. Adding a refresh-token flow would prevent the user from being logged
  out mid-session and improve the React app's user experience.
- **OpenAPI/Swagger integration** — replacing the hand-maintained `/api/docs` endpoint
  with SpringDoc OpenAPI would auto-generate interactive documentation, keeping it always
  in sync with the code and giving the React team a UI to test endpoints directly.

In short, adding CORS is the most immediate blocker to fix, but standardising error
responses and completing the v1 pagination coverage would make the frontend integration
significantly smoother.
