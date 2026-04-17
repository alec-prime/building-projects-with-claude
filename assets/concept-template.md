---
artifact: concept
phase: 0
project: "[[<Project Name>]]"
release:
status: draft
created: <ISO timestamp>
framework_version: <version>
descends_from: []
---
# <Project Name> — Concept

<!--
STAMPING INSTRUCTIONS

This template is operator substrate. A Claude instance running Phase 0 stamps it into the downstream project by filling every section below from operator-grounded content.

Three field rules apply throughout:

1. KERNEL PLACEMENT — The kernel must appear in the Introduction before any other framing.
   The kernel is the compressed statement of what the project is, one layer below its surface description.
   It is surfaced through the interrogator's three-move protocol, not proposed by Claude.
   Do not begin filling any other section until the kernel has landed and been written here.

2. CHANGELOG FORMAT — Once any downstream phase has begun, every changelog entry must name the downstream artifacts affected.
   Format: date — what changed — why — downstream artifacts affected.
   Entries without downstream impact naming are incomplete.

3. STUB RULE — No section is drafted from substance Claude had to invent.
   Sections the operator did not ground are left as stubs with a single italicized placeholder line.
   Stubs are not failures; they signal where Phase 0 work remains open.

These rules are enforced by the interrogator before any section goes to the scribe for production.
-->


## Introduction

<!--
Frames the project from the kernel outward. Teaches a cold reader why this project exists.

This is not a summary — it is an entry point. A reader encountering the project for the first time should finish the Introduction knowing what the project is for and why it matters, without needing to read anything else first.

The kernel must appear here before any other framing. If the interrogator has not yet surfaced the kernel, do not draft this section — stub it.

Write in science-communicator register: demonstrate rather than insist, teach rather than convince.
-->

_[Stub — kernel not yet surfaced. Run interrogator kernel-surfacing protocol before drafting.]_


## The Thesis

<!--
Compressed statement of what the project is and does.

The first sentence descends from the kernel. LLM collaboration, if present, is the enabling condition — not the subject.

One to two paragraphs. If the operator has grounded a clear thesis, render it here. If not, stub.
-->

_[Stub — fill from operator-grounded thesis after kernel is committed in Introduction.]_


## The Phases

<!--
Pipeline overview. One bullet per phase: name, primary mode, terminal artifacts.

Derive from the project's architecture once Phase 3 has been reached. For a fresh Phase 0 concept, this section describes the framework's seven-phase pipeline as it applies to this project, noting any phases that are degenerate (e.g., single-release projects with a minimal roadmap).

Format per phase:
- **Phase N — Name.** Primary mode. Terminal artifacts: `artifact-name.md`.
-->

_[Stub — fill after project-specific phase shape is grounded with operator.]_


## Boundaries

<!--
Three subsections: In scope, Out of scope, Fixed constraints.

IN SCOPE — What this project covers. Specific enough that a reader can determine whether a given thing is in scope.

OUT OF SCOPE — What is explicitly excluded. Prevents scope creep by naming exclusions, not just absences.

FIXED CONSTRAINTS — Constraints that are not negotiable within this release. Each carries a one-line gloss deriving it from the kernel. Format:
- <Constraint statement.> Derives from the kernel because <one-line rationale rooted in what the project is for>.

Stub any subsection the operator has not grounded.
-->

**In scope**

_[Stub — fill from operator-grounded scope definition.]_

**Out of scope**

_[Stub — fill from operator-grounded exclusions.]_

**Fixed constraints**

_[Stub — fill from operator-grounded constraints, each with a kernel-derived gloss.]_


## Success Criteria

<!--
Observable conditions. Written so a reader outside the project can evaluate them without additional context.

Each criterion should be checkable by someone who has read only this document. Avoid criteria that require inside knowledge to interpret.

Stub if the operator has not grounded what success looks like.
-->

_[Stub — fill from operator-grounded observable outcomes.]_


## Open Questions

<!--
Unresolved tensions with resolution mechanism named.

Format per question:
- <The question.> _Blocks:_ <what it prevents from being settled>. _Answer source:_ <where the answer comes from — which phase, which artifact, which event>.

Surface questions the interrogator could not resolve from available operator input. Do not invent resolutions.
-->

_[Stub — fill as interrogator surfaces unresolved tensions during Phase 0 session work.]_


## Precedent & Alternatives

<!--
Two subsections.

PRECEDENT — Lineage. What informed this version: prior work, analogous frameworks, disciplines this project descends from. A cold reader should be able to trace where the project's instincts come from.

ALTERNATIVES — What was considered and set aside. For each: what it was, why it was set aside. Alternatives sections earn their keep by showing that the current approach was chosen, not defaulted to.

Stub either subsection if the operator has not grounded it. Do not invent lineage or alternatives.
-->

**Precedent**

_[Stub — fill from operator-grounded lineage and informing prior work.]_

**Alternatives considered**

_[Stub — fill from operator-grounded alternatives that were considered and set aside.]_


## Stakeholders

<!--
Who cares about this project, what they care about, and what they influence.

Format per stakeholder:
- _<Role or description>._ <What they care about.> <What they influence in this project.>

Include the primary operator and any downstream audiences or collaborators whose needs shaped the project's scope or communicability requirements.

Stub if the operator has not grounded the stakeholder set.
-->

_[Stub — fill from operator-grounded stakeholder map.]_


## Changelog

<!--
Required once any downstream phase has begun.

Format per entry:
- **<ISO date> — <Short title of change>.** <What changed.> <Why.> _Affects:_ <downstream artifacts affected by this change, by name>.

Entries without downstream impact naming are incomplete. If a change has no downstream effects, note that explicitly rather than omitting the field.

Leave blank until a downstream phase begins. Do not pre-populate with placeholder entries.
-->
