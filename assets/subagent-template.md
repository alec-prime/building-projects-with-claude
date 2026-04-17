---
artifact: subagent-authoring-guide
phase: 2
project: "[[<Project Name>]]"
release:
status: draft
created: <ISO timestamp>
framework_version: <version>
descends_from:
  - "[[RELEASE]]"
---
# Authoring Subagent Definitions

A subagent definition is a `.claude/agents/{name}.md` file that tells Claude Code how to spawn a specialized Claude instance during execution. The file has two parts: a YAML frontmatter block that configures the spawn, and a system prompt that governs what the spawned instance does. This guide covers both parts and the reasoning behind each choice.

Phase 2 authors these definitions once the executor roster is committed in the [[RELEASE|release]] artifact. The definitions live at `.claude/agents/` in the project root and persist across sessions. Each definition describes one executor role.

---

## Frontmatter

The frontmatter block is machine-read at spawn time. Claude Code uses it to configure the instance before the system prompt runs. Five fields matter for Phase 2 authoring.

### `name`

The identifier Claude Code uses to locate this definition. Lowercase, hyphen-separated, no spaces. It appears in the coordinator's agent spawn calls, so it must be stable and unambiguous within the project.

Name the subagent after its role in the release, not after its implementation shape. `producer` names what the subagent does in the build; `skill-content-author` names how it does it. The first is what the coordinator routes against.

### `description`

The description field is how the coordinator decides which subagent to invoke. Claude Code reads it when routing a task and uses it to match the task against available subagents. If the description does not clearly distinguish this subagent from others in the same project, the coordinator may invoke the wrong one or fail to invoke the right one.

A description that works names: what kind of work this subagent does, when to invoke it, and what distinguishes it from its peers. Compare:

- "Skill-creator-class author for the phased decomposition skill. Invoke for each work package during Phase 6 execution to author or refine skill content. Fresh spawn per work package; no cross-package memory."
- "Iteration gate for the phased decomposition skill build. Invoke after each producer iteration to check producer output against the standard the coordinator delivers and return a verdict (advance, rework, or escalate). Fresh context per spawn."

Both descriptions work because they name the role, the invocation trigger, and the behavioral constraint that distinguishes this instance from the other. "An agent that writes content" fails on all three counts.

The description also serves as the scope boundary the coordinator enforces by routing. If the description is too broad, the coordinator cannot use it to distinguish work types. If it is too narrow, valid invocations may not match. Write it for the coordinator routing against it, not for a human reading it.

### `tools`

Tools are granted at spawn time and cannot be expanded by the subagent during its run. The principle is least privilege: the subagent receives only the tools its work requires.

The practical question is not "what tools might be useful" but "what does this subagent's work actually require, and what would it be harmful to grant unnecessarily." A subagent that reads files and writes output needs `Read`, `Write`, and possibly `Edit`. Granting it `Bash` when it has no need for shell access is not neutral — it expands the blast radius of any error or misapplication.

Common tools and when they are warranted:
- `Read` — any subagent that needs to consult existing files
- `Write` — any subagent that produces new files
- `Edit` — any subagent that modifies existing files in place
- `Bash` — subagents that need shell access; not a default grant
- `Glob` — subagents that need to discover file paths by pattern
- `Grep` — subagents that search file contents

The tool list commits the subagent's capability surface. Review it as a decision, not as a default.

### `model`

`inherit` defers the model tier to whatever the coordinator is running on. This is the default for most subagents unless the release's architecture commits a specific tier for this executor.

An explicit tier (`claude-opus-4-5`, `claude-sonnet-4-5`, `claude-haiku-4-5`) overrides the coordinator's tier for this subagent. Use an explicit tier when the release architecture has reasoned about the work this subagent does and concluded it needs different capabilities or cost profile than the coordinator. Do not set an explicit tier speculatively — the release's architecture section on model-tier targeting is the source, not the subagent definition itself.

This guide does not prescribe a tier. The release's execution resourcing section commits which tier each executor runs on, and the subagent definition reflects that commitment.

### `skills`

Skills are preloaded into the subagent's context at spawn time, before the system prompt runs. They give the subagent standing access to external knowledge or tool sets without requiring the coordinator to pass that material in each invocation.

Use skills when a subagent needs consistent access to a body of knowledge that:
- Does not change between spawns (or changes slowly enough that repackaging is acceptable)
- Would be impractical to pass as part of every spawn message
- Is not specific to any one unit of work

A producer that needs access to authoring documentation and source material on every spawn is a good candidate for a preloaded skill. A subagent that only needs material specific to the current task is not — that material should come from the coordinator's spawn message instead.

The `skills:` field is a YAML list. Omit it entirely if no skills apply. If framing artifacts in a preloaded skill are amended mid-execution, the skill must be repackaged before the next spawn — the definition does not pick up changes automatically.

---

## The System Prompt

The system prompt governs what the subagent does during its run. It is the instruction set the spawned instance operates against. The coordinator cannot override it at spawn time — what you commit here is what the subagent reads.

Subagent system prompts follow a five-part structure. The parts are not arbitrary sections to fill in; each one does a specific job.

### Role statement

Opens the system prompt. One or two sentences that tell the subagent what it is and what its job is in this release.

The role statement is not a restatement of the description field. The description is machine-read at routing time; the role statement is read by the subagent at run time. Where the description names the invocation trigger, the role statement names the operating identity.

A working role statement anchors the subagent's judgment for the rest of the run. When the subagent faces a decision not explicitly covered by the rest of its instructions, it reasons from this identity. "You are the producer for the phased decomposition skill build. Your job is to author skill content against a single work package delivered by the coordinator." That framing carries load when the subagent hits an edge case.

### Substrate

Names what the subagent has access to — what it can read, what reaches it through the coordinator's delivery, and what it does not have.

This section matters because the subagent cannot see its own tool grants or skill list directly during a run. It knows what it was told at authoring time. If the substrate section is absent or incomplete, the subagent may act on assumptions about its context that do not hold — reaching for files it cannot find, assuming knowledge it was not given, or asking the coordinator for information it already has.

A good substrate section covers three things: what the preloaded skills contain, how work arrives (coordinator spawn message, rework characterization), and what the subagent does not have standing access to. The last item is as important as the first two. A subagent that knows it does not have discovery tooling will flag missing inputs rather than hallucinate file paths.

### Procedure

The operating procedure tells the subagent how its run goes from receipt of work to handoff. It names the steps in order, what happens at each step, and what the output of the run looks like.

The procedure is not a script. It does not commit exact phrasing or exact actions for every situation. It commits the shape of the run so the subagent knows what completing its work looks like. A procedure that names "read what the coordinator delivered, produce the concrete change, hand back a summary" gives the subagent enough structure to orient without over-specifying how it executes.

Steps that are implied by the role but not named in the procedure tend to get dropped at edge cases. If reading inputs before producing output matters for correctness — and it usually does — name it explicitly. The procedure is the subagent's orientation for runs where the work is unfamiliar.

### Working rules

The working rules are the behavioral constraints the subagent operates under throughout its run. They are not a checklist for the procedure — they apply continuously, not step-by-step.

Rules earn their place in this section when they govern behavior the subagent would otherwise have to infer from context, and where getting them wrong causes compounding errors. "Derive, do not republish" earns its place because a producer that republishes source material rather than authoring from it produces output that fails downstream review. The rule names the failure mode directly so the subagent does not reason its way into it.

The working rules section should not be a generic list of good practices. Each rule should be specific enough that a subagent reading it knows what it applies to and what the failure shape looks like without the rule. If a rule is too general to fail against, it is not carrying load.

### What you do not do

An explicit list of things outside this subagent's scope. Not a restatement of what the subagent does do, phrased negatively — an explicit boundary-marking for the things the subagent might plausibly do but should not.

This section exists because role boundaries erode when a subagent is close to adjacent work. A producer that can see the supervisor's evaluation criteria might be tempted to pre-evaluate its own output. A supervisor that sees a gap in producer output might be tempted to draft a fix. The "what you do not do" section names these temptations explicitly and forecloses them.

The section is most useful when it names the specific failure modes of this role, not generic "do not overstep" language. "You do not judge your own output. You do not decide whether your iteration advances — the supervisor holds that." is more useful than "You stay within your scope." The first is actionable. The second is background noise.

---

## Memory and state

Whether subagents are fresh-spawn or stateful is a release architecture decision committed in the release artifact's execution resourcing section. This guide does not prescribe it.

What the guide does commit: any state that needs to persist across spawns must be written to files. A subagent spawn does not carry memory from prior spawns unless the coordinator explicitly delivers prior context as part of the spawn message. Assuming the subagent remembers prior work is a design error — the assumption fails silently and produces work that either duplicates or contradicts prior iterations.

If the release architecture commits cross-package memory, the mechanism is coordinator-mediated: the coordinator reads the state file and includes relevant history in the spawn message. The subagent definition does not create the persistence; it only authors what the subagent does with whatever history the coordinator passes.

---

## The locus test

Before finalizing a subagent definition, pass this test: does each instruction in the system prompt govern what this subagent does during its run, or does it govern what a different Claude instance does at a different time?

Instructions that govern skill-execution-time Claude — the Claude instances that will run downstream projects through the framework — do not belong in a build-time subagent definition. Those instructions belong in the skill's own files (`SKILL.md`, `references/`, assets). A build-time subagent that carries skill-execution-time instructions will apply them to the build itself, where they do not apply, and they will be absent from the skill, where they do.

The test has a concrete form: for each instruction in the system prompt, ask "who runs against this?" If the answer is "the subagent spawned from this definition during Phase 6 execution," the instruction belongs here. If the answer is "Claude running a future project through the phased decomposition framework," the instruction belongs in the skill. Enforceability at build time is not the test — an instruction can be enforceable by the build loop's eval suite and still belong in the skill, not in the subagent definition.

This distinction matters most for framework-level behavioral rules that look like they should govern the build but actually govern downstream project runs. Voice standards, interrogator protocols, scribe register — these are skill-execution-time behaviors. Build-time quality standards come from the build's own authority (the `skill-creator` skill, the work package acceptance criteria) rather than from instructions that will not be in scope during the build.
