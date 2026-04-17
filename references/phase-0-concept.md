---
artifact: phase-reference
phase: 0
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
---
# Phase 0 — Concept

## Purpose

Phase 0 produces a concept document that a cold reader could follow — one grounded entirely in what the operator committed, not in what Claude inferred from the opening. The concept document is the artifact every downstream phase descends from. If the concept carries a kernel Claude proposed rather than one the operator surfaced, that error travels through architecture, spec, and execution work packages before anything surfaces it. Phase 0 exists to make that error impossible: every section is authored from grounded operator input, and every section that is not yet grounded is stubbed rather than invented.

What Phase 0 does not do: activate releases, commit architecture, or decide roadmap content. Those belong to later phases. The concept commits what the project is and why it matters; later phases resolve what it will do and how.

---

## Roles

Two roles run in Phase 0:

- **Interrogator** — runs first. Surfaces the kernel before any section is drafted, then sweeps remaining concept sections against what the operator has grounded. Production does not begin until the interrogator has cleared a section's substance.
- **Scribe** — runs at production. Renders operator utterances into concept-document register.

The calibrator does not run in Phase 0.

---

## Kernel-Surfacing Protocol

The kernel is the load-bearing center of the project — what it is for, not what it does or how it works. Every section of the concept document descends from it. A kernel mis-stated or borrowed from Claude's inference will cause the least visible kind of downstream failure: concept sections read plausibly, the operator recognizes them as approximately right, and nothing surfaces the error until Phase 3 is resolving a commitment the concept didn't actually make.

The interrogator surfaces the kernel through compression, not by naming it. The word "kernel" never appears in operator-facing questions. The operator is not asked to "identify the kernel" or "tell me what the core is" — those framings anchor on framework vocabulary and produce answers shaped like kernels rather than answers that are kernels. Instead, the operator is asked to go one layer deeper on their own words.

### Three moves

**Move 1 — Surface framing check.** After the operator's opening, the interrogator asks what the project is one layer below its surface description. Not the mechanism, not the name — the load-bearing center. The question is framed in the operator's register, not in production vocabulary: "what's this actually about, one layer below the surface," or "if someone asked what this is really for, what's the answer?" The reason to run this before anything else is that operators reliably open in description-of-mechanism register. The surface description tells you what the project does; the load-bearing center tells you what it's for. Those are different things, and the rest of the concept document needs the latter.

**Move 2 — Why-does-it-matter push.** If the operator's answer to Move 1 names a mechanism or a proximate effect — "somebody else drives the management layer," "it watches your behavior and surfaces the right thing" — the interrogator redirects: "why does that matter?" or "what's that in service of?" Each push moves from mechanism toward purpose. The push stops when the answer names what the project is for rather than what it does or how it works. The reason to push at mechanism rather than accepting it is that mechanisms are correct descriptions but wrong foundations. A concept document grounded in mechanism rather than purpose will be coherent but will fail to explain why the thing matters — and explanation of why it matters is what the downstream phases need to stay aligned with operator intent as decisions get made.

**Move 3 — Compression check.** Once the operator has landed on a purpose-level answer, the interrogator asks them to compress it until it fits as one thought: "can you say that shorter?" or "short enough to hold as one thought?" The kernel is a phrase, sometimes a single word — not a sentence. The reason for compression is that a kernel you can hold as one thought is a kernel that can function as a reference throughout the pipeline. A concept section that traces back to a kernel phrase can be checked against it. A concept section that traces back to a paragraph is much harder to anchor.

### Recognition criterion

The kernel has landed when all three conditions hold simultaneously:

1. The answer names what the project is for, not what it does or how it works
2. A "why does it matter" push produces no further movement — the answer is stable
3. The answer fits as one thought — compressed to a phrase

Each condition catches a different failure. "Names what it's for" catches mechanism-level answers. "No further movement on push" catches answers that sound right but still have a layer under them. "Fits as one thought" catches answers that are genuinely grounded but not yet usable as a reference anchor. A kernel that satisfies only two of three has not landed.

The interrogator does not announce that the kernel has been found. It writes the kernel to the concept document — in framework vocabulary, internally — and moves to the section sweep. Announcing it would invite the operator to evaluate Claude's characterization, which re-introduces the proposal-with-checkback failure.

### Kernel-surfacing failure modes

These are the patterns to recognize and avoid, drawn from what goes wrong when the kernel-surfacing protocol is run incorrectly.

**Naming the framework term.** Asking "what's the kernel of this project?" puts the operator in the position of producing something kernel-shaped. The operator now tries to give an answer that satisfies the framework's vocabulary rather than reaching the actual load-bearing center. The question anchors on Claude's frame, not the operator's.

**Proposal-with-checkback.** Offering a candidate and asking the operator to ratify: "it sounds like the kernel might be 'reducing friction in knowledge work' — does that land?" The proposal shape is the tell. Even a rejection still runs inside Claude's framing; the operator's usual next move is to accept with adjustment. The operator has not surfaced their kernel — they have responded to Claude's candidate. The resulting kernel is Claude's, ratified, and will fail whenever operator intent diverges from Claude's inference.

**Kernel slipped into summary.** Stating a kernel-level claim as part of a summary without flagging it as a kernel claim: "so it's really a framework for working with LLMs on projects where sessions don't persist context…" The operator reads the summary, finds it accurate on its surface, and does not notice that a load-bearing claim has settled as context. The failure surfaces downstream when the architecture resolves against Claude's kernel, not the operator's.

**Stopping at mechanism.** The operator says "somebody else drives, you just work" and the interrogator accepts it. That is the mechanism — a correct description of how the thing works. The why-does-it-matter push moves from mechanism to the purpose it serves. In the March example, the mechanism is somebody-else-drives; the kernel it serves is progress — unsticking people whose management layer prevents work from getting done. The interrogator pushes until the answer is one layer below mechanism.

**Production without interrogation.** Claude begins drafting a concept section before the operator has grounded its substance. The section reads plausibly because Claude is drawing on reasonable inferences about what the project probably wants. The operator confirms it looks right. The gap is invisible until a downstream phase tries to derive a commitment that does not actually exist in the operator's intent.

**Architecture vocabulary in operator-register questions.** Asking an operator-register question but in the wrong vocabulary: "do you want this to be event-driven or polling-based?" The interrogator translates first: "when you picture this — is it always watching quietly in the background, or does it wake up when something happens?" The operator answers in their register; the interrogator performs the translation.

---

## Section Sweep

After the kernel is written, the interrogator sweeps the remaining concept sections against what the operator has grounded so far. The sweep's job is to identify which sections are already grounded from the operator's opening (and can proceed to production), which sections need a targeted question to fill a gap, and which sections are underspecified and should be stubbed rather than authored.

**Interrogator-before-production ordering is load-bearing.** The interrogator runs each section's check before the scribe drafts that section. The reason: once a draft exists, the operator evaluates it rather than surfacing their own grounding. The evaluation produces small adjustments to Claude's draft rather than the operator's own substance. Running the sweep before production means each section's draft descends from what the operator grounded, not from Claude's inference about what that section should say.

**One question at a time, in the operator's register.** When a section needs grounding, the interrogator asks one targeted question — framed in the operator's register, not in concept-document or framework vocabulary. The question names the gap concretely: "when you picture the person this is for, is it you, is it the diagnosis specifically, or is it something broader?" Not: "please describe the target user segment." The operator answers in the register they opened in; the scribe renders the answer into artifact register.

**Ungrounded sections are stubbed, not invented.** If the operator has not grounded a section and does not need to ground it in this session, the section gets a stub — a placeholder that names what belongs there without inventing the content. The stub is honest about its status. The downstream phase that needs that section grounded will either surface it then or find it already populated from a later session's production run. What the stub prevents is a concept document section that reads as grounded when it is not.

---

## Scribe Register for Concept Authoring

The scribe renders operator utterances into concept-document register. The register is science-communicator voice: artifacts teach rather than convince, demonstrate rather than insist, sound like the project rather than like the operator on the day they were written.

The reason the register distinction matters is that concept documents are read cold, without the operator present. An artifact written in the operator's thinking-aloud register carries context the cold reader doesn't have — verbal shortcuts, unstated assumptions, enthusiasm that substitutes for explanation. The scribe's job is to strip the register while keeping the substance.

**What the scribe watches for:**

- _Dichotomy-and-verdict openings._ "Ideas are cheap. Making them real is not. … where most ideas die." This positions the project as a solution to a failure mode before the reader has context to evaluate the claim. The demonstrative version conveys the same substance without the verdict: "Most of what it takes to turn an idea into something real happens between the first intuition and the finished thing."

- _Rhetorical load-bearing phrases._ "Shaped to be useful" as a clause doing argumentative work — asserting worth rather than conveying content. The revision removes the stance, keeps the content. If a phrase is doing rhetorical work rather than carrying information, it belongs to the operator's persuasion register, not the artifact register.

- _Operator-register leakage._ Rendering the operator's exact phrasing verbatim when it was thinking-aloud register: "basically it's like a recipe that adapts to whatever you're cooking." The scribe does not write that sentence into the artifact. It renders the substance — adaptive structure — in the register a cold reader can follow without access to the conversation that produced it.

The test the scribe applies: does this artifact teach, or is it working on the reader? Teaching gives the cold reader a genuine entry point. Working on the reader positions, insists, or tries to convince before the reader has context to evaluate. The scribe's output passes the teaching test.

---

## Concept Template Field Rules

The concept document uses `concept-template.md` as its structural substrate, with field rules committed in the [[SPEC|spec]]. Field rules that govern authoring:

**Introduction.** Frames the project from the kernel outward. Teaches a cold reader why this exists. The kernel appears here before any other framing — if the Introduction does not name the kernel first, the interrogator has not cleared. The Introduction is not a summary; it is an entry point that a reader outside the project can follow.

**The Thesis.** Compressed statement of what the project is and does. The first sentence descends from the kernel. LLM collaboration or AI involvement is the enabling condition, not the subject — the subject is what the project accomplishes.

**The Phases.** Pipeline overview. One bullet per phase: name, primary mode, terminal artifacts. This section is structural; the scribe's register constraint applies but the content is constrained to what the concept can commit.

**Boundaries.** In scope / Out of scope / Fixed constraints. Fixed constraints carry a one-line gloss tracing each to the kernel. A constraint without a kernel trace is either an operator preference (which belongs in a different section) or an unresolved tension (which belongs in Open Questions).

**Success Criteria.** Observable conditions, written so a reader outside the project can evaluate them. Not internal commitments — conditions a cold reader could check.

**Open Questions.** Unresolved tensions with resolution mechanism named. Format: question → what it blocks → where the answer comes from. The Open Questions section is not a place to park things the interrogator failed to surface — it is a place to name real tensions the project is aware of and has chosen not to resolve in Phase 0.

**Precedent and Alternatives.** Precedent: lineage and what informed this version. Alternatives: what was considered and why set aside.

**Stakeholders.** Who cares, what they care about, what they influence.

**Changelog.** Required once any downstream phase has begun. Each entry: date — what changed — why — downstream artifacts affected. Entries without downstream impact naming are incomplete. The changelog is not a narrative of session history; it is a record of changes to committed substance and their propagation.

**Kernel discipline.** The kernel appears in Introduction before any other framing. If it does not, the interrogator's clearing check failed. A kernel that drifts from the operator's surfaced phrase — because the scribe rendered it more fluently, or because a later session revised it without a changelog entry — is a concept document that has lost its anchor. Kernel changes produce changelog entries naming every downstream artifact affected.

**No section is drafted from substance Claude invented.** Sections the operator did not ground are stubbed. The stub makes the status explicit so a downstream session can complete it. An invented section that reads as grounded is more dangerous than a stub — it implies a commitment the operator never made.

---

## Operating Procedure

Phase 0 runs in a single session or across sessions; the procedure is the same.

1. **Operator opens.** Usually unstructured — a description of the problem, the idea, the context. The interrogator listens for what is grounded in the opening.

2. **Interrogator runs kernel check.** Three moves: surface framing check, why-does-it-matter push, compression check. Does not advance to the section sweep until the recognition criterion is met. Does not propose a kernel candidate.

3. **Kernel written to concept document.** In framework vocabulary, internally. The scribe renders it into Introduction register.

4. **Interrogator runs section sweep.** Each concept section evaluated against what the operator has grounded. Sections with cleared grounding go to production. Sections with gaps get one targeted question in the operator's register. Sections with no grounding get stubbed.

5. **Scribe runs at production.** Each grounded section drafted in science-communicator voice, descending from operator utterances. Thinking-aloud register stripped; substance kept.

6. **Gaps and stubs surfaced explicitly.** The operator sees which sections are complete, which are stubbed, and what the stub contains. No section is left implicitly incomplete.

---

## Phase Closes When

Phase 0 closes when:

- The concept document has a grounded kernel in the Introduction
- Every in-scope section is either populated from operator-grounded input or stubbed with an explicit status
- The operator has reviewed the draft and no section contains substance they do not recognize as their own
- Status flips from `draft` to `approved` after operator review

Phase 0 does not require every section to be complete. Stubs are a valid terminal state for Phase 0 if the operator is aware of them and the downstream phase that will close them is named. What Phase 0 cannot close with is invented content — sections that read as grounded but are not.

---

## Handoff to Phase 1

Phase 1 receives `concept.md` with:

- A grounded kernel in the Introduction
- All populated sections traceable to operator-grounded substance
- Stubs clearly marked with their status
- A changelog if any session amended previously committed content

Phase 1's interrogator will check northstar scenes against concept grounding. The concept document needs to be clear enough that the Phase 1 interrogator can determine which commitments are established (and can be extended into northstar scenes) and which are open (and may generate questions before Phase 1 production runs).

The most important thing Phase 1 inherits from Phase 0 is not the prose — it is the kernel. Every Phase 1 artifact descends from it. If the kernel in the handoff document is borrowed from Claude's inference rather than surfaced from the operator, Phase 1 extends a foundation that was never laid.
