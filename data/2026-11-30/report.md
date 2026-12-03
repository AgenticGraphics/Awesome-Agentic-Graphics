# Agentic Graphics daily report
Date: 2026-11-30 | Timezone: America/Chicago | As of: 2026-12-03T11:58:05.368059+00:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Historical window is the full Nov 30 Chicago day; actual execution start is preserved separately as as_of.
- Ten search batches and 24 attempted primary opens; retrieval stops at count caps without padding the approximate six-minute budget.
- Current category pages reflect execution day, not a reconstructed Nov 30 archive; dated searches and primary histories govern event assignment.
- Selective primary reading, blocked OpenReview/ACM access and indexing lag limit recall.
- Seven-day catch-up is Nov 23–29; older backlog remains separate. Prior unresolved leads remain unverified unless freshly checked.
- Frozen snapshot, provisional Tools and memory wording caveat preserved. No recall guarantee.

## already_reported (0)

## same_day_new (1)

### [AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly](https://arxiv.org/abs/2611.40798)
core | High | new_relative_to_snapshot
Application: Dynamic / Articulated assets, Datasets and Benchmarks; operations: Generation, Reconstruction
An executor assembles articulated parts with runtime checks; a separate skill-editing loop improves reusable procedures from rollout diagnostics.
Scope: An executor assembles articulated parts with runtime checks; a separate skill-editing loop improves reusable procedures from rollout diagnostics.
Limits: Selected method reading; GT-based scoring trains the outer skill loop, while ground-truth-free checks guide runtime assembly. No model-weight training inferred.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Assembles supplied parts into articulated assets. ([source](https://arxiv.org/html/2611.40798v1), Section 3.1) |
| input_form | Image, 3D Representation | Inputs are part meshes, reference image and URDF template. ([source](https://arxiv.org/html/2611.40798v1), Section 3.1) |
| output | Structured Specification, Graphics Artifact | Exports an articulated URDF asset. ([source](https://arxiv.org/html/2611.40798v1), Sections 3.1, 3.3) |
| model_type | VLM | Executor uses a fixed multimodal backbone and inspects rendered previews. ([source](https://arxiv.org/html/2611.40798v1), Sections 3.1, 7.1) |
| model_training | Off-the-Shelf | Model weights remain fixed while Skill files change. ([source](https://arxiv.org/html/2611.40798v1), Section 3.1) |
| planning | Unclear |  |
| workflow | Graph-Structured | Nested assembly and skill loops include acceptance branches. ([source](https://arxiv.org/html/2611.40798v1), Sections 3.2–3.4) |
| update_strategy | Local Patch, Candidate Selection | Edits skills; validation retains accepted candidates. ([source](https://arxiv.org/html/2611.40798v1), Section 3.4) |
| verifier | Programmatic | Runtime Validator scripts check candidate assemblies. ([source](https://arxiv.org/html/2611.40798v1), Section 3.3) |
| feedback_assessment | Diagnosis | Checks identify assembly errors for revision. ([source](https://arxiv.org/html/2611.40798v1), Section 3.3) |
| feedback_observation | Visual, Structural Scene State | Executor inspects previews and structural audit results. ([source](https://arxiv.org/html/2611.40798v1), Sections 3.3, 7.1) |
| memory_time | Short-Term Memory, Long-Term Memory | Persistent Python state supports a rollout; saved Skills transfer across objects. ([source](https://arxiv.org/html/2611.40798v1), Sections 3.1, 3.3) |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call, Code/Script | Tool calls execute Python assembly code. ([source](https://arxiv.org/html/2611.40798v1), Section 3.3) |
| graphics_software | Agent-Ready | Agent-native runtime exposes an Assembly SDK. ([source](https://arxiv.org/html/2611.40798v1), Section 3.3) |
| tools | Graphics Operations, Static Validator | SDK assembles joints; scripts audit structure. ([source](https://arxiv.org/html/2611.40798v1), Section 3.3) |
| resources | Documentation & Rules | Skill packages procedures, helpers and their documentation. ([source](https://arxiv.org/html/2611.40798v1), Section 3.1) |
| representation | Geometry, Code | Part meshes are assembled via executable Python. ([source](https://arxiv.org/html/2611.40798v1), Section 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-30T09:46:01+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 30 Nov 2026 09:46:01 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-30T03:46:01-06:00", "primary_url": "https://arxiv.org/abs/2611.40798", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## same_day_updates (0)

## late_discovery (2)

### [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609)
core | High | new_relative_to_snapshot
Application: Static / Object, Static / Scene, Dynamic / Animation and temporal scene; operations: Generation, Reconstruction, Editing
A shared Blender authoring loop edits meshes, animates native rigs and composes scenes using candidate-bound rendered evidence.
Scope: A shared Blender authoring loop edits meshes, animates native rigs and composes scenes using candidate-bound rendered evidence.
Limits: Selected passages; evaluation scores are withheld from the authoring agent. Secondary update date was not confirmed by primary history.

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

Events: [{"type": "first_submission", "value": "2026-11-28T07:31:15+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sat, 28 Nov 2026 07:31:15 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-28T01:31:15-06:00", "primary_url": "https://arxiv.org/abs/2611.38609", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [VASP: Visual-anchored Agent for Scientific Poster Generation](https://arxiv.org/abs/2611.36048)
core | High | new_relative_to_snapshot
Application: 2D Graphics; operations: Generation
A poster agent declares claim–evidence relations, writes HTML/CSS and revises the rendering using measured violations and visual feedback.
Scope: A poster agent declares claim–evidence relations, writes HTML/CSS and revises the rendering using measured violations and visual feedback.
Limits: Selected method passages; offline quality ratings are not labeled in-loop verifiers. Training and cross-run memory not established.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Creates scientific posters from papers. ([source](https://arxiv.org/html/2611.36048v1), Section 3.1) |
| input_form | Document | Input is a scientific paper. ([source](https://arxiv.org/html/2611.36048v1), Section 3.1) |
| output | Program, Rendered Media | Produces HTML/CSS poster source and rendering. ([source](https://arxiv.org/html/2611.36048v1), Figure 3; Section 3.3) |
| model_type | Hybrid | Text-only parser precedes a design agent receiving rendered views. ([source](https://arxiv.org/html/2611.36048v1), Figure 3) |
| model_training | Unclear |  |
| planning | PO-2 | Fixed two-stage harness contains an agent-declared design state. ([source](https://arxiv.org/html/2611.36048v1), Figure 3; Section 3.3) |
| workflow | Sequential | Parsing precedes composition and checkpoint revisions. ([source](https://arxiv.org/html/2611.36048v1), Figure 3) |
| update_strategy | Local Patch, Candidate Selection | Revisions apply exact replacements and return best checkpoint. ([source](https://arxiv.org/html/2611.36048v1), Section 3.3; Appendix A.2) |
| verifier | Programmatic, Self | Harness checks predicates; agent judges emphasis and aesthetics. ([source](https://arxiv.org/html/2611.36048v1), Section 3.3) |
| feedback_assessment | Binary, Diagnosis | Acceptance flag and measured violations guide revision. ([source](https://arxiv.org/html/2611.36048v1), Section 3.3; Appendix A.2) |
| feedback_observation | Visual | Agent receives rendered views at checkpoints. ([source](https://arxiv.org/html/2611.36048v1), Section 3.3) |
| memory_time | Short-Term Memory | Persistent session retains revision history. ([source](https://arxiv.org/html/2611.36048v1), Section 3.3) |
| memory_reach | Unclear |  |
| action_type | Code/Script | Agent writes HTML/CSS and exact replacements. ([source](https://arxiv.org/html/2611.36048v1), Appendix A.2) |
| graphics_software | Unclear |  |
| tools | Static Validator | Harness checks declared relations against measured boxes. ([source](https://arxiv.org/html/2611.36048v1), Section 3.3) |
| resources | Unclear |  |
| representation | Code, Layouts, Pixels | Source, layout boxes and rendered views are explicit. ([source](https://arxiv.org/html/2611.36048v1), Section 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-26T13:08:27+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 26 Nov 2026 13:08:27 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-26T07:08:27-06:00", "primary_url": "https://arxiv.org/abs/2611.36048", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## date_unresolved (0)

## unresolved (12)

### [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary verification pending.
Scope: Primary publisher blocked; secondary date does not establish a publication event.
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

### [ICAD: Search-based Algorithm for CAD Reconstruction](https://arxiv.org/abs/2611.37246)
excluded | High | new_relative_to_snapshot
Application: Static / CAD; operations: Reconstruction
Reconstructs CAD through primitive detection, genetic program search and gradient optimization; inspected abstract reports no language/vision-agent authoring loop.
Scope: Reconstructs CAD through primitive detection, genetic program search and gradient optimization; inspected abstract reports no language/vision-agent authoring loop.
Limits: Abstract screening only; useful CAD optimization context but excluded from current agentic scope.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs CAD from meshes. ([source](https://arxiv.org/abs/2611.37246), Abstract) |
| input_form | 3D Representation | Input is a triangle mesh. ([source](https://arxiv.org/abs/2611.37246), Abstract) |
| output | Program | Outputs CadQuery construction histories. ([source](https://arxiv.org/abs/2611.37246), Abstract) |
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
| representation | Code, Geometry | Mesh input becomes a CAD program. ([source](https://arxiv.org/abs/2611.37246), Abstract) |

next_action: "Retain exclusion with abstract evidence."

Events: [{"type": "first_submission", "value": "2026-11-27T10:55:53+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Fri, 27 Nov 2026 10:55:53 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-27T04:55:53-06:00", "primary_url": "https://arxiv.org/abs/2611.37246", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | [VASP: Visual-anchored Agent for Scientific Poster Generation](https://arxiv.org/abs/2611.36048) [late_discovery] |
| Static / Object | [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery] |
| Dynamic / Articulated assets | [AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly](https://arxiv.org/abs/2611.40798) [same_day_new]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery] |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | [AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly](https://arxiv.org/abs/2611.40798) [same_day_new] |
| Cross-category | [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

Verified one Nov 30 first submission (AgentAssemble); WorldSmith and VASP are separate seven-day catch-up candidates. ICAD is excluded.

Window: 2026-11-30T00:00:00-06:00 through 2026-12-01T00:00:00-06:00. Retrieval: 10 batches, 21 queries, 24 attempted opens, 74 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly | same_day_new | first_submission 2026-11-30T03:46:01-06:00 |
| WorldSmith: Unified Agentic 3D and 4D Content Creation | new_to_us_catch_up | first_submission 2026-11-28T01:31:15-06:00 |
| VASP: Visual-anchored Agent for Scientific Poster Generation | new_to_us_catch_up | first_submission 2026-11-26T07:08:27-06:00 |
| ICAD: Search-based Algorithm for CAD Reconstruction | excluded | first_submission 2026-11-27T04:55:53-06:00 |
| Agentic Graphics (SIGGRAPH Asia course) | unresolved |  |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven categories reached as current Dec 3 pages; recent GR and dated queries supplement historical Nov 30 targeting. Selective excerpts, not full enumeration. |
| hugging_face | partial | Nov 30 daily page reached; selected title finds only. Curation date not treated as submission date. |
| openreview | partial | Search endpoint blocked; indexed domain searches returned older work without target-date verification. |
| official_venues | partial | SIGGRAPH site reached; ACM DOI blocked. Conference schedule does not establish publication time. |
| project_author_lab | partial | WorldSmith and AgentAssemble official project pages reached; no release date inferred. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-03T11:58:12+00:00 | search_query | agentic graphics Blender CAD SVG November 30 2026 paper |
| [01](retrieval/01.json) | 2026-12-03T11:58:12+00:00 | search_query | agent scientific figure slides poster SVG generation recent 2026 |
| [01](retrieval/01.json) | 2026-12-03T11:58:12+00:00 | open | https://arxiv.org/list/cs.GR/recent |
| [01](retrieval/01.json) | 2026-12-03T11:58:12+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-03T11:58:12+00:00 | open | https://huggingface.co/papers/date/2026-11-30 |
| [02](retrieval/02.json) | 2026-12-03T11:58:20+00:00 | search_query | site:arxiv.org agent CAD scene generation "Nov 30" "2026" |
| [02](retrieval/02.json) | 2026-12-03T11:58:20+00:00 | search_query | site:openreview.net graphics agent procedural generation 2026 |
| [02](retrieval/02.json) | 2026-12-03T11:58:20+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-03T11:58:20+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-03T11:58:20+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [02](retrieval/02.json) | 2026-12-03T11:58:20+00:00 | find | turn0view0 [find: 30 Nov] |
| [02](retrieval/02.json) | 2026-12-03T11:58:20+00:00 | find | turn0view2 [find: Agent] |
| [03](retrieval/03.json) | 2026-12-03T11:58:28+00:00 | search_query | agent articulated rig animation simulation graphics paper "November" "2026" |
| [03](retrieval/03.json) | 2026-12-03T11:58:28+00:00 | search_query | site:dl.acm.org "Agentic Graphics" "3829341.3850004" |
| [03](retrieval/03.json) | 2026-12-03T11:58:28+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [03](retrieval/03.json) | 2026-12-03T11:58:28+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-03T11:58:28+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-03T11:58:28+00:00 | open | https://asia.siggraph.org/2026/ |
| [03](retrieval/03.json) | 2026-12-03T11:58:28+00:00 | open | https://arxiv.org/list/cs.GR/recent |
| [04](retrieval/04.json) | 2026-12-03T11:58:40+00:00 | search_query | agent graphics benchmark verification world auditing November 30 2026 |
| [04](retrieval/04.json) | 2026-12-03T11:58:40+00:00 | search_query | agent graphics memory replanning tool harness November 2026 |
| [04](retrieval/04.json) | 2026-12-03T11:58:40+00:00 | open | https://arxiv.org/abs/2611.40798 |
| [04](retrieval/04.json) | 2026-12-03T11:58:40+00:00 | open | https://arxiv.org/abs/2611.38609 |
| [04](retrieval/04.json) | 2026-12-03T11:58:40+00:00 | open | https://arxiv.org/abs/2611.37246 |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | search_query | site:arxiv.org "Nov 30, 2026" "graphics" |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | search_query | site:arxiv.org "Nov 30" "agent" "CAD" |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | open | https://arxiv.org/html/2611.40798v1 |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | open | https://arxiv.org/html/2611.38609v1 |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | open | https://dl.acm.org/doi/10.1145/3829341.3850004 |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | find | turn3view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | find | turn3view1 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | find | turn3view2 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-03T11:58:48+00:00 | find | turn3view2 [find: Abstract] |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | search_query | "AgentAssemble" official project |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | search_query | "WorldSmith" "November 30" |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | open | https://arxiv.org/abs/2611.36048 |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | open | https://arxiv.org/html/2611.36048v1 |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | open | https://gkgo14.github.io/worldsmith/ |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | find | turn4view0 [find: Runtime Validator.] |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | find | turn4view0 [find: Skill Evolver.] |
| [06](retrieval/06.json) | 2026-12-03T11:58:55+00:00 | find | turn4view1 [find: issue ledger] |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | search_query | site:arxiv.org "2026-11-30" "scene" agent |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | search_query | site:huggingface.co/papers/date/2026-11-30 graphics CAD animation |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | open | https://alaya-lab.github.io/AgentAssemble/ |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | open | https://arxiv.org/html/2611.38609v1 |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | find | turn5view0 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | find | turn5view1 [find: visual audit] |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | find | turn5view1 [find: 3.2] |
| [07](retrieval/07.json) | 2026-12-03T11:59:04+00:00 | find | turn4view0 [find: Input and output.] |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | search_query | site:asia.siggraph.org/2026 agent graphics courses |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | search_query | site:openreview.net "agent" "graphics" "Nov" "2026" |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | open | https://arxiv.org/html/2611.36048v1 |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | open | https://arxiv.org/html/2611.38609v1 |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | find | turn4view1 [find: source-preservation] |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | find | turn5view1 [find: same session] |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | find | turn3view0 [find: Authors] |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | find | turn3view1 [find: Authors] |
| [08](retrieval/08.json) | 2026-12-03T11:59:13+00:00 | find | turn5view0 [find: Authors] |
| [09](retrieval/09.json) | 2026-12-03T11:59:18+00:00 | search_query | site:arxiv.org agent simulation particle deformable "30 Nov 2026" |
| [09](retrieval/09.json) | 2026-12-03T11:59:18+00:00 | search_query | site:arxiv.org "Nov 2026" "agent" "SVG" |
| [09](retrieval/09.json) | 2026-12-03T11:59:18+00:00 | find | turn4view1 [find: The agent renders] |
| [09](retrieval/09.json) | 2026-12-03T11:59:18+00:00 | find | turn5view1 [find: refinement] |
| [09](retrieval/09.json) | 2026-12-03T11:59:18+00:00 | find | turn4view0 [find: fixed multi-modal] |
| [10](retrieval/10.json) | 2026-12-03T11:59:25+00:00 | search_query | "VIGA" "agent" "November 2026" graphics |
| [10](retrieval/10.json) | 2026-12-03T11:59:25+00:00 | search_query | "ShaderAgent" "OpenTopos" paper |
| [10](retrieval/10.json) | 2026-12-03T11:59:25+00:00 | search_query | site:arxiv.org "30 Nov 2026" "Blender" |
| [10](retrieval/10.json) | 2026-12-03T11:59:25+00:00 | find | turn5view1 [find: violated predicates] |
| [10](retrieval/10.json) | 2026-12-03T11:59:25+00:00 | find | turn0view2 [find: Nova3D] |
| [10](retrieval/10.json) | 2026-12-03T11:59:25+00:00 | find | turn0view0 [find: Agent] |

## Query-family coverage

- 2d: partial; journals 01, 06, 07, 08, 09
- object: partial; journals 01, 02, 05, 08, 10
- cad: partial; journals 01, 02, 05
- scene: partial; journals 02, 06, 07, 08
- articulation: partial; journals 03, 05, 07
- animation: partial; journals 03, 09
- simulation: partial; journals 03, 09
- benchmark: partial; journals 04, 10
- harness: partial; journals 02, 04, 05, 06, 08, 10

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
- MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds: Secondary search lead; canonical history and method not opened within cap.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
