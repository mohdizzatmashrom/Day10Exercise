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
