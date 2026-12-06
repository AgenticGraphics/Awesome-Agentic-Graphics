# Agentic Graphics daily report
Date: 2026-12-05 | Timezone: America/Chicago | As of: 2026-12-06T22:56:09.340791+00:00
partial browser-based same-day search; source coverage incomplete
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- 10 search batches and 24 attempted primary opens reached; selected method passages only. The historical Dec 5 window was searched on Dec 6.
- Dated HF Dec 5 and OpenReview search were blocked; HF root redirected to Dec 4. ACM primary access was blocked.
- Primary UTC histories determine Chicago event dates; announcement dates and daily-page dates do not. Search-index lag and partial category pages limit recall.
- Known events and seven-day catch-up are separated from older backlog. Prior unchecked leads remain unverified; frozen snapshot retained.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (6)

### [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Static / CAD, Datasets and Benchmarks; operations: Generation, Reconstruction
Interactive CAD benchmark exposes solver feedback during design; its isolated final grader is separate.
Scope: Interactive CAD benchmark exposes solver feedback during design; its isolated final grader is separate.
Limits: Final unseen-load grading is not an in-loop verifier.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Simulation | CAD reconstruction and structural design. ([source](https://arxiv.org/abs/2612.06015), Abstract) |
| input_form | Image, Document | Drawings and engineering standards specify tasks. ([source](https://arxiv.org/abs/2612.06015), Abstract) |
| output | Program, Graphics Artifact | Agents build parametric CAD scripts and geometry. ([source](https://arxiv.org/html/2612.06015v1), Section 3.1) |
| model_type | LLM | Benchmarks eleven language-model agents. ([source](https://arxiv.org/abs/2612.06015), Abstract) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Programmatic | Visible checks return engineering diagnostics. ([source](https://arxiv.org/html/2612.06015v1), Appendix F) |
| feedback_assessment | Binary, Diagnosis | Checks expose pass/fail and constraint failures. ([source](https://arxiv.org/html/2612.06015v1), Appendix F) |
| feedback_observation | Visual, Structural Scene State | Renders and constraint diagnostics inform edits. ([source](https://arxiv.org/html/2612.06015v1), Section 3.1; Appendix F) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Agents author parametric CAD code. ([source](https://arxiv.org/html/2612.06015v1), Section 3.1) |
| graphics_software | Unclear |  |
| tools | Graphics Operations, Solver Validator | Sandbox supports CAD and FEM calls. ([source](https://arxiv.org/html/2612.06015v1), Appendix C.1) |
| resources | Documentation & Rules | Tasks supply engineering standards. ([source](https://arxiv.org/abs/2612.06015), Abstract) |
| representation | Code, Geometry | Scripts materialize mechanical parts. ([source](https://arxiv.org/html/2612.06015v1), Section 3.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T16:26:33+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 16:26:33 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T10:26:33-06:00", "primary_url": "https://arxiv.org/abs/2612.06015", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/12.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [QAPT: Question-Aware Path Tracing for Vision-Language Models](https://arxiv.org/abs/2612.06237)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Static / Scene, Datasets and Benchmarks; operations: Other
Rendering infrastructure for visual criticism in iterative applications; demonstrated actions follow heuristics.
Scope: Rendering infrastructure for visual criticism in iterative applications; demonstrated actions follow heuristics.
Limits: VLM criticism does not establish VLM action planning.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Language, 3D Representation | Questions and rendered scenes drive sampling. ([source](https://arxiv.org/html/2612.06237v1), Sections 3 and 5.5) |
| output | Rendered Media | Produces question-adapted renders. ([source](https://arxiv.org/abs/2612.06237), Abstract) |
| model_type | VLM | Visual critic answers scene questions. ([source](https://arxiv.org/abs/2612.06237), Abstract) |
| model_training | Supervised Fine-Tuning | Sample-aware VLM is fine-tuned. ([source](https://arxiv.org/abs/2612.06237), Abstract) |
| planning | PO-1 | Applications use predefined motion and swap heuristics. ([source](https://arxiv.org/html/2612.06237v1), Section 5.5) |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Critic | VLM judges scene criteria during iteration. ([source](https://arxiv.org/html/2612.06237v1), Section 5.5) |
| feedback_assessment | Binary | Answers gate predefined application actions. ([source](https://arxiv.org/html/2612.06237v1), Section 5.5) |
| feedback_observation | Visual | Critic reads sampled renders. ([source](https://arxiv.org/html/2612.06237v1), Section 5.5) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Geometry, Pixels | Path tracing samples scene geometry. ([source](https://arxiv.org/abs/2612.06237), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T18:36:23+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 18:36:23 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T12:36:23-06:00", "primary_url": "https://arxiv.org/abs/2612.06237", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/12.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation](https://arxiv.org/abs/2612.04330)
scope_dependent | Medium | new_relative_to_snapshot
Application: Static / Scene, Dynamic / Articulated assets; operations: Reconstruction, Editing
An agent reconstructs and revises simulation scenes to support robotic rehearsal.
Scope: An agent reconstructs and revises simulation scenes to support robotic rehearsal.
Limits: Scoped self-review is not an independent collision oracle.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Simulation | Builds a sandbox for manipulation rehearsal. ([source](https://arxiv.org/abs/2612.04330), Abstract) |
| input_form | Image, 3D Representation | Uses RGB, depth, masks and robot state. ([source](https://arxiv.org/abs/2612.04330), Abstract) |
| output | Graphics Artifact | Constructs reusable articulated scenes. ([source](https://arxiv.org/abs/2612.04330), Abstract) |
| model_type | Unclear |  |
| model_training | Off-the-Shelf | Described as training-free. ([source](https://arxiv.org/abs/2612.04330), Abstract) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Replanning, Rollback, Regeneration | Failed reviews reset actions or rebuild scenes. ([source](https://arxiv.org/html/2612.04330v1), Section 2.3) |
| verifier | Self, Programmatic | Self-review precedes velocity and identity guards. ([source](https://arxiv.org/html/2612.04330v1), Section 2.3) |
| feedback_assessment | Binary, Diagnosis | Scoped verdict diagnoses action or scene error. ([source](https://arxiv.org/html/2612.04330v1), Section 2.3) |
| feedback_observation | Visual, Structural Scene State | Reviews cite renders and measurements. ([source](https://arxiv.org/html/2612.04330v1), Section 2.3) |
| memory_time | Long-Term Memory | Asset and skill pools support cross-episode reuse. ([source](https://arxiv.org/html/2612.04330v1), Section 2.4) |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Assets, Examples & Trajectories | Retains registered assets and reusable skills. ([source](https://arxiv.org/html/2612.04330v1), Section 2.4) |
| representation | Geometry, Dynamic State | Sandbox contains articulated scene and rollout state. ([source](https://arxiv.org/html/2612.04330v1), Sections 2.3–2.4) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-02T18:52:12+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 18:52:12 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T12:52:12-06:00", "primary_url": "https://arxiv.org/abs/2612.04330", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://arxiv.org/abs/2612.03411)
core | Medium | new_relative_to_snapshot
Application: Static / Object, Dynamic / Physical simulation and effects, Datasets and Benchmarks; operations: Generation, Editing
Coding agents improve a shared physics harness using development failures, then reuse its checks for later objects.
Scope: Coding agents improve a shared physics harness using development failures, then reuse its checks for later objects.
Limits: Development simulation is distinct from simulation-free asset validation.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Simulation | Creates physically typed everyday objects. ([source](https://arxiv.org/abs/2612.03411), Abstract) |
| input_form | Unclear |  |
| output | Program, Graphics Artifact | Part programs compile to simulation assets. ([source](https://arxiv.org/abs/2612.03411), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Rollback | Harness edits survive only regression checks. ([source](https://arxiv.org/html/2612.03411v1), Section 3.2) |
| verifier | Programmatic, Environment | Static checks and development rollouts guide repairs. ([source](https://arxiv.org/html/2612.03411v1), Sections 3.2–3.4) |
| feedback_assessment | Binary, Diagnosis | Failed tests and diagnostics trigger harness edits. ([source](https://arxiv.org/html/2612.03411v1), Section 3.2) |
| feedback_observation | Runtime, Visual | Development failures and videos guide revision. ([source](https://arxiv.org/html/2612.03411v1), Section 3.2) |
| memory_time | Long-Term Memory | Fixes persist across later objects. ([source](https://arxiv.org/abs/2612.03411), Abstract) |
| memory_reach | Unclear |  |
| action_type | Code/Script | Agent writes executable part programs. ([source](https://arxiv.org/abs/2612.03411), Abstract) |
| graphics_software | Unclear |  |
| tools | Static Validator, Solver Validator, Graphics Operations | Compilation checks precede development simulation. ([source](https://arxiv.org/html/2612.03411v1), Sections 3.2–3.4) |
| resources | Documentation & Rules | Shared stability rules retain improvements. ([source](https://arxiv.org/abs/2612.03411), Abstract) |
| representation | Code, Geometry, Dynamic State | Programs type bodies and couplings. ([source](https://arxiv.org/abs/2612.03411), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-02T08:43:31+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 08:43:31 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T02:43:31-06:00", "primary_url": "https://arxiv.org/abs/2612.03411", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene, Static / Scene; operations: Generation, Editing
A city-grounded agent plans camera routes and repairs simulation drafts before video generation.
Scope: A city-grounded agent plans camera routes and repairs simulation drafts before video generation.
Limits: Video evaluation is separate; world-model training does not establish agent fine-tuning.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation, Simulation | Drafts city scenarios for video simulation. ([source](https://arxiv.org/abs/2612.05086), Abstract) |
| input_form | Language, Image, Document | Queries combine imagery and city records. ([source](https://arxiv.org/html/2612.05086v1), Section 3, Module II) |
| output | Rendered Media | Generates scenario videos. ([source](https://arxiv.org/abs/2612.05086), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | PO-3 | Policy can skip, reorder and revisit modules. ([source](https://arxiv.org/html/2612.05086v1), Section 3, Module I) |
| workflow | Unclear |  |
| update_strategy | Regeneration, Replanning | Failed drafts prompt re-editing or upstream replanning. ([source](https://arxiv.org/html/2612.05086v1), Appendix A.5) |
| verifier | Critic, Programmatic, Self | Detectors, content critic and policy inspect drafts. ([source](https://arxiv.org/html/2612.05086v1), Appendix A.5) |
| feedback_assessment | Binary, Diagnosis | Failed checks select bounded repairs. ([source](https://arxiv.org/html/2612.05086v1), Appendix A.5) |
| feedback_observation | Visual | Drafts receive geometric and content checks. ([source](https://arxiv.org/html/2612.05086v1), Appendix A.5) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Pixels, Geometry | Geometric plans constrain image drafts. ([source](https://arxiv.org/html/2612.05086v1), Section 3, Module IV) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T06:39:10+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 06:39:10 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T00:39:10-06:00", "primary_url": "https://arxiv.org/abs/2612.05086", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image](https://arxiv.org/abs/2612.00969)
core | Medium | new_relative_to_snapshot
Application: Static / Scene, Dynamic / Physical simulation and effects; operations: Reconstruction, Editing
A visual agent reconstructs task-relevant objects, choosing bounded repairs and reverting poorer fits.
Scope: A visual agent reconstructs task-relevant objects, choosing bounded repairs and reverting poorer fits.
Limits: Taxonomy concerns lifting, not the separate robot-policy experiment.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Simulation | Lifts task objects into a physics scene. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| input_form | Image, Language, 3D Representation | Uses image, task, robot model and joints. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1, Figure S2) |
| output | Graphics Artifact | Builds simulation-ready scene objects. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| model_type | VLM | Multimodal lifting agent inspects check images. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| model_training | Unclear |  |
| planning | PO-2 | Fixed stages allow agent-selected corrective edits. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1, Figure S2) |
| workflow | Unclear |  |
| update_strategy | Local Patch, Regeneration, Rollback | Refits or replaces objects; worse IoU reverts. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| verifier | Self, Programmatic | Agent inspects images and IoU thresholds. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| feedback_assessment | Score, Diagnosis | Object IoU and stated reasons guide edits. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| feedback_observation | Visual | Mask-difference images reveal mismatches. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Scene changes occur through named tools. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Geometry, Pixels | Tool outputs update geometry and check images. ([source](https://arxiv.org/html/2612.00969v2), Appendix A.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-01T04:58:35+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 04:58:35 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-30T22:58:35-06:00", "primary_url": "https://arxiv.org/abs/2612.00969", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/10.json", "prior_event_status": "not_seen_in_supplied_history"}, {"type": "revision", "value": "2026-12-03T03:35:33+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 03:35:33 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T21:35:33-06:00", "primary_url": "https://arxiv.org/abs/2612.00969", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/10.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Previously reported events reverified (1)

### [AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly](https://arxiv.org/abs/2611.40798)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Articulated assets; operations: Generation
Previously reported articulated-assembly event rechecked; runtime validation and outer Skill improvement are distinct.
Scope: Previously reported articulated-assembly event rechecked; runtime validation and outer Skill improvement are distinct.
Limits: Fresh abstract/history check only; no new event found.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Assembles articulated parts. ([source](https://arxiv.org/abs/2611.40798), Abstract) |
| input_form | Image, 3D Representation | Consumes meshes, image and kinematic template. ([source](https://arxiv.org/abs/2611.40798), Abstract) |
| output | Structured Specification | Produces a valid URDF description. ([source](https://arxiv.org/abs/2611.40798), Abstract) |
| model_type | LLM | LLM Executor and Skill Evolver have distinct roles. ([source](https://arxiv.org/abs/2611.40798), Abstract) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Programmatic | Runtime script checks intermediate assembly. ([source](https://arxiv.org/abs/2611.40798), Abstract) |
| feedback_assessment | Diagnosis | Outer evaluator diagnostics guide Skill rewriting. ([source](https://arxiv.org/abs/2611.40798), Abstract) |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Evolver revises Skill checks and helper tools. ([source](https://arxiv.org/abs/2611.40798), Abstract) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-30T09:46:01+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 30 Nov 2026 09:46:01 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-30T03:46:01-06:00", "primary_url": "https://arxiv.org/abs/2611.40798", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/11.json", "prior_event_status": "already_seen"}]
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

### [EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments](https://arxiv.org/abs/2612.03496)
excluded | Low | new_relative_to_snapshot
Application: Dynamic / Physical simulation and effects; operations: Other
Abstract describes Gaussian physics and rendering infrastructure, without establishing an agentic graphics-authoring controller.
Scope: Abstract describes Gaussian physics and rendering infrastructure, without establishing an agentic graphics-authoring controller.
Limits: Selected primary passages only; uncoded fields remain Unclear.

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

next_action: "Retain exclusion with abstract evidence."

Events: [{"type": "first_submission", "value": "2026-12-02T09:40:22+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 09:40:22 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T03:40:22-06:00", "primary_url": "https://arxiv.org/abs/2612.03496", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | None verified in this run |
| Static / Object | [USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://arxiv.org/abs/2612.03411) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015) [late_discovery] |
| Static / Scene | [QAPT: Question-Aware Path Tracing for Vision-Language Models](https://arxiv.org/abs/2612.06237) [late_discovery]; [Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation](https://arxiv.org/abs/2612.04330) [late_discovery]; [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086) [late_discovery]; [WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image](https://arxiv.org/abs/2612.00969) [late_discovery] |
| Dynamic / Articulated assets | [Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation](https://arxiv.org/abs/2612.04330) [late_discovery]; [AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly](https://arxiv.org/abs/2611.40798) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086) [late_discovery] |
| Dynamic / Physical simulation and effects | [USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://arxiv.org/abs/2612.03411) [late_discovery]; [WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image](https://arxiv.org/abs/2612.00969) [late_discovery] |
| Datasets and Benchmarks | [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015) [late_discovery]; [QAPT: Question-Aware Path Tracing for Vision-Language Models](https://arxiv.org/abs/2612.06237) [late_discovery]; [USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://arxiv.org/abs/2612.03411) [late_discovery] |
| Cross-category | [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is bounded, with blocked HF/ACM/OpenReview checks. Six new-to-us seven-day catch-up records and one previously reported event were verified; one candidate was excluded.

Window: 2026-12-05T00:00:00-06:00 through 2026-12-06T00:00:00-06:00. Retrieval: 10 batches, 34 queries, 24 attempted opens, 184 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows | new_to_us_catch_up | first_submission 2026-12-03T10:26:33-06:00 |
| QAPT: Question-Aware Path Tracing for Vision-Language Models | new_to_us_catch_up | first_submission 2026-12-03T12:36:23-06:00 |
| Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation | new_to_us_catch_up | first_submission 2026-12-02T12:52:12-06:00 |
| EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments | excluded | first_submission 2026-12-02T03:40:22-06:00 |
| USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation | new_to_us_catch_up | first_submission 2026-12-02T02:43:31-06:00 |
| Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky | new_to_us_catch_up | first_submission 2026-12-03T00:39:10-06:00 |
| WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image | new_to_us_catch_up | first_submission 2026-11-30T22:58:35-06:00; revision 2026-12-02T21:35:33-06:00 |
| AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly | previously_reported_event_reverified | first_submission 2026-11-30T03:46:01-06:00 |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | GR/CV/AI/RO/HC category pages reached, selected abstracts and methods read; recent lists are partial. |
| hugging_face | partial | Dec 5 dated page blocked; root reached Dec 4 curation. |
| openreview | blocked | Search endpoint blocked; search queries yielded no verified new target-day event. |
| official_venues | blocked | ACM ShaderAgent primary page blocked; venue queries attempted. |
| project_author_lab | partial | USDCraft v2 official project reached; other project searches supply leads only. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-06T22:56:10+00:00 | search_query | agent graphics CAD Blender SVG "December 5" "2026" |
| [01](retrieval/01.json) | 2026-12-06T22:56:10+00:00 | search_query | "CADAgentBench" |
| [01](retrieval/01.json) | 2026-12-06T22:56:10+00:00 | search_query | agent graphics scientific figure scene recent December 2026 |
| [01](retrieval/01.json) | 2026-12-06T22:56:10+00:00 | open | https://arxiv.org/list/cs.GR/recent |
| [01](retrieval/01.json) | 2026-12-06T22:56:10+00:00 | open | https://arxiv.org/list/cs.CV/new |
| [01](retrieval/01.json) | 2026-12-06T22:56:10+00:00 | open | https://huggingface.co/papers/date/2026-12-05 |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | search_query | site:arxiv.org "5 Dec 2026" "agent" |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | search_query | site:arxiv.org "6 Dec 2026" graphics |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | search_query | agent articulated asset rig animation simulation December 2026 |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | search_query | site:openreview.net agent CAD graphics December 2026 |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | open | https://arxiv.org/list/cs.AI/recent |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | open | https://arxiv.org/list/cs.RO/recent |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | open | https://openreview.net/search?term=agentic%20graphics&content=all&source=all |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | find | turn12view1 [find: agent] |
| [02](retrieval/02.json) | 2026-12-06T22:56:20+00:00 | find | turn12view0 [find: Agent] |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | search_query | site:arxiv.org "5 Dec 2026" CAD animation graphics |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | search_query | site:arxiv.org "Rehearse Before You Act" |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | search_query | site:dl.acm.org "agent" "graphics" "2026" December |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | search_query | site:openreview.net "graphics" "2027" agent |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | open | https://huggingface.co/papers |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | open | https://dl.acm.org/doi/10.1145/3829340.3842164 |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | find | turn12view1 [find: Generation] |
| [03](retrieval/03.json) | 2026-12-06T22:56:31+00:00 | find | turn13view0 [find: Title:] |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | search_query | agent SVG diagram poster slide editable visual feedback recent |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | search_query | agent physical simulation particle effects deformable world December 2026 |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | search_query | site:arxiv.org "2026-12-05" "agent" graphics |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | open | https://arxiv.org/abs/2612.06015 |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | open | https://arxiv.org/abs/2612.06237 |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | find | turn14view0 [find: CADAgent] |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | find | turn12view1 [find: Rehearse] |
| [04](retrieval/04.json) | 2026-12-06T22:56:38+00:00 | find | turn12view0 [find: QAPT] |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | search_query | "5 Dec 2026" "agentic" graphics paper |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | search_query | "Rehearse Before You Act" "scene" |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | search_query | "agent" "CAD" "December 5, 2026" paper |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | open | https://arxiv.org/html/2612.06015v1 |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | open | https://arxiv.org/html/2612.06237v1 |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | find | turn15view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | find | turn15view1 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-06T22:56:48+00:00 | find | turn12view1 [find: scene] |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | search_query | "USDCraft v2" paper |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | search_query | "Seoul World Model 2" |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | search_query | "WorldLifter" arxiv |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | search_query | "agent" "December 5" "2026" scene reconstruction paper |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | open | https://arxiv.org/abs/2612.04330 |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | open | https://arxiv.org/abs/2612.03496 |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | find | turn16view0 [find: in-loop] |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | find | turn16view1 [find: agentic] |
| [06](retrieval/06.json) | 2026-12-06T22:56:59+00:00 | find | turn14view0 [find: USDCraft] |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | search_query | site:arxiv.org "5 Dec 2026" "3D" |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | search_query | site:arxiv.org "5 Dec 2026" "video" agent |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | search_query | site:arxiv.org agent benchmark world auditing verification December 2026 |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | open | https://arxiv.org/html/2612.04330v1 |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | open | https://arxiv.org/abs/2612.03411 |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | find | turn17view0 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | find | turn17view0 [find: Abstract:] |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | find | turn17view1 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | find | turn17view1 [find: Abstract:] |
| [07](retrieval/07.json) | 2026-12-06T22:57:08+00:00 | find | turn16view1 [find: Layout Design] |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | search_query | graphics agent memory replanning tool interface feedback program synthesis recent |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | search_query | site:arxiv.org "5 Dec 2026" "simulation" |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | search_query | site:arxiv.org "5 Dec 2026" "SVG" OR "poster" OR "slides" |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | open | https://arxiv.org/abs/2612.05086 |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | open | https://arxiv.org/html/2612.03411v1 |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | find | turn18view1 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | find | turn18view0 [find: reusable] |
| [08](retrieval/08.json) | 2026-12-06T22:57:15+00:00 | find | turn16view0 [find: https://] |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | search_query | site:arxiv.org "5 Dec 2026" "Blender" |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | search_query | site:arxiv.org "6 Dec 2026" "CAD" |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | search_query | site:openreview.net "USDCraft" OR "CADAgentBench" |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | search_query | "SceneSmith" "December 2026" |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | open | https://arxiv.org/html/2612.05086v1 |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | open | https://arxiv.org/abs/2612.00969 |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | find | turn19view0 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | find | turn19view0 [find: Abstract:] |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | find | turn19view1 [find: harness] |
| [09](retrieval/09.json) | 2026-12-06T22:57:23+00:00 | find | turn18view0 [find: 3.2] |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | search_query | "5 Dec 2026" "graphics" paper agent |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | search_query | "5 December 2026" "agentic" "paper" |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | search_query | site:arxiv.org "5 Dec 2026" "revised" |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | open | https://arxiv.org/html/2612.00969v2 |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | open | https://nvlabs.github.io/USDCraft/v2/ |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | open | https://arxiv.org/list/cs.HC/recent |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | open | https://arxiv.org/abs/2611.40798 |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | find | turn20view1 [find: Submission history] |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | find | turn20view0 [find: Module IV] |
| [10](retrieval/10.json) | 2026-12-06T22:57:32+00:00 | find | turn19view1 [find: simulation-free] |
| [11](retrieval/11.json) | 2026-12-06T22:59:05+00:00 | find | https://arxiv.org/abs/2611.40798 [find: Submission history] |
| [11](retrieval/11.json) | 2026-12-06T22:59:05+00:00 | find | https://arxiv.org/html/2612.00969v2 [find: agent] |
| [11](retrieval/11.json) | 2026-12-06T22:59:05+00:00 | find | https://arxiv.org/html/2612.05086v1 [find: agent] |
| [11](retrieval/11.json) | 2026-12-06T22:59:05+00:00 | find | https://arxiv.org/html/2612.04330v1 [find: review] |
| [11](retrieval/11.json) | 2026-12-06T22:59:05+00:00 | find | https://arxiv.org/abs/2611.40798 [find: Abstract] |
| [12](retrieval/12.json) | 2026-12-06T22:59:13+00:00 | find | https://arxiv.org/html/2612.00969v2 [find: IoU] |
| [12](retrieval/12.json) | 2026-12-06T22:59:13+00:00 | find | https://arxiv.org/abs/2612.06015 [find: Abstract] |
| [12](retrieval/12.json) | 2026-12-06T22:59:13+00:00 | find | https://arxiv.org/abs/2612.06237 [find: Abstract] |
| [12](retrieval/12.json) | 2026-12-06T22:59:13+00:00 | find | https://arxiv.org/abs/2612.03411 [find: Abstract] |

## Query-family coverage

- 2d: partial; journals 01, 04, 08
- object: partial; journals 01, 06, 07, 10
- cad: partial; journals 01, 03, 05, 09, 12
- scene: partial; journals 01, 03, 05, 06, 09
- articulation: partial; journals 02, 10
- animation: partial; journals 02, 03, 07, 10
- simulation: partial; journals 02, 04, 05, 06, 07, 08, 11
- benchmark: partial; journals 01, 03, 07
- harness: partial; journals 02, 04, 05, 06, 08, 09, 10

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
- ShaderAgent publisher date check: Fresh ACM open blocked; ShaderAgent publication event remains unresolved.
- ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation: Primary search lead; canonical history and method not opened within cap.
- ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes: Primary search lead; benchmark and authoring-loop scope need reading.
- VideoBanana: Agentic Multi-Turn Conversational Video Editing: Search discovery only; needs primary history and method.
- HarnessTax: How Much Does the Harness Matter for Coding Agents?: Category listing lead; scope and history await primary screening.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
