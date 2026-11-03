# Army — the chaos-engineering pen (στρατός)

> *"Chaos is the score upon which reality is written." — Henry Miller*

The estate's own **Simian Army** — a family of deliberate failure-injection
tools that break the estate on purpose so its services learn to survive.
Born from a Todo on 2026-11-02: *"find Netflix and other chaos engineering,
vendor it as Bun libs in the barn pen you name it."* The answer became a
**whole pen** — because chaos engineering isn't a single tool, it's an army.

## The Theme

Every pen in the estate is themed and every product inside carries the theme:

| Pen | Theme | Product names |
|---|---|---|
| `barn` | farm tools | thresher, weave, secretsmith |
| `geode` | minerals | bornite, rhodochrosite, chalcopyrite, azurite |
| `olympus` | Greek gods | tau, kappa, sigma, keryx, muse |
| `ergasterion` | the workshop | eidos, hephaistos, ergane |
| **`army`** | **the Simian Army** | **simian, gorilla, kong, arena** |

Bun-first, peer standalone checkouts, kitchen-sink gitignore, docs-driven.

## The Army (products)

| Product | Monkey | Failure mode | Deliberate question it answers |
|---|---|---|---|
| `simian` | **Chaos Monkey** | random target termination w/ blast radius | "can the estate lose any ONE daemon and recover?" |
| `gorilla` | **Chaos Gorilla** | wholesale node/cell loss | "can the fleet survive losing a WHOLE box/cell?" |
| `kong`  | **Chaos Kong** | region-wide outage (planned) | "can we lose a whole pen/region and not fall over?" |
| `arena` | **the test harness** | runs a SUT through all of the above | "does the invariant hold under EVERY random draw?" |

More monkeys land as needed: **latency-monkey** (artificial slowness on
upstream calls), **janitor-monkey** (stale-resource cleanup + attack surface),
**doctor-monkey** (health checks that evict unhealthy instances).

## Principles of Chaos (simian lineage)

1. **Hypothesize, inject, measure.** Every run opens with a steady-state
   hypothesis and closes by comparing observed vs expected. Chaos without a
   hypothesis is just vandalism.
2. **Blast radius first, always.** Every primitive demands an explicit
   `blastRadius`/`scope`; an unmeasured blast radius is how chaos becomes
   downtime. `simian` *refuses* to run p>0.5 without a scope allowlist.
3. **Run against the estate itself.** The estate's pitchfork daemons ARE the
   production surface; their health endpoints are the steady-state probes.
4. **Generative by default.** Deterministic seeds for CI (`SEED=20261102`),
   `SEED=$RANDOM` to explore. The `arena` reruns any failing trial's exact
   seed so a weird draw is a reproducible finding, not a ghost.
5. **Evidence, not pass/fail.** Every run emits a damage report (who was
   killed, who survived, per-target rationale). "It passed" is meaningless;
   "here is the weirdest draw and what it revealed" is the whole point.

## Layout

```text
army/
  .gitignore    kitchen-sink `*` + whitelist (submoduleless doctrine)
  README.md     this file — themed around the army
  LICENSE
  package.json
  mise.toml
  AGENTS.md     army doctrine (authoritative for this namespace)
  bin/          entrypoint symlink surface -> ~/.local/bin
  products/     peer standalone checkouts (auto-ignored, never tracked)
  docs/         pen-owned documentation
```

## Conventions

- Products are **peer standalone checkouts**, referenced-not-owned; this repo
  tracks only its metadata, `bin/`, `docs/`.
- Daemon ids use dashes, never underscores.
- Runtime is **Bun/TypeScript** everywhere; chaos products are bun libs, never
  Go ports of the originals.
- Submoduleless: no `git submodule add`, no gitlinks (mode 160000).
- Scoreboards are evidence: each product keeps `runs/` with raw output, so the
  weird findings are reproducible.

## License

Apache-2.0 unless a product states otherwise. Confidential products keep their
own license and visibility.