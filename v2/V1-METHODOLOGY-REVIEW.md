# V1 methodological review

Working design material, not runtime context for either role and not an operative migration plan.

Baseline: [V1.2.0 main at 5ff5701](https://github.com/carlrabbit/agentic-project-guides/tree/5ff570119011ff0b7a4d29a7824d342e58ffb904). Compared with [V2 design direction](DESIGN-DIRECTION.md). Result: [Core methodological knowledge](CORE-METHODOLOGY.md).

## Scope and method

This pass considers all 17 V1 meta-models, the four base guides, the central planning, execution and review prompts, and the task-specific prompts and engineering profiles for their broader methodological implications. The meta-models and prompts were examined at differing depths: full or substantial text for the central methodology, targeted sections and structure for secondary workflows. Selected ADRs (0020 decision preservation, 0021, 0030, 0031, 0033, 0035) were examined to understand the history of the central trade-offs. The remaining historical ADRs, migration chain, templates, scripts and profile-specific setup details were not exhaustively audited. This is a conceptual extraction from the current V1 model, not an obligation-by-obligation compatibility certification.

The draft preserves principles as an integrated account of how agentic engineering works. It intentionally does not carry all V1 operational rules, paths, metadata schemas, task routing or acceptance mechanics into the core. Omitting a mechanism from the core does not remove it from V1 or decide its future in V2.

## 1. What V1 already establishes

Our discussion largely re-emphasizes existing V1 knowledge rather than inventing a new engineering philosophy.

| Insight | V1 source | Treatment |
| --- | --- | --- |
| Coherent agent-scale delivery and reversible experiments | Milestone Execution Model; ADR-0030 | Retain, emphasizing actual human attention and consequences rather than volume or duration of work. |
| Planning enables the designated executor | Meta Guide; Milestone Execution Model; ADR-0021 | Retain the distinct environmental, implementation and verification feasibility concerns. No generic capability matrix. |
| Planning owns consequential decisions; implementation owns realization | Milestone Execution Model; execution prompt | Retain, with deliberate experiments and role-specific context. |
| Preserve decisions across disconnected sessions | ADR-0020; Milestone Execution Model | Retain the semantic information-preservation invariant, not exhaustive documentation. |
| Economy of validation and review | Validation Model; ADR-0031 | Retain, with human cost explicitly distinguished from automated work. |
| Avoid process inflation from review corrections | Review prompt; Milestone Execution Model | Retain the distinction between defect repair and changed or inadequate planning. |
| Planning feedback reflects observable misses | Milestone Execution Model | Retain as experience; no causal claims or automatic rule additions. |

Important correction to our earlier discussion: the current V1 execution prompt already begins with role orientation. It describes the separate Planner, the ready milestone as condensed planning work, the Implementer's autonomy boundaries and escalation of consequential invalidated decisions. The V2 design discussion should evaluate whether that context actually reaches each new implementation session, and whether it is sufficient for the executor, rather than assuming it is absent from V1. No change to that prompt is proposed in this pass.

## 2. Valuable knowledge to preserve more explicitly

These are not proposed new mandatory activities. They are refinements or additional methodological insights from V1 that are easy to lose if we write V2 solely from the recent discussion.

| Insight | Why it matters | Main source |
| --- | --- | --- |
| Change boundaries distinguish intended changes, permitted secondary consequences, protected invariants and affected interactions. | Preserving everything indiscriminately is as wrong as permitting unrelated damage. Planning and review need an understanding of what should and should not change. | Milestone Execution Model; planning prompt |
| Decision completeness differs from decision preservation. | Even a well-designed solution can be transmitted poorly. Synthesis has to preserve the meaning of decisions. | ADR-0020 |
| Acceptance aspirations differ from resolved design; quality-critical internal choices can matter. | Two implementations may meet the written outcome but differ materially in quality. The Planner needs to bridge gaps appropriate to the executor. | Meta Guide; Milestone Execution Model |
| Completeness differs from correctness. | An agent can omit an entire deliverable and pass all the checks it ran; a completed inventory is not correctness evidence. | ADR-0033; Validation Model |
| Discriminating verification requires an understanding of plausible incorrect results. | Positive examples, implementation-derived oracles and unrealistic doubles can provide false assurance. A meaningful starting state, boundary or contrast often matters more than test volume. | Validation Model |
| Development feedback, milestone confidence and release qualification are different purposes. | A real integration may be needed now without qualifying the final distribution now. Depth, target and execution locus are independent. | Validation Model; ADR-0031 |
| Evidence, authority and mutable execution state are distinct. | Research and source observations inform decisions but do not silently define the intended product. A future agent should not reconstruct decisions from a transcript. | Research Model; Documentation Layer Model |
| Evidence has provenance, scope and material freshness conditions. | Preserve useful knowledge and revalidate on relevant change; neither automatic expiry nor unconditional trust is sound. | Research Model; Constrained Execution Model |
| Capability provision differs from use; maturity changes relevant commitments. | Provider mechanics, consumer outcomes and released compatibility call for different evidence and responsibilities. | Repository Role Model; Maturity Model; profiles |
| Generic guidance differs from project-specific authority and genuine workflow obligations. | Reusable engineering shapes and tool knowledge do not determine project-specific semantics, authorization or when a tool is required. | Profile, Specialization and Planning Extension Models |
| Permission to implement, execute and provision are distinct. | Cheap reversible development does not justify mutation of shared systems or non-disposable targets. | Milestone Execution and Validation Models |
| Methodology evolves separately from project truth; migration aims at a coherent target state. | Reproducible disconnected work needs stable context. Historical requirements do not automatically become current ones. | Local Guide Snapshot, Migration and Versioning Models |

The core draft incorporates these concepts without assigning each one a required document, checklist item or planning situation.

## 3. Operational contracts and specialized knowledge

The following belong outside the condensed general methodological context. Some are established operational guarantees; others are V1 mechanisms that implement those guarantees. Keeping a contract need not mean keeping its exact representation forever. Initial planning experiments can continue to use V1-compatible handoffs without deciding their eventual V2 form.

| Area | Underlying purpose | Existing V1 mechanism or specialized material |
| --- | --- | --- |
| Accepted handoff and amendment identity | Both roles work from the same authorized decisions; changed contracts are explicit. | Exact Git baseline or reconciled ZIP overlay, lifecycle, amendment revisions. |
| Obligation completeness | No material intended outcome silently disappears across handoff or execution. | Stable obligation IDs, planner-seeded ledger, terminal reconciliation. |
| Authorization and completion reporting | Clear boundaries, honest progress and remaining blockers. | Explicit target authorization, COMPLETE/BLOCKED/AWAITING HUMAN REVIEW, required approval policy. |
| Shared/local authority and composition | Reproducible planning context; no silent policy overrides. | Pinned guide snapshot, profile metadata, semantic scopes, registered extensions, local authority. |
| Tool integrations | Project-selected cross-cutting operations survive handoff, including ordering and session boundaries. | Extension registration, concrete session-entry/completion/exit requirements, generated prompt instructions and provider skills. |
| Engineering execution | Consistent commands and truthful platform claims. | Direct commands, thin launchers, tested shared orchestration when justified; declared supported environments. |
| Human decisions | Genuine acceptance of identifiable subjects and evidence. | PR approval or concise records; optional structured review subsystem. |
| Documentation maintenance | Keep operative truth current without distributing unrelated documentation work across every milestone. | Direct scoped updates, separate sync tasks and pending hints. |
| Distribution and methodology changes | Stable released versions, authorized adoption and migration to intended target state. | Git tags, pinned commits, versioning, migration chains and target-state reconciliation. |
| Product-specific engineering knowledge | Preserve expertise relevant to the product without loading every domain into core context. | CLI/process contracts, .NET library, compile-time generator and artifact-first runtime profiles. |

The distinction is not between explicit rules being bad and contextual knowledge being good. The question is whether a statement conveys engineering understanding or defines an externally meaningful requirement or interface. A tool-provider instruction to run a particular command at session entry is not optional inspiration; its applicability and authorization must survive whatever planning method is used.

## 4. Substantive questions remaining after the pass

No newly discovered foundational disagreement requires reopening the V2 design direction. The following questions are candidates for discussion, not mandatory decision gates.

**Project knowledge and consolidation.** V1 already distinguishes authority, research, progress and methodology and permits selective research retention. It does not by itself establish how the evolving project understanding produced across discussions should be condensed and kept coherent for a new planning session. Examine existing planning state, guidance and project architecture documentation before adding new structures. Preserve authoritative decisions and evidence distinctions even if their presentation changes.

**Process and review.** V1 already requires decision discovery, change-impact analysis, feasibility and readiness review. The proposed five-phase process is different primarily in the deliberate recapitulation, iterative discussion, separate synthesis and critical review before milestone creation. How those activities are made meaningful without imposing an implicit rulebook remains open. A different sequence or prompt does not establish improved reliability.

**Completeness mechanism.** V1 deliberately restored the small obligation ledger after removing disproportionate evidence machinery. The underlying omission problem remains relevant. Whether a V2 Planner needs the same method for transferring complete obligations is not decided by a preference for contextual planning. Preserve the existing implementation interface initially; reconsider the mechanism with evidence rather than delete it or expand it on principle.

**Role context and scope.** Existing V1 role orientation is a useful starting point. The amount of role-specific knowledge and explicit instruction needed by the actual baseline executor remains to be tested. The core draft primarily articulates shared methodology for planning design; it is not proposed as mandatory reading for every fresh Implementer.

**Profiles, extensions and specialized knowledge.** Project-specific workflow requirements need reliable composition even in a contextual methodology. Their distinction from reusable engineering knowledge, and how the Planner encounters each, matters more than any specific file structure at this stage.

**Validation and review.** V1 already contains a strong risk-proportionate model and separates human approval from ordinary engineering review. There is no identified reason to replace it merely for V2. Reconsider how it is conveyed and applied, not automatically its substance. The same applies to agent-scale milestone decomposition.

**Examples and empirical evaluation.** Select concrete examples and retain experience without creating implicit mandatory situation categories. Observe real planning and implementation interactions, distinguish genuinely new information from omission of available knowledge, and account for human attention across the complete process. Causal explanations remain unverified.

## 5. Conclusion

The primary work for priority 1 is now a draft artifact rather than an abstract discussion. V2 can retain substantially all of V1's core engineering understanding without treating its procedural mechanisms as the only possible way to realize that understanding. No evidence yet demonstrates that the alternative presentation or proposed iterative process performs better.

The next natural discussion is project knowledge and consolidation, alongside refinement of the core draft where substantive gaps are identified. The operational design, adoption and evaluation of V2 remain open. No V1 artifact or project contract is superseded by this review.
