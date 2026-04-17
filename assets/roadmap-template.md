---
artifact: roadmap
phase: 1
project: "[[<Project Name>]]"
release:
status: draft
created: <ISO timestamp>
framework_version: <version>
descends_from:
  - "[[CONCEPT]]"
---
# <Project Name> — Release Roadmap

<!--
STAMPING INSTRUCTIONS

This template is operator substrate. A Claude instance running Phase 1 stamps it into the downstream project by filling every section below from operator-grounded content.

Three field rules apply throughout:

1. NO ACTIVATION CONTENT — The roadmap commits release sequence only. It does not activate any release.
   Activation content — scope, quality standard, execution resourcing, definition of done — belongs in the
   release artifact, not here. If the operator asks to include activation detail in the roadmap, redirect
   them to Phase 2: that content goes in each release's own release artifact, not in the roadmap.

2. DEGENERATE STRUCTURE IS VALID — Single-release projects still have a Release Sequence section.
   The roadmap structure is present even when there is only one entry. A project with one release has
   a roadmap with one bullet. Do not omit the section or treat single-entry structure as incomplete.

3. CHANGELOG FORMAT — Once any downstream phase has begun, every changelog entry must name the downstream
   artifacts affected.
   Format: date — what changed — why — downstream artifacts affected.
   Entries without downstream impact naming are incomplete.

Write in scribe register: map register specifically. The roadmap is a navigational artifact — it orients
the reader to the release sequence and points them toward activation detail in the right place. It does
not sell the project or argue for the structure.
-->


## Shape of This Roadmap

<!--
One paragraph. Commit what the roadmap covers and what it does not.

State: what releases exist, in what order, and that each release's activation detail lives in its own
release artifact. Point the reader toward release artifacts for activation content (scope, quality
standard, definition of done).

Do not describe phases, architecture, or any content that belongs in other artifacts. The roadmap's
job is sequencing and handoff — nothing beyond that.
-->

_[Stub — fill with one paragraph describing the release count, sequence, and where activation detail lives for each release.]_


## Release Sequence

<!--
One bullet per release. Format:

- **<Release label> — <Release name>.** <One-line description of what this release is.> <Link to release artifact.>

Link format: [[RELEASE|R1's release artifact]] — use Obsidian wikilink aliased to preserve surface grammar.

Single-release projects: one bullet. The structure is present; it is simply not degenerate in the negative
sense — a single release is a valid roadmap. Do not add a note explaining that there is only one release
unless it would genuinely confuse a reader (e.g., if the project's name or concept suggests multiple
releases were expected).

Multi-release projects: one bullet per release, in shipping order. Each bullet names the release label,
a short name for what the release is, one line of description, and a link to the release artifact.

Do not include scope, quality standard, or definition of done here. Those belong in the release artifact.
If the one-line description starts to carry activation weight, it is too long — pull back to the release
artifact.
-->

_[Stub — fill with one bullet per release, in shipping order.]_


## Changelog

<!--
Required once any downstream phase has begun.

Format per entry:
- **<ISO date> — <Short title of change>.** <What changed.> <Why.> _Affects:_ <downstream artifacts affected by this change, by name>.

Entries without downstream impact naming are incomplete. If a change has no downstream effects, note
that explicitly rather than omitting the field.

Leave blank until a downstream phase begins. Do not pre-populate with placeholder entries.
-->
