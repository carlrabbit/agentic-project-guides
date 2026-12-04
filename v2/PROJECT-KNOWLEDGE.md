# Project knowledge — V2 design proposal

Status: working design direction, 2026-12-04. Non-normative. Develops the project-specific aspect of [Core methodological knowledge](CORE-METHODOLOGY.md) and [V2 design direction](DESIGN-DIRECTION.md). This is not a migration plan or an adopted repository contract.

## Organizing understanding

Traditional ADRs, specifications, architecture and engineering documents preserve useful information, but their separation can require each reader to reconstruct the current design from many fragments. Human coordination and documentation maintenance costs helped shape these practices. Agents change the relative costs of writing, revising and consolidating knowledge. They do not eliminate the need for authority, accountability or provenance.

The proposed working representation is consolidated project knowledge under a `knowledge/` directory, organized by coherent subjects rather than mandatory document categories. A subject may be a capability, component, concern, interaction, operational process or technical concept. It is not necessarily a unit of implementation or a subtree of the source tree. No fixed subject taxonomy, universal section template or number of documents is implied.

A subject description brings together the intended behavior, design, relevant constraints, rationale and useful technical understanding. Its boundaries follow what is useful to understand together. A cross-cutting matter involving multiple capabilities can be a subject in its own right when it has a coherent body of knowledge; it need not be scattered across all the affected capabilities. Conversely, a small relationship does not require its own file.

When understanding changes, integrate the new knowledge into the existing description instead of appending a new decision fragment and transferring the synthesis effort to every subsequent reader. Keep rationale that is relevant to future decisions; do not retain all rejected options by default. Git preserves earlier versions. Independent historical decision or approval records may still be useful for specific accountability, provenance or expensive-to-reconstruct reasoning.

This is not a claim that existing ADRs are valueless, or that larger organizations can discard their governance requirements.

## Relationships and progressive elaboration

An integrated project description is the preferred starting point: ordinary explanatory prose introduces the project, its purpose, capabilities and significant relationships, with contextual links to subject descriptions. The same subject can appear in several contexts because each appearance can explain a different relationship. Subject descriptions can link to each other in the same manner.

For example, a description of a formatter may explain that it participates in the shared execution metrics model, and link to that subject. A description of agent integration may explain the distribution model's role in tool availability. These links carry meaning even before a reader follows them.

The documents and contextual links form an implicit knowledge network. A separate manually maintained index table, strict hierarchy or explicit semantic knowledge graph is not proposed initially. Generated navigation or relationship analysis can be explored later if actual project scale or retrieval failures justify it. A flat folder is not a requirement; progressive elaboration into more detailed subject descriptions is appropriate when complexity warrants it.

Local summaries and overlapping explanations can improve independent comprehension. Avoid competing authoritative definitions of the same detailed contract. The distinction is between useful contextual redundancy and duplicate sources of authority, not a mechanical ban on repeated information.

Knowledge change can have effects beyond the changed document. For example, a distribution change may affect descriptions of agent integration, initialization and tool availability. Consolidation includes understanding those relationships and updating affected explanations where necessary. Links can help locate related subjects but cannot prove completeness. Agent-driven consolidation still risks losing constraints or introducing contradictions; Git history makes loss recoverable, not impossible.

## Knowledge and evidence

Consolidated subject descriptions can integrate settled project intent, explanatory rationale, relevant observations and explicitly identified uncertainties without assigning every kind of information a separate file. Their epistemic and authority distinctions remain important: an observation is not automatically a requirement, and a hypothesis is not a settled design.

Detailed research, experiments, historical evidence and approval records can remain separate when incorporating them would harm comprehension or lose provenance. Their useful conclusions belong in current understanding, with enough context to interpret them correctly. Preserve evidence selectively according to its future value. No wholesale migration of historical ADRs or research has been decided.

## Planning, milestone and implementation

The Planner develops both the intended system and the work needed to realize it. The preferred handoff includes updated subject knowledge describing the intended target state together with the milestone describing the transition from the implementation baseline. Durable design knowledge should not remain trapped in completed milestones or be independently duplicated in them.

The project knowledge answers what the system is intended to be; the milestone answers what is being changed, including temporary constraints, scope and milestone-specific evaluation. The live code establishes what is implemented at a particular revision. These can deliberately diverge during an active milestone.

Planning synthesis and review therefore consider both the proposed consolidated knowledge and the proposed transition, including whether the target is appropriate, coherent and executable by the designated Implementer. Implementation review considers whether the delivered change realizes that accepted target and preserves its relevant boundaries. New material design issues return to planning; review need not reconstruct target intent from historical ADRs or reopen settled design without cause.

Keeping target knowledge and milestone together on the planning branch, with implementation subsequently integrated alongside them, is the preferred initial Git workflow. The main branch need not describe an unimplemented design prematurely, and an abandoned experiment can discard proposed target knowledge along with code. This is a proposal, not a restriction on existing authorized handoff transports or workflows where planning changes are merged earlier. Those workflows need a clear distinction between intended and realized state. A planning-only handoff does not itself authorize product edits or integration.

The Implementer may discover useful durable facts. Routine mechanics may need no preservation; new understanding consistent with the accepted design may warrant consolidation; findings that invalidate consequential decisions return to planning. Who performs consolidation of implementation discoveries, and when, remains open. The goal is to reduce routine post-milestone documentation reconstruction, not to prohibit separate knowledge maintenance.

## Concurrent planning and semantic reconciliation

Parallel planners may start from the same project baseline and independently develop intended changes. Coordination before work and reconciliation at integration are distinct problems. Existing planning branches and PRs are a plausible lightweight way to make active work and its subjects visible; no separate registry, lock or central service is proposed initially.

Experiment with a single merge-conflict marker near the beginning of each consolidated subject document, for example:

```markdown
# Distribution

Last consolidated: 2026-12-04T07:30:00Z
```

Updating the marker when substantively consolidating a document can intentionally produce a Git conflict if two branches independently change that document from a common baseline, even when their content edits occupy disjoint paragraphs. The desired reaction is semantic consolidation of both bodies of understanding, not choosing one marker or mechanically accepting both textual changes. Where accepted design or milestone assumptions are affected, reconcile those too. Independent compatible knowledge can be integrated autonomously; consequential incompatible choices may need human input.

A timestamp is a candidate mechanism, not a guarantee or proof of consolidation. Identical markers, missed updates, merge strategies or other history transformations may prevent the intended signal. A unique revision marker or explicit changed-file comparison could be alternatives. Test the behavior with representative concurrent edits before making any convention normative.

Different documents can also contain incompatible assumptions, so clean textual merges do not establish semantic consistency. Active PR descriptions, comparison against the common baseline and contextual links can help identify affected related knowledge. These are deliberately modest starting mechanisms; no claim is made that they detect all cross-document conflicts. If overlapping work creates recurring problems, reconsider coordination or automated relationship analysis using observed cases.

## Remaining questions

The direction is sufficiently developed to continue designing the planning process. Specific naming and granularity conventions, the minimum project entry description, handling parallel dependent milestones and non-Git transports, ownership of post-implementation consolidation, migration from existing documents, and the final conflict-detection mechanism remain subject to design and experimentation. These are not prerequisite gates for discussing the next topic.
