# agent-prompt -- Roadmap

> Path from scaffold to a stable 1.0. Each phase has hard exit criteria; the hard parts are front-loaded, not deferred.
>
> **Anti-deferral rule:** no phase pushes a listed hard task to a later phase unless this file is edited to record the move and the reason.

---

## v0.1.0 -- Scaffold (DONE)

Compiles, CI green, structure correct, no domain logic.

Exit criteria:
- [x] Manifest, README, CHANGELOG, REPS, license, CI, deny, clippy, rustfmt in place.
- [x] Public API surface sketched in `docs/API.md`.

---

## v0.2.0 -- Templating + token counting (THE HARD PART, NOT DEFERRED)

In scope: named-slot templates with typed substitution; per-model token counting against real tokenizers; the error type via `error-forge`.
Exit criteria:
- [ ] Every public item has rustdoc + runnable example.
- [ ] Token counts match reference counts for each supported model (property-tested).
- [ ] Template substitution round-trips; missing/extra slots are typed errors.

---

## v0.3.0 -- Context-window-aware assembly + few-shot

In scope: assemble system + history + few-shot + query within a model's window; explicit trimming policies; few-shot selection under a token budget.
Exit criteria:
- [ ] Assembly never exceeds the target window; over-budget is an explicit error, never a silent truncation.
- [ ] Trimming policies are documented and property-tested.

---

## v0.4.0 -- Multi-model coverage + feature freeze

In scope: broaden model/tokenizer coverage; `serde` configs; `examples/`.
Exit criteria:
- [ ] Supported-model matrix documented and tested.
- [ ] No `todo!`/`unimplemented!`. Feature freeze declared.

---

## v0.5.0 -- Hardening + API freeze

In scope: fuzz the template parser; cross-platform verification; `docs/API.md` complete.
Exit criteria:
- [ ] Public API frozen (recorded here). `cargo audit` + `cargo deny` clean.

---

## v0.6.0 -> v0.9.x -- Alpha / Beta -> RC

- 0.6.x-0.7.x: integrate against first real consumers; fix what they surface; MINOR-compatible additions only.
- 0.8.x (beta): bug fixes only; broader testing; final benchmarks captured.
- 0.9.x (rc): critical fixes + doc polish only.

---

## v1.0.0 -- Stable

Exit criteria:
- [ ] Definition of Done (DIRECTIVES section 7) fully satisfied.
- [ ] Public API frozen until 2.0.
- [ ] Release note written; published to crates.io; tag pushed.

---

## Out of scope for 1.0 (record, do not drift into)

- Sending requests to providers -- that is `agent-provider`'s job.
- Tool definitions / schemas -- owned by `agent-tools`.
- The reasoning loop -- owned by `agent-engine`.
