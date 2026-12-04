# V2 — Design direction and experimental proposal

Status: working design discussion, 2026-12-04. Non-normative; not an adopted guide, migration, or release specification. This document consolidates the discussion to date so that open questions can be explored without losing established context. Revise this synthesis as the discussion develops. V1 continues to be maintained independently.

## 1. Motivation and observations

The guide has accumulated explicit obligations and mechanisms intended to improve planning reliability. In practice, planners sometimes omit obligations or fail to apply available knowledge, then recognize the omission immediately when the human asks about it. A formally complete milestone may still be poorly executable.

A representative planner retrospective reported four mistakes: reading the configured baseline executor without planning for it; confusing access to Office automation with the capability to design and verify professional documents; delegating quality-critical design choices; and reviewing formal completeness without adequately evaluating executability. The planner acknowledged that the existing guide addressed these issues.

This is evidence of a practical failure, not proof of its cause. Instruction density, premature convergence, context loss, inadequate synthesis, superficial review and other explanations remain possible. A retrospective admission is not independent proof of the model's internal reasoning or capabilities.

Implementers also sometimes act as if they own the overall design. Fresh implementation sessions do not share the history of planning discussions and may not understand why their decision authority differs from that of the Planner.

## 2. Established design direction

### Agentic engineering economics

Human attention is a primary scarce resource. Agent execution time, tokens, machine resources and elapsed time are real costs, but the size of an implementation or the volume of discarded code is not a reliable proxy for overall cost. Even a substantial experimental implementation can be inexpensive when performed autonomously, with reversible consequences. Human participation in meaningful design and requirements discussions is productive; repeated human reminders to apply already available knowledge are avoidable overhead.

Experimentation can take place during planning or implementation. The distinction between the roles is their purpose and responsibility, not whether they write code. Avoid equating larger milestones with more expensive experiments, or optimizing for fewer corrections at any cost. Consider actual resource constraints, reversibility, consequences and human involvement.

### Iteration and consolidation

Planning is an iterative engineering activity, not a request for immediate delivery of a complete milestone. The human and Planner can explore alternatives, revise requirements, develop prototypes and reconsider decisions. The results of this work need to be consolidated into usable knowledge before milestone creation.

Implementation can uncover information that was not available during planning. Corrections and changes are legitimate and necessary. The problem we seek to reduce is avoidable omission: after milestone creation the Planner acknowledges that a relevant, already known consideration or decision was obvious but was not applied. The objective is neither perfect foresight nor exhaustive upfront analysis.

Knowledge is developed at several scales: accumulated methodological experience, evolving project understanding, and the outcome of an individual milestone discussion. Condensation should preserve consequential decisions, rationale, constraints and relevant uncertainty, not merely shorten text or accumulate historical records. These scales are conceptual, not a prescription for new files.

### Distinct roles and context

The Planner works with the human to understand objectives, explore possibilities, resolve consequential decisions and prepare executable milestones for the designated Implementer. Planning should account for actual executor capabilities, not only tool availability. Environmental, implementation and verification feasibility are distinct considerations.

The Implementer realizes the intended outcome and owns routine operational and implementation choices within the established design. Material planning deficiencies and consequential departures are valuable findings to bring back to the Planner, not invitations to silently take ownership of planning. This does not imply escalating every minor uncertainty.

The Implementer starts with fresh context each milestone. Each handoff should therefore explain the role and its relationship to the Planner and human, as well as provide the relevant project and milestone knowledge. Merely labeling an agent "Implementer" is unlikely to convey that relationship.

The roles need not use the same balance of contextual knowledge and explicit instructions. A more constrained baseline executor may benefit from specific instructions, technical seeds and concrete examples. Reducing Planner rules does not entail removing Implementer safeguards or operational contracts.

### Project knowledge organization

The working direction is consolidated, subject-oriented project knowledge under `knowledge/`, introduced through a coherent project description with contextual links. Subjects can overlap, include cross-cutting matters and elaborate into more detail where useful. Consolidation integrates new understanding while retaining material rationale, authority distinctions and uncertainty. The preferred planning handoff includes updated target-state project knowledge alongside a milestone describing the transition. Parallel work can use existing planning PRs for visibility and an experimental per-document conflict marker to prompt semantic reconciliation. A clean merge is not proof of coherence. See [Project knowledge](PROJECT-KNOWLEDGE.md) for the consolidated proposal and remaining questions.

## 3. Experimental proposal — planning

Test an alternative to the predominantly normative presentation of V1: a compact body of contextual methodological knowledge, few behavioral rules, and concrete examples available on demand. Convey the purpose and relationships underlying the methodology rather than translating each failure into another obligation. Do not recreate the rulebook indirectly through a mandatory taxonomy of situations, conditional reading rules or a new checklist.

This is a hypothesis, not a demonstrated remedy. Explicit contracts may still be appropriate where agents and tools need reliable interfaces, decision authority, durable handoffs or other externally observable guarantees.

### Proposed iterative process

1. **Recapitulation.** The Planner recaps what matters and what does not for the current topic, including relevant project and methodological knowledge and its relative importance.
2. **Discussion and exploration.** The Planner develops the topic, with human collaboration as useful. Investigations, experiments and alternative solutions are legitimate parts of this activity.
3. **Synthesis.** The Planner details the proposed milestone and summarizes the outcome of the discussion, integrating relevant discoveries, decisions, design and implementation knowledge into a coherent proposal.
4. **Review.** The Planner critically evaluates the synthesized proposal, including whether the intended executor can deliver and verify it, rather than only confirming structural completeness.
5. **Creation or iteration.** Create the milestone and implementation handoff if the proposal is ready. Otherwise return to synthesis, discussion or recapitulation according to the deficiency and continue the planning process.

These are reasoning activities, not a mandatory sequence of separate messages, intermediate files, approval gates, ledgers or agent invocations. Discussion and review can expose reasons to revisit prior understanding. The experiment is to separate the activities sufficiently to improve consolidation and critical reflection before persistence.

### Context and examples

The proposed core context explains the economics, responsibilities and purpose of the process in condensed form. Examples can illustrate practical differences: tool availability versus execution capability, acceptance aspirations versus resolved design, or productive exploration versus omission of established knowledge. Examples should be accessible when useful without requiring all of them to be loaded. Their organization and retrieval are open design questions; a planning-situation taxonomy has not been adopted.

### Implementation compatibility

A reasonable starting experiment is to retain V1-compatible implementation handoffs while exploring different planning behavior and improved Implementer role orientation. This is a proposed isolation strategy, not a decision to retain every V1 artifact or obligation permanently. No V1 contract is changed by this note.

## 4. Evaluating the experiment

Use actual planning work and concrete cases. The primary qualitative question is whether the human needs fewer reminders and corrections for considerations the Planner already knew or could reasonably establish at planning time, while preserving meaningful collaboration and productive experimentation.

Distinguish requirement clarification, design disagreement and newly discovered information from omissions of established knowledge. Observe milestone executability, preservation of decisions, appropriateness of escalation, and the human attention spent throughout planning, implementation and review. A large autonomous experiment or a legitimate correction is not by itself evidence of failure.

Model behavior varies across runs, tasks and releases. Comparative runs may provide useful heuristics, but do not claim scientific certainty or causal attribution from a small A/B comparison. Do not define new mandatory metrics, logs or acceptance thresholds at this stage. Existing feedback records may supply useful observations.

## 5. Potential impact beyond planning and implementation

The direct experimental focus is planning methodology and its representation, with role orientation relevant to implementation as well. The knowledge and economic principles may also affect other guide components. These are review topics, not adopted changes.

| Area | Question for subsequent design work |
| --- | --- |
| Project knowledge and documentation | [Subject-oriented knowledge proposal](PROJECT-KNOWLEDGE.md) drafted; lifecycle and concurrent reconciliation details remain experimental. |
| Feedback and retrospectives | How can experience refine understanding without accumulating rules or overreacting to individual model failures? |
| Validation and human review | Does the current risk-proportionate approach adequately distinguish automated agent effort, consequences of failure and human attention? |
| Milestone decomposition | Are boundaries chosen around coherent autonomous work, learning and decisions rather than human-scale effort estimates? |
| Handoffs and execution ledgers | Which information and observable guarantees are indispensable, and which procedural mechanisms are helpful rather than merely inherited? |
| Project initialization, extensions and profiles | How should project-specific knowledge, tools and genuine operational obligations compose with a contextual guide? |
| Repository conventions, versioning, migration and transport | No specific change has been identified; retain existing behavior unless a concrete reason emerges. |

## 6. Open design questions

- Refine the [draft core methodology](CORE-METHODOLOGY.md) where practical work reveals substantive gaps; the [V1 review](V1-METHODOLOGY-REVIEW.md) records its basis and retained distinctions.
- How should examples be represented and discovered without imposing another retrieval procedure?
- Refine the [project knowledge proposal](PROJECT-KNOWLEDGE.md), particularly implementation discoveries, concurrent dependent changes, non-Git handoffs and migration; no need to reopen the subject-oriented direction absent a concrete issue.
- How can synthesis and review become meaningful reasoning activities without a superficial checklist or unnecessary formalization?
- What minimum context and explicit contracts does each role need, considering model and environment differences?
- Which V1 interfaces and artifacts are necessary for the initial experiment, and which are candidates for later reconsideration?
- How should project-local planning extensions fit into V2 without losing real tool, environment or project-specific requirements?
- How should we conduct and interpret practical experiments, select cases, and preserve feedback without introducing premature measurement machinery?
- Which other guide components actually warrant change after considering their present rationale and behavior?

These questions can be discussed independently or iteratively. Do not treat them as a prerequisite checklist for continuing the design. This note preserves the current direction; it does not resolve all of them, prescribe a final repository architecture, or authorize adoption.

## 7. Next design work

The core methodological context and project knowledge direction are drafted. Next, develop the concrete realization of the five-phase planning process, including how synthesis and review encompass the proposed target knowledge and milestone transition, while avoiding mandatory intermediate artifacts or human approval gates. Revisit unresolved operational questions as they become relevant. Revisit this document when discussions change or refine the direction. Keep V1 maintenance separate; consider compatibility and change impact before making normative V2 changes. No release, migration, or claim of improved reliability is implied by this draft.
