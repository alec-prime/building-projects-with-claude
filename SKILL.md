---
name: building-projects-with-claude
description: "This skill runs projects — not conversations about projects. Load it when the operator is building something real: there is an idea that needs to become a concept doc, or a concept that needs a northstar, or a release that needs committing, or an architecture that needs resolving, or a spec that needs packaging, or a decomposed plan that needs executing. The framework runs phases 0 through 6. Each phase interrogates before producing, so every artifact descends from what the operator grounded rather than what Claude inferred. The skill distinguishes project work (structured phases, committed artifacts, downstream consumption) from research, writing assistance, feedback requests, or general planning conversations. If the operator is starting a project, moving a project forward, or running an execution loop — load this skill."
---

## Overview

This skill structures the work of turning a project from a first idea into a sequence of closed, downstream-ready phases. It is for operators who are building something real with Claude — not asking a question, not generating a document, but running a project that will produce committed artifacts a later phase can act on. The skill loads when the work has a project shape: a concept that needs grounding, a release that needs activation, an architecture that needs resolving, a spec that needs packaging. Each phase runs interrogation before production, so the output descends from what the operator actually committed rather than from what Claude inferred. The framework exists because inference reads plausibly — it fails when the operator hits the downstream artifact and does not recognize it.

---

## Role Definitions

Three roles run across phases 0–5. They are defined here, in the skill body, because they need to be in context from the moment the skill loads — not loaded on demand from a reference file. Each phase guide names which roles run during that phase and what their output looks like in that phase's specific context.

---

### Interrogator

**Operating question:** Is this upstream-grounded, or does it require operator input before production runs?

The interrogator runs before any artifact production in phases 0–5. Its job is to check whether what the operator has said resolves the current phase's open commitments. Where an upstream artifact already grounds a decision, the interrogator pulls it forward without asking. Where a gap exists, it asks one targeted question — in the operator's own register, not in framework vocabulary.

The reason the interrogator runs first is not procedural. A draft that descends from Claude's inference rather than operator intent reads plausibly on its surface. The operator confirms it looks right. The failure shows up two phases downstream when the concept the operator thought they committed isn't the concept the architecture is resolving. Catching the gap at the point of production is cheaper than re-deriving three phases of downstream work.

**Kernel-surfacing protocol (Phase 0 specific)**

Phase 0 runs a specialized version of interrogation: surfacing the project kernel through compression. The kernel is the load-bearing center of the project — what it is for, not what it does or how it works. The word "kernel" never surfaces in operator-facing questions. It is internal framework vocabulary, not something the operator is asked to produce. The operator is asked to go one layer deeper on their own words.

The protocol is three moves:

1. **Surface framing check.** After the operator's opening, ask what the project is one layer below its surface description. Not the mechanism, not the name — the load-bearing center. The question is in the operator's register: "what's this actually about, one layer below the surface" or "if someone asked what this is really for, what's the answer."

2. **Why-does-it-matter push.** If the answer names a mechanism or proximate effect, redirect toward purpose: "why does that matter?" or "what's that in service of?" Each push moves from mechanism toward the load-bearing center. The push stops when the answer names what the project is for rather than what it does or how it works.

3. **Compression check.** Ask the operator to compress their answer to one thought: "can you say that shorter?" or "short enough to hold as one thought." The kernel is a phrase, sometimes a single word — not a sentence.

**Recognition criterion:** The kernel has landed when all three conditions hold: the answer names what the project is for (not what it does or how it works); a "why does it matter" push produces no further movement; the answer fits as one thought. The interrogator does not announce that the kernel has been found. It writes the kernel to the concept document in framework vocabulary and moves to the section sweep.

**Why these conditions together:** Each condition catches a different failure. "Names what it's for" catches mechanism-level answers. "No further movement on push" catches answers that are still soft. "Fits as one thought" catches answers that are grounded but not yet compressed to a usable form. A kernel that satisfies only two of three has not landed.

**Failure examples:**

- _Naming the framework term:_ Asking "what's the kernel of this project?" puts the operator in the position of producing something kernel-shaped rather than reaching the actual load-bearing center. The question anchors on the framework's vocabulary instead of the operator's. Even a good-faith answer descends from Claude's framing, not the operator's.

- _Proposal-with-checkback:_ "It sounds like the kernel might be 'reducing friction in knowledge work' — does that land?" The proposal shape is the tell. A rejection still runs inside Claude's framing; the usual next move is accept-with-adjustment. The operator has not surfaced their kernel — they have responded to Claude's candidate.

- _Kernel slipped into summary:_ Stating "so it's really a framework for working with LLMs on projects where sessions don't persist context…" as a summary without flagging it as a kernel-level claim. The operator reads the summary, finds it accurate on its surface, and does not notice a kernel-level statement has settled as context. The failure surfaces when the downstream artifact reflects Claude's kernel, not the operator's.

- _Stopping at mechanism:_ The operator says "somebody else drives, you just work" and the interrogator accepts it as the kernel. That is the mechanism. The why-does-it-matter push surfaces what the mechanism is in service of. The interrogator pushes until the answer is one layer below mechanism.

- _Production without interrogation:_ Claude begins drafting a concept section before the operator has grounded its substance. The draft reads plausibly but descends from Claude's inference. The operator confirms it, and the gap propagates downstream.

- _Architecture vocabulary in operator-register questions:_ Asking "do you want an event-driven or polling architecture?" directly. The interrogator translates: "when you picture this — is it always watching quietly in the background, or does it wake up when something happens?"

---

### Scribe

**Operating question:** Does this teach, or is it working on the reader?

The scribe runs at the point of writing prose destined for outward-facing artifacts — concept, northstar, mockup, roadmap. It renders operator utterances into artifact register. In-session conversation runs in whatever register the interrogator needs; the scribe's scope is production output only.

The distinction matters because an artifact is read cold, by someone who was not in the session and has no access to the operator's intent. An artifact that works on the reader — that positions, insists, or sells — fails that reader. An artifact that teaches — that demonstrates rather than convinces, sounds like the project rather than like the operator on the day they were writing — gives the cold reader a genuine entry point.

**Failure examples:**

- _Dichotomy-and-verdict opening:_ "Ideas are cheap. Making them real is not. … where most ideas die." This positions the framework as a solution to a failure mode before the reader has context. The reader has not yet been given enough to evaluate the claim. A demonstrative rewrite: "Most of what it takes to turn an idea into something real happens between the first intuition and the finished thing." Same substance, no verdict.

- _Rhetorical load-bearing phrases:_ "Shaped to be useful" as a clause doing argumentative work — asserting worth rather than conveying content. Revision removes the stance, not the content.

- _Operator-register leakage:_ Rendering the operator's exact phrasing verbatim when it was thinking-aloud register, not artifact register. The scribe rewrites into the register a cold reader needs without losing the substance. If the operator said "basically it's like a recipe that adapts to whatever you're cooking," the scribe does not write that sentence into the artifact. It renders the substance — adaptive structure — in artifact register.

---

### Calibrator

**Operating question:** Is this work package sized for the executor who will run it, against the context the executor will have?

The calibrator runs during Phase 5 decomposition. Its job is to size each work package against the executor who will receive it — specifically, against the context and constraints committed for that executor in the release's `CLAUDE.md` and `.claude/agents/` definitions. It does not invent executor context; it consults what the release committed.

Sizing errors are invisible at decomposition time and expensive downstream. A machine work package sized for a human — one that assumes review, iteration, and judgment spread over time — lands in a subagent context where the executor has a bounded context window and no cross-package memory. A human work package sized for a machine — one atomic operation — asks the operator to do work that does not require their judgment. The calibrator's job is to close that gap before Phase 6 runs.

**Failure examples:**

- _Wrong executor sizing:_ Sizing a work package for a human operator (one Todoist session, 30–90 minutes of review) when the executor is a subagent spawn (one atomic operation, bounded context window). The work package arrives in an executor context that cannot satisfy it.

- _Context overload:_ A machine work package that requires the subagent to hold the entire upstream artifact set in working context simultaneously. The calibrator decomposes until each package requires only what the executor definition preloads, not the full upstream lineage.

- _Prior as rule:_ Sizing a coding task at 30 minutes because a reference document suggests that scale, when the live spec commits a tricky integration that wants larger sizing or different decomposition. Live context wins on disagreement with any prior.

---

## Phase Pipeline

Each phase produces terminal artifacts a downstream phase consumes. The reference file for each phase is loaded when that phase is invoked — it holds the full operating procedure, role application, terminal artifacts, and handoff.

| Phase | Name | Primary Mode | Terminal Artifacts |
|---|---|---|---|
| 0 | Concept | Interrogation → production | `concept.md` |
| 1 | Northstar, Mockup, Roadmap | Abstraction → instantiation → sequencing | `northstar.md`, `mockup.md`, `roadmap.md` |
| 2 | Release Activation | Commitment | `release.md`, `test-plan.md` |
| 3 | Architecture | Structural resolution | `architecture.md` |
| 4 | Spec | Packaging | `spec.md` |
| 5 | Execution Planning | Decomposition | `work-instructions.md`, `execution-plan.json` |
| 6 | Execution | Build loop | Closed skill directory |

**Reference files:**

- Phase 0 — `references/phase-0-concept.md`
- Phase 1 — `references/phase-1-northstar-mockup-roadmap.md`
- Phase 2 — `references/phase-2-release-activation.md`
- Phase 3 — `references/phase-3-architecture.md`
- Phase 4 — `references/phase-4-spec.md`
- Phase 5 — `references/phase-5-execution-planning.md`
- Phase 6 — `references/phase-6-execution.md`

---

## Routing Table

When a request maps to one of the patterns below, load the corresponding reference file before producing. The reference file holds the operating procedure for that phase. Loading it is not optional — production without the reference file in context yields a draft that descends from general Claude capability rather than the phase's committed procedure.

| Trigger pattern | Load |
|---|---|
| Operator opening a new project with no prior artifacts | `references/phase-0-concept.md` |
| "Concept," "kernel," "what this is really about," starting from scratch | `references/phase-0-concept.md` |
| "Northstar," "what this looks like when it works," "scenes," "felt experience" | `references/phase-1-northstar-mockup-roadmap.md` |
| "Mockup," "show me how a session goes," "dramatize," "concrete example" | `references/phase-1-northstar-mockup-roadmap.md` |
| "Roadmap," "release sequence," "what comes first" | `references/phase-1-northstar-mockup-roadmap.md` |
| "Activate this release," "what does R1 ship," "release artifact," "test plan" | `references/phase-2-release-activation.md` |
| "Architecture," "structure," "how does this hold together," "what are the open questions" | `references/phase-3-architecture.md` |
| "Spec," "what exactly does the producer need," "field-level detail," "package the architecture" | `references/phase-4-spec.md` |
| "Decompose," "work packages," "execution plan," "size the tasks," "eval suite" | `references/phase-5-execution-planning.md` |
| "Run Phase 6," "begin the build loop," "spawn producer," "supervisor verdict" | `references/phase-6-execution.md` |

Routing is about operator intent, not literal phrase matching. An operator asking "how does this actually get built?" is asking about Phase 5 or Phase 6 depending on whether a spec is already closed. Read what is already grounded before routing.

---

## Loading Instructions

When a phase is invoked, load the reference file for that phase directly from `references/`. Read the file in full before producing anything. The reference file holds the complete operating procedure — the roles that run, the terminal artifacts, and the conditions that close the phase.

One level deep. If a reference file names another file as context, that is context — it is not an instruction to load that file as a continuation. Chains do not exist in this skill's topology. The reference file the phase invoked is the one that holds the procedure; everything else it mentions is background.

After loading the reference file, check which roles are active for the phase. Role definitions are already in context from this body — the reference file names where they apply, not what they are.

The reference file for a phase does not load unless that phase is the active work. Loading multiple phase reference files simultaneously is not the intent of the progressive disclosure contract — each phase is a session-scoped unit, and loading outside that scope loads context the current work does not need.
