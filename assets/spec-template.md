# Spec Authoring Guide

## What a spec is for

The architecture document resolves structural questions. It makes commitments: which files live where, which roles run when, how the build loop terminates, which tier targets which phase. But architectural commitments operate at the level of decisions, not at the level of instructions to a producer who has never seen the project.

The spec bridges that gap. Its job is to package architecture into executable form — to take every architectural commitment and specify it to the level of detail a producer needs to author correctly. Structure, field semantics, required sections, failure modes, cross-reference conventions: the spec commits these so the producer can author without having to infer.

The spec does not author the skill artifacts. It specifies them. The spec closes when every architecture commitment has been packaged into a spec entry; the producer opens when the spec closes.

This means the spec is read by build-time Claude, not by operators. It is inward-facing throughout — structured fields and tables where substance allows, explanatory prose only where it calibrates judgment the producer needs to make. The register of a concept document, which a cold human reader receives, is the wrong register here. The spec is instruction to a machine; it writes accordingly.

## Descent from architecture

Every spec section descends from an architecture commitment. The spec does not originate content.

This matters because the spec's consumer — the producer — needs to know that spec entries are authoritative packaging of upstream decisions, not the spec author's interpretation of what would be useful. If a spec section has no upstream root in the architecture, it either names something the architecture forgot to commit (which is an architecture gap, not a spec addition) or it exceeds the spec's brief.

A downstream reader checking the spec against the architecture should find a clear correspondence: each architecture section maps to at least one spec section that packages it. The mapping does not have to be one-to-one — architecture commits structures at a high level and the spec may elaborate them across multiple sections — but the traceability must hold. A spec section with no upstream architecture root is a signal worth pausing on.

When the architecture has left something to Phase 4 to commit — the architecture's "out of scope" section will name these explicitly — the spec resolves them. These are legitimate spec-originated decisions, but they are a distinct category: the spec is not extending architecture, it is filling the gaps the architecture deliberately left for spec to fill.

## What every spec section needs to do

The spec covers the full scope of what the architecture committed. The architecture names every file in the skill directory — every reference file, every asset. The spec commits specifications for all of them: required sections, field semantics, what the file must address and must not prescribe. A producer reading the spec should never have to infer the shape of an artifact from context; the spec makes it explicit.

For reference files — the files in `references/` that get loaded when a phase is invoked — the spec commits what the file must address and what it must not prescribe. Must-address items are the content the file must deliver to be correct. Must-not-prescribe items are the boundaries: things that are release-specific, project-specific, or belong to a different phase. The spec names sources so the producer knows which upstream artifacts to consult for each file.

For asset templates — the files in `assets/` that get stamped into downstream projects — the spec commits frontmatter fields, required body sections with field-level guidance, and field rules governing the sections. The register here is different: asset templates will be read by operators and downstream Claude instances, so the spec's guidance for them is about what those audiences need.

The asset/reference distinction matters: templates that get stamped live in `assets/`; instructions that get loaded live in `references/`. A file that downstream Phase 2 stamps into a project belongs in assets even if it contains instructions — because it is stamped, not loaded. Getting this categorization right is what makes the reference topology hold.

## The four-part rhythm

The spec follows a four-part rhythm across its sections. This rhythm is structural, not prescriptive — it describes the shape that naturally emerges from the spec's job, not a required outline.

**Opener:** What this part of the spec is packaging. What the corresponding architecture commitment is, stated plainly. The producer reading this should know immediately what decision upstream made and why the spec section exists.

**Substance:** The commitments themselves. Field schemas, required sections, must-address lists, field rules. This is where the spec does its work. Tables where structure is the primary thing; prose where judgment calibration is the primary thing.

**Bounds and gaps:** What the spec does not commit and why. What follows from the release's architecture (and therefore is not the spec's to prescribe). What the producer should not invent. What fields are release-specific and will be filled by downstream projects rather than committed here. Being explicit about the boundaries is itself a form of specification — it prevents the producer from making decisions that belong elsewhere.

**Terminal:** Phase closes when conditions. What observable conditions confirm this section is complete. What a reviewer checking the spec can verify.

Not every section will have all four parts in equal weight. Architecture sections with no bounds worth naming can leave that part brief. But if a section has no terminal conditions, it is incomplete — the producer cannot tell when the work is done.

## The Execution Configuration section

Every spec includes an Execution Configuration section. This section commits runtime inputs the coordinator confirms with the operator at session start before any spawning begins.

Why this exists: the coordinator's session-start checklist needs to know exactly which fields to confirm with the operator and exactly which fields are blocking. If a required credential has no default value, the coordinator cannot spawn until the operator provides it. The spec commits this so the coordinator's `CLAUDE.md` can reference it explicitly — the fields enumerated here are the fields `CLAUDE.md` commits to confirming at session start.

The Execution Configuration section uses a specific schema:

| Field | Type | Default | Notes |
|---|---|---|---|
| `<field name>` | `Prompted at session start` | `<default value or —>` | `<what the field governs and where it is used>` |

Field rules:
- **Type** is the mechanism of collection: `Prompted at session start` means the coordinator asks the operator directly. If a field is read from an environment variable or a configuration file, name that mechanism here instead.
- **Default** is the value the coordinator uses if the operator does not specify. A dash (`—`) means no default — the field is blocking. The coordinator does not spawn until the operator confirms a value.
- **Notes** explains what the field governs and where it flows downstream. If a field controls where Todoist tasks land, say so. If a field is an API key, name which service.

The blocking/non-blocking distinction is the load-bearing content of this section. A coordinator reading `CLAUDE.md` needs to know which fields it can proceed without (using the default) and which fields halt the session until confirmed. The spec makes this unambiguous so `CLAUDE.md` can make it unambiguous in turn.

Fields in Execution Configuration are the complete set of runtime inputs for this release. If a field the coordinator needs is not in this section, either it belongs here and was omitted (a spec gap) or it is a configuration detail that does not require operator confirmation (and therefore does not belong here). The boundary between these two cases requires judgment, and the spec author must exercise it.

## Phase 5 terminal artifact structure

Phase 5 produces the decomposition tree and eval suite that Phase 6 executes against. The spec commits what Phase 5 produces in enough detail that the calibrator can size work packages against it. This section is not decorative — the calibrator reads it when deciding how to decompose.

Phase 5 produces three types of artifact: the operator-facing work instructions document, the machine-readable execution plan, and the individual work package files. The spec commits each.

**Work instructions.** This is what the operator reviews at the Phase 5 gate. The spec commits its frontmatter schema and its required body sections. The body sections need to be described at the level of what each section delivers — not just named, but explained: what the operator needs to see in this section to approve the plan, what detail level satisfies the gate.

**Execution plan.** This is what the coordinator reads to operate Phase 6. The spec commits the full JSON schema: the release-level wrapper, the task structure, the work package fields within each task. Every field in the schema needs its semantics committed: what values are valid, what an empty array means, which fields are required versus optional, which fields gate coordinator behavior.

The work package fields the spec must commit include: `id` (format and uniqueness scope), `type` (the `machine | human` distinction that drives coordinator routing), `executor` (subagent name or human), `file` (path to the work package file), `dependencies` (which work packages must close before this one begins), `iteration_bound` (the per-package limit on producer/supervisor cycles; required for machine packages), and `test_plan_entries` (which test plan rows this package pays off).

The `iteration_bound` field specifically is why this section matters to the calibrator: the calibrator is sizing work packages against what an executor can accomplish in one atomic operation, and the iteration bound is the safety net that catches runaway loops when that sizing is wrong. If the spec does not commit what iteration_bound means and how it is used, the calibrator cannot reason about it.

**Work package files.** Each work package gets a file that the producer and supervisor read. The spec commits the file schema: frontmatter fields, required body sections, additional sections for machine-only versus human-only packages, and field rules. This is the most detailed part of the terminal artifact structure because it is the most directly consumed — every producer spawn and every supervisor spawn reads a work package file.

The machine/human split matters here. Machine work packages are consumed by subagent spawns. Human work packages are consumed by Todoist tasks and then by the operator. The required sections differ: machine packages need a Supervisor Standard section (making the gating explicit) and Escalation Conditions (naming what triggers escalation versus rework). Human packages need Verification Steps. The spec commits this difference so Phase 5 knows exactly what to author into each package type.

## Phase 4 closes when

The spec closes when:
- Every architectural commitment in the architecture document maps to a spec entry. Auditable: a reader checking each architecture section finds the spec section that packages it.
- Reference file specifications cover every file in the architecture's `references/` directory.
- Asset template specifications cover every file in the architecture's `assets/` directory.
- The Execution Configuration section is complete: every runtime input enumerated, every blocking field marked with no default.
- The Phase 5 terminal artifact structure is committed with schema and field-level rules sufficient for the calibrator to size work packages against it — including the work package file schema, the execution plan JSON schema, and the work instructions body sections.
- Status flips from `draft` to `approved` after operator review.

Phase 5 begins on approval. Phase 5's first work is the eval suite, authored against the spec's role definitions failure examples, then decomposition against the Phase 5 terminal artifact structure committed here.
