# Agentic Graphics daily report
Date: 2026-12-01 | Timezone: America/Chicago | As of: 2026-12-03T12:01:57.864351+00:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Historical window covers all Dec 1 Chicago; execution clock is recorded separately.
- Count caps reached: 10 search batches and 24 attempted primary opens; no artificial wait to fill approximate six-minute budget.
- Current category pages are Dec 3 snapshots; target-date searches and primary histories determine events.
- Seven-day catch-up covers Nov 24–30; older backlog remains separate. MeshAxiom resolves the previous pass lead.
- WorldSmith method evidence explicitly reused from Nov 30, with a fresh history recheck; secondary Dec 1 update label unconfirmed.
- Selective reading, indexing delays and blocked OpenReview access limit recall. Frozen taxonomy snapshot retained.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## late_discovery (4)

### [PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](https://arxiv.org/abs/2611.40526)
enabling_or_adjacent | High | new_relative_to_snapshot
Application: Static / CAD, Datasets and Benchmarks; operations: Generation, Editing, Auditing
Native SolidWorks benchmark combines requirement checking and process diagnosis with experiments on feedback-driven CAD revision.
Scope: Native SolidWorks benchmark combines requirement checking and process diagnosis with experiments on feedback-driven CAD revision.
Limits: Evaluation agent is a benchmark component; do not assume its scores enter every tested authoring loop. Only selected method passages read.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Tests CAD generation and modification. ([source](https://arxiv.org/html/2611.40526v1), Section 3.2) |
| input_form | Language, Image | Generation uses text specifications or engineering drawings. ([source](https://arxiv.org/html/2611.40526v1), Section 3.2) |
| output | Program, Graphics Artifact | Models produce PySW programs and native CAD parts. ([source](https://arxiv.org/html/2611.40526v1), Section 3.2) |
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
| action_type | Code/Script | Generation emits complete PySW programs. ([source](https://arxiv.org/html/2611.40526v1), Section 3.2) |
| graphics_software | Agent-Adapted | PySW wraps SolidWorks modeling and inspection APIs. ([source](https://arxiv.org/html/2611.40526v1), Section 1) |
| tools | Graphics Operations | PySW exposes modeling and inspection functions. ([source](https://arxiv.org/html/2611.40526v1), Section 1) |
| resources | Documentation & Rules | Tasks provide API documentation. ([source](https://arxiv.org/html/2611.40526v1), Section 3.2) |
| representation | Code, Geometry | Programs and native part geometry underpin evaluation. ([source](https://arxiv.org/html/2611.40526v1), Section 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-30T06:05:30+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 30 Nov 2026 06:05:30 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-30T00:05:30-06:00", "primary_url": "https://arxiv.org/abs/2611.40526", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444)
core | High | new_relative_to_snapshot
Application: Static / CAD, Dynamic / Articulated assets, Datasets and Benchmarks; operations: Generation, Reconstruction
Workflow-CAD selects mined engineer-level operations in native CAD and revises from structured execution feedback, including motion-aware assembly checks.
Scope: Workflow-CAD selects mined engineer-level operations in native CAD and revises from structured execution feedback, including motion-aware assembly checks.
Limits: No weight adaptation or cross-run agent memory inferred from workflow mining; selected passages only.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Creates parts and articulated assemblies. ([source](https://arxiv.org/html/2611.38444v1), Sections 1, 3.3) |
| input_form | Language, Image | Tasks include briefs and three-view drawings. ([source](https://arxiv.org/html/2611.38444v1), Section 4.1) |
| output | Graphics Artifact | Produces editable native CAD models. ([source](https://arxiv.org/html/2611.38444v1), Section 1) |
| model_type | LLM | LLM selects workflows from structured observations. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Sequential | Each turn executes and verifies a selected workflow. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| update_strategy | Rollback, Local Patch | Failed operations roll back; repair hints support retries. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| verifier | Programmatic | Runtime verifies operation effects and motion. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| feedback_assessment | Binary, Diagnosis | Finish gates and repair hints report validity. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| feedback_observation | Structural Scene State, Runtime | Native state and errors return after execution. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Assembly workflows are exposed through function calling. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| graphics_software | Agent-Adapted | Workflow interface wraps native SolidWorks operations. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3; official project) |
| tools | Graphics Operations, Static Validator | Workflow calls build and check CAD features. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| resources | Documentation & Rules | Task brief includes five assembly strategy recipes. ([source](https://arxiv.org/html/2611.38444v1), Section 3.3) |
| representation | Geometry | Native parts and joint structures persist. ([source](https://arxiv.org/html/2611.38444v1), Sections 1, 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-28T02:28:47+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sat, 28 Nov 2026 02:28:47 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-27T20:28:47-06:00", "primary_url": "https://arxiv.org/abs/2611.38444", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds](https://arxiv.org/abs/2611.36484)
core | Medium | new_relative_to_snapshot
Application: Static / Object, Static / Scene, Dynamic / Animation and temporal scene; operations: Generation, Editing
An agent uses compact mesh generation, file-based tools and acceptance checks to create reusable assets; a pilot improves workflow skills from episode traces.
Scope: An agent uses compact mesh generation, file-based tools and acceptance checks to create reusable assets; a pilot improves workflow skills from episode traces.
Limits: Generator training is distinct from the fixed-weight agent. Showcase uses external materials and authored layouts; full autonomous scene production is not assumed.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Agent creates and revises mesh assets. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| input_form | Image, Language | Task supplies an image, goal and face budget. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| output | Graphics Artifact | Accepted meshes enter an asset library. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| model_type | LLM | Authoring agent is explicitly an LLM. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| model_training | Off-the-Shelf | Skill improvement keeps agent weights fixed. ([source](https://arxiv.org/html/2611.36484v1), Section 3; Figure 2) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Candidate Selection | Accepts improved harness only after same-object quality and cost comparison. ([source](https://arxiv.org/html/2611.36484v1), Section 3, RSI paragraph) |
| verifier | Self | Agent checks geometry, appearance and exportability. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| feedback_assessment | Binary | Failure triggers retry; passing assets enter library. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Agent calls generator and mesh/material tools. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| graphics_software | Unclear |  |
| tools | Graphics Operations, Perception models | Generator and material/geometry tools create assets. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| resources | Assets, Examples & Trajectories | Library assets support reuse; learner reads episode traces. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |
| representation | Geometry, Code | Explicit meshes feed assembly and scene programs. ([source](https://arxiv.org/html/2611.36484v1), Section 3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-26T17:59:26+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 26 Nov 2026 17:59:26 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-26T11:59:26-06:00", "primary_url": "https://arxiv.org/abs/2611.36484", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609)
core | High | new_relative_to_snapshot
Application: Static / Object, Static / Scene, Dynamic / Animation and temporal scene; operations: Generation, Reconstruction, Editing
A shared Blender authoring loop edits meshes, animates native rigs and composes scenes using candidate-bound rendered evidence.
Scope: A shared Blender authoring loop edits meshes, animates native rigs and composes scenes using candidate-bound rendered evidence.
Limits: Mechanism curation explicitly reused from Nov 30 fresh primary reading; canonical history freshly checked for alleged Dec 1 revision, which was not present.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Animation | Edits meshes and writes rig animation. ([source](https://arxiv.org/html/2611.38609v1), Section 3) |
| input_form | Language, Image, Video, 3D Representation | Editing takes instructions and assets; animation takes rig and video. ([source](https://arxiv.org/html/2611.38609v1), Sections 3.1–3.2) |
| output | Program, Graphics Artifact | Blender programs produce editable assets and exported GLB. ([source](https://arxiv.org/html/2611.38609v1), Sections 3–3.2) |
| model_type | VLM | Vision-language agent writes code and inspects renders. ([source](https://arxiv.org/html/2611.38609v1), Section 3) |
| model_training | Off-the-Shelf | No task-specific agent training is used. ([source](https://arxiv.org/html/2611.38609v1), Section 3) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Candidate Selection | Local mesh edits and candidate motion comparisons guide delivery. ([source](https://arxiv.org/html/2611.38609v1), Sections 3.1–3.2) |
| verifier | Self, Critic, Programmatic | Agent inspects renders, reviewer compares motions, harness checks protected geometry. ([source](https://arxiv.org/html/2611.38609v1), Sections 3.1–3.2) |
| feedback_assessment | Diagnosis | Issue ledger records discrepancies; reviewer comments guide choices. ([source](https://arxiv.org/html/2611.38609v1), Sections 3.1–3.2) |
| feedback_observation | Visual, Structural Scene State | Renders and preservation checks inform editing. ([source](https://arxiv.org/html/2611.38609v1), Section 3.1) |
| memory_time | Short-Term Memory | Issue ledger retains prioritized problems across edits. ([source](https://arxiv.org/html/2611.38609v1), Section 3.1) |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Writes Blender Python and calls specialist models. ([source](https://arxiv.org/html/2611.38609v1), Section 3) |
| graphics_software | Agent-Adapted | Harness adds previews and preservation checks around Blender. ([source](https://arxiv.org/html/2611.38609v1), Section 3) |
| tools | Graphics Operations, Perception models, Static Validator | Mesh edits, segmentation and preservation checking support authoring. ([source](https://arxiv.org/html/2611.38609v1), Sections 3–3.2) |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Scripts change meshes and inspect rendered images. ([source](https://arxiv.org/html/2611.38609v1), Section 3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-28T07:31:15+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sat, 28 Nov 2026 07:31:15 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-28T01:31:15-06:00", "primary_url": "https://arxiv.org/abs/2611.38609", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "already_seen"}]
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
| 2D Graphics | None verified in this run |
| Static / Object | [MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds](https://arxiv.org/abs/2611.36484) [late_discovery]; [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | [PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](https://arxiv.org/abs/2611.40526) [late_discovery]; [Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444) [late_discovery] |
| Static / Scene | [MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds](https://arxiv.org/abs/2611.36484) [late_discovery]; [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery] |
| Dynamic / Articulated assets | [Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds](https://arxiv.org/abs/2611.36484) [late_discovery]; [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery] |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | [PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](https://arxiv.org/abs/2611.40526) [late_discovery]; [Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444) [late_discovery] |
| Cross-category | [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Three new-to-us seven-day catch-up papers were verified; WorldSmith is a previously reported event recheck.

Window: 2026-12-01T00:00:00-06:00 through 2026-12-02T00:00:00-06:00. Retrieval: 10 batches, 25 queries, 24 attempted opens, 73 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation | new_to_us_catch_up | first_submission 2026-11-30T00:05:30-06:00 |
| Mining and Simulating Engineer Workflows for Agentic CAD Modeling | new_to_us_catch_up | first_submission 2026-11-27T20:28:47-06:00 |
| MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds | new_to_us_catch_up | first_submission 2026-11-26T11:59:26-06:00 |
| WorldSmith: Unified Agentic 3D and 4D Content Creation | previously_reported_event_reverified | first_submission 2026-11-28T01:31:15-06:00 |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | All seven category pages reached as current execution-day listings; dated searches and selected histories used. No exhaustive enumeration. |
| hugging_face | partial | Dec 1 page reached and searched for CAD/agent/world titles; curation labels not publication evidence. |
| openreview | partial | Direct search blocked; domain searches attempted, no verified target-day event. |
| official_venues | partial | SIGGRAPH courses and Agentic Graphics workshop reached; schedule not paper publication. |
| project_author_lab | partial | Workflow-CAD and MeshAxiom projects and SimScale blog reached. Blog and release dates do not establish paper events. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-03T12:01:59+00:00 | search_query | agent graphics CAD Blender SVG "December 1" "2026" paper |
| [01](retrieval/01.json) | 2026-12-03T12:01:59+00:00 | search_query | site:arxiv.org agent scene generation "1 Dec 2026" |
| [01](retrieval/01.json) | 2026-12-03T12:01:59+00:00 | open | https://arxiv.org/list/cs.GR/recent |
| [01](retrieval/01.json) | 2026-12-03T12:01:59+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-03T12:01:59+00:00 | open | https://huggingface.co/papers/date/2026-12-01 |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | search_query | site:arxiv.org "1 Dec 2026" agent graphics animation |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | search_query | agent articulated rigging physical simulation recent paper 2026 |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | search_query | site:openreview.net agent graphics CAD December 2026 |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | find | turn10view0 [find: 1 Dec] |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | find | turn10view2 [find: CAD] |
| [02](retrieval/02.json) | 2026-12-03T12:02:06+00:00 | find | turn10view2 [find: Agent] |
| [03](retrieval/03.json) | 2026-12-03T12:02:12+00:00 | search_query | agent SVG poster slide scientific illustration December 1 2026 paper |
| [03](retrieval/03.json) | 2026-12-03T12:02:12+00:00 | search_query | agent graphics world auditing benchmark memory replanning recent paper 2026 |
| [03](retrieval/03.json) | 2026-12-03T12:02:12+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [03](retrieval/03.json) | 2026-12-03T12:02:12+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-03T12:02:12+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-03T12:02:12+00:00 | open | https://asia.siggraph.org/2026/program/courses/ |
| [04](retrieval/04.json) | 2026-12-03T12:02:19+00:00 | search_query | site:arxiv.org/abs/2612 agent graphics CAD Blender |
| [04](retrieval/04.json) | 2026-12-03T12:02:19+00:00 | search_query | site:arxiv.org "Dec 1" "2026" "agent" "design" |
| [04](retrieval/04.json) | 2026-12-03T12:02:19+00:00 | open | https://arxiv.org/abs/2611.40526 |
| [04](retrieval/04.json) | 2026-12-03T12:02:19+00:00 | open | https://arxiv.org/abs/2611.38444 |
| [04](retrieval/04.json) | 2026-12-03T12:02:19+00:00 | open | https://arxiv.org/abs/2611.36484 |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | search_query | graphics agent paper after:2026-11-30 before:2026-12-02 |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | search_query | site:arxiv.org "1 Dec 2026" "SVG" |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | search_query | site:arxiv.org "1 Dec 2026" "CAD" |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | open | https://arxiv.org/html/2611.40526v1 |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | open | https://arxiv.org/html/2611.38444v1 |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | open | https://arxiv.org/html/2611.36484v1 |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | find | turn13view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | find | turn13view1 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-03T12:02:27+00:00 | find | turn13view2 [find: Submission history] |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | search_query | "agent" "graphics" "December 1, 2026" research |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | search_query | "CAD" "Dec 1, 2026" paper agent |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | search_query | "Blender" "1 Dec 2026" |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | open | https://arxiv.org/abs/2611.38609 |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | open | https://www.simscale.com/blog/ai-agents-engineering-simulation-paper-plane/ |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | find | turn14view0 [find: feedback] |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | find | turn14view1 [find: workflow library] |
| [06](retrieval/06.json) | 2026-12-03T12:02:36+00:00 | find | turn14view2 [find: agent] |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | search_query | "Mining and Simulating Engineer Workflows" project |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | search_query | "MeshAxiom" official project |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | search_query | site:arxiv.org "Tue, 1 Dec 2026" "agent" |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | open | https://siga26.agentic-graphics.com/ |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | open | https://arxiv.org/html/2611.38444v1 |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | find | turn14view1 [find: Workflow-CAD] |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | find | turn14view2 [find: recursive] |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | find | turn14view0 [find: Evaluation Agent] |
| [07](retrieval/07.json) | 2026-12-03T12:02:45+00:00 | find | turn15view0 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | search_query | site:openreview.net "CAD" "Dec 2026" |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | search_query | site:dl.acm.org agent graphics "December 2026" |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | open | https://workflowcad.github.io/ |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | open | https://alaya-lab.github.io/MeshAxiom/ |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | find | turn14view1 [find: 3.3] |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | find | turn14view2 [find: 3.4] |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | find | turn14view0 [find: 3.3] |
| [08](retrieval/08.json) | 2026-12-03T12:02:54+00:00 | find | turn15view1 [find: Published] |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | search_query | "Dec 1" "2026" "agent" "animation" paper |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | search_query | "December 1, 2026" "graphics" research arxiv |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | open | https://arxiv.org/html/2611.36484v1 |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | open | https://arxiv.org/html/2611.40526v1 |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | find | turn14view2 [find: Self-improvement] |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | find | turn14view2 [find: tool] |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | find | turn14view0 [find: agent receives] |
| [09](retrieval/09.json) | 2026-12-03T12:03:02+00:00 | find | turn14view1 [find: rollback] |
| [10](retrieval/10.json) | 2026-12-03T12:03:10+00:00 | search_query | "CohereWorld" arxiv |
| [10](retrieval/10.json) | 2026-12-03T12:03:10+00:00 | search_query | "GaussianDiT" arxiv |
| [10](retrieval/10.json) | 2026-12-03T12:03:10+00:00 | search_query | agent graphics "2026-12-01" SVG CAD simulation |
| [10](retrieval/10.json) | 2026-12-03T12:03:10+00:00 | find | turn14view0 [find: feedback is] |
| [10](retrieval/10.json) | 2026-12-03T12:03:10+00:00 | find | turn14view2 [find: 3 Method] |
| [10](retrieval/10.json) | 2026-12-03T12:03:10+00:00 | find | turn10view2 [find: World] |

## Query-family coverage

- 2d: partial; journals 01, 03, 05, 10
- object: partial; journals 01, 04, 06, 07, 09
- cad: partial; journals 01, 04, 05, 06, 07, 08
- scene: partial; journals 01, 10
- articulation: partial; journals 02
- animation: partial; journals 02, 09
- simulation: partial; journals 02, 06, 10
- benchmark: partial; journals 03, 05, 08, 10
- harness: partial; journals 02, 03, 04, 06, 07, 08, 09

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
- CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models: Target-day secondary/HF lead; primary history and agentic scope not opened within cap.
- GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion: Target-day secondary lead; primary date and scope unverified.
- Eidetic Code World Model: HF title only; primary identity and authoring mechanism unresolved.
- SimScale paper-plane engineering study: Official Dec 1 blog describes engineering workflow; research paper identity/event unestablished.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
