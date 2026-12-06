# Agentic Graphics daily report
Date: 2026-12-04 | Timezone: America/Chicago | As of: 2026-12-06T22:52:37.997199+00:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Bounded live pass: 10 search batches and 24 attempted primary opens; returned excerpts and selected method passages, not exhaustive archives.
- Current category pages show Dec 4 announcements; primary submission histories determine Chicago event dates. Full historical Dec 4 window was searched retrospectively on Dec 6.
- OpenReview returned a loading shell; venue coverage was a workshop page plus publisher queries, not complete proceedings. Search indexes may lag; recall is not guaranteed.
- Seven-day catch-up is separated from older backlog. Unchecked prior leads remain unverified; no snapshot refresh.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (7)

### [Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures](https://arxiv.org/abs/2612.05044)
core | Medium | new_relative_to_snapshot
Application: 2D Graphics, Datasets and Benchmarks; operations: Reconstruction
Reconstructs raster figures into editable slide objects using planned tasks, geometric fitting and iterative visual criticism.
Scope: Reconstructs raster figures into editable slide objects using planned tasks, geometric fitting and iterative visual criticism.
Limits: Selected primary passages read; remaining taxonomy fields are Unclear rather than inferred.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Reconstructs scientific figures. ([source](https://arxiv.org/abs/2612.05044), Abstract) |
| input_form | Image | Accepts raster figures. ([source](https://arxiv.org/abs/2612.05044), Abstract) |
| output | Graphics Artifact | Produces editable PowerPoint objects. ([source](https://arxiv.org/abs/2612.05044), Abstract) |
| model_type | VLM | VLM plans tasks and critiques overlays. ([source](https://arxiv.org/abs/2612.05044), Abstract) |
| model_training | Unclear |  |
| planning | PO-2 | Generated task groups route through fixed reconstruction branches. ([source](https://arxiv.org/html/2612.05044v1), Section 3.1) |
| workflow | Graph-Structured | Category branches merge into layered assembly. ([source](https://arxiv.org/html/2612.05044v1), Section 3, overview) |
| update_strategy | Local Patch | Critic targets particular points, paths and parts. ([source](https://arxiv.org/html/2612.05044v1), Section 3.2) |
| verifier | Critic | VLM critic reviews geometric overlays. ([source](https://arxiv.org/html/2612.05044v1), Section 3.2) |
| feedback_assessment | Diagnosis, Binary | Targeted changes repeat until accepted or capped. ([source](https://arxiv.org/html/2612.05044v1), Section 3.2) |
| feedback_observation | Visual | Overlays are compared with source crops. ([source](https://arxiv.org/html/2612.05044v1), Section 3.2) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Layouts, Pixels | Raster inputs become native slide elements. ([source](https://arxiv.org/abs/2612.05044), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T05:48:28+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 05:48:28 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T23:48:28-06:00", "primary_url": "https://arxiv.org/abs/2612.05044", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/03.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes](https://arxiv.org/abs/2612.03734)
core | Medium | new_relative_to_snapshot
Application: Static / Scene, Static / Object; operations: Reconstruction
Builds separate scene assets from measured inventories, revisiting source geometry after failed verification.
Scope: Builds separate scene assets from measured inventories, revisiting source geometry after failed verification.
Limits: Selected primary passages read; remaining taxonomy fields are Unclear rather than inferred.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs separate scene assets. ([source](https://arxiv.org/abs/2612.03734), Abstract) |
| input_form | Image, 3D Representation | Uses calibrated images and aligned Gaussian scene. ([source](https://arxiv.org/html/2612.03734v1), Section 3) |
| output | Graphics Artifact | Produces editable object meshes. ([source](https://arxiv.org/abs/2612.03734), Abstract) |
| model_type | VLM | Prompted visual experts build and audit inventories. ([source](https://arxiv.org/html/2612.03734v1), Section 3.1) |
| model_training | Off-the-Shelf | Experts are prompted rather than separately trained. ([source](https://arxiv.org/html/2612.03734v1), Section 3.1) |
| planning | PO-2 | Fixed stages contain generated object construction plans. ([source](https://arxiv.org/html/2612.03734v1), Section 3.1) |
| workflow | Unclear |  |
| update_strategy | Local Patch, Regeneration | Placement errors adjust transforms; mesh errors regenerate. ([source](https://arxiv.org/html/2612.03734v1), Section 3.2.2 correction) |
| verifier | Critic, Programmatic | VLM review combines with applicable size checks. ([source](https://arxiv.org/html/2612.03734v1), Section 3.2.2 joint verification) |
| feedback_assessment | Binary, Diagnosis | Failed checks identify placement, box or mesh errors. ([source](https://arxiv.org/html/2612.03734v1), Section 3.2.2) |
| feedback_observation | Visual, Structural Scene State | Source renders and measured dimensions guide corrections. ([source](https://arxiv.org/html/2612.03734v1), Section 3.2.2) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Experts call measurement, rendering and alignment tools. ([source](https://arxiv.org/html/2612.03734v1), Section 3) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Geometry, Learned State | Meshes and shared Gaussian scene support reconstruction. ([source](https://arxiv.org/abs/2612.03734), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-02T12:29:08+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 12:29:08 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T06:29:08-06:00", "primary_url": "https://arxiv.org/abs/2612.03734", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/03.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Physical simulation and effects, Dynamic / Animation and temporal scene, Datasets and Benchmarks; operations: Generation
PhysVideo compares requested physics with simulations and measured video motion to choose program repair or rerendering.
Scope: PhysVideo compares requested physics with simulations and measured video motion to choose program repair or rerendering.
Limits: Selected primary passages read; remaining taxonomy fields are Unclear rather than inferred.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Simulation, Animation | Produces physically specified video. ([source](https://arxiv.org/abs/2612.03471), Abstract) |
| input_form | Language | Tasks specify requested physical quantities. ([source](https://arxiv.org/html/2612.03471v1), Section 3.5) |
| output | Rendered Media | Delivers video and a physics bill. ([source](https://arxiv.org/abs/2612.03471), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Regeneration | Edits wrong programs or renders another seed. ([source](https://arxiv.org/html/2612.03471v1), Section 3.5) |
| verifier | Programmatic, Critic | Motion measurements and frozen VLM gate judge outputs. ([source](https://arxiv.org/html/2612.03471v1), Sections 3.4–3.5) |
| feedback_assessment | Diagnosis, Binary | Reconciliation identifies mismatches and acceptance. ([source](https://arxiv.org/html/2612.03471v1), Section 3.5) |
| feedback_observation | Visual, Structural Scene State | Tracked motion is compared with simulated values. ([source](https://arxiv.org/html/2612.03471v1), Sections 3.4–3.5) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Agent can simulate, render or finish. ([source](https://arxiv.org/html/2612.03471v1), Section 3.5) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Dynamic State, Pixels | Scene programs drive simulation and generated frames. ([source](https://arxiv.org/html/2612.03471v1), Section 3.5) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-02T09:23:51+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 09:23:51 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T03:23:51-06:00", "primary_url": "https://arxiv.org/abs/2612.03471", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation](https://arxiv.org/abs/2612.04915)
core | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Generation, Editing
Expands Gaussian worlds with panorama and world consistency checks that trigger localized repair or shorter exploration steps.
Scope: Expands Gaussian worlds with panorama and world consistency checks that trigger localized repair or shorter exploration steps.
Limits: Selected primary passages read; remaining taxonomy fields are Unclear rather than inferred.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Builds explorable 3D worlds. ([source](https://arxiv.org/abs/2612.04915), Abstract) |
| input_form | Language, Image | Starts from text or an image. ([source](https://arxiv.org/abs/2612.04915), Abstract) |
| output | Graphics Artifact | Produces an expanded Gaussian world. ([source](https://arxiv.org/abs/2612.04915), Abstract) |
| model_type | VLM | VLM reviews panoramas and world renders. ([source](https://arxiv.org/html/2612.04915v1), Sections 3.2–3.3) |
| model_training | Off-the-Shelf | Described as training-free. ([source](https://arxiv.org/abs/2612.04915), Abstract) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Candidate Selection | Repairs inconsistent objects and keeps passing expansions. ([source](https://arxiv.org/html/2612.04915v1), Sections 3.2–3.4) |
| verifier | Critic, Programmatic | VLM review and far-field PSNR threshold gate expansion. ([source](https://arxiv.org/html/2612.04915v1), Section 3.3) |
| feedback_assessment | Binary, Diagnosis | Checks reject inconsistencies and feed defects into edit prompts. ([source](https://arxiv.org/html/2612.04915v1), Section 3.2) |
| feedback_observation | Visual | Compares crops, panoramas and route renders. ([source](https://arxiv.org/html/2612.04915v1), Sections 3.2–3.3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Learned State, Pixels | Gaussian world and rendered panoramas. ([source](https://arxiv.org/abs/2612.04915), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T03:37:11+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 03:37:11 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T21:37:11-06:00", "primary_url": "https://arxiv.org/abs/2612.04915", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Cross-category, Datasets and Benchmarks; operations: Reconstruction
Uses sample-specific program search over perception tools, with intermediate hypothesis checks; relevant enabling harness rather than general asset authoring.
Scope: Uses sample-specific program search over perception tools, with intermediate hypothesis checks; relevant enabling harness rather than general asset authoring.
Limits: Selected primary passages read; remaining taxonomy fields are Unclear rather than inferred.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Image, Video, Language | Images or videos plus task instructions. ([source](https://arxiv.org/html/2612.06322v1), Section 3) |
| output | Program | Executed program trace adapts to each input. ([source](https://arxiv.org/html/2612.06322v1), Section 3.1) |
| model_type | Unclear |  |
| model_training | Off-the-Shelf | Uses unmodified coding agents. ([source](https://arxiv.org/html/2612.06322v1), Section 3.2) |
| planning | Unclear |  |
| workflow | Sequential | Actions append to the executed trace. ([source](https://arxiv.org/html/2612.06322v1), Section 3.1) |
| update_strategy | Unclear |  |
| verifier | Self, Programmatic | Agent checks hypotheses; validator checks output format. ([source](https://arxiv.org/html/2612.06322v1), Sections 3.1–3.2) |
| feedback_assessment | Unclear |  |
| feedback_observation | Visual, Runtime | Agent inspects generated images and execution observations. ([source](https://arxiv.org/html/2612.06322v1), Section 3) |
| memory_time | Short-Term Memory | Within-sample history persists; each container starts fresh. ([source](https://arxiv.org/html/2612.06322v1), Sections 3.1–3.2) |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Executes shell/Python and perception methods. ([source](https://arxiv.org/html/2612.06322v1), Section 3.2) |
| graphics_software | Unclear |  |
| tools | Perception models, Execution Utilities | Existing perception models and I/O helpers. ([source](https://arxiv.org/html/2612.06322v1), Section 3.2) |
| resources | Documentation & Rules | Tool descriptions and coordinate conventions supplied. ([source](https://arxiv.org/html/2612.06322v1), Section 3.2) |
| representation | Unclear |  |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T18:59:57+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 18:59:57 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T12:59:57-06:00", "primary_url": "https://arxiv.org/abs/2612.06322", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://arxiv.org/abs/2612.02018)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Datasets and Benchmarks, Dynamic / Animation and temporal scene; operations: Auditing, Generation
Benchmarks controllable video pipelines through three levels of agent-authored Blender previsualization.
Scope: Benchmarks controllable video pipelines through three levels of agent-authored Blender previsualization.
Limits: Abstract and official repository search evidence only; offline benchmark evaluation is not encoded as an in-loop verifier.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Benchmarks animated 3D proxies. ([source](https://arxiv.org/abs/2612.02018), Abstract) |
| input_form | Language, Image, Video | Tasks cover three input modalities. ([source](https://arxiv.org/abs/2612.02018), Abstract) |
| output | Program, Graphics Artifact, Rendered Media | Code agents create executable scenes and proxy animations. ([source](https://arxiv.org/abs/2612.02018), Abstract) |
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
| action_type | Code/Script | Code agents construct Blender scenes. ([source](https://arxiv.org/abs/2612.02018), Abstract) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Geometry, Dynamic State, Pixels | Scene code and animated proxies condition video. ([source](https://arxiv.org/abs/2612.02018), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-01T15:19:48+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 15:19:48 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-01T09:19:48-06:00", "primary_url": "https://arxiv.org/abs/2612.02018", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/11.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation
Learns a director that verifies generated shots before accepting them into story memory.
Scope: Learns a director that verifies generated shots before accepting them into story memory.
Limits: Abstract-level technical screening; verifier implementation and cross-run memory unestablished. Audio is outside the current input codebook.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Generates multi-shot audiovisual stories. ([source](https://arxiv.org/abs/2612.01798), Abstract) |
| input_form | Unclear |  |
| output | Rendered Media | Outputs long audiovisual sequences. ([source](https://arxiv.org/abs/2612.01798), Abstract) |
| model_type | Unclear |  |
| model_training | Supervised Fine-Tuning, RL Post-Training | Director uses demonstrations then GRPO. ([source](https://arxiv.org/abs/2612.01798), Abstract) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Candidate Selection, Regeneration | Director accepts or repairs generated candidates. ([source](https://arxiv.org/abs/2612.01798), Abstract) |
| verifier | Unclear |  |
| feedback_assessment | Binary | Only quality-screened accepted shots enter trusted memory. ([source](https://arxiv.org/abs/2612.01798), Abstract) |
| feedback_observation | Unclear |  |
| memory_time | Short-Term Memory | Accepted shots inform subsequent story shots. ([source](https://arxiv.org/abs/2612.01798), Abstract) |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Unclear |  |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-01T13:35:30+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 13:35:30 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-01T07:35:30-06:00", "primary_url": "https://arxiv.org/abs/2612.01798", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/11.json", "prior_event_status": "not_seen_in_supplied_history"}, {"type": "revision", "value": "2026-12-02T08:06:45+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 2 Dec 2026 08:06:45 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T02:06:45-06:00", "primary_url": "https://arxiv.org/abs/2612.01798", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/11.json", "prior_event_status": "not_seen_in_supplied_history"}]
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

### [EditableWorlds: Editing Infinite Diffusion Worlds Without Retraining](https://arxiv.org/abs/2612.05581)
excluded | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Editing
Abstract describes persistent regional diffusion edits and replayable history, but does not establish an agentic decision-and-feedback controller.
Scope: Abstract describes persistent regional diffusion edits and replayable history, but does not establish an agentic decision-and-feedback controller.
Limits: Abstract-level exclusion from agentic core; full method not read, so no claim that all agentic use is absent.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Language | Natural-language edits. ([source](https://arxiv.org/abs/2612.05581), Abstract) |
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
| representation | Pixels | Terrain and image-canvas editing are evaluated. ([source](https://arxiv.org/abs/2612.05581), Abstract) |

next_action: "Retain exclusion with abstract evidence."

Events: [{"type": "first_submission", "value": "2026-12-03T12:32:47+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 12:32:47 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T06:32:47-06:00", "primary_url": "https://arxiv.org/abs/2612.05581", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | [Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures](https://arxiv.org/abs/2612.05044) [late_discovery] |
| Static / Object | [Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes](https://arxiv.org/abs/2612.03734) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes](https://arxiv.org/abs/2612.03734) [late_discovery]; [Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation](https://arxiv.org/abs/2612.04915) [late_discovery] |
| Dynamic / Articulated assets | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471) [late_discovery]; [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://arxiv.org/abs/2612.02018) [late_discovery]; [GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798) [late_discovery] |
| Dynamic / Physical simulation and effects | [Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471) [late_discovery] |
| Datasets and Benchmarks | [Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures](https://arxiv.org/abs/2612.05044) [late_discovery]; [Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471) [late_discovery]; [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322) [late_discovery]; [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://arxiv.org/abs/2612.02018) [late_discovery] |
| Cross-category | [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322) [late_discovery]; [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is bounded and includes a nonfunctional OpenReview listing. Seven relevant recent papers were verified as catch-up; one diffusion-editing paper was excluded from the agentic core.

Window: 2026-12-04T00:00:00-06:00 through 2026-12-05T00:00:00-06:00. Retrieval: 10 batches, 30 queries, 24 attempted opens, 91 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures | new_to_us_catch_up | first_submission 2026-12-02T23:48:28-06:00 |
| Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes | new_to_us_catch_up | first_submission 2026-12-02T06:29:08-06:00 |
| Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics | new_to_us_catch_up | first_submission 2026-12-02T03:23:51-06:00 |
| Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation | new_to_us_catch_up | first_submission 2026-12-02T21:37:11-06:00 |
| EditableWorlds: Editing Infinite Diffusion Worlds Without Retraining | excluded | first_submission 2026-12-03T06:32:47-06:00 |
| Agentic Geometric Perception | new_to_us_catch_up | first_submission 2026-12-03T12:59:57-06:00 |
| PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization | new_to_us_catch_up | first_submission 2026-12-01T09:19:48-06:00 |
| GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation | new_to_us_catch_up | first_submission 2026-12-01T07:35:30-06:00; revision 2026-12-02T02:06:45-06:00 |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven category pages reached; selected passages and eight candidates screened. Announcement dates are not submission dates. |
| hugging_face | partial | Dec 4 dated daily page reached; selected matches inspected, curation dates not accepted as paper events. |
| openreview | partial | ICLR 2027 endpoint returned only loading shell; searches returned older papers. |
| official_venues | partial | SIGGRAPH Asia workshop page reached; ACM searches did not establish new primary publication events. |
| project_author_lab | partial | Splagent official project reached; other project/repository search signals remain leads. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-06T22:52:52+00:00 | search_query | agentic graphics Blender CAD SVG "December 4" "2026" |
| [01](retrieval/01.json) | 2026-12-06T22:52:52+00:00 | search_query | agent graphics scientific figure 3D scene latest December 2026 |
| [01](retrieval/01.json) | 2026-12-06T22:52:52+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-06T22:52:52+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-06T22:52:52+00:00 | open | https://huggingface.co/papers/date/2026-12-04 |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | search_query | site:arxiv.org "4 Dec 2026" agent graphics |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | search_query | agent articulated rig animation physical simulation December 2026 paper |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | search_query | site:openreview.net agent graphics CAD 2026 |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | open | https://openreview.net/group?id=ICLR.cc/2027/Conference |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | find | turn0view0 [find: Title:] |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | find | turn0view2 [find: Agent] |
| [02](retrieval/02.json) | 2026-12-06T22:52:59+00:00 | find | turn0view1 [find: Agent] |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | search_query | site:arxiv.org "4 Dec 2026" "CAD" |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | search_query | site:arxiv.org "4 Dec 2026" "agentic" |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | search_query | site:arxiv.org "PrevisWorld" OR "GenViC" OR "Simulate, Render, Measure" |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | open | https://siga26.agentic-graphics.com/ |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | open | https://arxiv.org/abs/2612.05044 |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | open | https://arxiv.org/abs/2612.03734 |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | find | turn0view0 [find: agent] |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | find | turn0view2 [find: GenViC] |
| [03](retrieval/03.json) | 2026-12-06T22:53:07+00:00 | find | turn0view2 [find: Previs] |
| [04](retrieval/04.json) | 2026-12-06T22:53:15+00:00 | search_query | site:arxiv.org "December 4" "2026" "graphics" |
| [04](retrieval/04.json) | 2026-12-06T22:53:15+00:00 | search_query | site:arxiv.org "GenViC" |
| [04](retrieval/04.json) | 2026-12-06T22:53:15+00:00 | search_query | site:arxiv.org "PrevisWorld" |
| [04](retrieval/04.json) | 2026-12-06T22:53:15+00:00 | open | https://arxiv.org/html/2612.05044v1 |
| [04](retrieval/04.json) | 2026-12-06T22:53:15+00:00 | open | https://arxiv.org/html/2612.03734v1 |
| [04](retrieval/04.json) | 2026-12-06T22:53:15+00:00 | open | https://arxiv.org/abs/2612.03471 |
| [04](retrieval/04.json) | 2026-12-06T22:53:15+00:00 | find | turn0view2 [find: ###] |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | search_query | site:openreview.net "agent" "Blender" |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | search_query | site:dl.acm.org "agentic" "2026" "December" |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | search_query | site:arxiv.org "4 Dec 2026" "benchmark" "graphics" |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | open | https://xuqianren.github.io/Splagent/ |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | open | https://arxiv.org/html/2612.03471v1 |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | find | turn3view0 [find: Critic-guided refinement.] |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | find | turn3view1 [find: Joint verification.] |
| [05](retrieval/05.json) | 2026-12-06T22:53:23+00:00 | find | turn1view0 [find: graphics] |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | search_query | site:arxiv.org "agent" "SVG" "Dec 2026" |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | search_query | site:arxiv.org "CAD" "Dec 2026" |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | search_query | site:arxiv.org "agent" "benchmark" "Dec 2026" graphics |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | open | https://arxiv.org/abs/2612.04915 |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | open | https://arxiv.org/abs/2612.05581 |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | find | turn4view1 [find: 3.5 Reconciliation] |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | find | turn3view0 [find: 3.1 Localization] |
| [06](retrieval/06.json) | 2026-12-06T22:53:34+00:00 | find | turn3view1 [find: 3.1 Scene] |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | search_query | "PrevisWorld" agentic video |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | search_query | "GenViC" audio video |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | search_query | "agentic" "graphics" "2026-12-04" |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | open | https://arxiv.org/html/2612.04915v1 |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | open | https://arxiv.org/abs/2612.06322 |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | find | turn5view0 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | find | turn5view1 [find: Abstract:] |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | find | turn5view1 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-06T22:53:41+00:00 | find | turn1view1 [find: Agentic] |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | search_query | "QAPT" "rendering" |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | search_query | site:arxiv.org "4 Dec 2026" "simulation" "agent" |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | search_query | site:arxiv.org "4 Dec 2026" "figure" |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | open | https://arxiv.org/html/2612.06322v1 |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | find | turn6view1 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | find | turn6view1 [find: Abstract:] |
| [08](retrieval/08.json) | 2026-12-06T22:53:47+00:00 | find | turn6view0 [find: verification] |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | search_query | site:arxiv.org "December 2026" agent mesh material shader |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | search_query | site:arxiv.org "4 Dec 2026" "revision" graphics |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | search_query | site:openreview.net "agentic graphics" "2026" |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | find | turn6view0 [find: ### 3] |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | find | turn7view0 [find: ### 3] |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | find | turn3view0 [find: D.1 Baseline] |
| [09](retrieval/09.json) | 2026-12-06T22:54:02+00:00 | find | turn7view1 [find: Title:] |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | search_query | site:arxiv.org "5 Dec 2026" graphics agent |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | search_query | "BlenderGym" "December 2026" agent |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | search_query | "Articraft" "December 2026" CAD agent |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | search_query | site:dl.acm.org "ShaderAgent" |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | open | https://arxiv.org/abs/2612.02018 |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | open | https://arxiv.org/abs/2612.01798 |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | find | turn6view0 [find: diagnos] |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | find | turn7view0 [find: harness provides] |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | find | turn8view0 [find: Title:] |
| [10](retrieval/10.json) | 2026-12-06T22:54:10+00:00 | find | turn8view1 [find: agent] |
| [11](retrieval/11.json) | 2026-12-06T22:54:17+00:00 | find | turn9view0 [find: Submission history] |
| [11](retrieval/11.json) | 2026-12-06T22:54:17+00:00 | find | turn9view0 [find: Abstract:] |
| [11](retrieval/11.json) | 2026-12-06T22:54:17+00:00 | find | turn9view1 [find: Submission history] |
| [11](retrieval/11.json) | 2026-12-06T22:54:17+00:00 | find | turn9view1 [find: Abstract:] |
| [11](retrieval/11.json) | 2026-12-06T22:54:17+00:00 | find | turn6view0 [find: candidate panorama] |
| [11](retrieval/11.json) | 2026-12-06T22:54:17+00:00 | find | turn7view0 [find: toolbox] |
| [12](retrieval/12.json) | 2026-12-06T22:54:22+00:00 | find | turn6view0 [find: VLM] |
| [12](retrieval/12.json) | 2026-12-06T22:54:22+00:00 | find | turn7view0 [find: tools] |
| [12](retrieval/12.json) | 2026-12-06T22:54:22+00:00 | find | turn3view1 [find: Correction and fallback.] |
| [12](retrieval/12.json) | 2026-12-06T22:54:22+00:00 | find | turn5view0 [find: Abstract:] |

## Query-family coverage

- 2d: partial; journals 01, 04, 05, 06, 08, 09
- object: partial; journals 01, 07, 08, 09, 12
- cad: partial; journals 01, 03, 06, 10
- scene: partial; journals 01, 04, 05, 06, 07, 11, 12
- articulation: partial; journals 02, 10
- animation: partial; journals 02, 03, 04, 07, 10, 11
- simulation: partial; journals 02, 05, 08
- benchmark: partial; journals 03, 04, 05, 06, 10, 11
- harness: partial; journals 02, 03, 05, 07, 08, 09, 10, 11, 12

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
- QAPT: Question-Aware Path Tracing for Vision-Language Models: Primary search result; canonical history and agentic scenario details not opened within cap.
- CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows: Secondary discovery; resolve canonical paper and event history.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
