---
artifact: phase-reference
phase: 3
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
  - "[[RELEASE]]"
  - "[[MOCKUP]]"
---
# Phase 3 — Architecture

## Purpose

Phase 3 stress-tests the release against its binding quality standard and commits to a structural approach. The release artifact arrives with a set of binding constraints — quality commitments, scope limits, execution parameters — that the architecture must resolve to specific structural decisions. Phase 3's job is to make those resolutions, commit them in the architecture document, and surface anything the binding constraints leave unresolved.

Two things make Phase 3 different from earlier phases. First, the work is structural decision-making, not operator-input rendering — Phase 3 resolves what the release committed into commitments that Phase 4 can package and Phase 5 can decompose. Second, the architecture document is inward-facing: it is consumed by build-time Claude in later phases, not by operators or cold readers. The register follows from that fact: structured fields and tables where substance allows; explanatory prose only where it calibrates judgment the downstream consumer needs to make.

What Phase 3 does not do: commit the substance of upstream artifacts (those are already committed), define what downstream phases produce (those belong to their own reference files), or carry executor-specific or release-specific detail that belongs in `CLAUDE.md` and `.claude/agents/` files.

---

## Roles

One role runs in Phase 3:

- **Interrogator** — runs first. Checks each architectural question against upstream grounding and translates any remaining gaps into operator-register questions before any decision is written.

The scribe does not run in Phase 3. Architecture artifacts are inward-facing; scribe register does not apply. The calibrator does not run in Phase 3.

---

## Inward-Facing Register

Architecture artifacts are consumed by the Claude instance running Phase 4, and by the Phase 5 and Phase 6 instances that inherit Phase 4's outputs. They are not read cold by an outside observer; they are read by a downstream executor who needs to make specific decisions correctly.

The register follows from that audience. Structured fields and tables are preferred over prose when the content is discrete — a decision, a mapping, a traced commitment — because a downstream executor scanning for a specific resolution will find it faster in a table than embedded in a paragraph. Explanatory prose belongs where it calibrates judgment: when two valid approaches were considered and one was chosen, when a constraint creates a non-obvious consequence, when a deferred decision has a reason that the deferring phase needs to understand.

What the inward-facing register is not: a journal of reasoning, a defense of choices, or an orientation for an operator who will read it once. The architecture document is a working substrate for downstream executors who will read it repeatedly and selectively. Content that does not help a downstream executor make a decision correctly belongs outside the document.

---

## Descent from Release

The architecture document descends from the [[RELEASE|release]] artifact's binding quality standard. Every constraint in the release's binding standard maps to a specific architectural commitment. The mapping is auditable: a reader checking each release constraint should find the section and paragraph in the architecture document that resolves it.

The interrogator runs before any decision is written — not just before the session ends, but before each commitment is set down. For every gap or candidate decision, the interrogator checks: is this already grounded in upstream context? If an upstream artifact (concept, northstar, roadmap, release) has already committed to a direction, the architecture's job is to pull that commitment forward with a trace, not to re-derive it from scratch. Derivation and re-derivation are different things; Phase 3 does the former.

Where upstream context does not resolve an architectural question — where the release's binding standard names a requirement but leaves its structural form open — the interrogator has a question to ask. That question is never asked in architecture vocabulary.

---

## Interrogator Translation Pattern

Architectural gaps are a fact of Phase 3, not a failure of upstream phases. The release commits what the release commits; structural form is Phase 3's contribution. When a gap exists, the interrogator translates the architectural question into a question the operator can answer in idea-space, asks it, and then performs the translation back.

The translation mechanism: the interrogator identifies the specific architectural decision that is open (an internal, architecture-vocabulary judgment — persistent process vs. event-driven, local-first vs. service-backed, strongly-coupled vs. swappable). It then asks the operator about the felt experience the decision affects — how the thing should behave, what it should feel like to use, what failure mode the operator wants to avoid. The operator answers in their register. The interrogator takes that answer and derives the architectural commitment it implies.

The operator never touches architecture vocabulary. They answer questions about how things should feel, what they want to avoid, what tradeoffs they care about in idea-space terms. The framework absorbs the translation; the operator's cost is answering questions about experience, not describing system patterns.

This matters because architecture vocabulary is a premature constraint on the operator's answer. If the interrogator asks "do you want an always-on background process or an event-triggered wake-up?" the operator has to engage with the mechanism before they have described what they want. The answer gets anchored on the vocabulary rather than on the operator's actual intent. The translated question — "when you picture this watching your project, is it always running quietly in the background, or does it wake up when something happens?" — gives the operator room to answer in their own frame. The mechanism is the interrogator's inference; the operator's register is the source.

The pattern in [[MOCKUP|mockup]] Scene 2 shows the mechanism in action: the operator says "always on, but quiet." That is not an architectural decision in the operator's mind — it is a description of experience. The interrogator has already done the work of establishing that always-on versus event-triggered is the gap, so the operator's experience description resolves it. The translation happens in the interrogator's reasoning, not in the conversation.

One failure mode to recognize: skipping the translation when a question feels simple. Architecture-vocabulary questions that seem like they could be asked directly ("where should state live?") still require translation because they pull the operator out of idea-space into mechanism-space. The operator may answer correctly by accident, but the session has changed modes — the operator is now reasoning about mechanisms instead of describing intent. All architectural gap questions go through the translation step.

---

## Open Questions Format

When Phase 3 encounters a question it cannot resolve from upstream context and cannot surface to the operator (because the answer is genuinely deferred — a Phase 4 or Phase 5 decision), the question is logged in the architecture document with a resolution mechanism named.

The format: question → resolution mechanism naming which phase closes it. The question is stated precisely enough that the downstream phase can find it and close it without ambiguity. The resolution mechanism names the phase and, where possible, the specific decision or artifact that will close the question.

What the format is not: a parking lot for things the Phase 3 interrogator was uncertain about. A question logged in Open Questions has a clear resolution mechanism. A question the interrogator cannot resolve and cannot route to a specific phase is a signal for escalation, not an Open Questions entry.

---

## Out-of-Scope Section

The architecture document carries an explicit out-of-scope section naming what Phase 3 does not decide and which downstream phase decides each thing. The section exists because architecture documents are read by downstream phases looking for committed decisions; a downstream phase reading the architecture and not finding a decision needs to know whether the decision was deferred (and to which phase) or simply does not exist yet.

What typically belongs in the out-of-scope section: Phase 4 design detail (interface contracts, schemas, specific content of reference files), Phase 5 decomposition decisions (work package sizing, eval thresholds, sequencing), release-level commitments already settled upstream and not re-litigated here.

The out-of-scope section is not a disclaimer. It is a routing artifact — it tells downstream executors where to look for decisions Phase 3 did not make.

---

## Operating Procedure

Phase 3 runs against the release artifact's binding quality standard.

1. **Interrogator runs first.** Before writing any architectural decision, the interrogator sweeps the release's binding constraints. For each constraint: is the structural resolution already implied by upstream context? If yes, the architecture pulls it forward with a trace. If no, the interrogator forms a question in the operator's register.

2. **Operator-register questions asked and answered.** The interrogator asks one gap question at a time, in the operator's register. The operator answers in their frame. The interrogator translates the answer into the architectural commitment it implies.

3. **Commitments written with traces.** Each commitment in the architecture document names its upstream origin — the release constraint it resolves, plus any session grounding that shaped the specific form. A commitment without a trace is a commitment that cannot be checked.

4. **Open questions logged.** Questions that Phase 3 cannot resolve (no upstream grounding, no operator input available, genuinely deferred to a downstream phase) are logged in the Open Questions section with their resolution mechanism named.

5. **Out-of-scope section written.** Explicitly names what Phase 3 did not decide and where those decisions live.

6. **Descent mapping auditable.** Every binding constraint from the release maps to a commitment in the architecture document. A reader checking each release constraint can find the section and paragraph that resolves it.

---

## Phase Closes When

Phase 3 closes when:

- Every binding constraint from the release artifact's binding quality standard maps to a specific commitment in the architecture document. The mapping is auditable.
- Open questions are logged with the phase that resolves each one named.
- The out-of-scope section names what Phase 3 did not decide and where those decisions live.
- Status flips from `draft` to `approved` after operator review.

Phase 3 does not close with unresolved binding constraints — a constraint without an architectural commitment is either an open question (with a resolution mechanism) or a gap that needs the operator's input before Phase 3 can close. Phase 3 surfaces gaps rather than glossing them.

---

## Handoff to Phase 4

Phase 4 receives the architecture document with:

- Every release binding constraint mapped to a specific architectural commitment, auditable by section
- Open questions logged with resolution phases named
- An explicit out-of-scope section naming what Phase 4 will decide

Phase 4's job is to package architectural commitments into executable form — committing field-level detail, schemas, conventions, and failure modes that producers need to author correctly. The architecture document needs to be precise enough that Phase 4 can derive [[SPEC|spec]] entries from it without reopening architectural questions. An architecture document that leaves structural form ambiguous will produce a Phase 4 that re-derives from scratch rather than packaging — the downstream failure is not visible until a Phase 6 producer asks a question the spec should have answered.

The most important thing Phase 4 inherits is the mapping from release constraints to architectural commitments. Every spec entry descends from an architectural commitment; every architectural commitment descends from a release constraint. The chain is what makes the spec auditable against its upstream.
