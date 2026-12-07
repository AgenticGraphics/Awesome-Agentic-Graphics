# Agentic Graphics daily report
Date: 2026-12-07 | Timezone: America/Chicago | As of: 2026-12-07T14:03:11-06:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- One bounded live pass reached 10 search batches and 24 primary-open attempts in 76 seconds; no artificial wait. Selective excerpts limit recall.
- December 7 covers 00:00:00–14:03:11 America/Chicago only. Primary UTC histories, converted to Chicago, govern events; feed and announcement dates do not.
- All seven arXiv category surfaces reached, but not exhaustively read. Dated HF and ACM access failed; OpenReview returned a loading shell.
- Five retained candidates contain new seven-day catch-up events; 3DCodeEdit also has an already-reported v1 identified in website history. No older backlog was freshly resolved.
- Frozen snapshot retained; Tools remains provisional and memory wording caveat remains. Prior exclusions and unchecked leads carry historical provenance only.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (5)

### [COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design](https://arxiv.org/abs/2612.05143)
core | High | new_relative_to_snapshot
Application: 2D Graphics, Static / CAD; operations: Editing
A collaborative 2D CAD agent applies multimodal edits while retaining geometric constraints.
Scope: A collaborative 2D CAD agent applies multimodal edits while retaining geometric constraints.
Limits: Selected method reading; solver constraints do not establish a separate automatic visual critic.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Edits 2D CAD designs. ([source](https://arxiv.org/abs/2612.05143), Abstract) |
| input_form | Language, Image | Text and freehand sketches specify edits. ([source](https://arxiv.org/abs/2612.05143), Abstract) |
| output | Structured Specification, Graphics Artifact | Maintains a design tree and its rendered geometry. ([source](https://arxiv.org/html/2612.05143v1), Section 3.1–3.2) |
| model_type | VLM | VLM grounds multimodal instructions. ([source](https://arxiv.org/html/2612.05143v1), Section 3.2) |
| model_training | Off-the-Shelf | Explicitly uses an off-the-shelf VLM. ([source](https://arxiv.org/html/2612.05143v1), Section 3, line 146) |
| planning | Unclear |  |
| workflow | Sequential | Patch application precedes constraint optimization. ([source](https://arxiv.org/html/2612.05143v1), Section 3.1) |
| update_strategy | Local Patch | Tree and constraint patches edit existing state. ([source](https://arxiv.org/html/2612.05143v1), Section 3.1) |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Visual, Structural Scene State | Current tree, constraints and sketch-overlaid render enter each round. ([source](https://arxiv.org/html/2612.05143v1), Section 3.2) |
| memory_time | Short-Term Memory | Design and constraints persist across editing rounds. ([source](https://arxiv.org/html/2612.05143v1), Section 3, line 146) |
| memory_reach | Unclear |  |
| action_type | Structured Specification | VLM emits tree and constraint patches. ([source](https://arxiv.org/html/2612.05143v1), Section 3.2) |
| graphics_software | Unclear |  |
| tools | Solver Validator | Optimization enforces the updated constraint set. ([source](https://arxiv.org/html/2612.05143v1), Section 3.1) |
| resources | Unclear |  |
| representation | Code, Layouts | CAD DSL encodes planar design structure. ([source](https://arxiv.org/html/2612.05143v1), Section 3.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T07:23:19+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 07:23:19 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T01:23:19-06:00", "primary_url": "https://arxiv.org/abs/2612.05143", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [3DCodeEdit: Benchmarking Instruction-Guided 3D Program Editing](https://arxiv.org/abs/2610.38231)
core | High | new_relative_to_snapshot
Application: Static / Object, Datasets and Benchmarks; operations: Editing
A 3D program-editing benchmark evaluates iterative editor–reviewer feedback.
Scope: A 3D program-editing benchmark evaluates iterative editor–reviewer feedback.
Limits: Taxonomy describes tested feedback conditions, not every baseline. Website records v1; v2 is separately deduplicated.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Edits code-built Blender objects. ([source](https://arxiv.org/abs/2610.38231), Abstract) |
| input_form | Language | Instructions specify requested edits. ([source](https://arxiv.org/abs/2610.38231), Abstract) |
| output | Program | Editing changes Blender programs. ([source](https://arxiv.org/abs/2610.38231), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Sequential | Reviewer feedback precedes successive editing rounds. ([source](https://arxiv.org/html/2610.38231v2), Section 4.4) |
| update_strategy | Unclear |  |
| verifier | Self, Critic | Self-review and independent-review conditions are tested. ([source](https://arxiv.org/html/2610.38231v2), Section 4.4, Table 5) |
| feedback_assessment | Binary, Diagnosis | Reviewer gives pass/fail items and discrepancy descriptions. ([source](https://arxiv.org/html/2610.38231v2), Section 4.4) |
| feedback_observation | Visual | Rendered edits feed the reviewer. ([source](https://arxiv.org/html/2610.38231v2), Section 4.4) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Models edit executable Blender code. ([source](https://arxiv.org/abs/2610.38231), Abstract) |
| graphics_software | General-Purpose | Benchmark uses native Blender programs. ([source](https://arxiv.org/abs/2610.38231), Abstract) |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Programs construct objects assessed through renders. ([source](https://arxiv.org/abs/2610.38231), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-10-28T03:29:59+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 28 Oct 2026 03:29:59 UTC", "raw_source_timezone": "UTC", "local_value": "2026-10-27T22:29:59-05:00", "primary_url": "https://arxiv.org/abs/2610.38231", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "already_seen"}, {"type": "revision", "value": "2026-12-03T22:25:43+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 22:25:43 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T16:25:43-06:00", "primary_url": "https://arxiv.org/abs/2610.38231", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [CodeV: Taming Video Generation via Agentic Coding](https://arxiv.org/abs/2612.07890)
core | High | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation
An agent hierarchy builds and repairs executable temporal proxies for video synthesis.
Scope: An agent hierarchy builds and repairs executable temporal proxies for video synthesis.
Limits: Renderer training is distinct from decision-agent adaptation. Decision-model training and memory remain Unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Builds shot-level motion and camera schedules. ([source](https://arxiv.org/html/2612.07890v1), Section 3.2.1) |
| input_form | Language, Image | Text plus optional reference images. ([source](https://arxiv.org/html/2612.07890v1), Section 3.1) |
| output | Program, Rendered Media | Executable proxies condition final videos. ([source](https://arxiv.org/html/2612.07890v1), Section 3.1) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | PO-2 | Fixed roles generate shot-by-shot storyboards. ([source](https://arxiv.org/html/2612.07890v1), Section 3.2.1) |
| workflow | Graph-Structured | Diagnosed errors route to corresponding agents. ([source](https://arxiv.org/html/2612.07890v1), Section 3.2.2) |
| update_strategy | Replanning, Local Patch | Refinement revises plans, motion guidance or code. ([source](https://arxiv.org/html/2612.07890v1), Section 3.2.2) |
| verifier | Critic | Dedicated Verifier inspects executed proxies. ([source](https://arxiv.org/html/2612.07890v1), Section 3.2.2) |
| feedback_assessment | Diagnosis | Constraint violations receive cause-specific feedback. ([source](https://arxiv.org/html/2612.07890v1), Section 3.2.2) |
| feedback_observation | Visual, Structural Scene State | Previews and execution metadata support checking. ([source](https://arxiv.org/html/2612.07890v1), Section 3.2.2) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Proxy programs execute through Three.js. ([source](https://arxiv.org/html/2612.07890v1), Section 3.1) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Scene programs produce clay proxy frames. ([source](https://arxiv.org/html/2612.07890v1), Section 3.1 and 3.3.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-04T17:58:05+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Fri, 4 Dec 2026 17:58:05 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-04T11:58:05-06:00", "primary_url": "https://arxiv.org/abs/2612.07890", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822)
core | High | new_relative_to_snapshot
Application: Dynamic / Physical simulation and effects, Datasets and Benchmarks; operations: Generation, Reconstruction
A typed effect-tree interface enables native VFX authoring and comparisons of models and coding agents.
Scope: A typed effect-tree interface enables native VFX authoring and comparisons of models and coding agents.
Limits: Former title: Inverse VFX. Render-in-the-loop training data and final checklist evaluation do not establish inference-loop verification; those fields remain Unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Effect trees encode timed motion and spawning. ([source](https://arxiv.org/html/2612.03822v2), Section 3.2) |
| input_form | Language, Video | Text with optional sampled reference-video frames. ([source](https://arxiv.org/abs/2612.03822), Abstract) |
| output | Program, Graphics Artifact | Trees compile to native engine effects. ([source](https://arxiv.org/abs/2612.03822), Abstract) |
| model_type | LLM | An LLM learns tree prediction. ([source](https://arxiv.org/abs/2612.03822), Abstract) |
| model_training | Supervised Fine-Tuning | Tree targets supervise fine-tuning. ([source](https://arxiv.org/abs/2612.03822), Abstract) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Structured Specification | Authors emit typed effect trees. ([source](https://arxiv.org/html/2612.03822v2), Section 3.2) |
| graphics_software | Agent-Adapted | Deterministic executors translate trees into engine effects. ([source](https://arxiv.org/abs/2612.03822), Abstract) |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Dynamic State, Pixels | Trees encode timing/motion and yield rendered effects. ([source](https://arxiv.org/html/2612.03822v2), Section 3.2) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-02T13:30:20+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 13:30:20 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T07:30:20-06:00", "primary_url": "https://arxiv.org/abs/2612.03822", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}, {"type": "revision", "value": "2026-12-03T10:03:29+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 10:03:29 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T04:03:29-06:00", "primary_url": "https://arxiv.org/abs/2612.03822", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Code-As-Policy Towards Agentic Generative Intelligence](https://arxiv.org/abs/2612.06940)
core | High | new_relative_to_snapshot
Application: 2D Graphics, Cross-category; operations: Generation, Editing
A training-free visual-generation harness verifies programmatic drafts before image synthesis.
Scope: A training-free visual-generation harness verifies programmatic drafts before image synthesis.
Limits: Classification concerns the inference harness; the separate video-training extension is not decision-agent fine-tuning. Selected method passages only.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Programmatic drafts include charts and planar layouts. ([source](https://arxiv.org/html/2612.06940v1), Appendix A.1) |
| input_form | Language, Image | Prompt and initial image define edits. ([source](https://arxiv.org/html/2612.06940v1), Section 2.2) |
| output | Program, Rendered Media | Draft programs guide generated images. ([source](https://arxiv.org/abs/2612.06940), Abstract) |
| model_type | VLM | A vision-language critic checks rendered drafts. ([source](https://arxiv.org/html/2612.06940v1), Section 2.3) |
| model_training | Off-the-Shelf | The inference framework is explicitly training-free. ([source](https://arxiv.org/abs/2612.06940), Abstract) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Critic | Visual critic validates spatial constraints. ([source](https://arxiv.org/html/2612.06940v1), Section 2.3) |
| feedback_assessment | Diagnosis | Critic findings guide repair or textual fallback. ([source](https://arxiv.org/html/2612.06940v1), Section 2.3) |
| feedback_observation | Visual | Rendered drafts are checked before synthesis. ([source](https://arxiv.org/html/2612.06940v1), Section 2.3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Python and Three.js implement drafts. ([source](https://arxiv.org/html/2612.06940v1), Appendix A.1) |
| graphics_software | General-Purpose | Drafts use native Python libraries and Three.js. ([source](https://arxiv.org/html/2612.06940v1), Section 3.1 implementation details) |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Layouts, Pixels | Draft code renders spatial layouts to images. ([source](https://arxiv.org/html/2612.06940v1), Appendix A.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-04T06:26:20+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Fri, 4 Dec 2026 06:26:20 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-04T00:26:20-06:00", "primary_url": "https://arxiv.org/abs/2612.06940", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/11.json", "prior_event_status": "not_seen_in_supplied_history"}]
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

## excluded (1)

### [ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction](https://arxiv.org/abs/2612.07983)
excluded | High | new_relative_to_snapshot
Application: Static / Scene; operations: Reconstruction
E2_NON_AGENTIC: frozen geometry and object priors exchange constraints in a fixed reciprocal pass; no agentic controller or agent-facing interface is established.
Scope: E2_NON_AGENTIC: frozen geometry and object priors exchange constraints in a fixed reciprocal pass; no agentic controller or agent-facing interface is established.
Limits: Exclusion based on abstract and Section 3.2; numerical optimization alone is not agentic feedback.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs complete scene objects. ([source](https://arxiv.org/abs/2612.07983), Abstract) |
| input_form | Image | Uses one image. ([source](https://arxiv.org/abs/2612.07983), Abstract) |
| output | Graphics Artifact | Produces reconstructed scene geometry. ([source](https://arxiv.org/abs/2612.07983), Abstract) |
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
| representation | Geometry | Object meshes exchange depth constraints. ([source](https://arxiv.org/html/2612.07983v1), Section 3.2) |

next_action: "Retain exclusion with abstract evidence."

Events: [{"type": "first_submission", "value": "2026-12-04T18:59:52+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Fri, 4 Dec 2026 18:59:52 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-04T12:59:52-06:00", "primary_url": "https://arxiv.org/abs/2612.07983", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | [COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design](https://arxiv.org/abs/2612.05143) [late_discovery]; [Code-As-Policy Towards Agentic Generative Intelligence](https://arxiv.org/abs/2612.06940) [late_discovery] |
| Static / Object | [3DCodeEdit: Benchmarking Instruction-Guided 3D Program Editing](https://arxiv.org/abs/2610.38231) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | [COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design](https://arxiv.org/abs/2612.05143) [late_discovery] |
| Static / Scene | None verified in this run |
| Dynamic / Articulated assets | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [CodeV: Taming Video Generation via Agentic Coding](https://arxiv.org/abs/2612.07890) [late_discovery] |
| Dynamic / Physical simulation and effects | [3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822) [late_discovery] |
| Datasets and Benchmarks | [3DCodeEdit: Benchmarking Instruction-Guided 3D Program Editing](https://arxiv.org/abs/2610.38231) [late_discovery]; [3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822) [late_discovery] |
| Cross-category | [Code-As-Policy Towards Agentic Generative Intelligence](https://arxiv.org/abs/2612.06940) [late_discovery]; [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is bounded by selective reading, indexing and access limitations. Five retained papers have new seven-day catch-up events, including a revision to previously reported 3DCodeEdit; one candidate was excluded.

Window: 2026-12-07T00:00:00-06:00 through 2026-12-07T14:03:11-06:00. Retrieval: 10 batches, 30 queries, 24 attempted opens, 76 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design | new_to_us_catch_up | first_submission 2026-12-03T01:23:19-06:00 (not_seen_in_supplied_history) |
| 3DCodeEdit: Benchmarking Instruction-Guided 3D Program Editing | new_to_us_catch_up | first_submission 2026-10-27T22:29:59-05:00 (already_seen); revision 2026-12-03T16:25:43-06:00 (not_seen_in_supplied_history) |
| CodeV: Taming Video Generation via Agentic Coding | new_to_us_catch_up | first_submission 2026-12-04T11:58:05-06:00 (not_seen_in_supplied_history) |
| 3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video | new_to_us_catch_up | first_submission 2026-12-02T07:30:20-06:00 (not_seen_in_supplied_history); revision 2026-12-03T04:03:29-06:00 (not_seen_in_supplied_history) |
| Code-As-Policy Towards Agentic Generative Intelligence | new_to_us_catch_up | first_submission 2026-12-04T00:26:20-06:00 (not_seen_in_supplied_history) |
| ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction | excluded | first_submission 2026-12-04T12:59:52-06:00 (not_seen_in_supplied_history) |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | All seven category pages reached (GR/AI/HC/RO/MM/eess.IV new; CV recent); returned excerpts only. Six paper histories and selected methods inspected. Announcement dates are not submission dates. |
| hugging_face | partial | Dated Dec 7 URL blocked; root reached and displays Dec 7. Curation dates are discovery signals only. |
| openreview | partial | ICLR 2027 page returned loading shell; searches returned older papers and venue listings, without verified target-day events. |
| official_venues | partial | ACM ShaderAgent DOI blocked; ACM/CVF searches reached indexed results, not comprehensive proceedings. |
| project_author_lab | partial | Official GameFactory repository reached; other project searches were selective. Repository activity not promoted to publication. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-07T20:03:54+00:00 | search_query | agent graphics SVG CAD Blender "December 7" "2026" |
| [01](retrieval/01.json) | 2026-12-07T20:03:54+00:00 | search_query | agent scientific figure diagram SVG poster slide generation recent December 2026 |
| [01](retrieval/01.json) | 2026-12-07T20:03:54+00:00 | search_query | agent 3D procedural modeling scene generation December 2026 |
| [01](retrieval/01.json) | 2026-12-07T20:03:54+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-07T20:03:54+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [02](retrieval/02.json) | 2026-12-07T20:04:01+00:00 | search_query | agent CAD generation reconstruction constraint solver December 2026 COMICA |
| [02](retrieval/02.json) | 2026-12-07T20:04:01+00:00 | search_query | agent articulated asset rig joint generation December 2026 |
| [02](retrieval/02.json) | 2026-12-07T20:04:01+00:00 | search_query | agent animation cutscene temporal scene December 7 2026 |
| [02](retrieval/02.json) | 2026-12-07T20:04:01+00:00 | open | https://huggingface.co/papers/date/2026-12-07 |
| [02](retrieval/02.json) | 2026-12-07T20:04:01+00:00 | open | https://openreview.net/group?id=ICLR.cc/2027/Conference |
| [02](retrieval/02.json) | 2026-12-07T20:04:01+00:00 | find | turn0view0 [find: Title:] |
| [02](retrieval/02.json) | 2026-12-07T20:04:01+00:00 | find | turn0view1 [find: agent] |
| [03](retrieval/03.json) | 2026-12-07T20:04:07+00:00 | search_query | agent physical simulation particle effects deformable world December 2026 |
| [03](retrieval/03.json) | 2026-12-07T20:04:07+00:00 | search_query | graphics agent benchmark world auditing verification December 7 2026 |
| [03](retrieval/03.json) | 2026-12-07T20:04:07+00:00 | search_query | graphics agent memory replanning tool interface feedback program synthesis recent |
| [03](retrieval/03.json) | 2026-12-07T20:04:07+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [03](retrieval/03.json) | 2026-12-07T20:04:07+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-07T20:04:07+00:00 | open | https://dl.acm.org/doi/10.1145/3829340.3842164 |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | search_query | site:arxiv.org "agent" "graphics" "7 Dec 2026" |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | search_query | site:openreview.net "agent" "CAD" 2026 |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | search_query | site:dl.acm.org "agent" "graphics" "December" "2026" |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | open | https://arxiv.org/abs/2612.05143 |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | open | https://arxiv.org/abs/2610.38231 |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | open | https://huggingface.co/papers |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | find | turn2view0 [find: CAD] |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | find | turn2view0 [find: graphics] |
| [04](retrieval/04.json) | 2026-12-07T20:04:15+00:00 | find | turn2view1 [find: agent] |
| [05](retrieval/05.json) | 2026-12-07T20:04:24+00:00 | search_query | "CodeV: Taming Video Generation via Agentic Coding" |
| [05](retrieval/05.json) | 2026-12-07T20:04:24+00:00 | search_query | "Inverse VFX: Recovering Executable Effect Trees" |
| [05](retrieval/05.json) | 2026-12-07T20:04:24+00:00 | search_query | "Toward Social World Models" arxiv |
| [05](retrieval/05.json) | 2026-12-07T20:04:24+00:00 | open | https://arxiv.org/html/2612.05143v1 |
| [05](retrieval/05.json) | 2026-12-07T20:04:24+00:00 | open | https://arxiv.org/html/2610.38231v2 |
| [05](retrieval/05.json) | 2026-12-07T20:04:24+00:00 | find | turn3view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-07T20:04:24+00:00 | find | turn3view1 [find: [v2]] |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | search_query | site:arxiv.org agent SVG poster slide "7 Dec 2026" |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | search_query | site:arxiv.org agent Blender CAD "Dec 2026" |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | search_query | site:openreview.net graphics agent 2027 |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | open | https://arxiv.org/abs/2612.07890 |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | open | https://arxiv.org/abs/2612.03822 |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | find | turn4view0 [find: 3.2] |
| [06](retrieval/06.json) | 2026-12-07T20:04:30+00:00 | find | turn4view1 [find: reviewer] |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | search_query | agent graphics "December 7, 2026" paper research |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | search_query | "ManimAgent" "December" 2026 |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | search_query | "SceneSmith" "December" 2026 agent |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | open | https://arxiv.org/html/2612.07890v1 |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | open | https://arxiv.org/html/2612.03822v2 |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | find | turn5view0 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | find | turn5view1 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-07T20:04:38+00:00 | find | turn5view2 [find: Title:] |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | search_query | site:github.io "CodeV" video |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | search_query | site:arxiv.org "agent" "7 Dec" "2026" animation simulation |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | search_query | site:openaccess.thecvf.com 2026 agent graphics benchmark |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | open | https://arxiv.org/abs/2612.07983 |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | find | turn6view0 [find: 3.1] |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | find | turn6view0 [find: Verifier] |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | find | turn6view1 [find: fine-tun] |
| [08](retrieval/08.json) | 2026-12-07T20:04:45+00:00 | find | turn6view2 [find: scene] |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | search_query | agent CAD scene simulation "2026-12-07" arxiv |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | search_query | agent articulated rig animation "December" "2026" research |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | search_query | "CodeV" "github.com" video generation |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | open | https://arxiv.org/html/2612.07983v1 |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | open | https://github.com/OpenDCAI/GameFactory-3A |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | find | turn7view1 [find: Abstract] |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | find | turn7view1 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | find | turn6view1 [find: effect tree] |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | find | turn6view0 [find: Choreographer] |
| [09](retrieval/09.json) | 2026-12-07T20:04:53+00:00 | find | turn7view0 [find: Title:] |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | search_query | "Code-As-Policy Towards Agentic Generative Intelligence" |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | search_query | site:arxiv.org "graphics" "7 Dec 2026" revision |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | search_query | site:dl.acm.org "agentic" "December 7" "2026" |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | open | https://arxiv.org/abs/2612.06940 |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | open | https://arxiv.org/html/2612.06940v1 |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | find | turn6view0 [find: Parser] |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | find | turn6view1 [find: LoRA] |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | find | turn8view0 [find: reciprocal] |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | find | turn8view1 [find: VFX] |
| [10](retrieval/10.json) | 2026-12-07T20:05:00+00:00 | find | turn4view0 [find: invalid] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn9view0 [find: Submission history] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn9view1 [find: Sandbox] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn9view1 [find: 2.2] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn6view0 [find: Global Spatiotemporal Planning.] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn6view1 [find: 3.4] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn7view1 [find: We propose] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn5view0 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn5view1 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn9view0 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-07T20:05:08+00:00 | find | turn7view1 [find: Authors:] |

## Query-family coverage

- 2d: partial; journals 01, 06, 07, 10, 11
- object: partial; journals 01, 06
- cad: partial; journals 02, 04, 05, 06, 09, 10
- scene: partial; journals 01, 07, 08, 09, 10, 11
- articulation: partial; journals 02, 09
- animation: partial; journals 02, 05, 07, 08, 09, 11
- simulation: partial; journals 03, 05, 08, 09, 11
- benchmark: partial; journals 03, 04, 08
- harness: partial; journals 03, 04, 06, 10, 11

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
- ShaderAgent publisher date check: Fresh publisher attempt blocked on Dec 7; publication date remains unresolved.
- Mundo: customizable executable scene world model: Secondary discovery; identity, primary source and event unverified.
- pixelcore agent graphics skill: Secondary toolkit signal; release identity/time and research scope unchecked.
- forma graphics toolkit: Secondary repository signal; activity is not a paper event.
- Toward Social World Models: Emergent Stories and Playable Cinematic Worlds: Search/HF lead; fresh canonical history and method were not read. Check historical identity before screening.
- GeoMeshy procedural modeling toolkit: Secondary toolkit lead only; official research identity and release event unverified.
- PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation: Secondary listing lead; identifier, primary history and method unresolved.
- DAR-Dub: A Multi-Agent Director-Actor-Reviewer Framework for Scenario-level Emotionally Consistent Movie Dubbing: MM title lead only; scope may be audio rather than graphics. Primary method/date not checked.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.

## Final artifact review

All six deliverables are populated. Six candidates were freshly screened: five retained papers with six new catch-up events, plus one exclusion. One previously reported 3DCodeEdit v1 event was reverified separately; its Chicago date is October 27, despite the historical website report being filed under October 28. The new v2 event is December 3. No new older-backlog resolution was counted. Prior exclusion records are preserved without fresh-check claims.
