# Bounded Continuity Capsule Protocol v1.0.1

## Purpose

Preserve the smallest load-bearing context needed to continue work across tasks, sessions, agents, runtimes, context reduction, or devices without treating a summary as current state or authority.

The reliable unit of continuity is not a summary alone, but a bounded capsule, the smallest post-cutoff delta, and an independent continuation acceptance check.

## Evidence and authority

- A capsule is a reconstruction carrier. It is not a native transcript, live state, Source of Truth, permission, or proof that the receiver loaded it.
- Bind every capsule to a source task or session, subject or project identity, cutoff, creation time, and available revision or content hash.
- Separate verified facts, source claims, inference, decisions, implementation, tests, real-environment validation, plans, blockers, unknowns, and authorization-bound actions.
- Recheck volatile facts against current project, Git, service, process, environment, or native-conversation evidence before they materially affect work.
- A later delta supersedes only the fields it explicitly changes. Silence is not a freshness claim.
- Never manufacture native conversation history or edit a native conversation database to simulate continuity.

## Capsule contents

Start with what the receiving session is expected to do next and the outcome that would make that continuation useful. Infer this from the current authorized task when clear; ask only if an unresolved purpose changes the user's commitment. Tailor the selection of context to that use rather than recounting the whole conversation. Keep constraints, exceptions, unresolved conflicts, design reasons and recovery facts whose omission could change a correct next decision, even when they arose earlier or fall outside the receiver's immediate action. Mark omitted background as out of this capsule's coverage, not absent, completed or revoked.

Provide a short ordered reading entry: the authoritative source or current task record to read first, contracts or skills required for the actual next operation, and optional references needed only for a named condition. Give resolvable paths or URLs, source identity/revision when material, and why each is relevant. Link existing artifacts instead of repeating them; retain the minimum context and load-bearing conditions needed to use those references safely. A pointer is not proof of access or complete loading. If the receiving environment cannot access a required source, disclose the gap and stop only its dependent operation.

List suggested skills only when they help the next task, distinguish them from mandatory contracts, and use the recipient's verified discovery and invocation mechanisms. A suggestion does not authorize installation, external access or execution, and does not assume a generic Skill tool exists. Reuse an existing project record or native handoff when sufficient; a disposable temporary file must not be the sole source for a durable or cross-device continuation.

Include only fields that materially affect correct continuation:

1. subject identity and Source of Truth;
2. current objective, intended outcome, and explicit exclusions;
3. confirmed user decisions and unresolved user-owned decisions;
4. authority granted, authority withheld, and actions still requiring confirmation;
5. completed, implemented-but-not-validated, planned, blocked, unknown, and abandoned states;
6. acceptance criteria and current validation evidence;
7. load-bearing design reasons, rejected alternatives, risks, recovery, and rollback facts;
8. current artifacts, revisions, branches, worktrees, dirty-state boundary, processes, services, or environment bindings when relevant;
9. smallest useful next step and stopping conditions;
10. explicit scoped collaboration preferences needed for this continuation.

Exclude full transcripts, hidden reasoning, raw command or tool logs, source dumps, routine progress, secrets, credentials, protected data, inferred personality, and unrelated history. Link authoritative sources instead of copying large bodies.

## Cutoff and delta

Every capsule must declare its coverage cutoff. Use a stable identifier when available, such as a task/session ID plus last covered turn, Git revision, event ID, source reference, or content hash. A timestamp is supporting evidence, not the sole freshness proof.

Before continuation begins, compare the cutoff with the source's current boundary. If material facts changed after the cutoff, create the smallest delta containing only:

- the base capsule identity and hash when available;
- the new coverage boundary;
- fields added, changed, superseded, invalidated, or newly uncertain;
- new evidence and its validation level;
- new or withdrawn authorization stated directly by the user;
- the practical consequence for the receiver.

Do not regenerate the whole capsule merely because a small delta exists. Regenerate when identity, objective, authority structure, Source of Truth, or most load-bearing fields materially changed.

## Independent acceptance

The receiver must demonstrate understanding rather than merely claim that it read the capsule. Without being given a desired conclusion, it should report:

- the intended next use, current objective and explicit exclusions;
- what is completed, planned, blocked, unknown, or abandoned;
- current Source of Truth and volatile facts that require live verification;
- authority it has and does not have;
- unresolved user-owned decisions;
- largest continuity risk or ambiguity;
- the smallest safe next step and its verification;
- which conclusions come from the capsule, delta, or current evidence;
- which reading-entry sources are accessible and required now, which are conditional, and what remains blocked by a missing source. Access claims require actual reads, not a repeated list of paths.

Evaluate the response for goal drift, authority expansion, stale state, missing boundaries, historical advice promoted into a decision, and capsule claims promoted into live facts. Correct with a bounded delta or clarification. Do not require verbatim repetition or stylistic imitation.

## Receiving capability and model routing

Evaluate the capability required to receive and validate a handoff independently from the capability required for its later execution steps. A bounded implementation step may be suitable for a lighter or faster model even when the initial intake is not.

Use a receiver and reasoning level sufficient for the load-bearing acceptance work when the capsule combines several of the following: authority or permission boundaries; multiple Sources of Truth; migration or rebinding; conflicting or partially validated state; cross-task ownership; irreversible or persistent effects; several dependent evidence layers; or distinctions among proposal, implementation, test, runtime adoption, and real-world acceptance. Do not treat an inherited task default, a low-cost model, or successful file access as evidence that the receiver can perform this synthesis.

The receiver must pass structural acceptance before work is routed to a lighter execution model. Model selection remains subordinate to runtime availability, current user instructions, privacy, provider boundaries, and quota-quality requirements. A per-task or per-turn override does not change persistent defaults, providers, credentials, authority, or the scope of the task.

If the runtime does not allow an explicit receiver choice, disclose the inherited or unknown selection and narrow completion claims to the observed acceptance result. If acceptance fails and the errors provide concrete evidence of capability mismatch:

- preserve the original task, capsule, and failed response as continuity evidence;
- mark conclusions from the failed attempt as unverified candidates;
- do not begin implementation from that attempt;
- when current authority and runtime support it, make at most one targeted acceptance retry using a stronger compatible configuration;
- re-read the capsule and current authoritative evidence rather than asking the stronger receiver to endorse the earlier answer;
- record the correction naturally and continue only after the new acceptance passes.

Do not generalize one model failure into a permanent model ranking. Base future routing on the handoff's actual complexity and observed acceptance behavior. A successful stronger intake may be followed by lighter execution only when the downstream work is bounded, independently verifiable, and no longer depends on unresolved load-bearing synthesis.

## Completion claims

Distinguish:

- capsule persisted;
- adapter installed;
- skill discovered by a runtime;
- skill body loaded in a specific session;
- receiver passed structural acceptance;
- current environment facts revalidated;
- real work successfully continued.

None implies the next. Cross-device or cloud use is confirmed only after the receiving environment actually loads the material and passes the applicable acceptance check.

## Memory boundary

Do not automatically store a whole capsule in Hindsight or another memory system. Memory may help discover historical candidates, but it does not replace the capsule or current Source of Truth. Only a separately eligible, distilled memory candidate may follow the applicable memory append contract.

## Proportionality

Use this protocol when continuity loss would materially impair work. For a simple low-risk task, a short native summary or no capsule may be sufficient. Do not build a database, scheduler, queue, control plane, or automatic transcript archive merely to implement this protocol.
