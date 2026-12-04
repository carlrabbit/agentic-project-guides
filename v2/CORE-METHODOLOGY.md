# Core methodological knowledge — V2 draft

Working draft for discussion and experimentation; not an operative replacement for V1. Derived from the [design direction](DESIGN-DIRECTION.md) and the [V1 review](V1-METHODOLOGY-REVIEW.md).

## Engineering with agents

Agentic development changes the economics of engineering. Human attention is scarce, while an agent can undertake substantial implementation, investigation and repeated experiments autonomously. The amount of code changed or discarded is a poor proxy for cost. An ambitious, disposable implementation may be cheaper than several small deliveries requiring human decisions, handoffs and reviews.

Human involvement is valuable when developing objectives, exploring trade-offs or making judgments an agent cannot make reliably. Repeated reminders to apply already available knowledge are a different kind of involvement. The objective is useful progress and trustworthy results with an appropriate use of human attention, not fewer interactions, fewer corrections or less agent work in isolation.

Reversible uncertainty is an opportunity to experiment. Consequences such as data loss, security violations, broken public or persisted contracts and changes to shared systems have different economics. Authorization to develop a capability is distinct from authorization to exercise it against a real target. Time, resource consumption and opportunity cost still matter when they are material.

A milestone represents a coherent outcome, not a human-sized batch of edits. Its natural boundary is a meaningful capability, an independent delivery, a point where new knowledge or judgment is needed, or a consequence that merits separate control. Agents can decompose their own work internally without turning that decomposition into a series of human-facing milestones.

## Roles and the transfer of understanding

Planning and implementation are different responsibilities within the same iterative engineering process. The Planner develops understanding and resolves consequential choices with the human as needed. The Implementer realizes the intended outcome and has autonomy over technical realization within the established design. Both may write code, investigate problems and conduct experiments.

The Planner's broader context and reasoning are useful only to the extent that their results reach the Implementer. A fresh implementation session does not share the conversation, rejected alternatives or reasons why a boundary matters. The Implementer needs enough role context to understand that the work is part of an existing development process rather than an unrestricted assignment to redesign the project.

Planning is enabling work. Its depth depends on the designated executor's actual capabilities, the novelty of the task and the expected quality. Tools and permissions establish opportunities, not competence: being able to generate a document does not establish the ability to design or judge one. The ability to implement and the ability to verify are also distinct. A design, concrete example, checked technical seed or discriminating verification method can bridge these gaps. Strengthening the executor is an available engineering choice, not a substitute for preserving the decisions planning already made.

A design is not sufficiently resolved just because its acceptance outcomes are named. Different solutions may satisfy the same written outcome while differing substantially in quality, ownership, performance or maintainability. Those distinctions are part of planning when they matter to the project and exceed the executor's delegated judgment. Interchangeable mechanics remain implementation work. A bounded experiment is also a valid handoff when its question, deciding criteria and protected boundaries enable the Implementer to reach a useful conclusion; genuinely new material decisions return to planning with evidence.

## Developing and consolidating a solution

Planning is an iterative process of understanding, exploration, decision-making and reflection. Initial requirements may be incomplete or change during discussion. Prototypes and source inspection can reveal previously unknown constraints. Human collaboration belongs in this process.

An existing system has contracts and interactions that are not necessarily apparent from the requested feature. Understanding a change means distinguishing what should become different, what secondary consequences are acceptable, what needs to survive, and which neighboring behaviors or modes may be affected. A deliberately breaking change is not a license for unrelated breakage; conversely, preserving everything indiscriminately can prevent the intended change. The relevant boundaries come from the project and the agreed outcome, not generic notions of safe refactoring.

Synthesis is the conversion of distributed discussion and investigation into a coherent proposed solution. It retains consequential decisions, relevant rationale and facts, unresolved uncertainties and the means of evaluating the result. It discards scratch work and alternatives that have no remaining value. Compression is useful only if it preserves meaning.

Review is a different reasoning activity from developing the solution. A proposal that appears internally coherent may be incomplete, contradict the repository, lose earlier decisions or require capabilities the Implementer does not have. Critical reflection on the consolidated proposal can lead back to earlier understanding, discussion or synthesis. The proposed V2 five-phase process in the design direction is an experiment in making these activities distinct, not a claim that review alone guarantees reliability.

Milestone creation externalizes the result of planning. Subsequent implementation discoveries may justify corrections or new decisions. The avoidable failure is discovering afterward that a material consideration was already available but never applied or transferred.

## Knowledge, evidence and authority

Projects accumulate different kinds of knowledge. Shared methodology describes transferable engineering experience. Project authority describes what this particular product intends, requires and supports. Research describes what evidence establishes, including uncertainty and the conditions under which it remains valid. Execution state describes progress rather than defining product intent.

These distinctions matter to a disconnected agent. Research can explain why a decision is plausible, but observations, tentative proposals and old experiments do not automatically become requirements. A settled implementation-affecting conclusion needs to exist in durable project authority or the milestone, in a form that stands on its own. Likewise, an accepted decision does not disappear because a later summary omits it. The live repository is evidence of current behavior, not necessarily the intended target.

Useful evidence preserves enough provenance and context to reassess its findings. Observed facts, inferences and assumptions have different strengths. Revalidation follows changes in relevant dependencies or contradictory evidence, not mere passage of time. Selective research preservation is valuable when rediscovery would be unreliable or wasteful; wholesale transcript preservation is not consolidation.

Reusable guidance and project-specific choices serve different purposes. A generic engineering shape can convey experience about libraries, command-line tools or generators without dictating one technology, architecture or validation topology. Different shapes can coexist within a repository. Project-local objectives, tool integrations and policies can impose actual requirements in their applicable scope. These are resolved with project intent rather than by arbitrary document ordering. Knowledge of how a tool works is not authority to use it or an instruction about when its use is required.

## Confidence in results

Deliverable completeness and correctness are independent. An agent can produce convincing evidence for the work it did while overlooking other intended outcomes. Equally, a completed inventory does not establish that the resulting behavior is correct. The obligation inventory in V1 is one mechanism for preserving completeness; its usefulness does not depend on attaching an individual test or proof artifact to every outcome.

Good verification distinguishes a correct implementation from a plausible incorrect one. A passing build, positive example or large green suite can miss the intended invariant. Relevant initial state, contrasting inputs, the actual integration boundary and an independent expected result often matter more than the number of tests. For example, a test of resetting pagination that starts on page one cannot establish that reset behavior works. Where correctness depends on a real framework, database, compiler or runtime, a representative real-boundary test may be more informative than many isolated tests. Tests written to mirror implementation structure need not protect product behavior.

Confidence is relative to the purpose and consequence of the work. Development feedback guides edits; milestone verification establishes the coherent capability and its important boundaries; release qualification establishes that the integrated candidate actually works for its supported consumers. These are different questions even when they reuse evidence. Testing depth, real integration target and execution location are independent. CI is not intrinsically stronger than an appropriate local run. A real integration is not necessarily a final package-installation test.

A reusable result is evidence only while its material inputs and assumptions remain applicable. An automated experiment can be valuable without becoming a permanent regression test. Lasting checks are useful when recurrence or consequences justify their maintenance. Infrastructure for resumability, evidence tracking or review is justified by an actual need, not by the possibility of a future need. Human acceptance is a real decision when human judgment or project authority requires it, not something an agent can infer or manufacture from successful tests.

## Learning and evolution

An implementation review evaluates the actual outcome against the intended whole capability, including its material boundaries and evidence. A concrete defect calls for a focused repair; an inadequate or changed contract calls for planning. Correction work is an opportunity to improve the result, not automatically to expand validation or impose additional process.

Recurring omissions, wrong assumptions, poor delegation and disproportionate requirements provide useful feedback about planning. Observations can be preserved without claiming to know their causes. Learning means integrating justified insights into current understanding, not converting every occurrence into a new rule or retaining every historical mechanism.

Project maturity and repository role matter. Exploring a capability, implementing a reusable provider, using that provider, and qualifying a published product call for different kinds of evidence and commitments. A framework's own tests are not a substitute for consumer behavior, nor does every provider milestone need full consumer qualification. Documentation and engineering mechanisms exist to support actual work, rather than to demonstrate procedural completeness.

Stable references and clear authority enable disconnected work. Versioned project state and reproducible handoffs allow agents to operate on the same decisions. Methodology can evolve independently of a consuming project; deliberate adoption and migration reconcile the intended target state without recreating obsolete intermediate processes. These are reasons for reliable interfaces and explicit contracts, not reasons to load every historical document into every agent session.
