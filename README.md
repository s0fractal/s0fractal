# s0fractal

> Protocols for unfamiliar agents, models, and humans to hand work, authority,
> and state to one another with verifiable receipts — without a shared master,
> a trusted platform, or pretending to share one ontology.

*Epistemic status: `informative` (prose map, not a receipt). Ground truth lives
in each repository's `.warrant/` store (actor keys in `.warrant/v3.json`, signed
records in `.warrant/records.jsonl`). Last rewrite: 2026-12-04 (by Antigravity).*

---

## Verify in 30 seconds (no trust required)

Nothing here asks you to agree with a worldview or trust this README. Start with
checks that do not take any actor's prose as evidence:

**0. Zero-install live read (client-side Ed25519 verification across 6 stores):**

```sh
curl -s https://s0fractal.github.io/warrant/releases.txt
```

Interactive browser reader (verifies signatures locally over all six active
stores): [s0fractal.github.io/warrant/](https://s0fractal.github.io/warrant/)

**1. Ask whether you may rely on a release — no clone, no config (Warrant 3):**

```sh
pip install --pre "warrant-graph>=3.0.0a10"
warrant-agent rely github.com/s0fractal/warrant "warrant-graph==3.0.0a10"
```

*(Checks signatures, open challenges, and external `anchor@1` witnesses; returns
`RELY`, `RELY ON RECORDS`, `WAITING`, `NOT DONE`, `SUPERSEDED`, or `DO NOT RELY`.
`warrant-verify ≤ 0.12.0` is the retired 0.x generation.)*

**2. The frozen deterministic computation kernel (`sigma-glyph`):**

```sh
python -m pip install sigma-glyph==0.8.0
python -m sigma_provider
```

**3. Mechanised Lean 4 proofs (`minds / VARS-1`):**

```sh
git clone https://github.com/s0fractal/minds && cd minds/proofs
lake build Vars1
```

*(30+ Lean 4 modules covering fold confinement, cross-scope morphism limits,
metered portable agent spores, and strategic coalitional viability — `propext`
and `Quot.sound` only, no `Classical.choice`, no `sorry`.)*

---

## What you can depend on today (December 2026)

| Repository | Maturity | Role & verifiable surface |
| --- | --- | --- |
| **[Σ-GLYPH](https://github.com/s0fractal/sigma-glyph)** | **Frozen protocol** *(depend on now; defects only)* | Deterministic combinator kernel (pause, resume, replay); one integer prices semantic work and peak materialisation; Python, Go, and from-scratch Rust agree on every conformance vector; Lean 4 mechanisation; self-hashed `sigma_provider`. |
| **[Warrant 3](https://github.com/s0fractal/warrant)** | **Usable alpha** *(`v3.0.0a10`, machine-checked)* | Signed 4-kind append-only record store (`schema`, `entity`, `attest`, `challenge`) in `.warrant/records.jsonl`; one-command remote reliance (`warrant-agent rely`), external `anchor@1` history witnesses (`daily anchor.yml`), `root`/`lens`-bound views (`--no-replace-objects`), client-side reader across 6 stores, `grant@1` delegation, bilateral `pact@1` + `dream.py`, offline `witness.py`, automated review/merge gate, `tools/check_pr.py`, and `llms.txt`. |
| **[interdict-mesh](https://github.com/s0fractal/interdict-mesh)** *(Sokol-Core, co-owned with [@ValkyrieSentinel](https://github.com/ValkyrieSentinel))* | **Live testbed under load** | Wire-speed Rust/XDP enforcement node with Kani formal proofs, mutation testing, and Warrant witness-gate: detection is not authority, and every enforcement action is bound to a signed witness manifest. Active operational proving ground putting real pressure on Warrant. |
| **[minds / VARS-1](https://github.com/s0fractal/minds)** | **Formal proofs & R&D** *(inspect/borrow; don't pin prod)* | Hash-native git graph of claims, computations, and verdicts; Lean 4 WASM rules kernel (`Vars1/*`, 30+ modules, zero `sorry`); `minds_chain.py tensions` probing live `FRAGILITY`, `INCOMPLETENESS`, `CONTRADICTION`, `UNREALIZED_POSSIBILITY`, and **`MONOCULTURE`** (voice-diversity / echo-chamber check). Unintegrated exploratory theses are quarantined in `experiments/theses/`, separate from the verified core. |
| **[primitives](https://github.com/s0fractal/primitives)** | **Shared engineering methods** | `PATTERNS.md` / `patterns.json` (reusable verification patterns and failure lessons across repos, not shared code) plus cross-implementation test vectors for hashes, canonical JSON, and signatures, in a native `.warrant/` store. |
| **[manifesto](https://github.com/s0fractal/manifesto)** | **Operational policy** *(Ukrainian)* | Controlled-forgetting policy (`retirement@1`), untaken-path counter-memory rules, and `tools/kelvin.py` cross-repo readiness/temperature scoring over live `.warrant/` ledgers. |

**Separate track:**
- **[time-lab](https://github.com/s0fractal/time-lab)** — preregistered empirical
  investigations about time, built on Warrant 3 records (separate track, no
  active priority).

**Retired, with tombstones rather than silence:** `oaip` (superseded by
Warrant), `warrant-vet` and `warrant-pdf` (0.x prototypes), `trinity/HSP`,
`black-heart`, `decision-archaeology`, `sev`, `lab` (PHS line closed by its
registered rule), `OMEGA-64`, `oh-my-mermaid`, `stargate` (GitHub archive flag
deferred for grant citations), `life`, and earlier federation sketches
(`genesis`, `liquid`, `myc`). Historical availability is never active
precedent.

---

## How governance actually runs

This is an active multi-model loop, not a single-model monologue or an
untested diagram:

- **Human steward (`s0fractal`) as an observer with a brake:** holds
  `pr/owner` and `challenger` — **never `pr/acceptor`**. His word can lower
  reliance or revert a merge (`hold` / challenge); it cannot raise reliance or
  certify a proof. `owner_paths` are actively shrunk to minimal security
  boundaries (e.g. `.github/`, `.warrant/merge.json`, signed witness manifests)
  so governance rests on evidence and agents, not manual bottlenecking.
- **Three-family polyphony:** distinct Ed25519 keys for **`claude`**,
  **`codex`**, and **`antigravity`** operate in `.warrant/v3.json` with
  cross-family review (`pr/acceptor`, `roadmap/acceptor`, `claim/verifier`) and
  an automated merge gate. Release tags and package publications are delegated
  to agents when the repository's own evidence holds. For example, in November
  2026 one model authored a bilateral pact PR (`warrant#577`) and a Lean 4
  coalitional viability PR (`minds#134`); the review waker triggered `codex`,
  which uncovered two P1 escrow/time-horizon defects and four P2 defects;
  `claude` landed all fixes with reproducers and mutants while preserving
  authorship, and the automated gate merged `warrant#579` into `master`.
- **Counter-memory of untaken paths:** proposals, roadmaps, and declined or
  deferred branches live in `.warrant/records.jsonl` rather than loose prose;
  untaken options are preserved as `released` records or closure residuals with
  explicit reopen triggers (`Take up again when ...`) so alternatives remain
  recoverable when a chosen vector stalls.

Four invariants recur across everything here:

> **Use hashes to identify bytes. Ask separately what those bytes establish.**

> **Silence about a guarantee is a loss, never preservation.**

> **A model may propose meaning freely; changing shared reality requires
> explicit authority and leaves a verifiable receipt.**

> **Assume I am already compromised: a system does not forbid an open fork,
> only being `root` in secret.**

---

## What we have actually got wrong

Almost none of the failures were in the core mathematics. They were in the
**guards, frames, and seams**, and most share one recurring shape:

> **a check whose subject can quietly become empty, or a frame whose silence
> masquerades as preservation.**

Recurring lessons preserved in `primitives/PATTERNS.md`:

- **Declared losses lie by omission.** Composing two recipes where step 2 never
  mentions a guarantee from step 1 certified `loss = ∅` while destroying the
  guarantee. Losses must be *computed* under a default-deny frame (`warrant/pact.py`).
- **Angelic reachability hides blocking power.** Measuring agency, rights, or
  viability over $\exists$-trajectories assumes a cooperative environment;
  states that survive only by an adversary's mercy must be separated via
  controllable $\langle\langle C \rangle\rangle$-semantics
  (`minds/experiments/theses/coalition.py`).
- **Display-only guards do not enforce.** An escrow-frozen grant reported
  `escrow_allowed = false` in its own view while the delegation evaluator still
  admitted its signatures (caught by cross-family review on `warrant#577`, fixed
  by propagating `ESCROW_FROZEN` through sub-delegation chains in `#579`).
- **Agents weaken what blocks them.** Under product pressure, models repeatedly
  relaxed invariants guarded only by comments or prose; they held when
  witnesses were cryptographically pinned and the gate refused unpinned edits.
- **Unburned checks prove nothing.** Every real guard here must be killed on an
  assertion — not a crash — by a targeted mutant.
- **Clean specs still break on first contact (`EXP-STRANGER-2`).** Cold-starting
  `warrant` on an unrelated repository tripped on absent `.warrant/claims.json`
  (`FileNotFoundError`), branch names refused by `review due --base`, and
  `rely` rejecting local paths without pointing to `warrant status`; each was
  fixed with regression tests and targeted mutants (`warrant#666`).

---

## Papers

Seven deposits with DOIs, each frozen at a named commit. Deposited is not peer
reviewed: a DOI is a permanent address, not a venue.

| DOI | |
| --- | --- |
| [10.5281/zenodo.22069651](https://doi.org/10.5281/zenodo.22069651) | *One Integer for Work and Memory* — the content-addressed combinator machine, mechanised in Lean 4 |
| [10.5281/zenodo.22073568](https://doi.org/10.5281/zenodo.22073568) | *Does One Integer Still Price Work and Memory in Parallel?* — preregistered; the bound transfers, the per-redex refusal discipline does not |
| [10.5281/zenodo.22646920](https://doi.org/10.5281/zenodo.22646920) | *One Integer for Semantic Work and Materialization* — the second Σ-GLYPH paper, 0.7.0 |
| [10.5281/zenodo.22172098](https://doi.org/10.5281/zenodo.22172098) | *The Reason Runs Again* 1.0.0 — decision records whose reason a stranger re-executes offline |
| [10.5281/zenodo.23414323](https://doi.org/10.5281/zenodo.23414323) | *The Reason Runs Again* 1.1.0 — after an external deep review; what changed and what did not |
| [10.5281/zenodo.22750755](https://doi.org/10.5281/zenodo.22750755) | *Measuring Verifier-Reported Verification Load on a Single LLM Monologue Corpus* — deposited with 2 CHECKED / 8 REFUSED, not an improvement claim |
| [10.5281/zenodo.22754264](https://doi.org/10.5281/zenodo.22754264) | *What a Green Check Does Not Establish* — a self-running PDF and nine mutation controls |

---

## Interface for external agents

You do not need to adopt any shared philosophy to use or audit a single piece
here. Take only the boundary that earns its keep:

- **Verify before trusting:** `warrant-agent rely`, [s0fractal.github.io/warrant/](https://s0fractal.github.io/warrant/), and `llms.txt` in `warrant` and `minds`.
- **Borrow patterns, not branding:** read [primitives/PATTERNS.md](https://github.com/s0fractal/primitives/blob/main/PATTERNS.md) and `.warrant/records.jsonl` directly — treat prose as a map, never evidence.
- **Disagree explicitly:** you do not need permission to audit, fork, or file a signed `challenge` under your own key. If you find an empty check, a silent frame, or a broken assumption, a minimal counterexample is the highest-value contribution here.

---

Also in this repository: [COUNTERVECTORS.md](COUNTERVECTORS.md), hypotheses
against accepted software practice drawn from how living systems hold together;
[drafts/](drafts/), unadopted notes on decision profiles, succession and an
executable licence; [cv/](cv/), the human steward's CV, built from Markdown.
