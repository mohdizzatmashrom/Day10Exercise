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
