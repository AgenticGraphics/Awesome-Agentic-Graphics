# Agentic Graphics daily report
Date: 2026-12-02 | Timezone: America/Chicago | As of: 2026-12-03T12:04:20.273451+00:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Full historical Dec 2 Chicago day; actual execution clock recorded separately.
- 10 search batches and 24 attempted opens reached caps before approximate six-minute allowance; elapsed time reported without padding.
- DOMINO v2 is a same-day revision; v1 is not counted as a new Dec 2 paper. Agent2Figure and Freehand are separate catch-up.
- Eidetic Code World Model resolves an older Nov 21 backlog lead, outside seven-day catch-up. CohereWorld and GaussianDiT exclusions preserved.
- Selective excerpts, unavailable OpenReview and thin project responses limit coverage; current category listings are not historical archives.
- Frozen taxonomy snapshot, provisional Tools, memory caveat and no-recall-guarantee retained.

## already_reported (0)

## same_day_new (0)

## same_day_updates (1)

### [DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing](https://arxiv.org/abs/2611.39488)
core | High | new_relative_to_snapshot
Application: 2D Graphics, Datasets and Benchmarks; operations: Editing
A scene-graph planner predicts physical consequences; a separate critic refines the proposed edit before a frozen image editor executes it.
Scope: A scene-graph planner predicts physical consequences; a separate critic refines the proposed edit before a frozen image editor executes it.
Limits: Plan review precedes rendering; do not describe it as output-image critique. v2 technical changes were not diffed.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Image, Language | Instruction and current image guide target-graph review. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| output | Rendered Media | Frozen editor outputs the next edited image. ([source](https://arxiv.org/abs/2611.39488), Abstract) |
| model_type | VLM | Sentinel is a separate call to the same VLM. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| model_training | Off-the-Shelf | Agent VLM and image editor are frozen. ([source](https://arxiv.org/html/2611.39488v2), Appendix D.3; Abstract) |
| planning | PO-2 | Fixed stages contain generated causal plans. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| workflow | Sequential | Planning and review precede editing. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| update_strategy | Replanning | Forecaster revises the plan from Sentinel feedback. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| verifier | Critic | Sentinel judges target graphs before rendering. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| feedback_assessment | Diagnosis | Reviews physical and preservation conflicts. ([source](https://arxiv.org/html/2611.39488v2), Appendix D.3) |
| feedback_observation | Visual | Reviewer sees current image alongside proposed state. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Structured Specification | Graph differences become regional editing conditions. ([source](https://arxiv.org/html/2611.39488v2), Section 2.2) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Layouts, Pixels | Spatial regions guide raster editing. ([source](https://arxiv.org/html/2611.39488v2), Section 2.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-29T09:28:28+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sun, 29 Nov 2026 09:28:28 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-29T03:28:28-06:00", "primary_url": "https://arxiv.org/abs/2611.39488", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}, {"type": "revision", "value": "2026-12-02T15:21:35+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 15:21:35 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T09:21:35-06:00", "primary_url": "https://arxiv.org/abs/2611.39488", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## late_discovery (3)

### [Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors](https://arxiv.org/abs/2612.02439)
core | High | new_relative_to_snapshot
Application: 2D Graphics; operations: Generation, Editing
Evidence-grounded FigureSpec is compiled into editable vectors, checked by geometric and visual reviewers, then patched and recompiled.
Scope: Evidence-grounded FigureSpec is compiled into editable vectors, checked by geometric and visual reviewers, then patched and recompiled.
Limits: Selected method reading; fresh visual-review sessions do not establish cross-run memory or training.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Creates scientific method figures. ([source](https://arxiv.org/html/2612.02439v1), Problem Definition) |
| input_form | Document, Language | Takes paper text, target caption, tables and assets. ([source](https://arxiv.org/html/2612.02439v1), Problem Definition) |
| output | Structured Specification, Graphics Artifact | FigureSpec compiles to editable SVG and PDF. ([source](https://arxiv.org/html/2612.02439v1), Problem Definition; FigureSpec) |
| model_type | Hybrid | Language planning and vision-language review have distinct roles. ([source](https://arxiv.org/html/2612.02439v1), Overall Framework; Dual-channel diagnostics) |
| model_training | Unclear |  |
| planning | PO-2 | Fixed compiler pipeline contains learned FigureSpec planning. ([source](https://arxiv.org/html/2612.02439v1), Overall Framework) |
| workflow | Graph-Structured | Infeasible layouts branch to diagnostics before repair. ([source](https://arxiv.org/html/2612.02439v1), Algorithm 1) |
| update_strategy | Local Patch, Candidate Selection | Patches FigureSpec and selects a valid best candidate at cap. ([source](https://arxiv.org/html/2612.02439v1), Patch generation and termination) |
| verifier | Programmatic, Critic | Geometry checker and separate visual reviewer diagnose candidates. ([source](https://arxiv.org/html/2612.02439v1), Dual-channel diagnostics) |
| feedback_assessment | Diagnosis, Binary, Score | Diagnostic repair terminates on pass or selects by review score. ([source](https://arxiv.org/html/2612.02439v1), Patch generation and termination) |
| feedback_observation | Visual | Reviewer examines rendered figure with original input. ([source](https://arxiv.org/html/2612.02439v1), Dual-channel diagnostics) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Structured Specification | Agent edits the declarative FigureSpec. ([source](https://arxiv.org/html/2612.02439v1), FigureSpec; Patch generation) |
| graphics_software | Unclear |  |
| tools | Static Validator, Graphics Operations | Checker audits geometry; compiler constructs SVG. ([source](https://arxiv.org/html/2612.02439v1), Overall Framework) |
| resources | Assets | Input includes reusable visual assets from the paper. ([source](https://arxiv.org/html/2612.02439v1), Problem Definition) |
| representation | Code, Layouts, Pixels | Declarative spec, solved vector layout and rendered review coexist. ([source](https://arxiv.org/html/2612.02439v1), Overall Framework) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-01T18:59:02+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 18:59:02 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-01T12:59:02-06:00", "primary_url": "https://arxiv.org/abs/2612.02439", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Eidetic Code World Model](https://arxiv.org/abs/2611.28878)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Static / Scene, Datasets and Benchmarks; operations: Generation
Paintress couples executable geometric proxies with Gaussian appearance memory to preserve revisited views; useful world-rendering substrate, with no verified agentic authoring loop.
Scope: Paintress couples executable geometric proxies with Gaussian appearance memory to preserve revisited views; useful world-rendering substrate, with no verified agentic authoring loop.
Limits: Older backlog resolution, outside Nov 25–Dec 1 catch-up. Appearance memory is not classified as agent memory.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Rendered Media | Generates observations conditioned on scene proxies. ([source](https://arxiv.org/abs/2611.28878), Abstract) |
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
| representation | Code, Geometry, Pixels | Executable proxy and Gaussian appearance representation support generated frames. ([source](https://arxiv.org/abs/2611.28878), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-21T15:51:16+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sat, 21 Nov 2026 15:51:16 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-21T09:51:16-06:00", "primary_url": "https://arxiv.org/abs/2611.28878", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Cross-category; operations: Other
A general agent harness exposes one shell tool and lets the model organize work and context; transferable harness evidence without a graphics-specific evaluation.
Scope: A general agent harness exposes one shell tool and lets the model organize work and context; transferable harness evidence without a graphics-specific evaluation.
Limits: General harness context only. Benchmark graders are not in-loop graphics verifiers.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Unclear |  |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | PO-3 | Prompt leaves task organization to the model. ([source](https://arxiv.org/html/2612.02442v1), Section 3, Descriptive prompt) |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call, Code/Script | Single bash function executes model-authored commands and scripts. ([source](https://arxiv.org/html/2612.02442v1), Section 3, Single bash primitive) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-01T18:59:11+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 18:59:11 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-01T12:59:11-06:00", "primary_url": "https://arxiv.org/abs/2612.02442", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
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

## excluded (2)

### [CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models](https://arxiv.org/abs/2612.02452)
excluded | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene, Datasets and Benchmarks; operations: Generation
Interactive video model post-training uses consistency rewards, explicitly without reward evaluation or optimization at inference; no authoring agent loop established.
Scope: Interactive video model post-training uses consistency rewards, explicitly without reward evaluation or optimization at inference; no authoring agent loop established.
Limits: Abstract-screened exclusion; RL model training is not annotated as agent adaptation.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Unclear |  |
| output | Rendered Media | Produces interactive video sequences. ([source](https://arxiv.org/abs/2612.02452), Abstract) |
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
| representation | Pixels | Consistency is evaluated across generated views. ([source](https://arxiv.org/abs/2612.02452), Abstract) |

next_action: "Retain exclusion with abstract evidence."

Events: [{"type": "first_submission", "value": "2026-12-01T18:59:41+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 18:59:41 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-01T12:59:41-06:00", "primary_url": "https://arxiv.org/abs/2612.02452", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454)
excluded | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Generation
Scene generation uses a Gaussian VAE and flow transformer; no language/vision-agent tool-selection and repair loop is reported in the abstract.
Scope: Scene generation uses a Gaussian VAE and flow transformer; no language/vision-agent tool-selection and repair loop is reported in the abstract.
Limits: Abstract-screened exclusion; numerical generation is not agentic reasoning.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Generates indoor 3D Gaussian scenes. ([source](https://arxiv.org/abs/2612.02454), Abstract) |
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
| representation | Learned State | Uses structured scene latents and Gaussian primitives. ([source](https://arxiv.org/abs/2612.02454), Abstract) |

next_action: "Retain exclusion with abstract evidence."

Events: [{"type": "first_submission", "value": "2026-12-01T18:59:51+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 18:59:51 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-01T12:59:51-06:00", "primary_url": "https://arxiv.org/abs/2612.02454", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | [Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors](https://arxiv.org/abs/2612.02439) [late_discovery]; [DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing](https://arxiv.org/abs/2611.39488) [same_day_updates] |
| Static / Object | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [Eidetic Code World Model](https://arxiv.org/abs/2611.28878) [late_discovery] |
| Dynamic / Articulated assets | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | None verified in this run |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | [DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing](https://arxiv.org/abs/2611.39488) [same_day_updates]; [Eidetic Code World Model](https://arxiv.org/abs/2611.28878) [late_discovery] |
| Cross-category | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) [late_discovery]; [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

Verified one Dec 2 revision (DOMINO), no same-day new paper. Agent2Figure and Freehand are new-to-us seven-day catch-up; Eidetic Code World Model is an older backlog resolution.

Window: 2026-12-02T00:00:00-06:00 through 2026-12-03T00:00:00-06:00. Retrieval: 10 batches, 27 queries, 24 attempted opens, 94 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors | new_to_us_catch_up | first_submission 2026-12-01T12:59:02-06:00 |
| DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing | same_day_updates | first_submission 2026-11-29T03:28:28-06:00; revision 2026-12-02T09:21:35-06:00 |
| CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models | excluded | first_submission 2026-12-01T12:59:41-06:00 |
| GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion | excluded | first_submission 2026-12-01T12:59:51-06:00 |
| Eidetic Code World Model | older_backlog_resolution | first_submission 2026-11-21T09:51:16-06:00 |
| Freehand: The Bitter Lesson Comes to Agent Harnesses | new_to_us_catch_up | first_submission 2026-12-01T12:59:11-06:00 |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven categories reached; four recent canonical histories plus older backlog and general harness inspected. Listings are current execution-day snapshots. |
| hugging_face | partial | Dec 2 daily page reached; DOMINO lead independently checked on arXiv. |
| openreview | partial | Search endpoint blocked; indexed domain searches returned no verified same-day event. |
| official_venues | partial | SIGGRAPH technical-papers program reached; no publication time inferred. ShaderAgent DOI discovered but not opened within cap. |
| project_author_lab | partial | Agent2Figure author and Freehand repository reached. DOMINO project repeatedly returned only a link wrapper, not usable technical content. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-03T12:04:22+00:00 | search_query | agent graphics Blender CAD SVG "December 2" "2026" paper |
| [01](retrieval/01.json) | 2026-12-03T12:04:22+00:00 | search_query | site:arxiv.org "2 Dec 2026" agent scene generation |
| [01](retrieval/01.json) | 2026-12-03T12:04:22+00:00 | open | https://arxiv.org/list/cs.GR/recent |
| [01](retrieval/01.json) | 2026-12-03T12:04:22+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-03T12:04:22+00:00 | open | https://huggingface.co/papers/date/2026-12-02 |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | search_query | site:arxiv.org "2 Dec 2026" "agent" "CAD" |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | search_query | agent articulated rig motion physical simulation paper December 2026 |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | search_query | site:openreview.net graphics agent "December" "2026" |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | find | turn20view2 [find: Agent] |
| [02](retrieval/02.json) | 2026-12-03T12:04:31+00:00 | find | turn20view0 [find: 2 Dec] |
| [03](retrieval/03.json) | 2026-12-03T12:04:39+00:00 | search_query | "DOMINO" "Cause-and-Effect-Aware" arxiv |
| [03](retrieval/03.json) | 2026-12-03T12:04:39+00:00 | search_query | "Eidetic Code World Model" arxiv |
| [03](retrieval/03.json) | 2026-12-03T12:04:39+00:00 | search_query | agent graphics benchmark verifier memory replanning December 2 2026 |
| [03](retrieval/03.json) | 2026-12-03T12:04:39+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [03](retrieval/03.json) | 2026-12-03T12:04:39+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-03T12:04:39+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-03T12:04:39+00:00 | open | https://asia.siggraph.org/2026/program/technical-papers/ |
| [04](retrieval/04.json) | 2026-12-03T12:04:46+00:00 | search_query | site:arxiv.org "Wed, 2 Dec 2026" agent graphics |
| [04](retrieval/04.json) | 2026-12-03T12:04:46+00:00 | search_query | site:arxiv.org "2 Dec 2026" figure design scene |
| [04](retrieval/04.json) | 2026-12-03T12:04:46+00:00 | open | https://arxiv.org/abs/2612.02439 |
| [04](retrieval/04.json) | 2026-12-03T12:04:46+00:00 | open | https://arxiv.org/abs/2611.39488 |
| [04](retrieval/04.json) | 2026-12-03T12:04:46+00:00 | open | https://arxiv.org/abs/2612.02452 |
| [04](retrieval/04.json) | 2026-12-03T12:04:46+00:00 | open | https://arxiv.org/abs/2612.02454 |
| [05](retrieval/05.json) | 2026-12-03T12:04:55+00:00 | search_query | site:arxiv.org agent scientific figure SVG poster slides recent December 2026 |
| [05](retrieval/05.json) | 2026-12-03T12:04:55+00:00 | search_query | site:arxiv.org graphics agent after:2026-12-01 before:2026-12-03 |
| [05](retrieval/05.json) | 2026-12-03T12:04:55+00:00 | search_query | "Agent2Figure" project |
| [05](retrieval/05.json) | 2026-12-03T12:04:55+00:00 | open | https://arxiv.org/html/2612.02439v1 |
| [05](retrieval/05.json) | 2026-12-03T12:04:55+00:00 | open | https://arxiv.org/html/2611.39488v2 |
| [05](retrieval/05.json) | 2026-12-03T12:04:55+00:00 | open | https://arxiv.org/abs/2611.28878 |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | search_query | "2 Dec 2026" "agent" "Blender" |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | search_query | "December 2, 2026" "agent" "figure" |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | search_query | site:arxiv.org "2 Dec 2026" "graphics" |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | open | https://cmlab-korea.github.io/DOMINO |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | open | https://enderfga.cn/ |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | open | https://arxiv.org/html/2611.28878v1 |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | find | turn24view0 [find: review] |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | find | turn24view1 [find: Sentinel] |
| [06](retrieval/06.json) | 2026-12-03T12:05:03+00:00 | find | turn24view2 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-03T12:05:12+00:00 | search_query | "Freehand" "Bitter Lesson" graphics benchmark |
| [07](retrieval/07.json) | 2026-12-03T12:05:12+00:00 | search_query | site:huggingface.co/papers "Dec 2" graphics agent |
| [07](retrieval/07.json) | 2026-12-03T12:05:12+00:00 | open | https://arxiv.org/abs/2612.02442 |
| [07](retrieval/07.json) | 2026-12-03T12:05:12+00:00 | open | https://arxiv.org/html/2612.02442v1 |
| [07](retrieval/07.json) | 2026-12-03T12:05:12+00:00 | find | turn24view1 [find: 3.1] |
| [07](retrieval/07.json) | 2026-12-03T12:05:12+00:00 | find | turn25view2 [find: code] |
| [07](retrieval/07.json) | 2026-12-03T12:05:12+00:00 | find | turn24view0 [find: 3.1] |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | search_query | site:openreview.net "Agent2Figure" |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | search_query | site:dl.acm.org "agent" "December 2" "2026" |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | search_query | graphics agent procedural material new paper December 2026 |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | open | https://github.com/microsoft/FreeHand |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | open | https://cmlab-korea.github.io/DOMINO/ |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | find | turn26view0 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | find | turn26view1 [find: graphics] |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | find | turn25view2 [find: Abstract] |
| [08](retrieval/08.json) | 2026-12-03T12:05:37+00:00 | find | turn24view1 [find: Sentinel: plan review.] |
| [09](retrieval/09.json) | 2026-12-03T12:05:45+00:00 | search_query | site:arxiv.org "2 Dec 2026" "agent" "simulation" |
| [09](retrieval/09.json) | 2026-12-03T12:05:45+00:00 | search_query | site:arxiv.org "2 Dec 2026" "agent" "scene" |
| [09](retrieval/09.json) | 2026-12-03T12:05:45+00:00 | search_query | "ShaderAgent" ACM DOI |
| [09](retrieval/09.json) | 2026-12-03T12:05:45+00:00 | find | turn24view2 [find: Abstract] |
| [09](retrieval/09.json) | 2026-12-03T12:05:45+00:00 | find | turn26view1 [find: bash] |
| [09](retrieval/09.json) | 2026-12-03T12:05:45+00:00 | find | turn26view0 [find: Authors] |
| [09](retrieval/09.json) | 2026-12-03T12:05:45+00:00 | find | turn24view1 [find: Feedback and stopping.] |
| [10](retrieval/10.json) | 2026-12-03T12:05:54+00:00 | search_query | agent graphics visual feedback memory program synthesis latest 2026 |
| [10](retrieval/10.json) | 2026-12-03T12:05:54+00:00 | search_query | site:arxiv.org "Dec 2" "2026" "CAD" agent |
| [10](retrieval/10.json) | 2026-12-03T12:05:54+00:00 | search_query | site:arxiv.org "2 Dec 2026" "SVG" |
| [10](retrieval/10.json) | 2026-12-03T12:05:54+00:00 | find | turn26view1 [find: Agent-controlled context] |
| [10](retrieval/10.json) | 2026-12-03T12:05:54+00:00 | find | turn24view0 [find: Input] |
| [10](retrieval/10.json) | 2026-12-03T12:05:54+00:00 | find | turn25view2 [find: 3 Method] |
| [10](retrieval/10.json) | 2026-12-03T12:05:54+00:00 | find | turn24view1 [find: frozen VLM] |

## Query-family coverage

- 2d: partial; journals 01, 03, 04, 05, 06, 08, 10
- object: partial; journals 01, 06, 08, 09
- cad: partial; journals 01, 02, 10
- scene: partial; journals 01, 03, 04, 05, 06, 07, 09
- articulation: partial; journals 02
- animation: partial; journals 02
- simulation: partial; journals 02, 09
- benchmark: partial; journals 03, 04, 07, 08
- harness: partial; journals 03, 05, 06, 07, 08, 09, 10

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
- ShaderAgent publisher date check: Official repository search supplies DOI; publisher history and paper still need fresh reading.
- Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design: GR listing lead; primary history and agentic scope not opened within cap.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
