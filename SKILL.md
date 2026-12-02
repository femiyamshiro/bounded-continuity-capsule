---
name: bounded-continuity-capsule
description: Create, update, receive, or test a bounded continuity capsule for continuation across Codex tasks, agents, runtimes, context reduction, or devices. Use when continuity matters; do not use for routine summaries or as a replacement for live project state.
metadata:
  protocol-version: 1.0.1
  runtime: codex
---

# Bounded Continuity Capsule

Use this Skill to preserve load-bearing collaboration context without copying a full transcript or creating a new control plane. A capsule carries bounded reconstruction; it does not create authority, current state, a task, or proof of adoption.

Read [references/protocol.md](references/protocol.md) completely before creating, updating, receiving, or testing a capsule. Shape the capsule around the receiver's next authorized use and provide its ordered reading entry under that protocol's Capsule contents operation. Use only the needed template from `templates/`.

## Codex adapter

- Verify the source and receiving task identities. When project work is involved, also verify the relevant project, Git root or common directory, branch, revision, worktree, and user changes in proportion to risk.
- Creating or messaging a user-visible Codex task requires the authority assigned to that action. Do not create a continuation-test task merely because this Skill applies.
- A native subagent is an internal execution carrier, not a user-visible continuation task or an independent native conversation. Use it only for a bounded supporting review when separately appropriate.
- Prefer native task records and project evidence for current facts. Memory, Handoff, a capsule, and a derived summary remain historical or reconstructed context.
- If the capsule cutoff predates material new events, create the smallest delta before acceptance rather than regenerating the entire capsule.
- Assess the receiving/acceptance capability separately from the capability needed for later execution. When the handoff carries authority boundaries, Sources of Truth, migration, conflicting state, or several dependent evidence layers, use a receiver and reasoning level sufficient to pass independent acceptance before routing any simpler downstream work to a lighter model. An inherited default is not evidence of suitability. Keep any explicit choice within current runtime and user authority; it does not change persistent defaults or expand task permissions.
- Before creating a complex user-visible continuation task whose first prompt could authorize writes or other material effects, establish the intended first-turn model and reasoning effort through an explicitly authorized task selection or a live check of the effective new-task default, including applicable project overrides. A later view of the task's current model is not evidence about its first turn.
- If the runtime or current authority does not permit an explicit model selection and the effective default cannot be verified before creation, make the initial prompt receive-only and prohibit tools, writes, delegation, and external effects. Before sending implementation authority, verify the native first-turn model, reasoning effort, and base-instructions provenance when the runtime exposes them; if that evidence is unavailable, keep the task no-write and report the limitation.
- Switching a task to a stronger model later does not retroactively validate its earlier analysis or changes. Audit affected outputs in place and preserve the original provenance; create a clean receiving task only when current evidence cannot establish a trustworthy state or a bounded correction cannot close the defects.
- The receiver passes only after an independent acceptance response and any material volatile facts needed for the next action are reverified.
- If acceptance fails and observed errors indicate a capability mismatch, preserve the task and failed attempt as evidence, treat its conclusions only as unverified candidates, and perform at most one targeted acceptance retry with a stronger compatible configuration when authorized. Do not recreate the task merely to hide the failure, and do not continue implementation from the failed acceptance.
- Do not edit Codex conversation databases or fabricate system messages. Do not write Hindsight unless its separate append gates and authority pass.

## Resources

- Create a capsule with [templates/capsule-template.md](templates/capsule-template.md).
- Record post-cutoff changes with [templates/delta-template.md](templates/delta-template.md).
- Test continuation with [templates/acceptance-template.md](templates/acceptance-template.md).
