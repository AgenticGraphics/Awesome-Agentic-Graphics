# Agentic Graphics daily report
Date: 2026-12-10 | Timezone: America/Chicago | As of: 2026-12-10T14:00:12-06:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- December 10 covers 00:00:00 through 14:00:12 CST, the actual start time; retrieval does not extend event eligibility.
- One live pass reached 10 search batches, 30 queries and 24 primary-open attempts in 77 seconds; the six-minute allowance was not padded. Selected excerpts and indexing delays limit recall.
- All nine query families and five source families were attempted. All seven arXiv category pages were reached; CV recent displayed only the first 50 of 243 target-date entries.
- Dated HF and OpenReview search pages were inaccessible. HF main feed and official venue/repository pages were reached; AHa-3D project exposed only a loading shell.
- Six papers were freshly screened plus one unresolved repository signal. Five records contain new-to-us seven-day events; HoloCode and RoboCodeVerse v1 were previously reported. Further plausible leads remain queued.
- Frozen October 15 snapshot retained; Tools labels are provisional and source memory wording is inconsistent. Offline evaluation does not establish an in-loop verifier.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (5)

### [AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim](https://arxiv.org/abs/2612.15487)
core | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Reconstruction, Editing
Agents reconstruct rooms with targeted visual checks and numerical fitting tools.
Scope: Agents reconstruct rooms with targeted visual checks and numerical fitting tools.
Limits: Selected passages only; static reconstruction does not establish dynamic authoring. Project page returned a JavaScript shell.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs rooms. ([source](https://arxiv.org/html/2612.15487v1), Section 4.1) |
| input_form | Image, Video | Accepts photos or video frames. ([source](https://arxiv.org/html/2612.15487v1), Section 4.1) |
| output | Program, Graphics Artifact | Python builds a Blender room. ([source](https://arxiv.org/html/2612.15487v1), Section 4.1) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Sequential | Initialization precedes geometry and appearance stages. ([source](https://arxiv.org/html/2612.15487v1), Section 4.1) |
| update_strategy | Local Patch | Fits object poses and lighting. ([source](https://arxiv.org/html/2612.15487v1), Abstract) |
| verifier | Self, Programmatic | Code ranks errors; agent judges proposed fits. ([source](https://arxiv.org/html/2612.15487v1), Sections 4.1–4.3) |
| feedback_assessment | Ranking, Binary | Error priorities and accept/reject decisions guide refinement. ([source](https://arxiv.org/html/2612.15487v1), Abstract; Section 4.1) |
| feedback_observation | Visual | X-Ray exposes depth and boundary discrepancies. ([source](https://arxiv.org/html/2612.15487v1), Abstract) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Agents write a Python scene program. ([source](https://arxiv.org/html/2612.15487v1), Section 4.1) |
| graphics_software | Unclear |  |
| tools | Perception models, Solver Validator | Pi3X/SAM supply geometry; solvers fit parameters. ([source](https://arxiv.org/html/2612.15487v1), Sections 4.1–4.3) |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Scene code, reference points and renders coexist. ([source](https://arxiv.org/html/2612.15487v1), Section 4.1; Algorithm 1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-09T18:58:34+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 9 Dec 2026 18:58:34 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-09T12:58:34-06:00", "primary_url": "https://arxiv.org/abs/2612.15487", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction](https://arxiv.org/abs/2612.15179)
core | Medium | new_relative_to_snapshot
Application: Datasets and Benchmarks, Static / Scene; operations: Reconstruction
A real-scan benchmark separates base-model performance from reconstruction-harness components.
Scope: A real-scan benchmark separates base-model performance from reconstruction-harness components.
Limits: Cells describe the default reconstruction setup. Five evaluation dimensions and human/VLM studies are offline evaluation, not default in-loop verifiers.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs indoor scenes. ([source](https://arxiv.org/html/2612.15179v1), Section 3.1) |
| input_form | Image | Posed photos are supplied. ([source](https://arxiv.org/html/2612.15179v1), Section 3.1) |
| output | Graphics Artifact | Delivers an editable Blender file. ([source](https://arxiv.org/html/2612.15179v1), Section 3.1) |
| model_type | VLM | Benchmarks vision-language reconstruction agents. ([source](https://arxiv.org/html/2612.15179v1), Abstract) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Blender MCP exposes Python execution and scene queries. ([source](https://arxiv.org/html/2612.15179v1), Appendix A.3.2) |
| graphics_software | Agent-Adapted | Blender is controlled through an MCP adapter. ([source](https://arxiv.org/html/2612.15179v1), Appendix A.3.2) |
| tools | Execution Utilities, Graphics Operations | Tools inspect scenes and execute Blender code. ([source](https://arxiv.org/html/2612.15179v1), Appendix A.3.2) |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Code builds objects with rendered appearance. ([source](https://arxiv.org/html/2612.15179v1), Section 3.1; Appendix A.3.2) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-09T15:45:46+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 9 Dec 2026 15:45:46 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-09T09:45:46-06:00", "primary_url": "https://arxiv.org/abs/2612.15179", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: ["Harness variants differ; no single planning, memory or verifier label is assigned across all variants."]

### [Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering](https://arxiv.org/abs/2612.14084)
core | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Reconstruction, Editing
A coordinator, fitting specialists and reviewer reconstruct scene programs with differentiable rendering.
Scope: A coordinator, fitting specialists and reviewer reconstruct scene programs with differentiable rendering.
Limits: Selected system and tool passages only; no claim of reproduced numerical results or independently verified physical validity.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs room structure and appearance. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |
| input_form | Image | Fits scene elements to photographs. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |
| output | Program | Coordinator writes the scene program. ([source](https://arxiv.org/html/2612.14084v1), Section 3, Coordinator agent) |
| model_type | VLM | VLM agents call parameter-fitting tools. ([source](https://arxiv.org/html/2612.14084v1), Section 2, Agents with gradient-based optimization) |
| model_training | Unclear |  |
| planning | PO-2 | Fixed roles use generated task cards. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |
| workflow | Graph-Structured | Coordinator dispatches element-specific cards to specialists and reviewer. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |
| update_strategy | Local Patch | Agents revise structure; fitting changes parameters. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |
| verifier | Critic | A reviewer judges specialist results. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Agents write programs and invoke fitting tools. ([source](https://arxiv.org/html/2612.14084v1), Sections 2–3) |
| graphics_software | Agent-Adapted | A falcor2 MCP server exposes renderer operations. ([source](https://arxiv.org/html/2612.14084v1), Appendix E) |
| tools | Solver Validator | Differentiable path tracing fits scene parameters. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Scene programs are fitted against captured photos. ([source](https://arxiv.org/html/2612.14084v1), Section 3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-08T23:21:57+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 8 Dec 2026 23:21:57 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-08T17:21:57-06:00", "primary_url": "https://arxiv.org/abs/2612.14084", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation](https://arxiv.org/abs/2612.13330)
core | Medium | new_relative_to_snapshot
Application: 2D Graphics; operations: Generation, Editing
Chart-code workers repair typed execution failures before delivery.
Scope: Chart-code workers repair typed execution failures before delivery.
Limits: Execution success does not imply chart correctness. Visual verification is proposed future work; the inspected system blocks image inspection.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Generates chart programs. ([source](https://arxiv.org/html/2612.13330v1), Abstract) |
| input_form | Language | Requests specify chart intent. ([source](https://arxiv.org/html/2612.13330v1), Abstract) |
| output | Program, Rendered Media | Delivers code after chart creation. ([source](https://arxiv.org/html/2612.13330v1), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | PO-2 | Fixed routing contains generated task plans. ([source](https://arxiv.org/html/2612.13330v1), Framework, Code generation) |
| workflow | Parallel, Graph-Structured | Concurrent isolated workers feed a synthesizer. ([source](https://arxiv.org/html/2612.13330v1), Framework, Code generation) |
| update_strategy | Regeneration, Replanning | Retries escalate to a simplified plan. ([source](https://arxiv.org/html/2612.13330v1), Reliability loop and minimal verified scaffold) |
| verifier | Programmatic | Ordered gates check and execute code. ([source](https://arxiv.org/html/2612.13330v1), Harness gates) |
| feedback_assessment | Binary, Diagnosis | Failure codes trigger typed repairs. ([source](https://arxiv.org/html/2612.13330v1), Harness gates) |
| feedback_observation | Runtime | Execution failures guide new attempts. ([source](https://arxiv.org/html/2612.13330v1), Harness gates) |
| memory_time | Short-Term Memory | Earlier failure summaries enter later rounds. ([source](https://arxiv.org/html/2612.13330v1), Reliability loop and minimal verified scaffold) |
| memory_reach | Local Memory | Workers use isolated contexts. ([source](https://arxiv.org/html/2612.13330v1), Framework, Code generation) |
| action_type | Code/Script | Workers implement chart code. ([source](https://arxiv.org/html/2612.13330v1), Framework, Code generation) |
| graphics_software | Unclear |  |
| tools | Execution Utilities, Static Validator | Separate-process execution follows static checks. ([source](https://arxiv.org/html/2612.13330v1), Harness gates) |
| resources | Unclear |  |
| representation | Code, Pixels | Programs must produce a chart artifact. ([source](https://arxiv.org/html/2612.13330v1), Harness gates) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-08T15:03:10+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 8 Dec 2026 15:03:10 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-08T09:03:10-06:00", "primary_url": "https://arxiv.org/abs/2612.13330", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](https://arxiv.org/abs/2612.10470)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Articulated assets; operations: Generation
A coding model refines articulated assets using simulator operability feedback.
Scope: A coding model refines articulated assets using simulator operability feedback.
Limits: Fresh v2 abstract/history check only; method changes between versions were not compared. Prior v1 is preserved as already seen.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Constructs articulated assets. ([source](https://arxiv.org/abs/2612.10470), Abstract) |
| input_form | Unclear |  |
| output | Program, Graphics Artifact | Each asset is a program. ([source](https://arxiv.org/abs/2612.10470), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Environment | Simulator checks operability during refinement. ([source](https://arxiv.org/abs/2612.10470), Abstract) |
| feedback_assessment | Score | Quantitative feedback guides iteration. ([source](https://arxiv.org/abs/2612.10470), Abstract) |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | A coding model writes asset programs. ([source](https://arxiv.org/abs/2612.10470), Abstract) |
| graphics_software | Unclear |  |
| tools | Solver Validator | Simulation verifies asset operation. ([source](https://arxiv.org/abs/2612.10470), Abstract) |
| resources | Unclear |  |
| representation | Code, Geometry | Programs define articulated objects. ([source](https://arxiv.org/abs/2612.10470), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T07:01:27+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 07:01:27 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T01:01:27-06:00", "primary_url": "https://arxiv.org/abs/2612.10470", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "already_seen"}, {"type": "revision", "value": "2026-12-08T22:06:58+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 8 Dec 2026 22:06:58 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-08T16:06:58-06:00", "primary_url": "https://arxiv.org/abs/2612.10470", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Previously reported events reverified (1)

### [HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation](https://arxiv.org/abs/2612.11499)
core | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Reconstruction, Editing
An arranger, geometry binder and render-guided refiner construct editable scene code.
Scope: An arranger, geometry binder and render-guided refiner construct editable scene code.
Limits: Fresh method check of an already reported website event. Training rewards are distinct from inference feedback; model weights and datasets were not independently tested.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Builds object layouts and geometry. ([source](https://arxiv.org/html/2612.11499v1), Abstract) |
| input_form | Image | Uses an image and localization cues. ([source](https://arxiv.org/html/2612.11499v1), Abstract) |
| output | Program, Graphics Artifact | Produces executable scene scripts. ([source](https://arxiv.org/html/2612.11499v1), Abstract) |
| model_type | VLM | Arranger uses vision-language reasoning. ([source](https://arxiv.org/html/2612.11499v1), Abstract) |
| model_training | Supervised Fine-Tuning, RL Post-Training | Code supervision precedes GRPO training. ([source](https://arxiv.org/html/2612.11499v1), Section 3.3; Appendix A) |
| planning | Unclear |  |
| workflow | Sequential | Arrangement precedes binding and refinement. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1) |
| update_strategy | Local Patch | Refiner changes object transforms. ([source](https://arxiv.org/html/2612.11499v1), Appendix B, Refiner Agent Prompt) |
| verifier | Self | Refiner combines diagnosis and correction. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1.3) |
| feedback_assessment | Diagnosis | Visual mismatches become code-level edits. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1.3) |
| feedback_observation | Visual | Refiner compares input and rendered images. ([source](https://arxiv.org/html/2612.11499v1), Section 3.1.3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Agents output Blender Python. ([source](https://arxiv.org/html/2612.11499v1), Appendix B) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Assets | Modeler retrieves object geometry. ([source](https://arxiv.org/html/2612.11499v1), Abstract) |
| representation | Code, Geometry, Pixels | Code binds meshes and renders feedback. ([source](https://arxiv.org/html/2612.11499v1), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T17:05:07+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 17:05:07 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T11:05:07-06:00", "primary_url": "https://arxiv.org/abs/2612.11499", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "already_seen"}]
Taxonomy deltas: []

## date_unresolved (0)

## unresolved (13)

### [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary verification pending.
Scope: Official repository has a technical-report link and multimodal SVG examples; report method and release history were not read within the cap. Agentic scope and publication event remain unverified.
Limits: Official repository has a technical-report link and multimodal SVG examples; report method and release history were not read within the cap. Agentic scope and publication event remain unverified.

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
| 2D Graphics | [Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation](https://arxiv.org/abs/2612.13330) [late_discovery] |
| Static / Object | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim](https://arxiv.org/abs/2612.15487) [late_discovery]; [AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction](https://arxiv.org/abs/2612.15179) [late_discovery]; [Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering](https://arxiv.org/abs/2612.14084) [late_discovery]; [HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation](https://arxiv.org/abs/2612.11499) [already_reported] |
| Dynamic / Articulated assets | [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](https://arxiv.org/abs/2612.10470) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | None verified in this run |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | [AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction](https://arxiv.org/abs/2612.15179) [late_discovery] |
| Cross-category | [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) [unresolved]; [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is bounded and incomplete. Four newly encountered papers and one newly verified revision belong to seven-day catch-up; HoloCode and RoboCodeVerse v1 are known events.

Window: 2026-12-10T00:00:00-06:00 through 2026-12-10T14:00:12-06:00. Retrieval: 10 batches, 30 queries, 24 attempted opens, 77 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim | new_to_us_catch_up | first_submission 2026-12-09T12:58:34-06:00 (not_seen_in_supplied_history) |
| AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction | new_to_us_catch_up | first_submission 2026-12-09T09:45:46-06:00 (not_seen_in_supplied_history) |
| Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering | new_to_us_catch_up | first_submission 2026-12-08T17:21:57-06:00 (not_seen_in_supplied_history) |
| HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation | previously_reported_event_reverified | first_submission 2026-12-07T11:05:07-06:00 (already_seen) |
| Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation | new_to_us_catch_up | first_submission 2026-12-08T09:03:10-06:00 (not_seen_in_supplied_history) |
| RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation | new_to_us_catch_up | first_submission 2026-12-07T01:01:27-06:00 (already_seen); revision 2026-12-08T16:06:58-06:00 (not_seen_in_supplied_history) |
| Qwen-SVG | unresolved |  |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven category surfaces reached; selected excerpts only. CV recent exposed first 50 of 243 target-date announcements. Submission histories checked for six candidates; announcement dates are not event dates. |
| hugging_face | partial | Dated daily URL blocked. Main feed reached and dated Dec 10; selected excerpts/search results only, not exhaustive feed screening. Curation dates do not establish paper events. |
| openreview | partial | Search URL blocked; site search returned older PDF excerpts. No fresh forum history verified. |
| official_venues | partial | StructSVG presentation and CVF searches reached; proceedings not enumerated. Presentation dates are not publication dates. |
| project_author_lab | partial | Qwen-SVG repository reached; AHa-3D project returned a JavaScript loading shell. Repository activity does not date a paper. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-10T20:00:49+00:00 | search_query | agentic graphics SVG CAD Blender "December 10" "2026" |
| [01](retrieval/01.json) | 2026-12-10T20:00:49+00:00 | search_query | agentic 3D modeling scene generation recent arxiv December 2026 |
| [01](retrieval/01.json) | 2026-12-10T20:00:49+00:00 | search_query | multi-agent scientific figure SVG slide generation arxiv December 2026 |
| [01](retrieval/01.json) | 2026-12-10T20:00:49+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-10T20:00:49+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-10T20:00:49+00:00 | open | https://huggingface.co/papers/date/2026-12-10 |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | search_query | agentic CAD articulated asset animation simulation "Dec" "2026" arxiv |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | search_query | site:openreview.net graphics agent CAD scene 2026 |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | search_query | site:dl.acm.org 2026 agentic graphics SVG |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | open | https://huggingface.co/papers |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | find | turn0view0 [find: Title:] |
| [02](retrieval/02.json) | 2026-12-10T20:00:56+00:00 | find | turn0view1 [find: Title:] |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | search_query | "2026-12-10" "agent" "graphics" arxiv |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | search_query | "AgentReconArena" |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | search_query | "Qwen-SVG" site:github.com/QwenLM |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | open | https://arxiv.org/abs/2612.15179 |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | find | turn0view0 [find: agent] |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | find | turn1view3 [find: Qwen] |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | find | turn1view0 [find: graphics] |
| [03](retrieval/03.json) | 2026-12-10T20:01:04+00:00 | find | turn1view1 [find: simulation] |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | search_query | site:arxiv.org "agent" "10 Dec 2026" Blender CAD SVG |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | search_query | "AHa-3D" |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | search_query | "Execution-Verified Multiagent Pipelines" |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | open | https://arxiv.org/abs/2612.15487 |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | open | https://arxiv.org/abs/2612.14084 |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | open | https://arxiv.org/abs/2612.11499 |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | find | turn2view3 [find: Submission history] |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | find | turn2view0 [find: agent] |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | find | turn2view1 [find: agent] |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | find | turn2view2 [find: agent] |
| [04](retrieval/04.json) | 2026-12-10T20:01:14+00:00 | find | turn1view3 [find: ###] |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | search_query | site:arxiv.org "10 Dec 2026" "CAD" |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | search_query | site:arxiv.org "10 Dec 2026" "animation" "agent" |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | search_query | site:openreview.net "2026" "agentic" "graphics" |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | open | https://arxiv.org/html/2612.15487v1 |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | open | https://arxiv.org/html/2612.15179v1 |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | open | https://arxiv.org/abs/2612.13330 |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | find | turn3view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | find | turn3view1 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-10T20:01:22+00:00 | find | turn3view2 [find: Submission history] |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | search_query | agentic physics simulation authoring particle effects recent December 2026 |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | search_query | agent harness graphics benchmark "2026-12-10" |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | search_query | site:sa2026.conference-schedule.org "agent" |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | open | https://arxiv.org/html/2612.14084v1 |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | open | https://arxiv.org/html/2612.11499v1 |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | open | https://arxiv.org/html/2612.13330v1 |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | find | turn4view0 [find: 4.1] |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | find | turn4view1 [find: A.3.2] |
| [06](retrieval/06.json) | 2026-12-10T20:01:30+00:00 | find | turn4view2 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | search_query | site:sa2026.conference-schedule.org "StructSVG" |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | search_query | site:openaccess.thecvf.com 2026 agentic CAD reconstruction |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | search_query | site:github.com agentic graphics "2026-12-10" |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | open | https://github.com/QwenLM/Qwen-SVG |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | open | https://sa2026.conference-schedule.org/presentation/?id=papers_2622&sess=sess149 |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | open | https://arxiv.org/abs/2612.10470 |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | find | turn4view0 [find: Initialization.] |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | find | turn4view1 [find: All reported runs] |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | find | turn5view0 [find: tool] |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | find | turn5view1 [find: Refiner Agent] |
| [07](retrieval/07.json) | 2026-12-10T20:01:40+00:00 | find | turn5view2 [find: four gates] |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | search_query | site:arxiv.org "Dec 10" "2026" "scene" "agentic" |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | search_query | "Articraft" "December 2026" revision |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | search_query | "ManimAgent" "December 2026" |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | open | https://kevinxu02.github.io/real2sim-indoor-site/aha3d/ |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | find | turn6view2 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | find | turn5view0 [find: 3.1] |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | find | turn5view0 [find: accept] |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | find | turn5view2 [find: OrchestratorAgent] |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | find | turn5view2 [find: Reliability loop] |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | find | turn6view0 [find: paper] |
| [08](retrieval/08.json) | 2026-12-10T20:01:49+00:00 | find | turn6view1 [find: Description] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | search_query | "agentic" "graphics" "December 10, 2026" |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | search_query | "CAD" "agent" "Dec 2026" site:arxiv.org/abs |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | search_query | "animation" "agent" "Dec 2026" site:arxiv.org/abs |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn5view0 [find: ## 3] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn5view0 [find: optimiz] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn4view0 [find: agent accepts] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn4view1 [find: Default harness] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn5view1 [find: 3.2] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn6view2 [find: Abstract:] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn1view3 [find: AHa] |
| [09](retrieval/09.json) | 2026-12-10T20:01:56+00:00 | find | turn0view1 [find: Showing] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | search_query | site:arxiv.org "agentic" "10 Dec 2026" revision |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | search_query | site:huggingface.co/papers/date/2026-12-10 graphics CAD agent |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | search_query | "Program2Video" "Programmatic Discovery of Physical Dynamics" |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn5view0 [find: coordinator] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn5view0 [find: gradient] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn4view0 [find: frozen] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn4view1 [find: Task.] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn5view1 [find: GRPO] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn5view2 [find: truncation] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn1view3 [find: Dec 10] |
| [10](retrieval/10.json) | 2026-12-10T20:02:05+00:00 | find | turn6view0 [find: agent] |

## Query-family coverage

- 2d: partial; journals 01, 03, 04, 07, 08, 10
- object: partial; journals 01, 04, 09
- cad: partial; journals 01, 02, 04, 05, 07, 09
- scene: partial; journals 01, 04, 07, 08
- articulation: partial; journals 02, 06, 07, 08
- animation: partial; journals 02, 03, 05, 06, 08, 09, 10
- simulation: partial; journals 02, 03, 06, 10
- benchmark: partial; journals 02, 03, 04, 05, 06, 09, 10
- harness: partial; journals 02, 03, 04, 05, 06, 07, 08, 09, 10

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
- StructSVG: Tree-Graph Guided Multi-Agent Text-to-SVG Generation: Venue description freshly reached; canonical manuscript and publication event remain unresolved. Schedule is not publication history.
- Designing in Context: A Scene-Contextual 2D-to-3D Generative AI Pipeline for Conversational XR Space Design: Publisher search excerpt only; primary manuscript, date and scope not screened.
- Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation: Primary category passage establishes a visual-program lead; canonical history and full scope not checked before the open cap.
- Programmatic Discovery of Physical Dynamics (AutoSim): Canonical search result describes iterative simulator programming, but the primary history and method were not opened. Fresh screening pending.
- How Mazda and OpenAI are rethinking automotive design with Astra: Official search result describes iterative CAD/simulation work and gives December 9 as a date only. Research paper identity and timezone-resolved release event unestablished; retain as a signal.
- WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis: Primary RO listing title only; graphics auditing scope and canonical submission history remain unchecked.
- AppCards visualization application proposal (listing lead): Primary HC excerpt describes agent-ready specifications for visualization applications. Canonical identity, event and method remain unchecked.
- Qwen-SVG: Official repository and report link reached; paper method and timezone-resolved release event unverified.
- Coding2Anything: HF daily title lead only; canonical identity, scope and history unchecked at the cap.
- Meshy Agent Desktop App: Syndicated commercial announcement; official research identity and primary event not checked.
- RobotArena∞ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring: RO category lead; graphics scope and canonical history not checked.
- Spatial++: Investigations in Embodied Interaction Configurations for Co-Creating with Real-Time Generative AI: HC category lead; canonical history and graphics authoring scope unchecked.
- SOLA: Text-Based Animated Vector Graphics Generation with Agentic Orchestration: Older OpenReview PDF search lead; canonical forum identity/history not verified.
- SparseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control: Secondary search excerpt only; canonical identity/date and animation scope unchecked.
- PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation: Secondary paper excerpt only; primary history and scene-generation controller unchecked within cap.
- AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation: Secondary abstract lead; primary history and whether the method is agentic remain unchecked.

## Previously reported identity signals

These search-returned identities match supplied history. Their events were not freshly reverified and are not new discoveries.

- ParticleGen: A Multi-Agent System for Particle Effects Generation (arXiv 2608.00629).
- Figures as Programs: Recursive Generation of Editable Scientific Figures (arXiv 2609.01006).
- Text2Sim: Agentic Physics-Based Simulation Generation with Distilled Expertise (arXiv 2609.36593).
- DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation (arXiv 2612.06105).

## Known source rediscoveries

- CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference: HF Dec 10 curation rediscovery does not establish a new submission/revision.
- PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation: Search returned a known identity; no fresh canonical event check.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
