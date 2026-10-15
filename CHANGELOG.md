# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

No tagged releases yet — the entries below are reconstructed from `git log`
(first commit `1cc0cf5`, 2026-09-12) and grouped by kind of change.
The maintainer can promote the `Unreleased` section to `v0.1.0` when the first
tag is cut.

## [Unreleased]

### Added

- **Architecture docs** — the thesis (Jung → architecture, metaphor vs mechanism), daemon + facade split,
  game theory of the psyche, the five missing layers, ecosystem catalog, roadmap, risks, harness,
  character and cache docs (`1cc0cf5`, `054ba64`).
- **Phase 0 runtime** (`core/jcr_core`): hash-chained `.eml` event bus (`MimeSpool`), libido ledger
  (decay, resonance injection, edge propagation, reward/penalty, repression), daemon and eval entry
  points; `core/scripts/jcr-daemon.sh` (`c6763f2`).
- **Harness plugin** (opencode TS): `system` / `messages` / `params` / `permission.ask` hooks, veto rules,
  context compiler, character block (`c6763f2`, `c760dad`).
- **Character ledger** — dispositions with weights and evidence, revised by outcomes, injected from
  outside the model (`c760dad`).
- **Dream cycle + telemetry** — outcome reinforcement/decay, trait induction as owner-ratified proposals
  (`a177852`).
- **Falsification helpers** — `ablation_delta`, `portability_consistency`, `sycophancy_rate`, plus
  `python -m jcr_core.eval` (`a177852`, `36e5d3b`).
- **Artifact Shadow** — critic with costly signaling: only a critique carrying a confirmed falsifiable
  artifact can veto (`36e5d3b`).
- **Self-play hardening** — adversary-generated breaking inputs, minimal counterexample patterns,
  no-false-positive constraint (`36e5d3b`).
- **Arbiter + enantiodromia governor** — Nash bargaining over disagreement points, homeostat forcing as
  one more position (`054ba64`).
- **Shapley credit** — trait/agent contribution from labelled outcomes, paid as libido (`054ba64`).
- **sint-memory bridge** — ingest existing blocks into the ledger, verify the source hash-chain
  (`054ba64`).
- **MCP review and catalog** — `catalog/servers.json` (24 servers) and `docs/13-mcp-review.md`
  (`054ba64`).
- **CI workflow** — core unittest suite on Python 3.11/3.12/3.13 and the harness directive tests on Node.

### Changed

- Cache discipline: byte-stable system prompt, volatile content moved to the tail, params quantized,
  hit rate measured from `tokens.cache.read/write` via `GET /cache` (`b85b90b`).

### Fixed

- Harness no longer mutates the system prompt by default (`9d5355c`).
- README repository map test counts refreshed (95 → 117 core tests, 8 → 13 harness tests).
