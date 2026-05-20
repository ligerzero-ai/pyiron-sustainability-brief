# Sustainable Code Ingestion in the pyiron Ecosystem

**A stakeholder brief on agent-assisted, spec-driven integration of legacy and third-party scientific software into the [pyiron](https://pyiron.org) workflow framework.**

*Author: Han Mai ([@ligerzero-ai](https://github.com/ligerzero-ai)), Max-Planck-Institut für Nachhaltige Materialien (MPI-SusMat) · 2026-05-20 · License: [CC BY 4.0](./LICENSE)*

---

## TL;DR

Bringing third-party scientific codes (e.g. [`oekosheri/GB_code`](https://github.com/oekosheri/GB_code)) or algorithms reconstructed from primary literature (e.g. a new hexagonal grain-boundary generator) into [`pyiron/pyiron_workflow_atomistics`](https://github.com/pyiron/pyiron_workflow_atomistics) used to be ad-hoc and contributor-dependent. With the **superpowers** agentic workflow, every ingestion now produces a chain of dated, version-controlled artefacts — design spec, implementation plan, tests, verification log, integration PR — that any future maintainer (human or agent) can audit, resume, or extend. This brief explains the workflow and its sustainability story.

---

## The end-to-end workflow

```mermaid
flowchart LR
    A["<b>Source</b><br/>OSS package<br/>or legacy paper"] --> B["<b>Brainstorm</b><br/>scope &amp; constraints<br/>(superpowers skill)"]
    B --> C["<b>Spec</b><br/>docs/superpowers/specs/<br/>YYYY-MM-DD-*.md"]
    C --> D["<b>Plan</b><br/>step-by-step<br/>implementation plan"]
    D --> E["<b>TDD loop</b><br/>red → green → refactor"]
    E --> F["<b>Verify</b><br/>evidence before<br/>completion"]
    F --> G["<b>Integrate</b><br/>pyiron_workflow node<br/>+ PR + CI"]
    G --> H["<b>Release</b><br/>conda-forge<br/>feedstock"]

    classDef artefact fill:#e8f4ff,stroke:#1f6feb,color:#0d1117;
    classDef gate fill:#fff8e1,stroke:#bf8700,color:#0d1117;
    class C,D,E,F,G,H artefact
    class B gate
```

Each box is a **persistent artefact in git**, not a meeting outcome or a contributor's memory. That is the core sustainability property.

---

## Stage 1 — Source

Two on-ramps feed the same pipeline:

1. **Existing open-source package.** Example: `oekosheri/GB_code`, a published grain-boundary generator. The ingestion task is *adaptation* — wrapping its CLI/API in a pyiron workflow node, normalising I/O to ASE/`pyiron_atomistics` objects, and capturing its scientific assumptions in tests.
2. **Algorithm reconstructed from literature.** Example: a hexagonal grain-boundary generator implemented from the geometric construction in an older paper that never shipped runnable code. The ingestion task additionally includes a *reference implementation* and a *numerical regression baseline* before the wrapping step.

Both on-ramps converge on the same downstream workflow, because both produce the same artefact shape: a Python entry point with documented inputs, outputs, and an executable verification plan.

---

## Stage 2 — Brainstorm and spec

```mermaid
flowchart TD
    U["User states intent<br/>(e.g. 'ingest GB_code')"] --> BS["<b>brainstorming</b> skill<br/>one question at a time"]
    BS --> Q1["Purpose<br/>&amp; success criteria"]
    BS --> Q2["Constraints<br/>(deps, license, perf)"]
    BS --> Q3["Boundaries<br/>(what's <i>not</i> in scope)"]
    Q1 & Q2 & Q3 --> APPR["2–3 approaches<br/>with trade-offs"]
    APPR --> DEC{"User<br/>approves?"}
    DEC -- "no" --> BS
    DEC -- "yes" --> SPEC["<b>Design spec</b><br/>committed to<br/>docs/superpowers/specs/"]
    SPEC --> REV["User reviews<br/>written spec"]
    REV --> NEXT["→ Stage 3"]

    classDef art fill:#e8f4ff,stroke:#1f6feb;
    class SPEC art
```

The `superpowers:brainstorming` skill enforces a deliberate, single-threaded dialogue: one clarifying question at a time, propose alternatives before settling, and **gate implementation on a written, dated design document**. The spec lives at `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` in the target repository. For a government stakeholder, this is the equivalent of a requirements document — auditable, signed-off, and frozen in version control before any code is written.

---

## Stage 3 — Plan, TDD, verify

```mermaid
flowchart LR
    SPEC["Approved spec"] --> PLAN["<b>writing-plans</b><br/>numbered steps<br/>+ checkpoints"]
    PLAN --> RED["Write failing test<br/>(red)"]
    RED --> GREEN["Minimal code<br/>to pass (green)"]
    GREEN --> REF["Refactor"]
    REF --> NEXT{"More<br/>steps?"}
    NEXT -- "yes" --> RED
    NEXT -- "no" --> VER["<b>verification-before-completion</b><br/>run full suite, capture output"]
    VER --> OK{"All<br/>green?"}
    OK -- "no" --> RED
    OK -- "yes" --> CR["<b>requesting-code-review</b><br/>independent agent or human"]

    classDef art fill:#e8f4ff,stroke:#1f6feb;
    classDef gate fill:#fff8e1,stroke:#bf8700;
    class PLAN art
    class VER,CR gate
```

The plan is itself a committed artefact — a numbered checklist a reviewer can tick through. `test-driven-development` then forces the red-green-refactor discipline that produces tests *before* implementation, so the test suite encodes the spec rather than the code's accidental behaviour. `verification-before-completion` requires the agent to **run the verification commands and quote the output** before claiming the task is done; assertions without evidence are explicitly disallowed.

For ingestions of scientific code, this is where numerical regression baselines (energies, geometries, symmetry counts) get pinned, so that future refactors cannot silently drift the science.

---

## Stage 4 — Integration into pyiron

The verified module is wired into `pyiron_workflow_atomistics` as a typed workflow node. The PR carries the spec, the plan, the tests, and the verification log together — a reviewer reads them in order and never has to reconstruct context from chat history. CI runs the suite on each push; conda-forge feedstock automation ships the release.

For `GB_code`, that node is a thin adapter exposing the upstream generator as a `pyiron_workflow` node consuming standard structure inputs and emitting an ASE `Atoms` object plus provenance metadata. For the planned hexagonal-GB generator, the same node interface will host the reconstructed algorithm — the framework absorbs the new capability without bespoke glue.

---

## Sustainability and compliance story

The artefact chain — **spec → plan → tests → verification log → PR** — has four properties that matter to a government stakeholder evaluating long-term software risk:

1. **Auditability.** Every decision is dated, attributed, and frozen in git. A future reviewer can reconstruct *why* a function exists, not just *what* it does.
2. **Resumability.** Work can be picked up by a different contributor or a different agent, weeks or years later, because the spec and plan are self-contained and the tests describe expected behaviour executably.
3. **Compliance with spec.** TDD plus evidence-gated verification means the shipped code provably satisfies the written requirements, rather than approximating them.
4. **Maintainability under personnel change.** The pipeline does not depend on any single contributor's memory or local environment — the same workflow runs whether the original author is available or not.

This is what makes a small, university-scale project like a hexagonal-GB generator a safe investment for a public funder: the cost of integration is bounded, the result is reviewable, and the maintenance cost stays low across the project's lifetime.

---

## Pointers

- pyiron framework: <https://pyiron.org>
- Atomistic workflow nodes: <https://github.com/pyiron/pyiron_workflow_atomistics>
- Example upstream ingestion target: <https://github.com/oekosheri/GB_code>
- Superpowers skill collection (Claude Code plugin): <https://github.com/obra/superpowers>
