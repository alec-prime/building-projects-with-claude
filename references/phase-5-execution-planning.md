---
artifact: phase-reference
phase: 5
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
---
# Phase 5 — Execution Planning

## Purpose

Phase 5 converts a [[SPEC|spec]] into something a coordinator can execute without planning further. The spec commits what artifacts to produce and to what standard. Phase 5 commits who produces each piece, in what order, against what criteria, and at what granularity. It also authors the eval suite the Phase 6 supervisor will run against producer output — meaning Phase 5 is where the build's quality gate gets specified, not just where the work gets organized.

The distinction matters because decomposition without eval authoring leaves Phase 6 with undefined pass conditions. A supervisor that cannot form a verdict without inventing criteria will either invent them — producing inconsistent gating — or escalate immediately. Phase 5 prevents that by delivering the supervisor's standard alongside the work packages.

What Phase 5 does not do: run any execution, author any skill content, or make design decisions the spec did not commit. Decomposition that introduces new design choices is a signal that upstream artifacts need amendment, not that Phase 5 should resolve the gap.

---

## Roles

Two roles run in Phase 5:

- **Interrogator** — runs first, before decomposition begins. Checks the spec against upstream grounding before any work packages are authored. If the spec carries an ungrounded commitment, decomposing against it produces a tree of work packages built on a gap. The interrogator surfaces this before Phase 5 produces anything.
- **Calibrator** — runs during decomposition. Sizes every work package against the executor who will run it, using the context that executor will actually have.

The scribe does not run in Phase 5. Phase 5 artifacts are inward-facing; science-communicator register does not apply.

---

## Calibrator in Phase 5

The calibrator's operating question is: *Is this work package sized for the executor who will run it, against the context the executor will have?*

Sizing requires knowing what the executor is and what context it enters the work package with. The calibrator consults the release's `CLAUDE.md` and `.claude/agents/` definitions — not intuition, not analogy to prior projects. Those files commit the executor roster, spawn patterns, preloaded skills, and tool access. The calibrator reads them before sizing anything.

The operating question resolves differently for different executor types. A human operator runs a work package in a bounded work session and brings accumulated project context across sessions. A subagent spawn runs a single atomic operation with a fixed context window, starts fresh per spawn, and only has what its spawn message delivers plus what its skills preload. Sizing a human-calibrated package for a machine executor, or a machine-calibrated package for a human, produces either under-specification (the executor cannot complete the work) or over-specification (the executor is handed more context than it can hold).

The calibrator does not invent executor context. If the release's executor definitions are ambiguous, that is a gap in upstream artifacts — the calibrator surfaces it rather than resolving it by assumption. A work package sized against invented context will fail in execution for reasons that look like implementation problems but are actually planning problems.

**Calibrator failure modes to recognize:**

*Wrong executor sizing.* Sizing a work package for a human work session when the executor is a subagent spawn — or vice versa. A subagent spawn runs one atomic operation; it does not accumulate context across packages the way an operator does. A work package that assumes accumulated context will overload a subagent spawn even if it looks modest in word count.

*Context overload.* A machine work package requiring the subagent to hold the entire upstream artifact set in working context simultaneously. The calibrator's job is to decompose until each package requires only what the executor definition preloads plus what the spawn message delivers. If a package cannot be scoped that way, the decomposition level is wrong — the package needs further splitting, not a larger context window.

*Prior as rule.* Sizing against a reference document's suggested scale when the live spec commits something that warrants different sizing. The calibrator uses live context — the actual spec, the actual executor definitions for this release — not inferences from what prior projects looked like.

---

## Phase 5 Terminal Artifacts

Phase 5 produces three outputs from one underlying decomposition tree. All three are in play at the gate.

### `work-instructions.md`

Operator-facing. The full decomposition tree in readable form. This is the artifact the operator reviews — it surfaces task ordering, executor types, work package descriptions, and sequencing rationale at a level the operator can evaluate. The operator is checking whether the decomposition covers the spec, whether sizing looks right for each executor type, and whether the sequencing makes sense.

### `execution-plan.json`

Machine-readable. The coordinator reads this to operate Phase 6. It contains the same decomposition tree as `work-instructions.md` but in the schema the coordinator processes: task and work package ids, executor type, file paths, dependency arrays, iteration bounds, and test plan entry ids. The two artifacts are authored in parallel from the same decomposition tree — they describe the same structure, not two different structures.

### Work package files

Each work package gets a file at `work-packages/<id>.md`. Machine packages are read by the producer at iteration start; human packages are referenced by Todoist tasks and read by the operator. Each file carries: scope, inputs (which source artifacts the executor consults), acceptance criteria, test plan entries, and — for machine packages — the supervisor standard and escalation conditions. The supervisor standard is what makes a machine work package file useful to the Phase 6 loop: it makes the gating criteria explicit so the supervisor does not have to invent them.

### Eval suite

The eval suite lives at `evals/evals.json` during the build. Phase 5 authors it against the role definition failure examples committed in the spec. Two categories:

- *Behavioral evals* — check that the skill behaves correctly given a well-formed invocation. These verify phase routing, reference-file discovery, interrogator-before-production ordering, and kernel-surfacing protocol fidelity. The failure examples in the spec's role definitions are the source material — each documented failure pattern becomes a negative test case.
- *Trigger-rate evals* — check that the skill description causes the skill to load when it should and not load when it should not. These are held-out cases used only during description optimization in the relevant work package.

The eval suite is not shipped with the distributable skill. It is build-time material — used by the supervisor during Phase 6 to gate iteration, then versioned with the project repository rather than the skill distribution.

---

## Work Package Authoring

Phase 5 authors work packages, not the work itself. The authoring job is to scope and specify each package well enough that the executor can run it without further planning.

For machine packages, the specification the supervisor standard section carries is the most consequential piece. The supervisor reads that section to decide whether a producer iteration advances or requires rework. A supervisor standard that is vague gives the supervisor no basis for a verdict other than its own inference — and a supervisor forced to invent criteria produces inconsistent gating across iterations. The calibrator's sizing question and the supervisor standard question are related: a package that is well-sized for its executor is also a package whose acceptance criteria are narrow enough to be explicit in the supervisor standard.

For human packages, the Verification Steps section carries the equivalent load — ordered, observable steps the operator performs to close the package. Human packages do not have iteration bounds or supervisor standards because the closing mechanism is operator judgment, not supervisor verdict.

---

## Dual-Artifact Gate

Phase 5 closes with operator review of `work-instructions.md` and `execution-plan.json` together. The two artifacts are reviewed together because each resolves something the other cannot. `work-instructions.md` shows the decomposition in readable form — the operator can evaluate coverage, ordering, and sizing at a human level. `execution-plan.json` shows the machine-readable structure — a reader checking the dependency graph, iteration bounds, and executor assignments against the work instructions finds any discrepancy between what the operator is reviewing and what the coordinator will actually execute.

A gate that covers only `work-instructions.md` leaves the coordinator's operating plan unreviewed. A gate that covers only `execution-plan.json` leaves the human-level decomposition reasoning unreviewed. Both artifacts are required before Phase 6 begins.

Gate approval also triggers the Todoist load operation for human packages.

---

## Todoist Load Operation

Human work packages become Todoist tasks after gate approval. Phase 5 produces `todoist-tasks.json` alongside the other terminal artifacts, containing the task titles and destination project derived from the human packages. After the operator confirms gate approval and the Todoist configuration at session start, the coordinator posts each entry to the Todoist REST API.

The Todoist configuration — API key and destination project name — is confirmed with the operator at session start per the release's Execution Configuration section. The coordinator does not post until both are confirmed.

---

## Operating Procedure

1. **Interrogator runs against the spec.** Before any decomposition, the interrogator checks whether spec commitments are grounded in upstream artifacts. Gaps surface as questions; resolution either amends the spec or confirms the commitment was implicit but sound. Decomposition does not begin until the interrogator clears.

2. **Calibrator reads executor definitions.** Before sizing anything, the calibrator reads the release's `CLAUDE.md` and `.claude/agents/` files. These commit the executor roster for Phase 6. The calibrator understands what each executor type is before deciding how to size work against it.

3. **Decomposition against the spec.** Each spec commitment decomposes into tasks, each task into work packages. The calibrator applies the sizing check at the work-package level: is this package sized for the executor who will run it, against the context that executor will have? Packages that fail the check are decomposed further or restructured.

4. **Work package files authored.** Each package gets its file: scope, inputs, acceptance criteria, test plan entries, supervisor standard (machine), escalation conditions (machine), or verification steps (human).

5. **`execution-plan.json` and `work-instructions.md` authored in parallel.** Same decomposition tree, two surfaces — machine-readable and operator-readable. Dependencies are explicit in both.

6. **Eval suite authored.** Behavioral evals drawn from spec role definition failure examples. Trigger-rate evals authored against the description constraints committed in the spec.

7. **`todoist-tasks.json` authored.** Human packages become entries with title and destination project. Ready for posting after gate approval.

8. **Operator reviews at the gate.** Both `work-instructions.md` and `execution-plan.json` reviewed together. Coverage, sizing, sequencing, and eval suite all in scope for review.

9. **Gate approval triggers Phase 6 and Todoist load.** Coordinator begins against `execution-plan.json`. Todoist load posts human packages after configuration is confirmed.

---

## Phase Closes When

- Every spec commitment maps to at least one work package. A reader checking each spec section finds the work package or packages that execute it.
- Every machine work package has a supervisor standard explicit enough that the supervisor can form a verdict without inventing criteria.
- `work-instructions.md` and `execution-plan.json` describe the same decomposition tree without discrepancy.
- The eval suite is complete: behavioral evals cover the role definition failure examples; trigger-rate evals cover the description trigger-rate optimization.
- The operator has reviewed both gate artifacts and approved.
- Status flips from `draft` to `approved` after gate approval.

---

## Handoff to Phase 6

Phase 6 receives:

- `execution-plan.json` — the coordinator's operating plan
- `work-packages/` — one file per package, with supervisor standards for machine packages
- `evals/evals.json` — the supervisor's gating standard
- `todoist-tasks.json` — human packages ready for posting

The coordinator reads `execution-plan.json` to determine which work packages are eligible to begin (dependencies satisfied, status `pending`). For each eligible machine package, it reads the work package file to scope the producer spawn. The supervisor reads the work package's supervisor standard and the eval suite to gate each iteration.

Phase 5's decomposition quality determines Phase 6's execution quality. A work package with a vague supervisor standard produces an inconsistent gate. A package sized for the wrong executor produces failures that look like producer failures but are calibration errors. The eval suite quality determines whether the supervisor's verdicts are grounded or inferred. Phase 6 cannot compensate for gaps Phase 5 left; the handoff needs to be complete.
