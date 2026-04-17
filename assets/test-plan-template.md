---
artifact: test-plan
phase: 2
project: "[[<Project Name>]]"
release: <R1 | R2 | ...>
status: draft
created: <ISO timestamp>
framework_version: <version>
descends_from:
  - "[[RELEASE]]"
---
# <Project Name> — <Release> Test Plan

<!--
STAMPING INSTRUCTIONS

This template is operator substrate. A Claude instance running Phase 2 stamps it into the downstream project by filling every section below from the release artifact and operator-grounded content.

Four field rules apply throughout:

1. OUTCOME REGISTER — Test rows describe operator-observable outcomes, not mechanism checks.
   A row is operator-observable if the operator can evaluate it by running the skill and looking at the result.
   Mechanism checks (trigger rate, routing accuracy, interrogator-before-production, reference discovery) belong
   in the Phase 5 eval suite, not here. If a candidate row requires inspecting model internals or running a
   programmatic eval to assess, it belongs in the eval suite, not this plan.

2. TABLE SCHEMA — Every row in §The Outcome follows the schema: id | check | traces_to | status | operator_signoff.
   Release-level rows (rows in this file) have no parent — the traces_to field is —.
   Downstream plan rows (spec-level, task-level) name the release-level row id they descend from in traces_to.
   The schema is preserved at all layers so downstream plans can trace upward to this plan.

3. ID FORMAT — Row ids follow the pattern {RELEASE}-TP-{NN} — e.g. R1-TP-01, R2-TP-01.
   Ids are sequential within a release. Do not reuse ids within a plan.

4. CHANGELOG FORMAT — Once any downstream phase has begun, every changelog entry must name the downstream
   artifacts affected.
   Format: date — what changed — why — downstream artifacts affected.
   Entries without downstream impact naming are incomplete.

These rules are enforced by the interrogator before any section goes to the scribe for production.
-->


## Shape of This Test Plan

<!--
One paragraph. What the release is validated against and what it is not.

Describe the operator-level outcome that dominates release validation. Name what counts as passing. Name what
does not belong here (mechanism-level checks) and where those checks live instead (Phase 5 eval suite).

This paragraph should make clear to a reader what the plan is for — not a catalog of every possible check, but
the outcome that determines whether the release ships.

Write in science-communicator register: state the purpose plainly, without inflating it.
-->

_[Stub — describe the operator-level outcome this release is validated against and what the plan excludes.]_


## The Outcome

<!--
Table of test rows. One row per operator-observable check.

Each row follows the schema below. Rows are sorted by theme or project block as the release warrants.

Schema:
| id | check | traces_to | status | operator_signoff |

FIELD SEMANTICS:

id
  Format: {RELEASE}-TP-{NN} — e.g. R1-TP-01. Sequential within this release.
  Ids are permanent once committed. Downstream plans name these ids in their traces_to fields.

check
  One sentence. The observable condition the operator validates.
  Written in the register the operator will use when performing it — not in architecture vocabulary,
  not in mechanism vocabulary. If evaluating the row requires running a programmatic check, it belongs
  in the Phase 5 eval suite, not here.

traces_to
  Parent test row id. Release-level rows have no parent — field is —.
  This column is preserved here so downstream plans (spec-level, task-level) can trace upward to these rows.

status
  One of: pending | passed | failed | accepted-limitation
  Leave as pending until the operator performs the check.
  accepted-limitation is valid when a failure is explicitly accepted and logged in the skill or its references.

operator_signoff
  Leave empty until the operator closes the row.
  Populated by the operator at validation time, not at authoring time.

Derive row content from the release artifact's §Definition of Done. Every Definition of Done condition
maps to at least one test row. Rows that cannot be traced to a Definition of Done condition are suspect —
either the condition belongs in the eval suite or the Definition of Done is incomplete.
-->

| id | check | traces_to | status | operator_signoff |
|---|---|---|---|---|
| _[RELEASE]-TP-01_ | _[Stub — fill from release §Definition of Done.]_ | — | pending | |

<!--
Continue adding rows until every Definition of Done condition maps to at least one row.
Sort rows by project or theme block as the release warrants.
-->


## Test Plan Closure

<!--
One paragraph. Conditions under which the plan closes.

Reference row statuses and operator signoff. The plan closes when all rows are passed or accepted-limitation
with operator signoff recorded.

Name any additional upstream conditions the release artifact commits (e.g. a Definition of Done condition
that is tested outside this plan's row set). Reference the upstream artifact by name.

Write plainly. This section is read by the operator at validation time to confirm when they are done.
-->

_[Stub — describe the conditions under which the plan closes, referencing row statuses, operator signoff, and any upstream release conditions.]_


## Changelog

<!--
Required once any downstream phase has begun.

Format per entry:
- **<ISO date> — <Short title of change>.** <What changed.> <Why.> _Affects:_ <downstream artifacts affected by this change, by name>.

Entries without downstream impact naming are incomplete. If a change has no downstream effects, note that
explicitly rather than omitting the field.

Leave blank until a downstream phase begins. Do not pre-populate with placeholder entries.
-->
