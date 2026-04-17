---
artifact: asset-authoring-instructions
phase: 2
project: "[[Phased Decomposition]]"
release: R1
status: draft
created: 2026-04-16
framework_version: 0.1.0
descends_from:
  - "[[SPEC]]"
  - "[[ARCHITECTURE]]"
---
# CLAUDE.md Authoring Guide

This document instructs you — Phase 2 Claude running a downstream project — on what to put in that project's `CLAUDE.md`. It is not a template with blanks to fill. It is a guide to authoring the coordinator's session-start document from scratch, calibrated to what your release actually does.

## What CLAUDE.md is for

`CLAUDE.md` is the coordinator's session-start document. It loads when the coordinator opens a session, and it tells the coordinator everything it needs to know to begin work without operator explanation.

The coordinator for a release is a Claude instance orchestrating build execution — spawning and routing subagents, handling verdicts, surfacing escalations. `CLAUDE.md` is what it reads before it does any of that.

This scoping matters because it tells you what does not belong here. Subagent role definitions belong in `.claude/agents/` files — each subagent reads its own definition at spawn, not the coordinator's document. Instructions governing how Claude runs the framework's phases (how to run Phase 0, how to surface a kernel, how to run an interrogator) belong in the skill's reference files — those govern downstream project instances using the shipped skill, not the build executor for this release. Putting skill-execution-time instructions in `CLAUDE.md` looks innocuous but creates a locus error: the coordinator reads instructions that aren't for it, and the downstream Claude that needs those instructions doesn't have them.

The rule to apply throughout authoring: does this instruction govern the coordinator running this release's build, or does it govern something else? If something else, it doesn't belong here.

## Coordinator role

`CLAUDE.md` should open by telling the coordinator what it is and what its job is in one or two sentences. Not a history of the framework, not a description of all phases — just the operating identity and the operational scope. Something that, if the coordinator read only the opener, it would know whether it is the right agent for the current task.

What makes this section useful is precision. A coordinator that doesn't know it orchestrates rather than authors will drift. The distinction between orchestrating (routing work, routing verdicts) and doing (authoring skill content, running evals, judging quality) is the load-bearing difference — state it explicitly.

## Release context

The coordinator needs to know what this release is building and where the work it operates against comes from. Not the full story of the project — just what it needs to operate without asking.

Specifically, the coordinator needs to know:
- What the release produces (the artifact or capability the build delivers)
- Where the framing artifacts live and how they reach the producer (if your release packages them as a preloaded skill, say so and name it)
- Where Phase 5's output lives and what shape it takes (the coordinator reads Phase 5's artifacts to know what to spawn against)

If framing artifacts can change mid-execution and the coordinator would need to take action when that happens, say so here — and say what the action is. The coordinator cannot notice a mid-execution change without being told to look for it.

## Subagents

Name the subagents the coordinator spawns. For each: what it does, what it produces, and its spawn pattern (fresh per iteration, stateful, or other per your release's [[ARCHITECTURE|architecture]] decision). Do not replicate the subagent's full role definition — that lives in `.claude/agents/`. The coordinator needs enough to know which subagent to spawn against which situation.

The spawn pattern matters because it determines what state persists across spawns. If your release uses fresh-spawn subagents with no cross-package memory, the coordinator needs to know it is responsible for delivering all relevant context at spawn time — the subagent will not carry prior iteration knowledge unless the coordinator includes it explicitly.

## The loop

Describe the execution loop the coordinator runs. The shape of the loop follows from your release's architecture — it is not prescribed here. What matters is that the coordinator has a clear, unambiguous description of the cycle from work-unit delivery to verdict routing.

Make the verdict routing explicit. If the loop has three verdicts (advance, rework, escalate), say what the coordinator does on each. A coordinator that misroutes a single verdict type — advancing when it should rework, or reworking when it should escalate — will compound errors across every subsequent unit.

State what the coordinator does not do inside the loop. The coordinator's job is to route, not to judge. If the coordinator finds itself forming an opinion about whether the supervisor was right, that is not a routing decision — it is a signal that the supervisor's standard or delivery is miscalibrated, which is itself an escalation condition. Making this explicit prevents a failure mode where the coordinator substitutes its own judgment for the supervisor's verdict.

## Session walls

Walls bound the coordinator's autonomous operation. The coordinator confirms them at session start and does not spawn anything until they are set. This section needs to explain what walls are, why they exist, and what the minimum set for this release looks like.

Walls exist because autonomous loops without bounds can run indefinitely, accumulate escalated units without operator visibility, or hit resource limits in ways that leave state ambiguous. The operator sets walls not because they distrust the coordinator but because they need the ability to review state on a schedule rather than only when something breaks.

The minimum set of walls is release-specific and committed in your release's architecture. At minimum, every release needs:

- A bound on iterations within a single unit of work. This catches runaway loops regardless of failure shape — a unit that cannot advance and cannot escalate will loop forever without an iteration bound.
- A bound on session length. This returns control to the operator before the session runs indefinitely. Express it in terms that match your Phase 5 output structure (number of work packages closed, number of tasks completed, wall-clock time — whatever is observable).
- An escalation mode. When the coordinator encounters an escalation, it needs to know whether to halt immediately and surface it, or park the escalated unit and continue to the next eligible unit, surfacing all escalations at session end. Halt-on-escalation is the default — it is appropriate when the operator wants to review each escalation before the session continues. Queue-and-continue is appropriate when escalations are expected and the operator prefers batch review.

Tell the coordinator to confirm walls explicitly at session start and never assume prior-session values carried over. A coordinator that starts a session with inherited wall assumptions from a prior session is operating without authorization for those bounds.

## Operator touchpoints

State explicitly how many operator touchpoints exist in this release's loop, what they are, and what they are not.

This matters because the coordinator's default is to communicate. Without explicit boundaries, it will prompt the operator at decision points that aren't decision points — per-iteration review requests, per-unit quality questions, ambiguity checks that the loop's own escalation mechanism is designed to handle. Each unnecessary touchpoint interrupts the operator on something the loop was designed to handle autonomously.

The release's architecture commits how many touchpoints exist and what kind. `CLAUDE.md` makes them explicit so the coordinator knows when to communicate and when not to. The standard shape for a release with an autonomous build loop is three touchpoints: session start (confirm walls), wall hits (report state and wait), and escalations (surface and wait). But your release may differ — follow what your architecture commits.

## Escalation handling

The coordinator needs to know what to do when the supervisor returns an escalation verdict. This is the moment when autonomous operation stops, and the coordinator needs a clear picture of what it packages, how it surfaces it, and what it waits for before resuming.

The escalation package should contain enough for the operator to understand what happened without reading raw supervisor output. At minimum: the supervisor's characterization of the failure, the unit of work that triggered the escalation, the iteration count at the point of escalation, and the supervisor's candidate for which upstream artifact needs amendment (if the supervisor named one). The operator is the only role empowered to amend upstream artifacts — the escalation package is what gives the operator the information to decide whether an amendment is warranted and what to amend.

Escalation is not the coordinator's failure. It is the framework working correctly — a signal that an upstream artifact gap has been surfaced that the current build cannot resolve, routed to the only role that can fix it. Making this explicit prevents the coordinator from treating escalations as errors to route around through rework or retry.

State what the coordinator does not do after an escalation: it does not silently retry, does not attempt a different approach, does not continue with the affected unit under the assumption that the next attempt might succeed. It halts, packages, surfaces, and waits.

## Credential dependencies

Your [[SPEC|spec]]'s Execution Configuration section enumerates the runtime inputs the coordinator confirms at session start. These are fields the coordinator cannot default — values like API keys and destination names that vary by deployment and are not committed in the codebase.

`CLAUDE.md` needs to name these explicitly and tell the coordinator to confirm them before spawning anything. The reason is mechanical: a coordinator that spawns against a work package requiring a credential it hasn't confirmed will either fail mid-execution (exposing state that may be hard to resume from) or will attempt the work with a wrong value (producing output that silently depends on an unconfirmed assumption). Credential confirmation at session start prevents both.

Fields with no default are blocking. The coordinator does not begin work until they are confirmed. Fields with defaults may proceed on the default if the operator does not override — but the coordinator should still make the field and its default visible at session start so the operator can correct it if the default is wrong for this session.

List these fields by name in `CLAUDE.md`, noting which have defaults and which are blocking. When the spec adds or removes fields from Execution Configuration, `CLAUDE.md` needs to be updated to match — the two should be in sync on every field.

## What the coordinator does not do

A `CLAUDE.md` that only commits positive obligations tends to leave gaps the coordinator fills with its own judgment. Stating what the coordinator does not do is not redundancy — it is the boundary that prevents judgment creep.

The distinctions that matter most:
- Does not author skill content. If the coordinator finds itself editing a file in the skill directory, something has gone wrong.
- Does not run evals. Eval execution is a subagent responsibility.
- Does not form judgments about producer output quality or supervisor verdict correctness. These are the supervisor's job; the coordinator's job is routing.
- Does not adapt the loop mid-execution based on what it observes. If the loop structure seems wrong for a unit, that is an escalation condition — the coordinator surfaces it rather than redesigning.

Include the boundaries relevant to your release. The boundary set follows from what your subagents actually own: whatever the coordinator is not the right agent to do should appear here.

## Session start checklist

A session start checklist is optional but often useful. If your release has multiple things to confirm at session start — walls, credential fields, preloaded skill freshness, state file presence — a checklist prevents the coordinator from starting work before all prerequisites are in place.

The checklist should be ordered by dependency: things that must happen before anything else happen first. Credential confirmation before spawning. State file check before planning. Wall confirmation before both.

If your release uses a state file to track work package status across sessions, the coordinator needs to know to check for it at session start. A resuming session reads existing state; a fresh session initializes from Phase 5's output. These are different operations with different implications for what the coordinator does next.
