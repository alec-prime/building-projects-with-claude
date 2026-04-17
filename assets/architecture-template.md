---
artifact: asset-authoring-instructions
asset: architecture-template
phase: 3
framework_version: 0.1.0
descends_from:
  - "[[RELEASE]]"
---
# Architecture Document Authoring Guide

This is an authoring guide for a Claude instance running Phase 3 on a downstream project. It explains what an architecture document needs to accomplish, why each part of it matters, and how to author it correctly. It is not a fill-in template.

---

## What Phase 3 Is For

Phase 3's job is to stress-test the [[RELEASE|release]] against its binding quality standard before anyone spends time building. The release arrived from Phase 2 with a set of constraints — the standards and commitments that define what a successful release looks like. Phase 3 receives each of those constraints and asks: what structural decision resolves this? What specific commitment would make this constraint auditable?

The architecture document is where those resolutions live. Its purpose is not to plan the project at a high level or describe what it will build. It is to prove, section by section, that every binding constraint from the release has been turned into a specific commitment that can be checked downstream. A constraint that survives Phase 3 without a corresponding commitment is a deferred decision wearing the clothes of a made one — and the downstream phases will surface it the hard way.

If Phase 3 surfaces questions the release left open, those questions get logged with a resolution mechanism: a named phase and a named artifact that will close them. Architecture does not leave questions hanging; it either resolves them or explicitly routes them.

When Phase 3 closes, two things should be true: every constraint is mapped, and every open question names who resolves it.

---

## The Register

Architecture artifacts are inward-facing. They are consumed by build-time Claude — a Phase 4 instance reading this document to author a [[SPEC|spec]] — not by operators or future users. Write accordingly.

In practice, this means: prefer structured fields and tables where substance allows. Prose that calibrates judgment — explaining why a decision was made, what it rules out, what edge case it addresses — earns its place. Prose that orients, introduces, or explains what is already clear from the structure does not.

The architecture document is not the place to demonstrate understanding of the project. It is the place to commit to structural decisions in a form the downstream consumer can act on. Terseness is a virtue here; completeness is a requirement.

---

## Descent from Release

The architecture document descends from the release's Binding Quality Standard. Every constraint in that section must map to a specific commitment in the architecture. The mapping must be auditable: a reader who takes any constraint from the release and goes looking in the architecture should find the section and paragraph that resolves it, without ambiguity.

This means the architecture is shaped by the release it descends from, not by any generic template for what an architecture document looks like. Two releases with different binding quality standards will produce architecturally different documents. That is correct. An architecture document that looks the same regardless of what release it's resolving is not serving its purpose.

As you author, maintain the mapping explicitly. Whether you do this through section naming, through a cross-reference table, or through explicit annotation is a structural decision you make for this release — but the mapping itself is not optional. A reader checking descent should not have to infer it.

---

## Open Questions

Architecture surfaces the questions Phase 3 cannot close. These are not failures; they are honest accounting. The format is: the question, what it would block if left unresolved, and which phase closes it.

The resolution mechanism is not decoration. A question without a named resolution phase is an orphan — Phase 4 or Phase 5 will eventually discover the gap, often after work has been built against it. Phase 3's architecture document is the last moment when the project still has a clean slate; routing questions here is cheap. Discovering them in Phase 5 is not.

Write questions that are genuine open questions — things the architecture has a reason not to close. Do not record decisions you've made as open questions to hedge them. The architecture document is a commitment record; hedged decisions are worse than no decision at all.

---

## Out of Scope

Every architecture document should have an explicit section naming what Phase 3 does not decide and which downstream phase decides each thing. This is not a disclaimer; it is a boundary-setting commitment that the downstream phases depend on.

The reason this matters: without an explicit out-of-scope section, downstream phases inherit a question about whether something was decided or merely unaddressed. A Phase 4 instance reading an architecture that commits to X and Y but is silent on Z must decide whether Z was deliberately left to Phase 4 or was accidentally omitted. The out-of-scope section removes that ambiguity. Z belongs to Phase 4, explicitly, and Phase 4 can act on that without re-litigating Phase 3.

Name the downstream phase for each excluded decision. "Not decided" without a downstream owner is not an out-of-scope entry — it is a gap.

---

## The Interrogator in Phase 3

The interrogator runs before production in Phase 3. Its job here is not kernel-surfacing — that work happened in Phase 0. Its job is to check each architectural question against its upstream grounding before committing to an answer.

The pattern to watch for: an architectural question that the release left genuinely open, where the upstream artifacts don't contain enough substance to ground a structural decision. When this happens, the interrogator does not invent a resolution. It translates the question into the operator's register — without architecture vocabulary — and asks before the commitment lands in the document.

The translation matters because architecture vocabulary tends to anchor the operator's answer. "Do you want an event-driven or polling architecture?" asked directly invites the operator to pick a term. "When you picture this — is it always watching quietly in the background, or does it wake up when something happens?" invites the operator to describe what they actually mean. The second question produces substrate for the architectural decision; the first produces label selection.

If the interrogator has confirmed upstream grounding before Phase 3 begins, and the release's binding quality standard is sufficiently concrete, the interrogator may run quickly through Phase 3 with few questions. That is the expected case for a well-formed release. Architectural questions that resist upstream grounding are the signal worth attending to.

---

## What the Architecture Document Does Not Decide

Phase 3 commits what the release constrains. It does not originate requirements, design interfaces, author reference file contents, or commit the specifics Phase 4 will package into a spec.

The practical corollary: if a decision belongs to Phase 4 — field-level structure, specific file contents, schema and format details — do not commit it in the architecture. Committing it here either boxes Phase 4 into a decision it should have room to make, or results in a duplicate commitment that has to stay in sync across both documents. Phase 3's commitments are at the structural level; Phase 4's are at the specification level. The boundary is real and matters.

Similarly, Phase 3 does not re-litigate Phase 2. The release's binding quality standard arrived from Phase 2 as an input. If something in the standard seems wrong, that is a Phase 2 issue — surface it as an escalation rather than routing around it in the architecture.

---

## Phase 3 Closes When

Phase 3 closes under three conditions, all required:

Every binding constraint from the release's Binding Quality Standard maps to a specific structural commitment in this document. The mapping is auditable — a reader checking any release constraint finds the section and paragraph that resolves it.

Open questions are logged with the resolution mechanism named: which phase closes each question, and where the answer lands.

Status flips from `draft` to `approved` after operator review. The operator is the authority who confirms that the architecture is a complete and credible resolution of the release's constraints before Phase 4 begins.

Phase 4 begins on approval. Its first work is packaging the architectural commitments into a spec that producers can execute against.
