# Agentic Graphics daily report
Date: 2026-12-08 | Timezone: America/Chicago | As of: 2026-12-08T14:01:20-06:00
partial browser-based same-day search; source coverage incomplete
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- December 8 covers 00:00:00 through the actual start time 14:01:20 America/Chicago. Later retrieval does not extend event eligibility.
- One live pass reached 10 search batches and 24 primary-open attempts in 88 seconds, below the six-minute allowance; no padding. Selected excerpts do not establish recall.
- All seven arXiv category surfaces were reached but only selected passages were inspected. Announcement dates are not submission dates. Exact-date searches returned no qualifying result.
- The dated Hugging Face page failed; its main feed was reached. OpenReview search failed twice. Official venue and project pages were reached; complete proceedings were not inspected.
- Five retained catch-up submissions, one provisional abstract-level exclusion, and unchecked leads remain separate. Prior reports and website history are identity/event context, never fresh evidence.
- Frozen October 15 snapshot retained. Tools labels remain provisional; memory wording caveat retained. Model names and offline metrics do not establish adaptation or an in-loop verifier.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (5)

### [WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning](https://arxiv.org/abs/2612.09051)
core | High | new_relative_to_snapshot
Application: Static / CAD, Static / Object, Datasets and Benchmarks; operations: Generation, Editing
An agent designs wooden assemblies and repairs them using non-overridable joint and physics checks.
Scope: An agent designs wooden assemblies and repairs them using non-overridable joint and physics checks.
Limits: Selected method passages; engineering validity claims were not independently reproduced. Static load tests do not establish dynamic authoring.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Designs wooden assemblies. ([source](https://arxiv.org/html/2612.09051v1), Section 3.5) |
| input_form | Language, Image, 3D Representation | Accepts briefs, optional images and existing designs. ([source](https://arxiv.org/html/2612.09051v1), Section 3.5) |
| output | Program, Graphics Artifact | Outputs build.py and scene.blend. ([source](https://arxiv.org/html/2612.09051v1), Section 4.1, task example) |
| model_type | VLM | An MLLM chooses designs and revisions. ([source](https://arxiv.org/html/2612.09051v1), Section 3.5) |
| model_training | Unclear |  |
| planning | PO-2 | Assembly planning operates within four prescribed stages. ([source](https://arxiv.org/html/2612.09051v1), Section 3.5) |
| workflow | Graph-Structured | A router revisits the earliest affected stage. ([source](https://arxiv.org/html/2612.09051v1), Section 3.5) |
| update_strategy | Local Patch | Revises affected programs under frozen loads. ([source](https://arxiv.org/html/2612.09051v1), Section 3.5) |
| verifier | Programmatic, Environment | Joint checks and FEA govern acceptance. ([source](https://arxiv.org/html/2612.09051v1), Sections 3.4–3.5) |
| feedback_assessment | Diagnosis | Reports failure modes and repair targets. ([source](https://arxiv.org/html/2612.09051v1), Section 3.4, Diagnostic distillation) |
| feedback_observation | Structural Scene State | Reports failing joint locations and capacities. ([source](https://arxiv.org/html/2612.09051v1), Section 3.4) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Writes Blender programs and invokes verifiers. ([source](https://arxiv.org/html/2612.09051v1), Section 3.5) |
| graphics_software | Agent-Adapted | Prescribed physics procedures are exposed as tools. ([source](https://arxiv.org/html/2612.09051v1), Sections 3–3.5) |
| tools | Graphics Operations, Solver Validator, Static Validator | Joint construction, FEA and geometry checks. ([source](https://arxiv.org/html/2612.09051v1), Sections 3.1–3.5) |
| resources | Unclear |  |
| representation | Code, Geometry | Programs define solids and joints. ([source](https://arxiv.org/html/2612.09051v1), Sections 3.1 and 3.5) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-05T17:22:23+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sat, 5 Dec 2026 17:22:23 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-05T11:22:23-06:00", "primary_url": "https://arxiv.org/abs/2612.09051", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation](https://arxiv.org/abs/2612.11499)
core | High | new_relative_to_snapshot
Application: Static / Scene; operations: Reconstruction, Editing
Scene agents produce executable layouts, bind object geometry, and revise code from rendered feedback.
Scope: Scene agents produce executable layouts, bind object geometry, and revise code from rendered feedback.
Limits: Selected method passages; refined transforms do not imply material editing. Training rewards are not inference-time verifier scores.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs editable 3D scenes. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1) |
| input_form | Image | Uses images and mask-derived boxes. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1, Figure 3) |
| output | Program, Graphics Artifact | Produces scene scripts and bound geometry. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1) |
| model_type | VLM | Image-conditioned code agents interpret scenes. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1) |
| model_training | Supervised Fine-Tuning, RL Post-Training | Code agents use SFT and GRPO objectives. ([source](https://arxiv.org/html/2612.11499v1), Sections 3.2–3.3) |
| planning | PO-2 | Layout prediction precedes prescribed binding and refinement. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1) |
| workflow | Graph-Structured | Geometry binding branches between retrieval and diffusion. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1, Figure 3) |
| update_strategy | Local Patch | Refiner corrects positions, rotations and scales. ([source](https://arxiv.org/html/2612.11499v1), Appendix B, Refiner Agent Prompt) |
| verifier | Self | Refiner combines diagnosis and code editing. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1.3) |
| feedback_assessment | Diagnosis | Identifies visual mismatches before edits. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1.3) |
| feedback_observation | Visual | Compares the reference with rendered feedback. ([source](https://arxiv.org/html/2612.11499v1), Appendix B, Refiner Agent Prompt) |
| memory_time | Short-Term Memory | Current script passes into the refinement call. ([source](https://arxiv.org/html/2612.11499v1), Appendix B, Refiner Agent Prompt) |
| memory_reach | Unclear |  |
| action_type | Code/Script | Outputs executable Blender Python. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1) |
| graphics_software | Agent-Adapted | Scripts use a shared create interface. ([source](https://arxiv.org/html/2612.11499v1), Appendix B) |
| tools | Graphics Operations, Perception models | Binds retrieved or generated meshes. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1, Figure 3) |
| resources | Assets | Retrieves high-confidence object matches. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1, Figure 3) |
| representation | Code, Geometry, Pixels | Scene scripts, meshes and feedback renders. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T17:05:07+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 17:05:07 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T11:05:07-06:00", "primary_url": "https://arxiv.org/abs/2612.11499", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [AIR: Agentic Inverse Rendering of Indoor Lighting and Materials](https://arxiv.org/abs/2612.08726)
core | High | new_relative_to_snapshot
Application: Static / Scene; operations: Reconstruction, Editing
A vision-language agent assigns lights and material regions; measurement tools and render review guide corrections.
Scope: A vision-language agent assigns lights and material regions; measurement tools and render review guide corrections.
Limits: Assumes known geometry and cameras; evaluated on synthetic rooms. Single-run results do not establish repeatability.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Recovers room lighting and materials. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| input_form | Image, 3D Representation | Uses photos, cameras and a stitched mesh. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| output | Graphics Artifact | Exports a relightable scene. ([source](https://arxiv.org/html/2612.08726v1), Sections 3 and 3.6) |
| model_type | VLM | Vision-language agent interprets regions and lights. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| model_training | Unclear |  |
| planning | PO-3 | Agent decides operation order. ([source](https://arxiv.org/html/2612.08726v1), Section 3, paragraph 3) |
| workflow | Graph-Structured | Review may return to any earlier step. ([source](https://arxiv.org/html/2612.08726v1), Section 3.6) |
| update_strategy | Local Patch, Rollback | Revises regions/lights and can restore versions. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| verifier | Self, Programmatic | Agent reviews renders; tools report contradictions. ([source](https://arxiv.org/html/2612.08726v1), Sections 3 and 3.6) |
| feedback_assessment | Diagnosis, Score | Tools expose contradictions and scene misfit. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| feedback_observation | Visual, Structural Scene State | Inspects renders and fitted scene quantities. ([source](https://arxiv.org/html/2612.08726v1), Sections 3 and 3.6) |
| memory_time | Short-Term Memory | Retains scene versions during a run. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Calls fitting and state-inspection tools. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| graphics_software | Agent-Adapted | Dedicated tools wrap Mitsuba/PyTorch and Blender export. ([source](https://arxiv.org/html/2612.08726v1), Section 4.1, Implementation details) |
| tools | Graphics Operations, Solver Validator | Fits scene parameters and diagnoses contradictions. ([source](https://arxiv.org/html/2612.08726v1), Section 3) |
| resources | Unclear |  |
| representation | Geometry, Pixels | Mesh materials and rendered comparisons. ([source](https://arxiv.org/html/2612.08726v1), Sections 3.1 and 3.6) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-05T09:29:04+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sat, 5 Dec 2026 09:29:04 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-05T03:29:04-06:00", "primary_url": "https://arxiv.org/abs/2612.08726", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation](https://arxiv.org/abs/2612.06124)
enabling_or_adjacent | High | new_relative_to_snapshot
Application: Dynamic / Articulated assets; operations: Reconstruction, Generation
A VLM predicts an explicit articulated-object specification that conditions geometry decoding and assembly.
Scope: A VLM predicts an explicit articulated-object specification that conditions geometry decoding and assembly.
Limits: Structured generation enables agent-facing representations; inspected passages do not establish an inference-time repair loop. Physical evaluation is not an in-loop verifier.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Builds articulated assets from images. ([source](https://arxiv.org/html/2612.06124v1), Section 3) |
| input_form | Image | Takes a single object image. ([source](https://arxiv.org/html/2612.06124v1), Section 3.1) |
| output | Structured Specification, Graphics Artifact | Predicts structural text and assembled meshes. ([source](https://arxiv.org/html/2612.06124v1), Sections 3.1 and 3.4) |
| model_type | VLM | VLM predicts structure and contextual representations. ([source](https://arxiv.org/html/2612.06124v1), Section 3.1) |
| model_training | Unclear |  |
| planning | PO-2 | Predicted structural plan precedes fixed decoding. ([source](https://arxiv.org/html/2612.06124v1), Section 3 overview) |
| workflow | Sequential | Structure, decoding, synthesis and assembly follow in order. ([source](https://arxiv.org/html/2612.06124v1), Section 3 overview) |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Short-Term Memory | Second query retains the preceding conversation. ([source](https://arxiv.org/html/2612.06124v1), Section 3.1) |
| memory_reach | Unclear |  |
| action_type | Structured Specification | Serializes parts, joints and properties as text. ([source](https://arxiv.org/html/2612.06124v1), Section 3.1) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Geometry, Learned State | Part meshes are decoded from contextual geometry codes. ([source](https://arxiv.org/html/2612.06124v1), Sections 3.1–3.2) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T17:31:07+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 17:31:07 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T11:31:07-06:00", "primary_url": "https://arxiv.org/abs/2612.06124", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071)
core | High | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation, Editing
A trained director plans shots and 3D proxies, calls diffusion tools, and reviews film continuity.
Scope: A trained director plans shots and 3D proxies, calls diffusion tools, and reviews film continuity.
Limits: Selected sections only. Reported speed and quality remain author claims; streaming history is not automatically agent memory.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Authors multi-shot films. ([source](https://arxiv.org/html/2612.11071v1), Figure 1) |
| input_form | Language, Image, Video | Accepts prompts and visual references. ([source](https://arxiv.org/html/2612.11071v1), Introduction) |
| output | Program, Rendered Media | Authors executable proxies and rendered films. ([source](https://arxiv.org/html/2612.11071v1), Introduction and Figure 1) |
| model_type | VLM | Director performs visual grounding and shot review. ([source](https://arxiv.org/html/2612.11071v1), Introduction) |
| model_training | Supervised Fine-Tuning, RL Post-Training | Director is adapted with LoRA SFT and RLOO. ([source](https://arxiv.org/html/2612.11071v1), Introduction, director adaptation) |
| planning | PO-2 | Director storyboards within a production loop. ([source](https://arxiv.org/html/2612.11071v1), Figure 1) |
| workflow | Sequential | Alternates planning, inspection and renderer calls. ([source](https://arxiv.org/html/2612.11071v1), Section 5.3) |
| update_strategy | Unclear |  |
| verifier | Self | Director reviews continuity across cuts. ([source](https://arxiv.org/html/2612.11071v1), Figure 1) |
| feedback_assessment | Unclear |  |
| feedback_observation | Visual | Director inspects rendered shots. ([source](https://arxiv.org/html/2612.11071v1), Figure 1 and Section 5.3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Writes proxies and invokes diffusion tools. ([source](https://arxiv.org/html/2612.11071v1), Introduction) |
| graphics_software | Unclear |  |
| tools | Perception models | Calls diffusion rendering and refinement models. ([source](https://arxiv.org/html/2612.11071v1), Figure 1) |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Uses executable proxies and rendered shots. ([source](https://arxiv.org/html/2612.11071v1), Introduction and Figure 1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T13:38:56+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 13:38:56 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T07:38:56-06:00", "primary_url": "https://arxiv.org/abs/2612.11071", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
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

### [VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image](https://arxiv.org/abs/2612.11034)
excluded | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Reconstruction
E2_NON_AGENTIC: the inspected abstract describes geometric refinement modules without establishing an agentic-system contribution.
Scope: E2_NON_AGENTIC: the inspected abstract describes geometric refinement modules without establishing an agentic-system contribution.
Limits: Provisional abstract-level exclusion; revisit if full text establishes an agent-facing representation or controller.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs scenes. ([source](https://arxiv.org/abs/2612.11034), Abstract) |
| input_form | Image | Uses one image. ([source](https://arxiv.org/abs/2612.11034), Abstract) |
| output | Graphics Artifact | Produces stable reconstructed scenes. ([source](https://arxiv.org/abs/2612.11034), Abstract) |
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
| representation | Geometry | Refines and settles meshes. ([source](https://arxiv.org/abs/2612.11034), Abstract) |

next_action: "Retain exclusion with abstract evidence."

Events: [{"type": "first_submission", "value": "2026-12-07T13:17:37+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 13:17:37 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T07:17:37-06:00", "primary_url": "https://arxiv.org/abs/2612.11034", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | None verified in this run |
| Static / Object | [WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning](https://arxiv.org/abs/2612.09051) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | [WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning](https://arxiv.org/abs/2612.09051) [late_discovery] |
| Static / Scene | [HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation](https://arxiv.org/abs/2612.11499) [late_discovery]; [AIR: Agentic Inverse Rendering of Indoor Lighting and Materials](https://arxiv.org/abs/2612.08726) [late_discovery] |
| Dynamic / Articulated assets | [PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation](https://arxiv.org/abs/2612.06124) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071) [late_discovery] |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | [WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning](https://arxiv.org/abs/2612.09051) [late_discovery] |
| Cross-category | [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is bounded by the documented queries, selected excerpts and access failures. Five retained papers have newly verified seven-day catch-up submissions; one additional candidate is excluded on abstract-level scope evidence.

Window: 2026-12-08T00:00:00-06:00 through 2026-12-08T14:01:20-06:00. Retrieval: 10 batches, 33 queries, 24 attempted opens, 88 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning | new_to_us_catch_up | first_submission 2026-12-05T11:22:23-06:00 (not_seen_in_supplied_history) |
| HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation | new_to_us_catch_up | first_submission 2026-12-07T11:05:07-06:00 (not_seen_in_supplied_history) |
| AIR: Agentic Inverse Rendering of Indoor Lighting and Materials | new_to_us_catch_up | first_submission 2026-12-05T03:29:04-06:00 (not_seen_in_supplied_history) |
| PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation | new_to_us_catch_up | first_submission 2026-12-03T11:31:07-06:00 (not_seen_in_supplied_history) |
| LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction | new_to_us_catch_up | first_submission 2026-12-07T07:38:56-06:00 (not_seen_in_supplied_history) |
| VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image | excluded | first_submission 2026-12-07T07:17:37-06:00 (not_seen_in_supplied_history) |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven categories reached; selective listing/method passages and six canonical histories, not exhaustive enumeration. |
| hugging_face | partial | Dated December 8 page blocked; main feed reached as discovery only, not publication-date authority. |
| openreview | blocked | Search URL inaccessible on initial attempt and one retry; indexed search results did not verify a new event. |
| official_venues | partial | StructSVG SIGGRAPH Asia presentation page reached; event schedule is not publication timing. ACM/CVF queries returned no fresh verified paper event. |
| project_author_lab | partial | HoloCode project reached; other author/repository results remain discovery signals. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-08T20:02:05+00:00 | search_query | agentic graphics 3D CAD generation December 8 2026 arxiv |
| [01](retrieval/01.json) | 2026-12-08T20:02:05+00:00 | search_query | agentic SVG diagram poster slide generation December 2026 |
| [01](retrieval/01.json) | 2026-12-08T20:02:05+00:00 | search_query | agentic procedural 3D object scene generation recent research |
| [01](retrieval/01.json) | 2026-12-08T20:02:05+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-08T20:02:05+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-08T20:02:05+00:00 | open | https://huggingface.co/papers/date/2026-12-08 |
| [01](retrieval/01.json) | 2026-12-08T20:02:05+00:00 | open | https://openreview.net/search?term=agentic%20graphics |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | search_query | site:arxiv.org "Dec" "2026" "agentic" "animation" |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | search_query | site:arxiv.org "Dec" "2026" "articulated" agent |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | search_query | site:arxiv.org "December 8" "2026" graphics agent |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | search_query | site:openreview.net agent graphics CAD 2026 |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | open | https://huggingface.co/papers |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | find | turn0view0 [find: Agent] |
| [02](retrieval/02.json) | 2026-12-08T20:02:12+00:00 | find | turn0view1 [find: Agent] |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | search_query | agentic physics simulation effects graphics benchmark December 2026 |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | search_query | agentic graphics SIGGRAPH Asia 2026 WoodCrafter AIR HoloCode |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | search_query | LLM graphics harness memory verifier rendering tools December 2026 |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | open | https://arxiv.org/abs/2612.09051 |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | open | https://arxiv.org/abs/2612.11499 |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | open | https://sa2026.conference-schedule.org/presentation/?id=papers_2622&sess=sess149 |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | find | turn0view0 [find: AIR] |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | find | turn1view2 [find: 3D] |
| [03](retrieval/03.json) | 2026-12-08T20:02:19+00:00 | find | turn1view1 [find: agent] |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | search_query | "VibeShaping" arxiv |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | search_query | "RoboSimReady" arxiv |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | search_query | "PlanSimArt" arxiv |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | search_query | "LynnReal-Omni 2.0" arxiv |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | open | https://arxiv.org/abs/2612.08726 |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | open | https://arxiv.org/html/2612.09051v1 |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | open | https://arxiv.org/html/2612.11499v1 |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | find | turn2view0 [find: Submission history] |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | find | turn2view1 [find: Submission history] |
| [04](retrieval/04.json) | 2026-12-08T20:02:27+00:00 | find | turn2view2 [find: StructSVG] |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | search_query | site:arxiv.org "8 Dec 2026" "agent" graphics |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | search_query | site:arxiv.org "8 Dec 2026" "CAD" |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | search_query | site:arxiv.org "8 Dec 2026" "SVG" |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | open | https://arxiv.org/html/2612.08726v1 |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | open | https://arxiv.org/abs/2612.06124 |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | find | turn3view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | find | turn3view1 [find: 3.1] |
| [05](retrieval/05.json) | 2026-12-08T20:02:36+00:00 | find | turn3view2 [find: 3.2] |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | search_query | "agentic" "graphics" "December 8, 2026" |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | search_query | "ManimAgent" "December" "2026" |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | search_query | "PosterMELD" new paper SVG agent |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | open | https://arxiv.org/html/2612.06124v1 |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | open | https://arxiv.org/abs/2612.11071 |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | find | turn4view1 [find: Submission history] |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | find | turn4view0 [find: ### 3.6] |
| [06](retrieval/06.json) | 2026-12-08T20:02:42+00:00 | find | turn3view2 [find: Given an] |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | search_query | site:arxiv.org "8 Dec 2026" "simulation" "agent" |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | search_query | site:arxiv.org "8 Dec 2026" "animation" |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | search_query | site:arxiv.org "8 Dec 2026" "revised" "3D" |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | open | https://arxiv.org/html/2612.11071v1 |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | open | https://arxiv.org/abs/2612.11034 |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | find | turn5view1 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | find | turn5view0 [find: 3.1] |
| [07](retrieval/07.json) | 2026-12-08T20:03:07+00:00 | find | turn4view0 [find: agent] |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | search_query | graphics agent benchmark reconstruction "December 2026" arxiv |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | search_query | "agentic" "rigging" "December" "2026" |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | search_query | "agentic" "SVG" "Dec" "2026" |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | find | turn6view0 [find: Omni-Director] |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | find | turn6view1 [find: Abstract] |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | find | turn6view1 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | find | turn3view2 [find: Refiner Agent] |
| [08](retrieval/08.json) | 2026-12-08T20:03:16+00:00 | find | turn6view2 [find: visualization] |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | search_query | "WoodCrafter" project |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | search_query | site:dl.acm.org "agentic" "2026" "ShaderAgent" |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | search_query | site:openaccess.thecvf.com "agent" "graphics" 2026 |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | open | https://holocode3d.github.io/ |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | find | turn6view0 [find: ### 6.6] |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | find | turn7view0 [find: simulation] |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | find | turn7view1 [find: agent] |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | find | turn1view0 [find: graphics] |
| [09](retrieval/09.json) | 2026-12-08T20:03:24+00:00 | find | turn3view2 [find: ### 3.3] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | search_query | "agentic" "3D" "2026-12-08" |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | search_query | "RoboCodeVerse" arxiv |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | search_query | "HoloCode" "revision" |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | search_query | site:openreview.net "graphics" "2026" agentic generation |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | open | https://openreview.net/search?term=agentic%20graphics |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn7view0 [find: RoboCodeVerse] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn6view0 [find: cross-shot] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn3view2 [find: SFT followed] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn5view0 [find: Training] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn6view1 [find: Our pipeline] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn2view0 [find: Authors:] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn2view1 [find: Authors:] |
| [10](retrieval/10.json) | 2026-12-08T20:03:32+00:00 | find | turn5view1 [find: Authors:] |

## Query-family coverage

- 2d: partial; journals 01, 05, 06, 08
- object: partial; journals 01, 07, 09, 10
- cad: partial; journals 01, 05
- scene: partial; journals 01, 03, 04, 05, 08, 09, 10
- articulation: partial; journals 02, 04, 07, 08, 10
- animation: partial; journals 02, 04, 06, 07
- simulation: partial; journals 03, 04, 07, 09
- benchmark: partial; journals 03, 08, 10
- harness: partial; journals 02, 03, 05, 06, 09, 10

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
- DAR-Dub: A Multi-Agent Director-Actor-Reviewer Framework for Scenario-level Emotionally Consistent Movie Dubbing: MM title lead only; scope may be audio rather than graphics. Primary method/date not checked.
- RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation: Primary RO listing supports an asset-generation lead; canonical history and method not opened before cap. Announcement date does not establish submission event.
- RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?: Search abstract only; fresh canonical history and method pending. Reported UTC Dec 1 time may fall on Chicago Nov 30, outside seven-day catch-up.
- InterPlay: Secondary lead describes simulation-guided video authoring; canonical history and method not checked.
- StructSVG: Tree-Graph Guided Multi-Agent Text-to-SVG Generation: Official presentation describes a graphics harness, but paper identity and publication history remain unresolved. Dec 4 presentation is not a paper event.
- Designing in Context: A Scene-Contextual 2D-to-3D Generative AI Pipeline for Conversational XR Space Design: Publisher search excerpt only; primary manuscript, date and scope not screened.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
