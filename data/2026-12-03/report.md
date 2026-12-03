# Agentic Graphics daily report
Date: 2026-12-03 | Timezone: America/Chicago | As of: 2026-12-03T12:06:58.864451+00:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Today covers midnight through actual start clock 06:06:58.864451 America/Chicago only; later retrieval does not extend event eligibility.
- 10 search batches and 24 attempted opens reached caps within approximately six-minute retrieval allowance; actual elapsed time reported without padding.
- No qualifying same-day Agentic Graphics paper was verified in the browsed source set. This is a bounded scoped result, not a recall guarantee.
- Five earlier submissions are seven-day catch-up, including one scope-dependent floor-plan method; no older backlog event was promoted to today.
- OpenReview, dated HF and ACM access failures plus selective method excerpts limit coverage. Remaining plausible candidates stay pending.
- Frozen taxonomy snapshot, provisional Tools and agent-memory caveat retained.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## late_discovery (5)

### [Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs](https://arxiv.org/abs/2612.03558)
core | High | new_relative_to_snapshot
Application: 2D Graphics, Cross-category; operations: Generation, Editing
A meta-agent evolves image-generation programs through visual diagnosis, local edits and candidate evaluation. This is program evolution, not proof of a repair loop in every deployed generator.
Scope: A meta-agent evolves image-generation programs through visual diagnosis, local edits and candidate evaluation. This is program evolution, not proof of a repair loop in every deployed generator.
Limits: Selected passages only. VLM noise and limited validation prompts may distort selection; training adaptation and memory reach remain unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Language | Validation prompts drive image production. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| output | Program | Evolution selects an executable agent program. ([source](https://arxiv.org/html/2612.03558v1), Algorithm 1) |
| model_type | Hybrid | LLM meta-agent coordinates VLM image diagnosis. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3; LLM Usage Statement) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Sequential | Diagnosis precedes revision and evaluation. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| update_strategy | Local Patch, Candidate Selection | Local edits are evaluated before retention. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| verifier | Critic, Programmatic | VLM reviews images; syntax check gates candidate evaluation. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| feedback_assessment | Diagnosis, Ranking | Checklist failures and paired comparisons guide selection. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| feedback_observation | Visual | Generated images expose prompt mismatches. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| memory_time | Short-Term Memory | Initially empty evolution memory accumulates iteration records. ([source](https://arxiv.org/html/2612.03558v1), Algorithm 1; Section 3.3) |
| memory_reach | Unclear |  |
| action_type | Code/Script | Meta-agent proposes local program edits. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| graphics_software | Unclear |  |
| tools | Static Validator | Candidate grammar and interface are checked. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| resources | Documentation & Rules | Fixed checklist supplies diagnostic criteria. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |
| representation | Code, Pixels | Programs produce images for diagnosis. ([source](https://arxiv.org/html/2612.03558v1), Section 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-02T10:14:50+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 10:14:50 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T04:14:50-06:00", "primary_url": "https://arxiv.org/abs/2612.03558", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [VISTA-CAD: Vision-Informed Structured Text-to-Parametric CAD with Deterministic Verification](https://arxiv.org/abs/2612.02631)
core | High | new_relative_to_snapshot
Application: Static / CAD; operations: Generation, Editing
VLM proposals refine executable CAD, while deterministic multi-view scores decide acceptance. The VLM is not the acceptance judge.
Scope: VLM proposals refine executable CAD, while deterministic multi-view scores decide acceptance. The VLM is not the acceptance judge.
Limits: Only v1 found in primary history. Author page is not publication authority; residual-localization effect is within run variation.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Refines parametric CAD models. ([source](https://arxiv.org/html/2612.02631v1), Section 3) |
| input_form | Image | Reference views guide residual-driven edits. ([source](https://arxiv.org/html/2612.02631v1), Section 3.4) |
| output | Program | Refinement outputs editable CAD programs. ([source](https://arxiv.org/html/2612.02631v1), Section 3) |
| model_type | VLM | Vision-language proposer reads reference and candidate views. ([source](https://arxiv.org/html/2612.02631v1), Section 3.4) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Candidate Selection | Best proposal must improve average score without excessive per-view loss. ([source](https://arxiv.org/html/2612.02631v1), Section 3.5) |
| verifier | Programmatic | Deterministic scores govern acceptance. ([source](https://arxiv.org/html/2612.02631v1), Section 3.3; Section 3.5) |
| feedback_assessment | Score, Binary | Numeric margins determine acceptance. ([source](https://arxiv.org/html/2612.02631v1), Section 3.5) |
| feedback_observation | Visual | Reference, candidate and residual overlays guide proposals. ([source](https://arxiv.org/html/2612.02631v1), Section 3.4; Appendix loop ablations) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Proposer edits the CAD program. ([source](https://arxiv.org/html/2612.02631v1), Section 3.4) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | CAD programs generate shapes and comparison renders. ([source](https://arxiv.org/html/2612.02631v1), Section 3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-01T19:11:58+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 19:11:58 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-01T13:11:58-06:00", "primary_url": "https://arxiv.org/abs/2612.02631", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design](https://arxiv.org/abs/2612.00528)
scope_dependent | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Generation, Editing
Retrieves and adapts floor-plan precedents with guarded refinement and VLM paired preference. Abstract does not establish an autonomous language-agent planner.
Scope: Retrieves and adapts floor-plan precedents with guarded refinement and VLM paired preference. Abstract does not establish an autonomous language-agent planner.
Limits: Abstract-only scope decision; full method needed before core inclusion. VLM preference alone does not establish autonomous authoring.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Adapts residential floor plans. ([source](https://arxiv.org/abs/2612.00528), Abstract) |
| input_form | Unclear |  |
| output | Graphics Artifact | Produces fitted floor-plan layouts. ([source](https://arxiv.org/abs/2612.00528), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Examples & Trajectories | Retrieves human-designed RPLAN precedents. ([source](https://arxiv.org/abs/2612.00528), Abstract) |
| representation | Layouts | Boundary and room arrangement guide adaptation. ([source](https://arxiv.org/abs/2612.00528), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-30T23:17:53+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 30 Nov 2026 23:17:53 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-30T17:17:53-06:00", "primary_url": "https://arxiv.org/abs/2612.00528", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/10.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](https://arxiv.org/abs/2612.00098)
core | High | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation
Memory agent observes generated clips, proposes entity-state changes, verifies them and retrieves historical states for subsequent shots.
Scope: Memory agent observes generated clips, proposes entity-state changes, verifies them and retrieves historical states for subsequent shots.
Limits: Selected passages establish inter-shot memory, not cross-run persistence; verification actor and memory reach remain unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Coordinates consecutive video shots. ([source](https://arxiv.org/html/2612.00098v1), Section 3.2) |
| input_form | Video, Language | Generated clips and shot requests enter decision context. ([source](https://arxiv.org/html/2612.00098v1), Section 3.2) |
| output | Rendered Media | Historical references condition next-shot synthesis. ([source](https://arxiv.org/html/2612.00098v1), Figure 2) |
| model_type | Unclear |  |
| model_training | RL Post-Training | Memory agent is enhanced through reinforcement learning. ([source](https://arxiv.org/html/2612.00098v1), Section 3.3) |
| planning | Unclear |  |
| workflow | Sequential | Observe, deliberate, act and verify govern state evolution. ([source](https://arxiv.org/html/2612.00098v1), Section 3.2) |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Binary | Verification approves, modifies or rejects proposed states. ([source](https://arxiv.org/html/2612.00098v1), Figure 2) |
| feedback_observation | Visual | Samples timestamped frames from generated clips. ([source](https://arxiv.org/html/2612.00098v1), Section 3.2) |
| memory_time | Short-Term Memory | Entity states persist and are retrieved across shots. ([source](https://arxiv.org/html/2612.00098v1), Section 3.2; Figure 2) |
| memory_reach | Unclear |  |
| action_type | Structured Specification | Explicit add, update and noop actions alter entity states. ([source](https://arxiv.org/html/2612.00098v1), Figure 2) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Dynamic State, Pixels | Entity-state history retains visual references. ([source](https://arxiv.org/html/2612.00098v1), Figure 2) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-30T16:33:46+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 30 Nov 2026 16:33:46 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-30T10:33:46-06:00", "primary_url": "https://arxiv.org/abs/2612.00098", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation](https://arxiv.org/abs/2611.38151)
core | High | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation
Executable scene feedback filters director training trajectories and later gates harness changes. The two improvement stages are distinct.
Scope: Executable scene feedback filters director training trajectories and later gates harness changes. The two improvement stages are distinct.
Limits: Harness-search feedback is an outer improvement loop; do not claim final benchmark metrics are in-loop verifiers for every generated video.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Director writes programs controlling scene motion and cameras. ([source](https://arxiv.org/html/2611.38151v1), Introduction) |
| input_form | Language | Training prompts seed candidate scene programs. ([source](https://arxiv.org/html/2611.38151v1), Section 3, Stage I) |
| output | Program, Rendered Media | Scene programs yield proxies for video generation. ([source](https://arxiv.org/html/2611.38151v1), Introduction) |
| model_type | LLM | Language model serves as scene-program director. ([source](https://arxiv.org/html/2611.38151v1), Introduction) |
| model_training | Supervised Fine-Tuning | Rejection-sampling fine-tuning updates director weights. ([source](https://arxiv.org/html/2611.38151v1), Section 3, Stage I) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Candidate Selection | Stage II proposes and compares executable harness edits. ([source](https://arxiv.org/html/2611.38151v1), Section 3, Stage II) |
| verifier | Unclear |  |
| feedback_assessment | Score, Diagnosis, Ranking | 4D diagnostics and pairwise comparisons select trajectories and harnesses. ([source](https://arxiv.org/html/2611.38151v1), Figure 3; Section 3, Stages I–II) |
| feedback_observation | Structural Scene State | Program execution exposes unified 4D scene state. ([source](https://arxiv.org/html/2611.38151v1), Figure 3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Director produces executable 3D scene programs. ([source](https://arxiv.org/html/2611.38151v1), Introduction) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Dynamic State, Pixels | Scene programs, 4D state and proxy video coexist. ([source](https://arxiv.org/html/2611.38151v1), Introduction; Figure 3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-27T19:00:03+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Fri, 27 Nov 2026 19:00:03 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-27T13:00:03-06:00", "primary_url": "https://arxiv.org/abs/2611.38151", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## date_unresolved (0)

## unresolved (12)

### [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary verification pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: Primary publisher blocked; secondary date does not establish a publication event.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

Events: []
Taxonomy deltas: []

### [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: All mechanism fields remain Unclear until a fresh primary check. A prior reported identity may still have unresolved verification work.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Reopen primary history and method before updating this verification record."

Events: []
Taxonomy deltas: []

### [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos)
unresolved | Low | new_relative_to_snapshot
Application: Static / Object, Dynamic / Articulated assets; operations: Generation
Procedural object-generation research signal.
Scope: Carried unresolved from latest queue; fresh primary check pending.
Limits: Repository-only signal; no submission or artifact-release date inferred.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Resolve canonical paper and dated release before paper classification."

Events: []
Taxonomy deltas: []

## excluded (0)

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | [Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs](https://arxiv.org/abs/2612.03558) [late_discovery] |
| Static / Object | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | [VISTA-CAD: Vision-Informed Structured Text-to-Parametric CAD with Deterministic Verification](https://arxiv.org/abs/2612.02631) [late_discovery] |
| Static / Scene | [Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design](https://arxiv.org/abs/2612.00528) [late_discovery] |
| Dynamic / Articulated assets | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](https://arxiv.org/abs/2612.00098) [late_discovery]; [VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation](https://arxiv.org/abs/2611.38151) [late_discovery] |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | None verified in this run |
| Cross-category | [Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs](https://arxiv.org/abs/2612.03558) [late_discovery]; [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Five prior submissions are new-to-us seven-day catch-up: Code-as-Agent, VISTA-CAD, EvoMA, VideoRSI and scope-dependent Spatial Precedent. Today is partial through the actual start clock.

Window: 2026-12-03T00:00:00-06:00 through 2026-12-03T12:06:58.864451+00:00. Retrieval: 10 batches, 32 queries, 24 attempted opens, 204 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs | new_to_us_catch_up | first_submission 2026-12-02T04:14:50-06:00 |
| VISTA-CAD: Vision-Informed Structured Text-to-Parametric CAD with Deterministic Verification | new_to_us_catch_up | first_submission 2026-12-01T13:11:58-06:00 |
| Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design | new_to_us_catch_up | first_submission 2026-11-30T17:17:53-06:00 |
| EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation | new_to_us_catch_up | first_submission 2026-11-30T10:33:46-06:00 |
| VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation | new_to_us_catch_up | first_submission 2026-11-27T13:00:03-06:00 |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven current category pages reached. Five canonical histories verified; selected methods for four papers and abstract-only floor-plan screening. Announcement labels are not event dates. |
| hugging_face | partial | Dec 3 dated page blocked; main daily page reached. Discovery leads require independent primary verification. |
| openreview | partial | Search endpoint blocked; indexed searches yielded no verified same-day event. |
| official_venues | partial | SIGGRAPH technical-papers page reached. ShaderAgent ACM DOI blocked; publisher date unresolved. |
| project_author_lab | partial | VISTA-CAD author, EvoMA project and VideoRSI project reached. Project text does not override arXiv submission timestamps. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-03T12:07:00+00:00 | search_query | agent graphics Blender CAD SVG "December 3" "2026" paper |
| [01](retrieval/01.json) | 2026-12-03T12:07:00+00:00 | search_query | agent graphics scientific figure CAD scene latest paper December 2026 |
| [01](retrieval/01.json) | 2026-12-03T12:07:00+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-03T12:07:00+00:00 | open | https://arxiv.org/list/cs.CV/new |
| [01](retrieval/01.json) | 2026-12-03T12:07:00+00:00 | open | https://huggingface.co/papers/date/2026-12-03 |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | search_query | site:arxiv.org "3 Dec 2026" "agent" "graphics" |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | search_query | agent articulated asset rig animation simulation recent paper December 2026 |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | search_query | site:openreview.net graphics agent December 3 2026 |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | open | https://huggingface.co/papers |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | find | turn30view1 [find: agent] |
| [02](retrieval/02.json) | 2026-12-03T12:07:18+00:00 | find | turn30view0 [find: Title] |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | search_query | "Code-as-Agent" arxiv |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | search_query | agent graphics world auditing benchmark visual feedback December 3 2026 |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | search_query | site:arxiv.org "3 Dec 2026" SVG CAD |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | open | https://asia.siggraph.org/2026/program/technical-papers/ |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | find | turn30view1 [find: Code-as-Agent] |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | find | turn31view3 [find: Dec] |
| [03](retrieval/03.json) | 2026-12-03T12:07:26+00:00 | find | turn30view1 [find: CAD] |
| [04](retrieval/04.json) | 2026-12-03T12:07:34+00:00 | search_query | "Code-as-Agent" "2612.03558" |
| [04](retrieval/04.json) | 2026-12-03T12:07:34+00:00 | search_query | "VISTA-CAD" agent project |
| [04](retrieval/04.json) | 2026-12-03T12:07:34+00:00 | search_query | site:arxiv.org "3 Dec 2026" "agent" "design" |
| [04](retrieval/04.json) | 2026-12-03T12:07:34+00:00 | open | https://arxiv.org/abs/2612.03558 |
| [04](retrieval/04.json) | 2026-12-03T12:07:34+00:00 | open | https://arxiv.org/abs/2612.02631 |
| [04](retrieval/04.json) | 2026-12-03T12:07:34+00:00 | open | https://arxiv.org/abs/2612.00528 |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | search_query | site:arxiv.org "3 Dec 2026" "agent" "animation" |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | search_query | site:arxiv.org "3 Dec 2026" "agent" "simulation" |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | search_query | site:huggingface.co/papers/date/2026-12-03 agent graphics |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | open | https://arxiv.org/html/2612.03558v1 |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | open | https://arxiv.org/html/2612.02631v1 |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | open | https://dl.acm.org/doi/10.1145/3829340.3842164 |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | find | turn33view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | find | turn33view1 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-03T12:07:43+00:00 | find | turn33view2 [find: Abstract] |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | search_query | "VideoRSI" arxiv |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | search_query | "ProxyVerse-15K" arxiv |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | search_query | "RoboEscape" arxiv |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | search_query | "ReWorldBench" arxiv |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | find | turn34view0 [find: diagnosis] |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | find | turn34view1 [find: acceptance] |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | find | turn31view3 [find: Agent] |
| [06](retrieval/06.json) | 2026-12-03T12:07:53+00:00 | find | turn33view2 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | search_query | "Simulate, Render, Measure" arxiv |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | search_query | "EvoMA" "Evolving Entity" arxiv |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | search_query | "VideoBanana" arxiv |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | search_query | "Code-as-Agent" "github" |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | open | https://itsmustafamr.github.io/research/ |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | find | turn34view1 [find: 3.4] |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | find | turn34view0 [find: Evaluation.] |
| [07](retrieval/07.json) | 2026-12-03T12:08:02+00:00 | find | turn31view3 [find: Code-as] |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | search_query | "Simulate, Render, Measure" paper physics |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | search_query | "3 Dec 2026" "agent" "visual" |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | search_query | site:openreview.net "VISTA-CAD" |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | open | https://arxiv.org/abs/2612.00098 |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | open | https://arxiv.org/html/2612.00098v1 |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | open | https://arxiv.org/abs/2611.38151 |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | open | https://arxiv.org/html/2611.38151v1 |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | find | turn34view1 [find: Residual localization] |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | find | turn33view0 [find: Authors] |
| [08](retrieval/08.json) | 2026-12-03T12:08:13+00:00 | find | turn33view1 [find: Authors] |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | search_query | site:arxiv.org "3 Dec 2026" ("CAD" OR "scene" OR "animation") agent |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | search_query | site:arxiv.org "2026" "Simulate, Render, Measure" |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | search_query | "2026-12-03" "graphics" agent paper |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | open | https://yfbacc.github.io/EvoMA/ |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | find | turn37view0 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | find | turn37view2 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | find | turn37view1 [find: OBSERVE] |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | find | turn37view3 [find: rejection] |
| [09](retrieval/09.json) | 2026-12-03T12:10:12+00:00 | find | turn34view1 [find: Overlay] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | search_query | "2026-12-03" ("agentic" OR "LLM") ("articulated" OR "rigging" OR "simulation") |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | search_query | site:openreview.net "2026" ("graphics" OR "CAD") agent |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | search_query | "Simulate, Render, Measure" video agent |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | search_query | "2026-12-03" ("SVG" OR "image editing") agent |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | open | https://steller-chen.github.io/VideoRSI/ |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn37view1 [find: Verify: Consistency] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn37view1 [find: reinforcement] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn37view3 [find: Stage II] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn37view3 [find: director] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn37view1 [find: ADD] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn37view0 [find: Authors] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn37view2 [find: Authors] |
| [10](retrieval/10.json) | 2026-12-03T12:10:22+00:00 | find | turn33view2 [find: Authors] |

## Query-family coverage

- 2d: partial; journals 01, 03, 04, 05, 07, 10
- object: partial; journals 01, 05, 10
- cad: partial; journals 01, 03, 04, 08, 09, 10
- scene: partial; journals 01, 04, 06, 09
- articulation: partial; journals 02, 10
- animation: partial; journals 02, 05, 06, 07, 08, 09
- simulation: partial; journals 02, 05, 07, 08, 09, 10
- benchmark: partial; journals 03, 06
- harness: partial; journals 02, 03, 04, 06, 07, 08, 09, 10

## Pending queue

- NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- Agent-Guided Immersive World Generation with Alpha-Textured Proxies: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- DramaAgent: Agentic Storytelling Video Generation: Historical classifications and timestamps are unverified leads, not fresh primary evidence. All 18 cells remain Unclear.
- EvoDesign first-submission date anomaly: The primary page reports February 20 first submission under an identifier beginning 2604. Revised method was read, but the first date remains unresolved.
- TRIP event-driven robot harness: Listing passage describes agent-written interrupt programs; candidate paper identity/scope/date not opened within cap.
- QuantiPhy reconstruction-based physical reasoning lead: Selected listing passage describes reconstruction-grounded physical quantities; identity/scope not fully inspected.
- RFW-A: Agentic Procedural Generation of 400K Articulated Assets over 500 Categories: Older search lead outside seven-day catch-up; no new event verified.
- AnyMachine: Secondary lead to machine modeling/rigging workflow; research identity/date unresolved.
- ShaderAgent: Self-Evolving Agentic Procedural Material Generation: Official repository supports a plausible graphics-authoring system, but no publisher date or paper text was verified; retain as unresolved signal.
- RUIBench: What Makes a Good Robot-Use Interface?: Robot interface lead; transferable graphics scope unverified.
- AutoPILOT: A Visual Agent Harness for Real-Time Gameplay: Gameplay harness lead; graphics-authoring relevance unverified.
- GameDojo: Benchmarking Real-Time Interactive Agents in Video Games: Game agent benchmark lead; scope and dates unverified.
- ReWeave: Emergent Physical Task Topologies for Embodied Harness Optimization and Cross-Task Meta-Distillation: HF listing only; primary scope and dates unverified.
- Where is the Interface for the AI Harness?: HC listing lead; transferable graphics scope and canonical history not checked.
- SlidesWeaver first-submission date anomaly: Primary history reports September 8 v1 under a November identifier. Retained v2 revision separately; first event needs versioned metadata confirmation.
- Blueprint procedural house workflow: Secondary repository signal only; no verified research or artifact event.
- OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback: Research preview confirmed; canonical paper and release event not established.
- USDCraft-10K package 1.1.0 release signal: Search excerpt reports November 28 package changes; primary release history and relation to known paper event remain unchecked.
- diagram-design repository signal: Secondary directory result only; research identity and release date unverified.
- Human–Agent Collaboration in CAD-to-Revit Reconstruction: An MCP-Based Framework and Case Study: Primary version-notes search signal; manuscript and publication event not read.
- VisKnacks: Agentic ParaView Visualization on HPC: Venue search result only; presentation date is not a verified publication date.
- Agentic Graphics (SIGGRAPH Asia course): Secondary Nov 30 publication claim; primary ACM page blocked, so event and scope remain unverified.
- SimScale paper-plane engineering study: Official Dec 1 blog describes engineering workflow; research paper identity/event unestablished.
- ShaderAgent publisher date check: Fresh publisher open blocked Dec 3; paper and publication history remain unverified.
- ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation: Primary search lead; canonical history and method not opened within cap.
- ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes: Primary search lead; benchmark and authoring-loop scope need reading.
- VideoBanana: Agentic Multi-Turn Conversational Video Editing: Search discovery only; needs primary history and method.
- Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics: HF main-page lead; canonical identifier, history and method remain unresolved.
- PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization: Secondary discovery title only; no publication date accepted.
- GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation: Secondary discovery only; canonical primary source and event history needed.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
