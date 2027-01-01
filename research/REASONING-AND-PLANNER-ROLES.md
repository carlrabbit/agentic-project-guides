# Engineering reasoning and planner workload

Status: exploratory research brief; non-normative.
Discussion: 2027-01-01/02.

## Motivation

A recent migration to another AI provider and planner/implementer arrangement exposed a distinction: the existing guide worked well for milestone planning and implementation, but architectural discussion, ideation, technical discussion and reviews were unsatisfactory despite migrating memory files. This is the owner's reported experience, not a controlled comparison.

As projects grow, extensive repository investigations before technical seeding and detailed post-implementation reviews also make the current planner expensive. Preserve the quality of engineering decisions and delivery while investigating a more economical allocation of work.

## A — Engineering reasoning and collaboration methodology

Reconstruct the methodology developed through sustained user–AI engineering collaboration. Carl is the primary user; his persistent insistence on rational, critical thinking is a foundational source of the methodology, not an optional personalization layer. Do not prematurely generalize it into a universal methodology or equate it with agreement with the user.

Distinguish communication preferences, engineering preferences and epistemic standards, while retaining their interactions. The objective is independent judgment at the user's expected standard of scrutiny, including justified disagreement and novel perspectives.

### Preliminary themes (not adopted rules)

- Establish the underlying problem and necessity of requirements before selecting mechanisms.
- Evaluate proposals against concrete project semantics and realistic scenarios, not generic best practices alone.
- Challenge assumptions, prior decisions, external feedback and the AI's own reasoning independently.
- Pursue consequential questions beyond the first plausible answer; stop when further investigation is unlikely to change the decision.
- Seek simple outcomes through rigorous reasoning; avoid defensive overengineering and speculative future-proofing.
- Identify decision-relevant uncertainty before proposing investigation or experimentation.
- Distinguish evidence, inference, recommendation and authorized decision.
- Evaluate preferred designs independently of sunk costs, then account for real migration costs.
- Preserve agent independence while respecting the owner's authority over consequential product and architectural decisions.
- Provide concrete technical proposals and trade-offs, not merely desirable properties or abstract directions.

Capture operational reasoning mechanisms rather than generic exhortations. For example, instead of merely saying “avoid overengineering,” examine which concrete failure a proposed mechanism prevents, whether it matters, and whether existing mechanisms already address it. Preserve tensions between rigor and simplicity, persistence and proportionality, continuity and willingness to reconsider.

### Agreed approach

1. Extract recurring reasoning patterns, preferences, corrections and successful discussion practices from historical conversations and available accumulated context.
2. Consolidate them into a coherent account of engineering philosophy, reasoning and collaboration methodology; resolve apparent contradictions.
3. Discuss and critically refine the findings with the owner before codifying them.
4. Develop actionable guidance for real engineering discussions.
5. Apply it in ongoing projects and refine it from actual shortcomings and the owner's judgment.

Historical discussions are source material for extraction, not formal case studies. No artificial evaluation framework, benchmarks, controlled model comparisons, clean-memory accounts or experiments to validate the methodology. Accumulated memory and gradually developed context are part of the working system; do not discard them for evaluation. Practical use and owner judgment are sufficient.

The exclusion of methodology experiments does not prohibit ordinary decision-relevant technical investigations in product projects.

## B — Planner workload and possible third role

Investigate an optional third role, provisionally called Technical Analyst, to delegate context-intensive work while preserving architectural judgment. This is a proposal to explore, not an adopted role or mandatory handoff.

Potential analyst responsibilities: targeted repository investigation, change-impact analysis, technical feasibility evidence, detailed implementation review, correctness and regression findings, test adequacy and documentation consistency. Reports should expose source references, uncertainty and material findings rather than merely pass/fail conclusions.

The planner would retain user-facing ideation, architectural discussion, synthesis, milestone ownership, architectural review and acceptance recommendations. It must remain able to inspect critical evidence directly. The implementer retains implementation ownership under the existing guide.

Investigate the division of context complexity versus reasoning complexity, review independence from the implementer, handoff fidelity, cost including coordination and rework, and when delegation is beneficial. Do not assume a cheaper model is adequate for technical review. Preserve the existing two-role workflow where appropriate.

## Scope and next step

A and B are independent but related workstreams. Begin with A, extracting historical reasoning patterns before drafting normative guidance. B remains open for subsequent discussion. No changes to the current guide contracts, role definitions, version, release or migration policy are authorized by this brief. Integration and placement of eventual guidance remain open.
