---
artifact: phase-reference
phase: 1
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
  - "[[NORTHSTAR]]"
  - "[[MOCKUP]]"
  - "[[ROADMAP]]"
---
# Phase 1 — Northstar, Mockup & Roadmap

## Purpose

Phase 1 makes the concept tangible and maps the route to completion. Where Phase 0 teaches a cold reader what the project is and why it matters, Phase 1 extends that understanding outward along two axes: what the project feels like to succeed at (the [[NORTHSTAR|northstar]] and [[MOCKUP|mockup]]) and how the project gets built (the [[ROADMAP|roadmap]]). These three artifacts are the first outward-communicating artifacts in the pipeline — legible to readers outside the project, useful as guides for the phases that follow.

Phase 1 does not activate releases, commit architecture, or design execution. The northstar and mockup illustrate the concept's payoff; the roadmap maps the release sequence. Activation is Phase 2's job.

---

## Roles

Three roles run in Phase 1:

- **Interrogator** — runs first. Checks northstar scenes against concept grounding and checks the roadmap's release sequence against what the concept and illustrated end state commit. Production does not begin until the interrogator has cleared the substance.
- **Scribe** — runs at production. Northstar is authored in abstraction register; mockup in instantiation register; roadmap in map register.
- **Calibrator** — not active in Phase 1.

---

## The Northstar

The northstar extends a specific concept commitment into phenomenological territory — it describes what the project's success feels like at the level of experience, not what it technically delivers. The distinction matters because the northstar is the artifact the release-level test plan ultimately traces back to. A northstar authored at the technical-capability level produces test criteria that can pass mechanically while the actual felt experience fails.

### Abstraction level

The northstar is written at the level of abstraction — no specific project names, operator names, or filenames inside scene bodies. This is not stylistic; it is what makes the northstar re-instantiable. If a northstar scene requires knowing the specific project to understand it, the scene is anchored to an instance rather than to the pattern the instance illustrates. A re-instantiable scene can be satisfied by any project running the same framework; the pattern holds regardless of what is being built or by whom.

Northstar scenes name which concept claim they pay off. This trace is what connects the phenomenological description back to the grounded commitments in the concept document — it is what makes the northstar descend from the concept rather than float independently.

### Scene structure

Each scene has a setting, a description of how it goes, a summary of what it produced, and a statement of what makes this the scene — which pattern it illustrates, which claim it earns. The setting establishes context at abstraction level. How it goes is the substantive content: what happens, in enough detail that a reader can understand whether a real session satisfied the scene. What it produced names the tangible output. What makes this the scene is the interpretive beat — the explicit claim the scene is earning, stated so a reader checking the northstar against actual experience knows what they are checking against.

### Re-instantiability

The northstar includes an explicit re-instantiability section that confirms the scenes survive substitution of project, operator, filenames, and tools. This section follows the scenes rather than preceding them — the claim of re-instantiability is earned by having shown the scenes first, not asserted in advance. A reader can verify the claim by checking whether each scene's essential pattern holds once all the specific names are swapped out.

### Scribe register for northstar

The scribe authors the northstar in abstraction register: operationally concrete enough to be useful as a reference, abstract enough to survive substitution. The failure mode is scenes that read as plausible but are secretly anchored to one instance — they contain specifics that appear generic, project-type assumptions, or medium assumptions that do not hold across project types.

---

## The Mockup

The mockup is one concrete instantiation of the northstar scenes. Where the northstar describes the pattern at abstraction level, the mockup renders it in the register the project's actual external surface calls for. A different project running the same framework would have a different mockup against the same northstar.

### Medium-follows-surface rule

The mockup medium follows the project's external surface. Visual products get visual mockups. Scripted experiences get scripts. Document-and-reading frameworks get narrated prose. This is not a format preference — it is a functional constraint. The mockup is the artifact that closes the gap between "what it feels like" (northstar) and "what it actually is" (the product itself). That gap closes only if the mockup is rendered in the medium the product operates in. A text-document framework whose mockup consists of interface screenshots is illustrating a different project from the one being built.

The reason to make this explicit in the reference file is that the default temptation is to mock up whatever is easiest or most familiar to render, rather than what the project's surface actually calls for. The medium-follows-surface rule redirects that instinct.

### Scene-to-scene correspondence

One mockup scene per northstar scene, in the same order. This correspondence is structural: it keeps the mockup traceable to the northstar and the northstar traceable to the concept. A mockup scene that does not correspond to a northstar scene is either illustrating something outside the northstar's scope (and therefore not grounded in the concept commitments) or the northstar is missing a scene it should have had.

### Mockup scene structure

Each mockup scene has the same subsections:

- **Setting** — concrete project, concrete moment, concrete artifacts in play. This is where abstraction collapses into instance: the specific project is named, the specific session is named, the specific artifacts open on the desk are named.
- **How it goes** — dramatized prose, with operator utterances and Claude responses in blockquotes. Narration at decision points explains what is happening and why, particularly the interrogator's logic at points where it asks a question or decides not to ask one.
- **What the session produced** — the tangible output of this scene: artifacts written, decisions committed, questions answered.
- **What makes this the scene** — the pattern the scene dramatizes, the claim it earns, stated explicitly.

The narration at decision points carries interpretive weight that the dialogue alone cannot. A scene that shows what was said without explaining what the interrogator was doing at each choice reads as a transcript, not as an illustration of a pattern. The pattern is what the reader needs to recognize in their own sessions; the narration is what surfaces it.

### Scribe register for mockup

The scribe authors the mockup in instantiation register: specific, dramatized, with names and artifacts and moments that are particular to this one instance. The failure mode is a mockup that reads as abstract — scenes that could apply to any project because the specifics have been softened. That failure collapses the mockup into a second northstar rather than into the concrete illustration the northstar requires.

---

## The Roadmap

The roadmap commits the release sequence: how many releases, what each one is, in what order they ship. It is a Phase 1 sibling alongside the northstar and mockup, not a Phase 0 artifact and not a Phase 2 activation. The roadmap descends from the concept — it is the concept's projection onto a release timeline, not a derivation from the illustrated end state.

### What the roadmap commits

The roadmap commits release count, release names, one-line descriptions, and the order. It points at each release's release artifact for activation detail. What the roadmap does not do: activate releases, commit scope, set quality standards, or establish definitions of done. Those belong to Phase 2. Any activation-flavored content in the roadmap is a scope error.

The reason for this strict separation is that the roadmap is a project-level artifact — it maps the whole project, not a single release. The release artifact activates one release at a time, carrying the specific commitments that govern that release's execution. Mixing activation content into the roadmap would couple a release's scope decisions to the project-level view, making it harder to revise either independently.

Single-release projects still have a Release Sequence section. The structure is present even when degenerate: a roadmap with one entry is still a roadmap, and the activation/roadmap distinction still applies. This matters for downstream phases that read the roadmap as a fixed artifact independent of how many entries it has.

### Roadmap descent from concept

The roadmap descends from the concept, not from the northstar. The concept commits what the project is; the roadmap maps how the project gets built. The northstar commits what success feels like; the roadmap maps how to get there. These are parallel derivations from the concept rather than a chain where roadmap follows northstar.

The frontmatter `descends_from` field names `CONCEPT`, not `NORTHSTAR`. This lineage matters for the interrogator's check in Phase 1: the interrogator checks the roadmap's release sequence against concept grounding, not against northstar scenes. A release sequence that is coherent with the northstar but not grounded in the concept is floating — it may be beautifully illustrated but has no anchor in the project's committed substance.

### Scribe register for roadmap

The scribe authors the roadmap in map register: clear, navigational, concerned with sequence and destination. The roadmap reads as a map, not as a justification or an argument. Its job is to show where the project is going and in what order, not to make the case for that ordering. If the ordering needs justification, that justification belongs in the concept's rationale or in a changelog entry, not in the roadmap's prose.

---

## Interrogator in Phase 1

The interrogator runs before any Phase 1 production. Its two checks are related but distinct.

**Northstar grounding check.** For each proposed northstar scene, the interrogator checks whether the concept commits a specific claim this scene extends into phenomenological territory. A northstar scene that does not pay off a concept claim is either illustrating something the concept does not commit (a scope error) or the concept has an implicit commitment that was not surfaced (an interrogator failure in Phase 0). Either condition produces a question before production runs — either to clarify which concept claim the scene descends from, or to surface the implicit commitment and determine whether it belongs in the concept.

**Roadmap release-sequence check.** The interrogator checks whether the proposed release sequence is grounded in what the concept commits about project scope and completion criteria. A release sequence that implies a scope beyond the concept, or that is ordered in a way the concept's open questions would contest, is not yet production-ready. The interrogator asks one targeted question in the operator's register — not about release planning vocabulary, but about what the operator pictures when they imagine the project being done.

The interrogator's Phase 1 work is lighter than Phase 0: much of the grounding is already committed in the concept document, and Phase 1's job is extension rather than origination. But lighter does not mean optional. The concept document commits what the project is; Phase 1 commits what success feels like and how to get there. Those are new commitments, and new commitments need grounding before production.

---

## Operating Procedure

1. **Interrogator checks northstar grounding.** For each proposed scene, checks whether the concept grounds the claim the scene will pay off. Where grounding is present, notes which concept commitment the scene extends. Where grounding is absent or ambiguous, asks one targeted question.

2. **Northstar production runs.** Scribe authors northstar scenes in abstraction register, each scene explicitly naming which concept claim it pays off. Re-instantiability section written after scenes.

3. **Mockup production runs.** Scribe authors one mockup scene per northstar scene, in the same order, in the medium the project's surface calls for. Each scene dramatizes the corresponding northstar pattern with concrete project, names, and artifacts.

4. **Interrogator checks roadmap release sequence.** Checks proposed release sequence against concept grounding — release count, order, and one-line descriptions are each grounded in what the concept commits about the project's scope and completion criteria.

5. **Roadmap production runs.** Scribe authors roadmap in map register: release sequence committed, each release pointing at its release artifact for activation detail.

6. **No activation content.** Any scope, quality standard, definition of done, or executor detail that surfaces during Phase 1 does not land in the northstar, mockup, or roadmap. It waits for Phase 2.

---

## Phase Closes When

Phase 1 closes when:

- The northstar has scenes at abstraction level, each paying off a named concept commitment
- The re-instantiability section follows the scenes and the claim holds — each scene's pattern survives substitution of project, operator, filenames, and tools
- The mockup has one scene per northstar scene, in the same order, in the medium the project's surface calls for
- The roadmap commits a release sequence without activation content, pointing at release artifacts for activation detail
- The operator has reviewed all three artifacts and no scene, description, or release entry contains substance they do not recognize as consistent with the concept
- Status flips from `draft` to `approved` after operator review

Phase 1 does not require perfect prose — it requires that the patterns are correct. A northstar scene with draft-quality language but a clear abstraction-level pattern is a better handoff to Phase 2 than a polished scene that is secretly anchored to one instance.

---

## Handoff to Phase 2

Phase 2 receives:

- `northstar.md` — scenes at abstraction level, each naming its concept claim, with a re-instantiability confirmation
- `mockup.md` — one concrete instantiation per northstar scene, dramatized in the project's medium
- `roadmap.md` — release sequence committed, pointing at release artifacts for activation detail

Phase 2's interrogator checks release commitments against roadmap grounding. The roadmap needs to be clear enough that the Phase 2 interrogator can determine which release is being activated and what the concept and roadmap committed about it. A roadmap that lists releases without grounded one-line descriptions or that implies activation content in its prose will require a Phase 1 amendment before Phase 2 can proceed cleanly.

The northstar and mockup are not Phase 2 inputs in the same operational sense — Phase 2 does not derive from them directly. But they are standing reference: the release artifact's definition of done and the release-level test plan both ultimately trace back to the northstar. Phase 2 needs to be able to reach the northstar through the Phase 1 artifacts it inherits. Downstream from Phase 2, the [[SPEC|spec]] and execution planning phases inherit the northstar's patterns as the lived-experience standard the build loop ultimately serves.
