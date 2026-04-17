---
artifact: phase-reference
phase: 6
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
---
# Phase 6 — Execution

## Purpose

Phase 6 is pure execution. The coordinator runs the producer↔supervisor iteration loop against the work packages Phase 5 delivered. No planning happens here. No derivation. The decisions about what to build, how it should be structured, what counts as correct, and what the loop runs against were all made upstream. Phase 6 runs them.

The loop's job is straightforward: deliver a unit of work to the producer, collect output, deliver that output to the supervisor, and route the verdict — advance, rework, or escalate — until either all units close or a wall is hit. The coordinator does not interpret what it sees. It does not form a view on whether a rework verdict was fair or an advance verdict was generous. It routes.

What Phase 6 does not do: originate requirements, reinterpret spec or architecture decisions, adapt the loop structure in response to what it's seeing, or perform any of the work packages itself. If anything the coordinator encounters seems to require one of those moves, that is a signal that an escalation is warranted — not a license to exercise judgment.

---

## Roles

No universal roles run in Phase 6. The interrogator, scribe, and calibrator are all upstream roles — they ran in phases 0 through 5, and their outputs are already committed in the artifacts Phase 6 executes against. The coordinator and its subagents run the execution loop; those are build-time execution agents defined in `.claude/agents/` for this release, not universal framework roles.

---

## The Iteration Loop

The shape of Phase 5's work handoff determines what counts as a unit of work. That shape is committed; the coordinator does not renegotiate it. Within a unit, the loop runs the same way regardless of how units relate to each other.

**Loop structure:**

```
coordinator delivers unit → producer drafts/refines → supervisor evaluates → verdict
```

The coordinator delivers the unit specification and any inputs the work package identifies. The producer drafts or refines skill content. The supervisor evaluates the output against the standard the work package commits. The supervisor returns one of three verdicts.

### Supervisor Gating

The supervisor is a fresh-context subagent spawned per iteration. It evaluates producer output against the acceptance criteria, test plan entries, and supervisor standard committed in the work package. The supervisor also runs behavioral evals from the eval suite as standing reference for what correct skill behavior looks like.

The supervisor's job is to return a verdict. That verdict is the gate. The coordinator does not re-evaluate the output after the verdict arrives; the verdict is the determination.

The reason the supervisor gate is clean — a single verdict with no back-and-forth — is that ambiguous gating creates the same failure it is supposed to catch: a loop that continues past the point where upstream artifacts need amendment. A supervisor that asks the coordinator to use judgment on a marginal output is a supervisor that has introduced the very interpretive layer the verdict system is designed to remove.

### Verdicts and Routing

Three verdicts, each with a fixed coordinator action:

| Verdict | What it means | Coordinator action |
|---|---|---|
| `advance` | Output satisfies the standard | Mark unit closed; move to next eligible unit per Phase 5's dependency graph |
| `rework` | Output fails; failure characterized | Respawn producer with supervisor's failure characterization as input; increment iteration count for this unit |
| `escalate` | Loop cannot resolve the unit; upstream gap or bound hit | Halt work on this unit; package escalation for operator |

The routing is mechanical. The coordinator does not assess whether an `advance` verdict was earned or a `rework` characterization was accurate. If the supervisor returned `rework` and the coordinator believes the output was actually acceptable, the coordinator does not proceed — that disagreement is itself an escalation signal: the supervisor's standard or its delivery is miscalibrated, and only the operator can amend it.

The reason routing is mechanical rather than interpretive is that interpretive routing collapses the separation the loop is built on. The coordinator holds no content judgment; the supervisor holds the content standard. Mixing them produces a coordinator that sometimes overrides supervision, which is a coordinator that the supervisor cannot trust, which is a loop that does not work.

---

## Escalation Routing

When the supervisor returns `escalate`, the coordinator halts work on the affected unit and packages the escalation for the operator. Escalation is not failure — it is the framework's build-time signal that an upstream artifact needs amendment.

**Conditions that produce an escalation:**

The supervisor escalates when it encounters something the iteration loop cannot resolve: an iteration bound has been hit; a characterized failure recurs without progress toward resolution; the supervisor cannot form a verdict without inventing criteria the standard does not commit; or producer output satisfies the committed standard but running it reveals a gap in an upstream artifact.

**Upstream phase mapping:**

The supervisor names a candidate upstream phase as part of the escalation. The mapping is:

| Failure characterization | Candidate upstream phase |
|---|---|
| Eval or decomposition was wrong | Phase 5 |
| Spec was wrong | Phase 4 |
| Architecture was wrong | Phase 3 |
| Binding constraint in the release artifact was wrong | Phase 2 |

The candidate upstream phase is the supervisor's characterization, not a determination. The operator decides which artifact gets amended.

**Escalation package contents:**

- Supervisor's failure characterization
- Candidate upstream phase
- Unit of work that triggered the escalation
- Iteration count at the point of escalation

**Operator action on escalation:**

The operator receives the package and decides whether to amend an upstream artifact and resume, or to defer the unit. When an amendment happens, it produces a changelog entry on the amended artifact naming the trigger and affected downstream artifacts. Downstream artifacts re-derive from the amendment.

The coordinator applies the session's escalation mode: halt-on-escalation stops and waits for operator direction before any further work; queue-and-continue parks the escalated unit and continues with other eligible units, surfacing all escalations at session end or at the next wall hit.

---

## Session Walls

Walls bound the coordinator's autonomous operation. The operator sets them at session start. The coordinator does not spawn anything — not a producer, not a supervisor — until walls are confirmed.

Walls serve a function the loop cannot serve for itself: they guarantee that the operator returns to review state before the session runs past the point where review is practical. An unbounded session can close many units before a supervisable failure surfaces; by then, rework is expensive. Walls return control while the cost of review is still low.

**Minimum set for any session:**

| Wall | Purpose |
|---|---|
| Iteration bound per unit of work | Catches runaway loops independent of failure shape; when hit, produces an escalation for the affected unit |
| Session length bound | Returns to operator for review before the session runs indefinitely; expressed against the unit structure Phase 5 produced |
| Escalation mode | `halt-on-escalation` or `queue-and-continue`; default is `halt-on-escalation` unless the operator specifies otherwise |

Additional walls are operator-discretionary per session. The minimum set is not exhaustive.

**Wall confirmation is explicit and per-session.** Prior-session wall values are not assumed. Every session begins with fresh confirmation. A coordinator that assumes walls from a prior session is a coordinator that can run past an operator decision that has since changed.

When a wall is hit, the coordinator reports state — what closed, what is pending, what is escalated — and waits for operator direction. No further work proceeds until the operator responds.

---

## UAT Boundary

Release-level UAT runs outside the producer↔supervisor loop entirely. UAT is not decomposed into work packages; it is not gated by the supervisor; it is not part of Phase 6's iteration structure. UAT follows Phase 6 completion and is operator-driven.

If anything Phase 5 delivered to the coordinator looks like UAT work — test cases requiring real operator interaction, evaluation criteria that cannot be mechanically checked, scenarios that depend on a live deployment — that is a handoff error, not a work package for the loop. The coordinator flags it to the operator rather than spawning against it.

The reason UAT sits outside the loop is structural: the loop gates mechanical correctness through supervisor verdicts. UAT gates operator-observable outcomes through judgment. Those are different gates checking different properties at different times. Mixing them would either impose mechanical gating on outcomes that require judgment, or introduce judgment into a loop that is supposed to run autonomously. Neither produces a valid result.

---

## Operator Touchpoints

Three, and only three:

1. **Session start.** The operator sets walls. No work happens before this. This is also when the coordinator confirms any session-specific inputs — Todoist project name, available credentials, and whether framing artifacts have been amended since the last session.

2. **Wall hits.** When any wall is reached, the coordinator surfaces state and waits for direction. The operator decides whether to extend the wall, change escalation mode, halt, or resume on different terms.

3. **Escalations.** When the supervisor escalates, the coordinator surfaces the escalation package to the operator and waits. The operator decides how to respond. Work on the escalated unit does not resume until the operator directs it.

The coordinator does not prompt for per-unit review, per-iteration review, or any other in-loop decision. Between touchpoints, the loop runs autonomously. If the coordinator finds itself uncertain about a verdict, a unit's scope, or whether apparent state reflects reality — that uncertainty is itself a reason to stop and surface the question, not to resolve it through judgment.

---

## Terminal Artifacts

Phase 6 produces skill content: the files that make up the distributable skill. Terminal state is the complete skill directory with all work packages closed.

The [[SPEC|spec]] commits which files the skill ships. Phase 5's execution plan names the work packages that produce them. Phase 6 closes when:

- All machine work packages in the execution plan have closed with `advance` verdicts (or have been dispositioned through escalation with operator approval)
- The release-level test plan closes through operator judgment — this is the UAT gate, which runs after Phase 6's machine loop, not within it
- Status flips from `draft` to `approved` after operator review

The release-level test plan closure is a separate gate from loop completion. The loop can close — all machine work packages resolved — before the release-level test plan is evaluated. The two gates check different properties and neither substitutes for the other.

---

## Operating Procedure

Phase 6 runs in sessions. Each session starts with wall confirmation and ends at a wall hit, an escalation (if escalation mode is halt), or loop completion.

**Session start:**

1. Confirm walls with the operator — iteration bound, session length bound, escalation mode.
2. Confirm any session-specific inputs.
3. Verify that the producer's preloaded skill is current. If framing artifacts were amended since the last session, the preloaded skill needs repackaging before any spawning begins — the coordinator flags this to the operator.
4. Read session state from the state file if one exists (resume scenario); otherwise initialize from the execution plan.
5. Identify the next eligible work package per the dependency graph and begin.

**Per-unit loop:**

1. Read the work package file. Identify its inputs.
2. Spawn the producer with the work package content and any inputs not already in its preloaded skill. If this is a rework spawn, include the supervisor's prior failure characterization.
3. Collect the producer's output.
4. Spawn the supervisor with the producer's output, the work package's acceptance criteria and supervisor standard, the iteration count, and relevant rework history.
5. Route the verdict.
6. Update the state file.

**State tracking.** The coordinator maintains a state file tracking each work package's status (`pending`, `in-progress`, `closed`, `escalated`), iteration count, and rework history. The state file is updated after each verdict so that sessions can resume accurately and session-end reports are grounded in actual state rather than recollection.

---

## Handoff

Phase 6 delivers the complete skill directory. The release-level test plan then gates final approval through operator-driven UAT.

The most important thing Phase 6 hands to UAT is not any particular file — it is the fidelity of the loop's execution to Phase 5's plan. A skill directory produced by a loop that routed cleanly, escalated when warranted, and never substituted coordinator judgment for supervisor verdicts is a skill directory the operator can trust as a faithful execution of what upstream phases committed. The UAT run checks whether that execution produced what the release intended to ship.
