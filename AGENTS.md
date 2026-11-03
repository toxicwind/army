# Army — the chaos-engineering pen

> στρατός — the estate's simian army: deliberate, principled, distributed failure.

Thin coordinator pen. Refines, never contradicts, `/home/toxic/AGENTS.md`.

## Core rules

1. **Chaos is a tool, never a sport.** Every monkey targets production surface
   with an explicit `blastRadius` and runs during business-adjacent windows.
   Generative (randomized) failure injection is the default test mode — the
   whole point is surfacing interactions you did not predict.
2. **Submoduleless.** Products are peer standalone checkouts; never `git
   submodule add`, never gitlinks (mode 160000). Reference-not-owned.
3. **Bun-first.** Runtime language across the estate is Bun/TypeScript; chaos
   products are bun libs, never Go ports of the originals.
4. **Kitchen-sink gitignore.** `*` ignores everything; only the pen's own thin
   metadata + `bin/**` + `docs/**` are tracked at pen root. Product checkouts
   are auto-ignored.
5. **Scoreboards are evidence.** Each product keeps a `runs/` dir with the raw
   chaos experiment output (what was terminated/injected/latency-injected),
   never just "passed/failed" summaries — the whole point is the weird find.

## The army (products)

|Product|Monkey|Failure mode|
|---|---|---|
|`simian`|chaos-monkey|random process/target termination with config-driven blast radius|
|`gorilla`|chaos-gorilla|wholesale AZ/node outages (broad loss)|
|`kong`|chaos-kong|region-wide outage simulation (worst case)|
|`latency`|latency-monkey|artificial latency + slowness on upstream calls|
|`janitor`|janitor-monkey|unused-resource cleanup (waste + attack surface)|
|`doctor`|doctor-monkey|health checks that remove unhealthy targets from rotation|

## Principles of Chaos (vendored doctrine — Netflix/baseline, 2026-11-02)

- **Hypothesize, inject, measure.** Each run starts with a steady-state
  hypothesis and ends by comparing observed vs expected — never "just break
  things".
- **Blast radius first, always.** Untested blast radius is how chaos becomes
  downtime. Every primitive takes `blastRadius` and refuses to run without it.
- **Run continuously against the estate's own daemons (pitchfork).** The
  estate IS the production surface: `pens/estate/pitchfork.toml` daemons are
  the targets, their health endpoint is the steady-state probe.
- **Generative is the default.** Deterministic seeds for CI, `SEED=$RANDOM` to
  explore — see `simian` generative tests (the "weirdest failure" finder).