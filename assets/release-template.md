---
artifact: release
phase: 2
project: "[[<Project Name>]]"
release: <R1 | R2 | ...>
status: draft
created: <ISO timestamp>
framework_version: <version>
descends_from:
  - "[[ROADMAP]]"
---
# <Project Name> — <Release ID>

<!--
STAMPING INSTRUCTIONS

This template is operator substrate. A Claude instance running Phase 2 stamps it into the downstream project by filling every section below from roadmap-grounded and operator-grounded content.

Five field rules apply throughout:

1. DESCENT FROM ROADMAP — Every commitment in this release must trace back to a roadmap entry.
   The release activates a roadmap-planned release; it does not introduce scope the roadmap did not name.
   If the operator asks for scope the roadmap does not support, flag the gap — do not fill it silently.

2. STANDALONE PRODUCT FRAMING — This release is a complete thing, not an increment toward something.
   "Shape of This Release" frames the release on its own terms, not as a step in a sequence.
   Reference the sequence only to orient the reader; do not let sequencing become the frame.

3. BINDING QUALITY STANDARD AS INPUT TO PHASE 3 — Each constraint in "Binding Quality Standard"
   passes forward to Phase 3 as a resolution requirement. Write each constraint specifically enough
   that an architect reading it knows exactly what they must resolve. Vague constraints produce
   vague architecture.

4. CHANGELOG FORMAT — Once any downstream phase has begun, every changelog entry must name
   the downstream artifacts affected.
   Format: date — what changed — why — downstream artifacts affected.
   Entries without downstream impact naming are incomplete.

5. STUB RULE — No section is drafted from substance Claude had to invent.
   Sections the operator has not grounded are left as stubs with a single italicized placeholder line.
   Stubs are not failures; they signal where Phase 2 work remains open.

STUB SECTIONS — Two sections are intentionally structural stubs. Do not fill them:
- Schedule links outward to the Schedule artifact. Replace [[SCHEDULE]] with the project's actual wikilink.
- Test Plan links outward to the Test Plan artifact. Replace [[TEST-PLAN]] with the project's actual wikilink.
These sections are navigation stubs in the release; their content lives in the linked artifacts.
-->


## Shape of This Release

<!--
What this release is within the project sequence. Standalone product framing.

Frame the release as a complete thing — what it is, what it produces, why it stands on its own.
Reference the roadmap sequence only enough to orient the reader. Do not let "release N of M"
become the primary frame; a reader should understand the release without knowing how many releases
the project has.

If this is a single-release project, say so. A single-release project still frames its release
as a complete product — the sequence is degenerate, not the framing.

One to two paragraphs. Stub if operator has not grounded the release's shape.
-->

_[Stub — fill from operator-grounded release framing. State what this release is as a standalone product and where it sits in the project sequence.]_


## What This Release Ships

<!--
Concrete artifacts and capabilities. Specific enough that a reader can determine whether a given
thing is in scope.

List the release's deliverables. Each item should be specific: a named artifact, a named capability,
a named system. Avoid abstract category names that don't constrain scope ("a set of documents,"
"necessary tooling").

The list here is the authoritative scope boundary. Anything not listed is out of scope unless
explicitly called out in a later section. If you need to qualify scope (e.g., "Phase 3 will
determine the exact file structure"), do so — but name what is unresolved, don't omit it.

Stub if operator has not grounded what the release produces.
-->

_[Stub — fill from operator-grounded deliverables. Name each artifact, file, or capability this release produces.]_


## Binding Quality Standard

<!--
Each constraint from the release's external standard mapped to a specific commitment.

Phase 3 receives each item in this section as an input constraint and resolves it to a
specific structural commitment. Write constraints specifically enough for an architect to act on:
not "conform to good engineering practice" but "conform to [named standard] as documented at
[source], specifically [what that means for this release]."

Format per constraint:
- **[Constraint name].** [What the constraint requires.] [What it means for Phase 3 to resolve it.]
  - Sub-bullets for clarifying sub-commitments, if needed.

Where the external standard has named sub-requirements, enumerate them rather than summarizing.
An architect who has not read the external standard should be able to derive Phase 3's full
scope of resolution work from this section alone.

Stub if operator has not grounded the quality standard.
-->

_[Stub — fill from operator-grounded quality commitments. Map each external standard to a specific constraint Phase 3 must resolve.]_


## Execution Resourcing

<!--
Executor roster: name, role, tool access, spawn pattern.

List every executor this release uses. For each:
- Name and role: what this executor does in the release.
- Full definition location: where the executor's tool access, system prompt, and substrate live.
  Machine executors live in .claude/agents/; the coordinator's session-start instructions live in CLAUDE.md.
- Spawn pattern: how and when the coordinator spawns this executor (fresh per iteration, persistent,
  once per session, etc.).

Reference .claude/agents/ definitions and CLAUDE.md for detail — do not reproduce their content
here, just orient the reader to where each executor is fully defined.

If the executor roster is not yet decided, stub this section. Do not fabricate executors.
-->

_[Stub — fill from operator-grounded executor roster. Name each executor, their role, where their full definition lives, and their spawn pattern.]_


## Scope Exclusions

<!--
What is explicitly not in this release. Prevents scope creep.

Name exclusions, not just absences. An absence is something not on the list above; an exclusion
is something that might plausibly appear on the list above but is deliberately not there.

Format per exclusion:
- **[Excluded thing].** [One sentence explaining why it is excluded — not just that it is excluded.]

Stub if operator has not grounded what the exclusions are. A release with no named exclusions
is a release that has not been stress-tested against scope creep.
-->

_[Stub — fill from operator-grounded exclusions. Name what is explicitly out of scope and why each exclusion was deliberate.]_


## Definition of Done

<!--
Observable conditions that close the release.

Each condition must be traceable: name the test plan row or upstream artifact section it traces to.
A condition that cannot be traced is either incomplete or belongs in the test plan as a new row.

Format per condition:
- [Observable condition.] _Traces to:_ [test plan row id or upstream artifact section.]

Write conditions in the register the operator will use when checking them — not mechanism checks,
but what the operator can see and confirm. Mechanism checks (trigger rate, routing fidelity, etc.)
belong in the test plan, not here.

Stub if the definition of done is not yet grounded. Phase 3 and Phase 5 may refine this section
as they resolve structural questions — plan for iteration.
-->

_[Stub — fill from operator-grounded observable closure conditions. Each condition names what to check and where it traces in the test plan.]_


### Schedule

- _See: [[SCHEDULE|Schedule]]_


### Test Plan

- _See: [[TEST-PLAN|Test Plan]]_


## Changelog

<!--
Required once any downstream phase has begun.

Format per entry:
- **<ISO date> — <Short title of change>.** <What changed.> <Why.> _Affects:_ <downstream artifacts affected by this change, by name>.

Entries without downstream impact naming are incomplete. If a change has no downstream effects,
note that explicitly rather than omitting the field.

Leave blank until a downstream phase begins. Do not pre-populate with placeholder entries.
-->
