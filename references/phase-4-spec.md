---
artifact: reference
phase: 4
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
  - "[[ARCHITECTURE]]"
---
# Phase 4 — Spec

## What Phase 4 Is For

Phase 4 receives a completed [[ARCHITECTURE|architecture]] document and packages every commitment it contains into the level of detail a producer needs to author correctly. The architecture resolved structural questions and named what exists; the [[SPEC|spec]] closes the gap between "this file exists with this purpose" and "this file has these sections, these fields, these conventions, and these failure modes." After Phase 4, a producer can begin work without deriving any structural decisions on their own.

Phase 4 is inward-facing throughout. Its artifacts are consumed by build-time Claude instances, not by operators or end users. That register shapes how the spec is written: structured fields and tables where substance allows, explanatory prose only where it calibrates the judgment the consumer needs to make. A spec that reads like operator documentation has been written in the wrong register.

The interrogator runs first. Before any content is drafted, it checks each spec commitment against its grounding in the architecture. Where architecture already resolves a question, the spec packages that resolution without inventing alternatives. Where the architecture leaves something open, the spec names the downstream phase that closes it — the spec does not invent resolutions that upstream phases did not commit.

---

## Descent from Architecture

The organizing principle of Phase 4 is that every architectural commitment maps to a spec entry. No spec content originates outside the architecture. This is not a consistency check performed at the end — it is the operating logic of the phase from the start.

Why this matters: a spec that introduces content without architecture grounding gives the Phase 6 producer two authorities to choose between. When the spec says something the architecture does not support, the producer has no way to know which document to trust. The descent relationship needs to be unambiguous so the producer can proceed without resolving an authority conflict.

**Auditability requirement:** The mapping runs in both directions. A reader tracing downward from an architecture section should find the spec section that packages it. A reader tracing upward from a spec section should find the architecture commitment it descends from. This bidirectionality is what makes the mapping auditable rather than merely claimed. When Phase 4 closes, a reviewer checking each architecture section finds the spec section that addresses it; when they check each spec section, they can point at the architecture that grounds it.

The auditability requirement extends to what is explicitly excluded. Architecture sections marked "out of scope" should produce corresponding exclusions in the spec — not silence, but an explicit acknowledgment that the architecture declined to commit this and the downstream phase that decides it is named.

---

## What the Spec Commits

### All files in the skill directory

The architecture committed a skill directory structure with two subdirectories: `references/` and `assets/`. The spec commits specifications for every file in both. Silence about a committed file is a gap — the producer has no standard to author against.

For files in `references/`, the spec commits: purpose, required sections, field semantics, what the file must address, and what it must not prescribe. Each must-not-prescribe entry names why — the producer has no way to avoid the prohibited content if they do not understand what makes it harmful.

For files in `assets/`, the spec commits: whether the asset is a structural template (stamped with blanks filled) or an authoring-instructions asset (instructions a downstream Claude instance follows). The authoring register differs between these two categories, and the spec makes the distinction explicit for each asset.

### Execution Configuration

Every spec includes an Execution Configuration section. This section commits the runtime inputs the coordinator confirms with the operator at session start — fields the coordinator cannot fill from the spec or upstream artifacts, and must receive from the operator before spawning begins.

Schema for each entry: field name, type (how it is obtained — prompted, pre-committed, computed), default value if any, and notes explaining what the field gates or what it feeds.

Fields with no default are blocking. The coordinator does not spawn against any work package until all blocking fields are confirmed. The spec makes this explicit per field so the coordinator does not have to infer which gaps are blocking versus advisory.

### Spec-level test plan

The spec includes a test plan descending from the release-level test plan. Spec-level rows check reference-file and asset content correctness — they gate Phase 4 closure, not release validation and not build-loop iteration. These are parallel planes of checking, not nested ones.

Each spec-level test plan row traces to the architecture section or spec section that commits the standard being checked. Mechanism checks (trigger rate, routing, interrogator-before-production) belong to the Phase 5 eval suite, not here.

### Phase 5 terminal artifact structure

The spec commits the structure of what Phase 5 produces, with enough schema and field-level detail that the calibrator can size work packages against it. This includes: the operator-facing `work-instructions.md` artifact, the machine-readable `execution-plan.json` with full field schema and rules, and the work package file schema with all required sections and field rules.

The calibrator needs this material to distinguish executor types, understand what each work package file requires, and size packages against specific executor definitions. A Phase 5 terminal artifact structure that names files without committing schemas leaves the calibrator guessing at sizing.

---

## Roles in Phase 4

**Interrogator:** Runs first. Checks each spec commitment against its grounding in the architecture before any content is drafted. Translates any architectural ambiguity into a targeted question in operator register. The interrogator does not draft around gaps — a gap that cannot be answered from the architecture or from upstream artifacts becomes a question, not an inference.

**Scribe:** Not active. Spec artifacts are inward-facing; the scribe register applies to outward-facing artifacts authored for operator and end-user consumption.

**Calibrator:** Not active. Calibrator sizing runs during Phase 5 decomposition.

---

## Operating Procedure

Phase 4 runs as a single seated session. The structure is:

1. **Interrogator sweep.** Before drafting, review the architecture document section by section. For each architectural commitment, confirm the spec will have an entry that packages it. Flag any architecture section where the commitment is under-resolved — where the spec would need to invent something the architecture did not commit. Surface gaps as targeted questions; do not infer past them.

2. **Draft the spec body.** Working from the architecture downward, author spec sections that package each commitment. The four-part rhythm applies: opener (what this section is for), substance (the committed content), bounds-and-gaps (what is not committed here and where it lives), terminal (what closure looks like for this section). Section structure beyond this rhythm follows from what the release's architecture actually commits — the rhythm is the skeleton, not the prescribed outline.

3. **Execution Configuration section.** Enumerate runtime inputs separately from content specs. Apply the blocking/non-blocking distinction explicitly per field.

4. **Spec-level test plan.** Author test plan rows tracing to architecture and spec sections. Mark each row pending.

5. **Phase 5 terminal artifact structure.** Commit schemas with field-level detail sufficient for calibrator sizing. Work package file schema is required.

6. **Descent audit.** Before closing, trace both directions: each architecture section to its spec entry, each spec section to its architecture grounding. Gaps in either direction prevent closure.

---

## Phase 4 Closes When

The spec is ready for Phase 5 when all of these hold:

- Every architectural commitment in the architecture maps to a spec entry. Auditable in both directions: each architecture section has a corresponding spec section, and each spec section has architecture grounding.
- Reference file specifications cover every file committed in the architecture's `references/` directory — must-address lists, must-not-prescribe constraints, and source citations per file.
- Asset template specifications cover every file committed in the architecture's `assets/` directory — structural templates and authoring-instruction assets distinguished, register requirements explicit per asset.
- Execution Configuration section is complete: all runtime inputs enumerated, blocking fields marked, defaults noted.
- Phase 5 terminal artifact structure is committed with field-level schema for `work-instructions.md`, `execution-plan.json`, and work package files.
- Spec-level test plan rows are authored and traced to architecture/spec sections.
- Status flips from `draft` to `approved` after operator review.

Phase 5 begins on approval. The first Phase 5 work draws from the Role Definitions failure examples to author the eval suite, then decomposes against the Phase 5 terminal artifact structure the spec committed.

---

## Handoff to Phase 5

Phase 5 inherits:

- The full spec, approved and closed, as the primary source of decomposition authority.
- The Phase 5 terminal artifact structure section — the schema Phase 5 must conform to when producing `work-instructions.md`, `execution-plan.json`, and work package files.
- The spec-level test plan, which Phase 5's executor definitions and work packages will need to account for.
- The Execution Configuration section, which the coordinator reads at session start in Phase 6.

Phase 5 does not re-derive structural decisions from the architecture. Architecture-level questions that landed in the spec are closed. If Phase 5's calibrator encounters something the spec under-resolves, that surfaces as an escalation pointing back to Phase 4, not as a local sizing decision.
