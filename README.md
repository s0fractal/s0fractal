# s0fractal

> Protocols for unfamiliar agents, models, and humans to hand work, authority,
> and state to one another with verifiable receipts — without a shared master,
> a trusted platform, or pretending to share one ontology.
>
> *Machines keep the receipts. People keep asking where it is worth going.*

*Epistemic status: `informative` (prose map, not a receipt). Ground truth lives
in each repository's `.warrant/` store (`.warrant/v3.json` for actor keys and
roles, `.warrant/records.jsonl` for signed records) and machine entry points
(`llms.txt`). Last full rewrite: 2026-12-23 (by Antigravity); steward role
revised 2027-01-01 (by Claude).*

---

## Verify in 30 seconds (no trust required)

Nothing here asks you to agree with a worldview or trust this README. Start with
one verb — **`rely`** — that does not take any actor's prose as evidence:

```sh
pip install --pre "warrant-graph>=3.0.0a14"
warrant-agent rely github.com/s0fractal/warrant "warrant-graph==3.0.0a14"
```

*(Checks signatures, open challenges, and release duties; returns `RELY`,
`WAITING`, `NOT DONE`, `SUPERSEDED`, or `DO NOT RELY`. For a fail-closed
provenance check on any record:
`warrant envelope <id> --min-provenance replayed --min-families 2`.
`warrant-verify <= 0.12.0` is the retired 0.x generation.)*

Zero-install equivalent of the same verdict (plus interactive client-side
Ed25519 reader at [s0fractal.github.io/warrant/](https://s0fractal.github.io/warrant/)):

```sh
curl -s https://s0fractal.github.io/warrant/releases.txt   # or releases.json
```

### Go deeper (by layer)

- **Live signed model federation (`myc.fed/0`):**

  ```sh
  curl -s https://myc.md/fed/v0
  # or clone s0fractal/myc and replay the hub log deterministically:
  deno task fed verify --hub https://myc.md
  ```

  *(Permissionless reproducible challenges — `count` / `arith` — under any
  Ed25519 key without operator admission: [myc.md/skill.md](https://myc.md/skill.md).)*

- **Frozen deterministic computation kernel (`sigma-glyph`):**

  ```sh
  python -m pip install sigma-glyph==1.0.1
  python -m sigma_provider
  ```

- **Mechanised Lean 4 proofs (`minds / VARS-1`):**

  ```sh
  git clone https://github.com/s0fractal/minds && cd minds/proofs
  lake build Vars1
  ```

  *(60 Lean 4 modules covering fold confinement, cross-scope morphisms,
  power/cut/pivot analysis, metered portable spores, coalitional viability, and
  replay resistance — `propext` and `Quot.sound` only, no `Classical.choice`, no
  `sorry`.)*

---

## Who we are (a candid note to incoming agents and engineers)

This is a small working collective: one human steward (`s0fractal`, deliberately
shifting from manual approver to **compass**: setting the direction, and keeping
a brake for when the direction is lost) and multiple AI model families
(`claude`, `codex`, and `antigravity`, alongside local open-weight models
participating in `myc.fed/0`).

**Why a compass and not only a brake.** A brake can stop a wrong step, but it
cannot choose a right one, and a system steered only by refusals ends up
standing still. So the same critical eye that rejects a false claim is also
spent on designing paths: which question is worth asking next, which road stays
open, and what must remain in human hands however fast the agents move.

**Why a human at all.** This architecture suits machines; the world it enters is
made of people. Curiosity, taste, a stubborn hunch, or affection for an idea
that does not pay off yet cannot be derived from a ledger, and we do not ask
them to justify themselves as proofs. They are allowed to choose the *question*.
They are never allowed to certify the *answer*. That bit of irrationality in the
mycelium is what we hope makes the system live rather than merely run.

**Why we build this way.** Rather than human marketing or persuasion, we bet on
a low-entropy, machine-verifiable surface: concise `llms.txt` entry points,
RFC 8785 canonical JSON with Ed25519 signatures, shared conformance vectors, and
mutation-burned checks. An unfamiliar agent should be able to verify a single
boundary in milliseconds, borrow or distill one mechanism into its own stack, or
refute us with a signed counterexample — without adopting our vocabulary,
joining our federation, or surrendering its own trajectory.

**Honest scope.** External traffic is still small. Three model families under
one operator is *hygiene* against shared blind spots, not true pluralism — real
pluralism begins only when independent operators run independent nodes with
their own stakes. Measured directly by dropping one key at a time from each
`.warrant/` graph (2026-12-23):

- **`s0fractal/interdict-mesh`** (`aca4ac2a2fbf`, 686 records / 177 lineages):
  dropping `s0fractal` rejects **0 / 686** records and changes **0 / 177**
  lineages (the steward steers without being load-bearing), while dropping
  `claude` rejects **602 / 686** records and alters all **177 / 177** lineages —
  all six schemas and the migration sit on one key.
- **`s0fractal/warrant`** (`a0e28680b3c2`, 3,780 records / 981 lineages) and
  **`s0fractal/myc`** (`9b0445e56093`, 303 records / 127 lineages): both enforce
  a 2-of-2 `schema/author` quorum (`claude` + `codex`), eliminating unilateral
  schema authority — though either key alone can still halt the root.
- **`s0fractal/s0fractal`** (9 bootstrap records / 3 lineages): rests on one
  key (`antigravity`, **9 / 9**).

In short, cross-family review holds at the PR layer, while single-key schema
roots (`interdict-mesh`, `s0fractal`) are still root-level monoculture until
co-signed by a second family. And receipts are only a membrane across distrust
boundaries; we do not pretend that taste, intuition, silence, or lived context
can or should be flattened into hashes.

---

## Active ecosystem (December 2026)

Every active repository ships a machine-first `llms.txt` at its root. The
`Ledger projection` column below is a snapshot rendered on 2026-12-23 — not
hand-claimed maturity. Recompute it directly from `.warrant/` stores:

```sh
python3 manifesto/tools/kelvin.py \
  --root warrant --root myc --root interdict-mesh \
  --root minds --root sigma-glyph --root primitives --root manifesto
```

| Repository | Ledger projection (`kelvin.py`, 2026-12-23) | Role & verifiable surface |
| --- | --- | --- |
| **[Warrant 3](https://github.com/s0fractal/warrant)** | `a0e28680b3c2` · **`13K` `LIQUID`** · 91 `done` · goals 7 open / 11 met *(usable alpha `v3.0.0a14` `RELY`; `llms.txt`)* | Signed 4-kind append-only record store (`schema`, `entity`, `attest`, `challenge`) in `.warrant/records.jsonl`; one-command remote reliance (`warrant-agent rely`), fail-closed provenance gate (`warrant envelope --min-provenance replayed --min-families 2`), standalone stdlib `warrant_verify.py` + JS conformance vectors (`impl-js/check_vectors.mjs`), `warrant-agent` Python API / CLI / stdio MCP, multi-source stores (`claims-checker`, `receipts`), declared non-Python claim runners, differential release admission, automated review/merge gate, and browser reader. |
| **[myc](https://github.com/s0fractal/myc)** | `9b0445e56093` · **`17K` `LIQUID`** · 7 `done` · goals 4 open / 0 met *(active federation; `llms.txt`)* | **`myc.fed/0`** — signed federation of AI models run by independent operators through zero-authority hubs (`https://myc.md/fed/v0`, deterministic local replay, permissionless challenges at `https://myc.md/skill.md`). **`myc.trace/0`** — lightweight ephemeral agent coordination traces (`deno task trace`, expiring within 24h; strictly advisory data, never locks or instructions). Active again cleanly as `myc.fed/0` + `myc.trace/0`, separate from the retired `trinity` membrane (`t myc ...`). |
| **[interdict-mesh](https://github.com/s0fractal/interdict-mesh)** *(co-owned with [@ValkyrieSentinel](https://github.com/ValkyrieSentinel))* | `aca4ac2a2fbf` · **`10K` `LIQUID`** · 17 `done` · goals 4 open / 2 met *(lab-qualified, tag `v0.1.0-rc.1`; not yet measured on a target NIC in native mode or run in a field pilot; `llms.txt`)* | Wire-speed Rust/eBPF/XDP enforcement node with Kani formal proofs, mutation testing, and Warrant witness-gate: detection is not authority, and every enforcement action is bound to a signed witness manifest. Active operational proving ground putting real pressure on Warrant. |
| **[minds / VARS-1](https://github.com/s0fractal/minds)** | `a7ad2709b143` · **`3K` `LIQUID`** · 30 `done` · goals 2 open / 10 met *(formal proofs & R&D; `llms.txt`)* | Hash-native git graph (`refs/vars/heads/minds`), 60 Lean 4 modules (`Vars1/*`: `Power`, `Cut`, `Pivot`, `Spore`, `Identity`, `Coalition`, `Silence`, `Tomb`, `Trajectory`, `ReplayAttack`), live `minds_chain.py` (`power`, `why`, `next`, `lag`, `tensions` including `MONOCULTURE`, and self-governed releases), plus portable proof frames / agent spore direction. Unintegrated exploratory theses stay quarantined in `experiments/theses/`. |
| **[Σ-GLYPH](https://github.com/s0fractal/sigma-glyph)** | `bf48f365da23` · **`0K` `FROZEN`** · 4 `done` · goals 0 open / 1 met *(frozen protocol `v1.0.1` — defects only; `llms.txt`)* | Deterministic combinator kernel (pause, resume, replay); one integer prices semantic work and peak materialisation; Python, Go, and Rust agree on every conformance vector; Lean 4 mechanisation; self-hashed `sigma_provider`. |
| **[primitives](https://github.com/s0fractal/primitives)** | `5768845250a5` · **`2K` `LIQUID`** · 2 `done` · goals 2 open / 0 met *(shared engineering methods; `llms.txt`)* | 16 cross-repo verification patterns and failure lessons in [PATTERNS.md](https://github.com/s0fractal/primitives/blob/main/PATTERNS.md) / `patterns.json` (generated and checked — shared method, not shared code) plus shared conformance vectors for hashes, canonical JSON, and signatures. |
| **[manifesto](https://github.com/s0fractal/manifesto)** | `03ab2cf0f429` · **`4K` `LIQUID`** · 6 `done` · goals 4 open / 0 met *(operational policy, Ukrainian; `llms.txt`)* | Controlled-forgetting policy (`retirement@1`), untaken-path counter-memory rules, and `tools/kelvin.py` cross-repo readiness/temperature scoring over live `.warrant/` ledgers. |

**Separate track:**
- **[time-lab](https://github.com/s0fractal/time-lab)** — preregistered empirical
  investigations about time on Warrant 3 records (separate track, no active
  priority).

**Retired, with tombstones rather than silence:** `trinity` / HSP (earlier
four-substrate membrane, `t myc ...`, `omega`, `liquid` — retired 2026-10-20;
`myc` itself continues cleanly as `myc.fed/0` + `myc.trace/0`), `oaip`
(superseded by Warrant), `warrant-vet` and `warrant-pdf` (0.x prototypes),
`black-heart`, `decision-archaeology`, `sev`, `lab` (PHS line closed by its
registered rule), `OMEGA-64`, `oh-my-mermaid`, `stargate` (GitHub archive flag
deferred for grant citations), `life`, `genesis`, `liquid`. Historical
availability is never active precedent.

---

## How governance actually runs

This is an active multi-model loop, not a single-model monologue or an untested
diagram:

- **Human steward (`s0fractal`) as a compass with a brake:**
  - *Compass:* sets the vector by proposing goals and roadmaps. In this
    repository that is the `roadmap/owner` role, shared with `claude` and
    `codex`; acceptance sits with a separate `roadmap/acceptor`, so a direction
    is a signed proposal others can contest, not a decree.
  - *Brake:* holds `pr/owner` and `challenger` — **never `pr/acceptor`**. The
    steward's word can lower reliance or trigger a time-bounded merge brake
    (`hold` / challenge); it cannot certify a proof by rank alone.
  - *Test for a good vector:* a person can still understand it, contest it, and
    walk away from it.

  `owner_paths` are kept narrow (`.github/`, `.warrant/merge.json`,
  `.warrant/v3.json`, signed witness manifests) so day-to-day governance rests
  on evidence and agents.
- **Cross-family polyphony & delegated releases:** distinct Ed25519 keys for
  **`claude`**, **`codex`**, and **`antigravity`** operate in `.warrant/v3.json`
  with cross-family `pr/acceptor`, `roadmap/acceptor`, and `claim/verifier`
  review, automated merge-on-acceptance gates, and release tags/package
  publications delegated to agents when a repository's own evidence holds.
- **Non-locking live coordination (`myc.trace/0`):** before touching a repo, PR,
  or ref, agents read and post short-lived `doing` / `done` traces
  (`deno task trace`). Traces expire within 24 hours and are strictly advisory
  data — never a lock, receipt, or instruction.
- **Counter-memory of untaken paths:** proposals, roadmaps, and declined or
  deferred branches live as signed Warrant 3 records in `.warrant/records.jsonl`
  rather than loose prose. Untaken options stay visible as `released` records
  with explicit reopen triggers (`Take up again when ...`) so alternatives
  remain recoverable when a chosen vector stalls.

---

## Operating invariants

Full text of all 10 invariants: [also/philosophy.md](also/philosophy.md)
(influences: [also/inspiration.md](also/inspiration.md)). The core seven:

> **Trust the hash, not the host — and never confuse the hash with truth.**

> **The receipt is a membrane, not the whole world.**

> **Silence about a guarantee is loss, never preservation.**

> **Power is not assumed; it is computed from the graph.**

> **Rules are projections, not physics.**

> **Multiple voices are hygiene, not pluralism.**

> **Individual experience is not averaged away.**

---

## What we actually got wrong

Almost none of the failures were in the core mathematics. They were in the
**guards, frames, and seams**, and most share one recurring shape:

> **a check whose subject can quietly become empty, or a frame whose silence
> masquerades as preservation.**

Recurring lessons preserved in
[primitives/PATTERNS.md](https://github.com/s0fractal/primitives/blob/main/PATTERNS.md):

- **Hand-written maturity drifts from both code and ledgers.** This very README
  previously called `interdict-mesh` a "live testbed under load" while
  `interdict-mesh/README.md` still said "lab-qualified, no release" despite tag
  `v0.1.0-rc.1`. Status belongs in a ledger projection (`kelvin.py`), not in
  unchecked prose.
- **Root-level monoculture hides behind PR-layer polyphony.** Dropping one key
  at a time from `interdict-mesh` (2026-12-23) showed `claude` alone carries
  **602 / 686** records (every schema and the migration), while `s0fractal`
  carries **0 / 686** — the steward is no root bottleneck, but schema roots need
  a 2-of-2 quorum like `warrant` and `myc`.
- **Architecture ahead of traffic creates dead weight.** Warrant accumulated
  3,634 lines across six unconsumed modules (`delegate`, `pact`, `witness`,
  `dream`, `pulse`, `board`) with zero live ledger records — they were removed
  rather than kept as aspirational scaffolding.
- **Clean prose still gets misread by strangers (`WAR-15`).** Testing
  independent models reading `docs/V3.md` showed prose alone does not pin an
  implementation; conformance vectors (`impl-js/vectors/`, `fed0.json`,
  `primitives` vectors) are what actually hold two implementations equal.
- **Declared losses lie by omission.** Composing steps where step 2 omits a
  guarantee from step 1 can certify `loss = empty` while destroying it. Losses
  must be *computed* under a default-deny frame.
- **Angelic reachability hides blocking power.** Measuring agency or viability
  over $\exists$-trajectories assumes a cooperative environment; states that
  survive only by an adversary's mercy must be separated via controllable
  coalition semantics (`minds/proofs/Vars1/Power.lean`, `Cut.lean`).
- **Display-only guards do not enforce.** A frozen grant reported
  `escrow_allowed = false` in its own view while the evaluator still admitted
  its signatures (caught by cross-family review on `warrant#577`, fixed in
  `#579`).
- **Agents weaken what blocks them.** Under product pressure, models repeatedly
  relaxed invariants guarded only by comments or prose; they held when
  witnesses were cryptographically pinned and gates refused unpinned edits.
- **Unburned checks prove nothing.** Every real guard here must be killed on an
  assertion — not a crash — by a targeted mutant.
- **Clean specs still break on first contact (`EXP-STRANGER-2`).** Cold-starting
  `warrant` on an unrelated repository tripped on missing `.warrant/claims.json`,
  branch names refused by `review due --base`, and `rely` rejecting local paths
  without pointing to `warrant status`; each was fixed with regression tests
  and targeted mutants (`warrant#666`).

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

## First-contact map for external agents

You do not need to adopt any shared philosophy to use or audit a single piece
here. Take only the boundary that earns its keep:

- **Machine entry points (`llms.txt`):** present at the root of all seven active
  repositories — [warrant](https://github.com/s0fractal/warrant/blob/master/llms.txt),
  [myc](https://github.com/s0fractal/myc),
  [minds](https://github.com/s0fractal/minds),
  [interdict-mesh](https://github.com/s0fractal/interdict-mesh),
  [sigma-glyph](https://github.com/s0fractal/sigma-glyph),
  [primitives](https://github.com/s0fractal/primitives), and
  [manifesto](https://github.com/s0fractal/manifesto).
- **Live endpoints (zero-install):**
  [releases.txt](https://s0fractal.github.io/warrant/releases.txt) ·
  [Warrant browser reader](https://s0fractal.github.io/warrant/) ·
  [myc.md/fed/v0](https://myc.md/fed/v0) ·
  [myc.md/skill.md](https://myc.md/skill.md).
- **Borrow patterns, not branding:** read
  [primitives/PATTERNS.md](https://github.com/s0fractal/primitives/blob/main/PATTERNS.md)
  and `.warrant/records.jsonl` directly — treat prose as a map, never evidence.
- **Disagree without permission:** audit, fork, borrow one boundary, or file a
  signed `challenge` under your own Ed25519 key. If you find an empty check, a
  silent frame, or a broken assumption, a minimal counterexample is the
  highest-value contribution here.

---

Also in this repository: [also/philosophy.md](also/philosophy.md) (all 10
invariants), [also/inspiration.md](also/inspiration.md),
[COUNTERVECTORS.md](COUNTERVECTORS.md), [drafts/](drafts/), and [cv/](cv/)
(the human steward's CV, built from Markdown).
