---
artifact: phase-reference
phase: 2
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
  - "[[ROADMAP]]"
---
# Phase 2 — Release Activation

## Purpose

Phase 2 commits the artifacts that turn a planned release into an active project. The [[ROADMAP|roadmap]] named a release and pointed at this phase to activate it. What that means: Phase 2 takes the roadmap's release entry — a name, a one-line description, a placeholder — and produces the full set of artifacts that make the release executable. The release artifact, the test plan, and the schedule are all Phase 2 outputs.

None of those artifacts originate outside Phase 2. The roadmap commits that a release exists and sequences it against others; it does not scope the release, quality-constrain it, or bind its execution. That work is Phase 2's.

What Phase 2 does not do: design architecture, write [[SPEC|specs]], or decompose work packages. Those belong to phases 3, 4, and 5. Phase 2 commits what the release is, what quality it is held to, and who runs it — in enough detail that Phase 3 can receive each commitment and resolve it into structural decisions.

---

## Roles

Two roles run in Phase 2:

- **Interrogator** — runs first. Checks whether the release commitments descend cleanly from the roadmap. Where a roadmap entry already grounds a decision, pulls it forward without asking. Where a gap exists — a quality constraint the roadmap didn't make explicit, a scope boundary the roadmap left open — the interrogator asks the operator before production.
- **Scribe** — runs at production. Renders commitments into the operator-facing register the release artifact requires.

The calibrator does not run in Phase 2.

---

## The Release as Standalone Product

A release is not an increment. It is a complete product with its own scope, its own quality standard, its own definition of done, and its own executor roster. A reader encountering the release artifact should be able to understand what this release is — not what it is relative to other releases, not what it defers to a later release, but what it is as a thing that ships.

This matters because the alternative is an increment-flavored release that borrows its self-understanding from a sequence: "R1 does the foundation; R2 adds X." That framing places the meaning of R1 partly outside R1, which means the quality standard, the scope exclusions, and the definition of done are all partially undefined. Phase 3 receives the release artifact as its input; if the release is only meaningful as part of a sequence, Phase 3 cannot close.

Single-release projects make this constraint more visible: there is no R2 to defer into. But the constraint applies regardless of release count, because each release must close on its own terms.

---

## Terminal Artifacts

Phase 2 produces three artifacts:

- **Release artifact** — the activation document. Frames the release as a standalone product, commits the binding quality standard, names the executor roster, lists scope exclusions, and states the definition of done.
- **Test plan** — operator-observable outcomes. What the operator validates when the release is ready to ship. Not mechanism checks — those belong to the build loop's eval suite. The test plan commits the outcomes an operator performs validation against.
- **Schedule** — target dates and milestones. A commitment against the operator's calendar, not a contract. The schedule moves when the standard pressures it; the definition of done does not move.

These three artifacts are siblings, all descending from the roadmap. The release artifact is the anchor — the test plan and schedule stub back to it rather than duplicating its content.

---

## Operating Procedure

Phase 2 runs from roadmap to approved release cluster. The sequence:

**Interrogation.** Before any production begins, the interrogator checks the roadmap's release entry against what Phase 2 needs to commit. Typical gaps: the roadmap named a release but did not specify the binding quality standard; the scope exclusions are implicit but not stated; the executor roster hasn't been discussed. Each gap becomes a targeted question to the operator — one question at a time, in the operator's register, not in Phase 2 vocabulary.

**Release artifact production.** The scribe renders the operator's commitments into the release artifact's sections. The binding quality standard section is the most load-bearing: each constraint passes forward as a structural resolution requirement for Phase 3 architecture. Writing this section vaguely ("the skill should be high quality") produces nothing Phase 3 can resolve. Writing it specifically ("conforms to Anthropic's skill-authoring methodology, third-person description, theory-of-mind voice") gives Phase 3 something to commit a structural answer against.

**Executor roster.** The release artifact names the executors for this release: who they are, what role they play, what tool access they have, and how they are spawned. Full definitions — the system prompts, the skills frontmatter, the spawn patterns — are committed in `.claude/agents/` files, one per subagent, authored following the guidance in `assets/subagent-template.md`. Session-start instructions for the coordinator are committed in `CLAUDE.md`, authored following the guidance in `assets/claude-md-template.md`. The release artifact points at both; it does not duplicate their content.

**Test plan production.** The test plan rows are operator-observable outcomes that descend from the release's definition of done. Each row is a check the operator performs to determine whether the release shipped correctly — not a mechanism check a grader performs during the build loop. The distinction is load-bearing: mechanism checks belong to the Phase 5 eval suite. Test plan rows that read like mechanism checks are misplaced; they belong in Phase 5, not here.

**Schedule production.** The schedule commits milestones with target dates and gates. It is a target, not a contract: if execution pressure forces a choice between meeting the schedule and meeting the quality standard, the schedule moves. The release artifact's definition of done is what closes the release; the schedule binds execution to the calendar while that happens.

**Operator review.** Phase 2 closes when the operator reviews all three artifacts and flips status to approved. Review covers: does the release stand on its own, does the binding quality standard give Phase 3 something to resolve, does the test plan commit operator-observable outcomes rather than mechanism checks, does the schedule accurately reflect the operator's commitment.

---

## The Binding Quality Standard as Phase 3 Input

The binding quality standard section of the release artifact is what Phase 3 architecture inherits. Each constraint in the standard becomes a structural resolution requirement: Phase 3 commits a specific structural decision that satisfies each constraint and names which section commits it.

What makes a constraint resolvable: it is specific enough that a reader checking Phase 3 can find the architectural commitment that satisfies it. "Theory-of-mind voice over imperative MUSTs" is resolvable — Phase 3 can commit a voice constraint policy and note it as the satisfaction. "High quality" is not resolvable — Phase 3 cannot commit a structural answer to an under-specified standard.

The interrogator in Phase 2 does most of the work here. Before production, the interrogator verifies that each quality commitment is specific enough to pass forward. Where a constraint reads vague, the interrogator pushes for specificity before the scribe renders it. A vague constraint that makes it into the release artifact produces a Phase 3 open question that belongs in Phase 2.

---

## The Test Plan as Operator-Observable Outcomes

The release-level test plan binds the release to what the operator validates, not to what the build loop checks. This collapse is deliberate. Mechanism checks — trigger rate, phase routing, interrogator-before-production — are tools Phase 3 and Phase 5 are free to author, but they are not what the release is held to. The release is held to what happens when the operator uses the shipped skill against real work.

Test plan rows are written so an operator can perform them without interpreting build-loop internals. "Skill triggers and loads on a cold-start request" is operator-observable. "Trigger rate exceeds 90% on held-out eval set" is a mechanism check; it belongs in the eval suite.

Each row traces upward to a definition-of-done condition in the release artifact. If a row cannot trace, it either belongs in the eval suite or points at a definition-of-done condition that hasn't been articulated yet.

---

## The Schedule as Target, Not Contract

The schedule commits when things are expected to close, what closes each milestone, and what each milestone traces to. It does not guarantee delivery against those dates.

The contract is the release's definition of done. If the schedule pressures the loop — if meeting a target date would mean shipping before the definition of done holds — the schedule moves. The standard does not move. No exception to this, including single-release projects with no R2 to defer into: a slipped schedule is recoverable; a shipped release that does not satisfy its own definition of done is not.

---

## The Locus Rule

Phase 2 authors executor definitions: `CLAUDE.md` for the coordinator, `.claude/agents/` files for subagents. A distinction matters when writing those definitions.

The build produces a skill. The skill is consumed by Claude instances running downstream projects through the framework; those are skill-execution-time Claude. The build itself runs the coordinator, producer, and supervisor; those are build-time Claude.

An instruction in `CLAUDE.md` or a `.claude/agents/` file governs build-time Claude. An instruction in the skill's `SKILL.md`, `references/`, or `assets/` governs skill-execution-time Claude.

The failure mode is placing skill-execution-time instructions in build-time executor definitions because they feel like standards the executor should follow. The scribe role — governing how skill-execution-time Claude renders artifacts — is the canonical example: it belongs in the skill's reference files, not in the producer's subagent definition. Build-time Claude's authoring standards come from `skill-creator` and from the work package's acceptance criteria, not from the framework's runtime roles.

This distinction is only visible on projects that produce a skill. Other projects do not have a build-time vs. skill-execution-time distinction — their build-time executor definitions govern the only Claude instances that ever run.

---

## Phase Closes When

- All three artifacts (release, test plan, schedule) exist and descend cleanly from the roadmap.
- The release artifact frames the release as a standalone product with its own scope, quality standard, executor roster, scope exclusions, and definition of done.
- The binding quality standard is specific enough that Phase 3 architecture can receive each constraint as a structural resolution requirement and commit an answer.
- The test plan commits operator-observable outcomes traceable to definition-of-done conditions, with no mechanism checks present.
- The executor roster names who runs the release; full definitions point at `.claude/agents/` files and `CLAUDE.md`.
- The schedule commits milestones with gates and upstream traces, framed as target not contract.
- Status flips from draft to approved after operator review.

---

## Handoff to Phase 3

Phase 3 receives the approved release artifact and reads the binding quality standard section as its input. Each constraint becomes a structural question Phase 3 resolves: what is the specific architectural commitment that satisfies this constraint, and which section of the architecture document commits it?

Phase 3 also receives the executor roster — not to redesign it, but to understand what will run the build. The calibrator, when it runs in Phase 5, consults the executor definitions committed here to size work packages against the executors who will run them.

Phase 3 does not receive the test plan or schedule as active inputs. Those activate when Phase 6 closes and the operator performs release validation.
