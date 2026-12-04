# ADR 007: Modular monolith instead of microservices

Status: Accepted (2026-05-14)

## Context
We are a team of three shipping an MVP. Load is low and there is no
independent-scaling need yet. Microservices would add deployment,
network and data-consistency cost we can't afford right now.

## Decision
We build a single deployable, split internally into modules by
bounded context (Ordering, Billing, Shipping), each behind a public
front door. No service is extracted until a concrete need appears.

## Consequences
+ One deploy, one database, easy local dev and testing.
+ Boundaries are in place, so extraction later is cheap.
- Everything scales together; a heavy module can't scale alone yet.
- We must enforce module boundaries in CI or the mud returns.
