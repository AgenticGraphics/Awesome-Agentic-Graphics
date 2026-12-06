# Agentic Graphics daily report
Date: 2026-12-06 | Timezone: America/Chicago | As of: 2026-12-06T23:00:35.362663+00:00
partial browser-based same-day search; source coverage incomplete
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Live bounded pass reached 10 search batches and 24 primary-open attempts before the six-minute ceiling; selected excerpts and methods only, with no recall guarantee.
- Dec 6 is partial through its actual run-start as-of clock. Current arXiv category pages still announce Dec 4; submission histories, not announcements, govern event dates.
- HF Dec 6 and ACM primary opens failed; OpenReview returned a loading shell; DuetCrafter project open failed. Six category pages were reached; eess.IV was not opened in this pass.
- Two seven-day catch-up records are separate from three older-backlog resolutions. Prior unchecked leads and prior exclusions remain preserved, and frozen snapshot status is unchanged.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (2)

### [ArticuLatent: Grounding Articulation in Generative Latent Space](https://arxiv.org/abs/2612.04937)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Dynamic / Articulated assets; operations: Generation
Visual tool use constructs kinematic prompts for a learned articulator; submission validation is narrower than motion verification.
Scope: Visual tool use constructs kinematic prompts for a learned articulator; submission validation is narrower than motion verification.
Limits: Decoder training is not evidence of agent fine-tuning; no physical motion verifier established.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Grounds part articulation. ([source](https://arxiv.org/abs/2612.04937), Abstract) |
| input_form | 3D Representation | Agent receives a textured mesh. ([source](https://arxiv.org/html/2612.04937v1), Section 6.5) |
| output | Structured Specification, Graphics Artifact | Agent specifies kinematics for geometric decoding. ([source](https://arxiv.org/html/2612.04937v1), Sections 3.1 and 6.5) |
| model_type | VLM | Visual agent inspects meshes and supplies prompts. ([source](https://arxiv.org/html/2612.04937v1), Section 3.1) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Programmatic | Invalid structured submissions return errors. ([source](https://arxiv.org/html/2612.04937v1), Section 6.5) |
| feedback_assessment | Binary, Diagnosis | Submission checker reports missing or invalid fields. ([source](https://arxiv.org/html/2612.04937v1), Section 6.5) |
| feedback_observation | Visual, Runtime | Agent can render views and receive validation errors. ([source](https://arxiv.org/html/2612.04937v1), Section 6.5) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call, Code/Script | Agent runs geometry scripts and submits through tools. ([source](https://arxiv.org/html/2612.04937v1), Section 6.5) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Geometry, Pixels | Mesh coordinates and rendered views support kinematic reasoning. ([source](https://arxiv.org/html/2612.04937v1), Section 6.5) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T04:01:52+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 04:01:52 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-02T22:01:52-06:00", "primary_url": "https://arxiv.org/abs/2612.04937", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation](https://arxiv.org/abs/2612.06105)
core | Medium | new_relative_to_snapshot
Application: Static / Object; operations: Generation, Editing
Hybrid object construction combines procedural parts, native generated meshes and relation-dependent geometric repairs.
Scope: Hybrid object construction combines procedural parts, native generated meshes and relation-dependent geometric repairs.
Limits: Native generator distillation does not establish agent post-training. Official project open failed.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Builds complex part-structured assets. ([source](https://arxiv.org/abs/2612.06105), Abstract) |
| input_form | Image | Starts from an object reference image. ([source](https://arxiv.org/html/2612.06105v1), Section 3) |
| output | Graphics Artifact | Produces textured assemblies. ([source](https://arxiv.org/html/2612.06105v1), Section 11, Algorithm 1) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | PO-2 | Agent selects parts and routes within defined assembly stages. ([source](https://arxiv.org/html/2612.06105v1), Sections 3.3 and 11) |
| workflow | Graph-Structured, Parallel | Independent branches execute under component dependencies. ([source](https://arxiv.org/html/2612.06105v1), Section 3.3) |
| update_strategy | Local Patch | Alignment and deformation repair inter-part contact. ([source](https://arxiv.org/html/2612.06105v1), Sections 3.2–3.3) |
| verifier | Self | Orchestrator inspects assembly renders before acceptance. ([source](https://arxiv.org/html/2612.06105v1), Section 3.3) |
| feedback_assessment | Binary | Rendered checks decide acceptance or further iteration. ([source](https://arxiv.org/html/2612.06105v1), Section 3.3) |
| feedback_observation | Visual | Assembly renders guide subsequent decisions. ([source](https://arxiv.org/html/2612.06105v1), Section 3.3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Routes parts to scripts or generated meshes and invokes geometric tools. ([source](https://arxiv.org/html/2612.06105v1), Section 3.3) |
| graphics_software | Unclear |  |
| tools | Graphics Operations | Contact alignment and ARAP edit generated meshes. ([source](https://arxiv.org/html/2612.06105v1), Section 3.2) |
| resources | Unclear |  |
| representation | Geometry, Layouts | Component graph records placement and attachment relations. ([source](https://arxiv.org/html/2612.06105v1), Section 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T17:22:03+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 17:22:03 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T11:22:03-06:00", "primary_url": "https://arxiv.org/abs/2612.06105", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Older backlog (outside seven-day catch-up) (3)

### [ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation](https://arxiv.org/abs/2611.36315)
core | Medium | new_relative_to_snapshot
Application: Static / Scene, Dynamic / Animation and temporal scene, Datasets and Benchmarks; operations: Reconstruction, Editing
Gold-subset agent corrections become reusable detectors, repairs and narrow visual questions for scalable proxy reconstruction.
Scope: Gold-subset agent corrections become reusable detectors, repairs and narrow visual questions for scalable proxy reconstruction.
Limits: Older backlog, outside seven-day lane. Human guidance belongs to gold-harness development, not every production clip.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Animation | Reconstructs editable temporal proxies. ([source](https://arxiv.org/abs/2611.36315), Abstract) |
| input_form | Video | Pairs real clips with proxies. ([source](https://arxiv.org/abs/2611.36315), Abstract) |
| output | Graphics Artifact | Produces frame-aligned 4D scenes. ([source](https://arxiv.org/abs/2611.36315), Abstract) |
| model_type | LLM, VLM | Language agents edit while visual models answer narrow questions. ([source](https://arxiv.org/html/2611.36315v1), Section 4.3) |
| model_training | Off-the-Shelf | Harness consolidation adds no model weights. ([source](https://arxiv.org/html/2611.36315v1), Section 4.2) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Regeneration, Rollback | Detectors trigger edits or layer rebuilds; worse repairs revert. ([source](https://arxiv.org/html/2611.36315v1), Section 4.2) |
| verifier | Human, Critic, Programmatic | Gold construction uses human/model feedback and measurable detectors. ([source](https://arxiv.org/html/2611.36315v1), Sections 4.1–4.2) |
| feedback_assessment | Diagnosis | Observed defects select targeted repairs. ([source](https://arxiv.org/html/2611.36315v1), Section 4.2) |
| feedback_observation | Visual, Structural Scene State | Overlays and alignment measures guide reconstruction. ([source](https://arxiv.org/html/2611.36315v1), Section 4.1) |
| memory_time | Long-Term Memory | Reusable repairs persist across clips. ([source](https://arxiv.org/html/2611.36315v1), Section 4.2) |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Examples & Trajectories, Documentation & Rules | Gold examples calibrate questions and reusable repair rules. ([source](https://arxiv.org/html/2611.36315v1), Section 4.2) |
| representation | Geometry, Dynamic State | Proxies contain typed objects and camera trajectories. ([source](https://arxiv.org/abs/2611.36315), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-26T16:07:23+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 26 Nov 2026 16:07:23 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-26T10:07:23-06:00", "primary_url": "https://arxiv.org/abs/2611.36315", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes](https://arxiv.org/abs/2611.36206)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Static / Scene, Datasets and Benchmarks; operations: Reconstruction, Editing
A scene benchmark includes agentic data construction with bounded corrections and a reusable solution library.
Scope: A scene benchmark includes agentic data construction with bounded corrections and a reusable solution library.
Limits: Older backlog. Taxonomy describes construction workflow; final benchmark scoring is separate from its agent feedback.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Benchmarks code-based scene reconstruction and edits. ([source](https://arxiv.org/abs/2611.36206), Abstract) |
| input_form | Image | References guide scene construction. ([source](https://arxiv.org/html/2611.36206v1), Section 3.1) |
| output | Program, Graphics Artifact | Blender scripts create explicit scenes. ([source](https://arxiv.org/html/2611.36206v1), Section 3) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | PO-2 | Fixed stages consume generated scene plans. ([source](https://arxiv.org/html/2611.36206v1), Sections 3.1–3.2) |
| workflow | Unclear |  |
| update_strategy | Local Patch | Validation feedback targets relevant code. ([source](https://arxiv.org/html/2611.36206v1), Appendix A.3) |
| verifier | Critic, Human | Independent agent checks corrections; people resolve ambiguity. ([source](https://arxiv.org/html/2611.36206v1), Appendix A.2) |
| feedback_assessment | Score, Diagnosis | Acceptance thresholds and issue diagnosis guide revisions. ([source](https://arxiv.org/html/2611.36206v1), Appendices A.2–A.3) |
| feedback_observation | Visual | Renders are compared with references. ([source](https://arxiv.org/html/2611.36206v1), Appendix C.2) |
| memory_time | Long-Term Memory | Verified solutions are consolidated for later runs. ([source](https://arxiv.org/html/2611.36206v1), Appendix A.2) |
| memory_reach | Unclear |  |
| action_type | Code/Script | Pipeline authors Blender Python. ([source](https://arxiv.org/html/2611.36206v1), Section 3) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Examples & Trajectories | Category library preserves verified repairs. ([source](https://arxiv.org/html/2611.36206v1), Appendix A.2) |
| representation | Code, Geometry | Programs preserve object boundaries and scene relations. ([source](https://arxiv.org/html/2611.36206v1), Section 3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-26T15:03:36+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 26 Nov 2026 15:03:36 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-26T09:03:36-06:00", "primary_url": "https://arxiv.org/abs/2611.36206", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [VideoBanana: Agentic Multi-Turn Conversational Video Editing](https://arxiv.org/abs/2611.35928)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene, Datasets and Benchmarks; operations: Editing
Goal tracking and verified checkpoints support conversational editing, undo and reuse without repeatedly editing every prior output.
Scope: Goal tracking and verified checkpoints support conversational editing, undo and reuse without repeatedly editing every prior output.
Limits: Older backlog. If both attempts fail, the better valid candidate may still be committed; evaluator questions are not available to the agent.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Edits videos across conversational turns. ([source](https://arxiv.org/abs/2611.35928), Abstract) |
| input_form | Language, Video | User turns revise a source video. ([source](https://arxiv.org/abs/2611.35928), Abstract) |
| output | Rendered Media | Returns edited videos. ([source](https://arxiv.org/abs/2611.35928), Abstract) |
| model_type | VLM | Visual-language verifier scores candidate videos. ([source](https://arxiv.org/html/2611.35928v1), Section 5.1; Appendix D.3) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Rollback, Regeneration, Candidate Selection | Reuses checkpoints or resamples; selects the best candidate. ([source](https://arxiv.org/html/2611.35928v1), Algorithm 1; Appendix C.3) |
| verifier | Critic | Separate verifier judges edits before commitment. ([source](https://arxiv.org/html/2611.35928v1), Sections 4.4 and 5.1) |
| feedback_assessment | Score, Binary | Intent scores feed an acceptance gate. ([source](https://arxiv.org/html/2611.35928v1), Appendix C.3) |
| feedback_observation | Visual | Verifier checks video against the current goal. ([source](https://arxiv.org/html/2611.35928v1), Section 4.4) |
| memory_time | Short-Term Memory | Checkpoint tree retains videos and score ledgers across turns. ([source](https://arxiv.org/html/2611.35928v1), Section 4.3) |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Pixels | Checkpoints store source and edited videos. ([source](https://arxiv.org/html/2611.35928v1), Section 4.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-26T11:19:50+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 26 Nov 2026 11:19:50 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-26T05:19:50-06:00", "primary_url": "https://arxiv.org/abs/2611.35928", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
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

### [Tokenized Avatar Composition in a USD-ECS Runtime for Mixed Reality](https://arxiv.org/abs/2612.05985)
excluded | Medium | new_relative_to_snapshot
Application: Dynamic / Articulated assets; operations: Generation
The implemented generator samples grammar-constrained avatar tokens; inspected text does not establish an LLM/VLM agent controller.
Scope: The implemented generator samples grammar-constrained avatar tokens; inspected text does not establish an LLM/VLM agent controller.
Limits: Runtime validation and editable representations alone do not establish agentic generation.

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

Events: [{"type": "first_submission", "value": "2026-12-03T16:04:02+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 16:04:02 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T10:04:02-06:00", "primary_url": "https://arxiv.org/abs/2612.05985", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)
excluded | Medium | new_relative_to_snapshot
Application: Cross-category; operations: Other
Study of general coding-agent harness cost and success on software and terminal benchmarks; inspected abstract establishes no graphics task.
Scope: Study of general coding-agent harness cost and success on software and terminal benchmarks; inspected abstract establishes no graphics task.
Limits: Potentially useful background for harness comparisons, excluded from this graphics-focused daily selection.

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

Events: [{"type": "first_submission", "value": "2026-12-03T13:15:15+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 13:15:15 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T07:15:15-06:00", "primary_url": "https://arxiv.org/abs/2612.05657", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | None verified in this run |
| Static / Object | [DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation](https://arxiv.org/abs/2612.06105) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation](https://arxiv.org/abs/2611.36315) [late_discovery]; [ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes](https://arxiv.org/abs/2611.36206) [late_discovery] |
| Dynamic / Articulated assets | [ArticuLatent: Grounding Articulation in Generative Latent Space](https://arxiv.org/abs/2612.04937) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation](https://arxiv.org/abs/2611.36315) [late_discovery]; [VideoBanana: Agentic Multi-Turn Conversational Video Editing](https://arxiv.org/abs/2611.35928) [late_discovery] |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | [ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation](https://arxiv.org/abs/2611.36315) [late_discovery]; [ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes](https://arxiv.org/abs/2611.36206) [late_discovery]; [VideoBanana: Agentic Multi-Turn Conversational Video Editing](https://arxiv.org/abs/2611.35928) [late_discovery] |
| Cross-category | [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is bounded with blocked HF/ACM/project pages and an OpenReview loading shell. Two new seven-day catch-up records and three older-backlog resolutions were retained; two candidates were excluded.

Window: 2026-12-06T00:00:00-06:00 through 2026-12-06T23:00:35.362663+00:00. Retrieval: 10 batches, 30 queries, 24 attempted opens, 114 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| ArticuLatent: Grounding Articulation in Generative Latent Space | new_to_us_catch_up | first_submission 2026-12-02T22:01:52-06:00 |
| Tokenized Avatar Composition in a USD-ECS Runtime for Mixed Reality | excluded | first_submission 2026-12-03T10:04:02-06:00 |
| HarnessTax: How Much Does the Harness Matter for Coding Agents? | excluded | first_submission 2026-12-03T07:15:15-06:00 |
| ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation | older_backlog_resolution | first_submission 2026-11-26T10:07:23-06:00 |
| ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes | older_backlog_resolution | first_submission 2026-11-26T09:03:36-06:00 |
| VideoBanana: Agentic Multi-Turn Conversational Video Editing | older_backlog_resolution | first_submission 2026-11-26T05:19:50-06:00 |
| DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation | new_to_us_catch_up | first_submission 2026-12-03T11:22:03-06:00 |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | GR/CV/AI/RO/HC/MM pages reached; partial listings and seven candidate histories/methods checked. eess.IV not opened. |
| hugging_face | partial | Dec 6 dated page blocked; root redirected to Dec 4 daily page. |
| openreview | partial | ICLR 2027 returned loading shell; search queries did not verify a target-day event. |
| official_venues | blocked | ACM ShaderAgent DOI blocked; dated venue queries executed. |
| project_author_lab | partial | DuetCrafter official project open blocked; project/repository searches recorded as discovery signals. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-06T23:00:51+00:00 | search_query | agentic graphics "December 6, 2026" |
| [01](retrieval/01.json) | 2026-12-06T23:00:51+00:00 | search_query | site:arxiv.org "6 Dec 2026" ("agent" OR "LLM") (graphics OR CAD OR scene) |
| [01](retrieval/01.json) | 2026-12-06T23:00:51+00:00 | search_query | "2026-12-06" agent 3D graphics |
| [01](retrieval/01.json) | 2026-12-06T23:00:51+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-06T23:00:51+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-06T23:00:51+00:00 | open | https://huggingface.co/papers/date/2026-12-06 |
| [02](retrieval/02.json) | 2026-12-06T23:01:04+00:00 | search_query | agent SVG diagram chart slide poster editable visual feedback December 2026 |
| [02](retrieval/02.json) | 2026-12-06T23:01:04+00:00 | search_query | agent animation cutscene temporal world cinematography "Dec 6" 2026 |
| [02](retrieval/02.json) | 2026-12-06T23:01:04+00:00 | search_query | site:openreview.net graphics agent 2026 December |
| [02](retrieval/02.json) | 2026-12-06T23:01:04+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-06T23:01:04+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-06T23:01:04+00:00 | open | https://openreview.net/group?id=ICLR.cc/2027/Conference |
| [02](retrieval/02.json) | 2026-12-06T23:01:04+00:00 | find | https://arxiv.org/list/cs.GR/new [find: Title:] |
| [03](retrieval/03.json) | 2026-12-06T23:01:16+00:00 | search_query | agent articulated asset joint mechanism rig generation December 2026 |
| [03](retrieval/03.json) | 2026-12-06T23:01:16+00:00 | search_query | agent physical simulation particle effects deformable world December 2026 |
| [03](retrieval/03.json) | 2026-12-06T23:01:16+00:00 | search_query | site:dl.acm.org agent graphics "December" "2026" |
| [03](retrieval/03.json) | 2026-12-06T23:01:16+00:00 | open | https://huggingface.co/papers |
| [03](retrieval/03.json) | 2026-12-06T23:01:16+00:00 | open | https://dl.acm.org/doi/10.1145/3829340.3842164 |
| [03](retrieval/03.json) | 2026-12-06T23:01:16+00:00 | find | https://arxiv.org/list/cs.AI/new [find: graphics] |
| [03](retrieval/03.json) | 2026-12-06T23:01:16+00:00 | find | https://arxiv.org/list/cs.CV/recent [find: Agent] |
| [04](retrieval/04.json) | 2026-12-06T23:01:25+00:00 | search_query | site:arxiv.org "5 Dec 2026" agent graphics CAD scene |
| [04](retrieval/04.json) | 2026-12-06T23:01:25+00:00 | search_query | site:arxiv.org "6 Dec 2026" SVG animation simulation |
| [04](retrieval/04.json) | 2026-12-06T23:01:25+00:00 | search_query | agent graphics benchmark world auditing verification December 2026 |
| [04](retrieval/04.json) | 2026-12-06T23:01:25+00:00 | open | https://arxiv.org/abs/2612.04937 |
| [04](retrieval/04.json) | 2026-12-06T23:01:25+00:00 | open | https://arxiv.org/abs/2612.05985 |
| [04](retrieval/04.json) | 2026-12-06T23:01:25+00:00 | open | https://arxiv.org/abs/2612.05657 |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | search_query | agent 3D object procedural modeling Blender material December 2026 arxiv |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | search_query | agent CAD generation reconstruction constraint solver "December 6" 2026 |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | search_query | site:openreview.net "2026" "graphics" "agent" "revision" |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | open | https://arxiv.org/html/2612.04937v1 |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | open | https://arxiv.org/html/2612.05985v1 |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | find | https://arxiv.org/abs/2612.04937 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | find | https://arxiv.org/abs/2612.05985 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-06T23:01:34+00:00 | find | https://arxiv.org/abs/2612.05657 [find: Abstract] |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | search_query | "ProxyVerse-15K" arxiv |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | search_query | "ReWorldBench" arxiv |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | search_query | graphics agent memory replanning tool interface feedback program synthesis "December" "2026" |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | open | https://arxiv.org/abs/2611.36315 |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | open | https://arxiv.org/abs/2611.36206 |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | find | https://arxiv.org/html/2612.04937v1 [find: agent] |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | find | https://arxiv.org/html/2612.05985v1 [find: agent] |
| [06](retrieval/06.json) | 2026-12-06T23:01:43+00:00 | find | https://arxiv.org/abs/2612.05657 [find: HarnessTax] |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | search_query | "VideoBanana" arxiv |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | search_query | "DuetCrafter" project |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | search_query | agent 3D scene layout world generation reconstruction editing "December 6" 2026 |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | open | https://arxiv.org/html/2611.36315v1 |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | open | https://arxiv.org/html/2611.36206v1 |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | find | https://arxiv.org/abs/2611.36315 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | find | https://arxiv.org/abs/2611.36206 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | find | https://arxiv.org/abs/2612.05657 [find: Abstract:] |
| [07](retrieval/07.json) | 2026-12-06T23:01:51+00:00 | find | https://arxiv.org/html/2612.05985v1 [find: Abstract] |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | search_query | site:arxiv.org "6 Dec 2026" "agentic" |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | search_query | "2026-12-06" "SVG" "paper" |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | search_query | "2026-12-06" "simulation" "agent" arxiv |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | open | https://arxiv.org/abs/2611.35928 |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | open | https://arxiv.org/abs/2612.06105 |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | find | https://arxiv.org/html/2611.36315v1 [find: harness] |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | find | https://arxiv.org/html/2611.36206v1 [find: feedback] |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | find | https://arxiv.org/abs/2612.05985 [find: Abstract:] |
| [08](retrieval/08.json) | 2026-12-06T23:02:02+00:00 | find | https://arxiv.org/abs/2612.04937 [find: Abstract:] |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | search_query | site:arxiv.org "Dec 2026" agent BIM architecture environment spatial arrangement |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | search_query | site:arxiv.org "Dec 2026" agent scientific illustration Manim animation code |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | search_query | site:dl.acm.org "agent" "SIGGRAPH Asia 2026" material |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | open | https://arxiv.org/html/2611.35928v1 |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | open | https://arxiv.org/html/2612.06105v1 |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | find | https://arxiv.org/abs/2611.35928 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | find | https://arxiv.org/abs/2612.06105 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | find | https://arxiv.org/html/2611.36206v1 [find: 3.1] |
| [09](retrieval/09.json) | 2026-12-06T23:02:11+00:00 | find | https://arxiv.org/html/2612.05985v1 [find: language] |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | search_query | "DuetCrafter" "revision" |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | search_query | "6 December 2026" "agent" "graphics" research |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | search_query | "2026-12-06" "agent" "CAD" paper |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | open | https://liuliujerry.github.io/DuetCrafter-project/ |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | find | https://arxiv.org/html/2612.06105v1 [find: verification] |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | find | https://arxiv.org/html/2611.35928v1 [find: 4.4 Verification] |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | find | https://arxiv.org/abs/2611.36315 [find: Abstract:] |
| [10](retrieval/10.json) | 2026-12-06T23:02:19+00:00 | find | https://arxiv.org/abs/2611.36206 [find: Abstract:] |
| [11](retrieval/11.json) | 2026-12-06T23:02:26+00:00 | find | https://arxiv.org/html/2612.06105v1 [find: Relation-aware] |
| [11](retrieval/11.json) | 2026-12-06T23:02:26+00:00 | find | https://arxiv.org/html/2612.06105v1 [find: Visual feedback] |
| [11](retrieval/11.json) | 2026-12-06T23:02:26+00:00 | find | https://arxiv.org/html/2611.35928v1 [find: Gate] |
| [11](retrieval/11.json) | 2026-12-06T23:02:26+00:00 | find | https://arxiv.org/html/2611.35928v1 [find: C.3] |
| [11](retrieval/11.json) | 2026-12-06T23:02:26+00:00 | find | https://arxiv.org/html/2612.05985v1 [find: generator] |
| [11](retrieval/11.json) | 2026-12-06T23:02:26+00:00 | find | https://arxiv.org/abs/2612.06105 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-06T23:02:26+00:00 | find | https://arxiv.org/abs/2611.35928 [find: Authors:] |
| [12](retrieval/12.json) | 2026-12-06T23:02:44+00:00 | find | https://arxiv.org/html/2611.35928v1 [find: Gemini] |
| [12](retrieval/12.json) | 2026-12-06T23:02:44+00:00 | find | https://arxiv.org/html/2612.06105v1 [find: Detailed Harness Workflow] |
| [12](retrieval/12.json) | 2026-12-06T23:02:44+00:00 | find | https://arxiv.org/list/cs.HC/new [find: agent] |
| [12](retrieval/12.json) | 2026-12-06T23:02:44+00:00 | find | https://arxiv.org/list/cs.MM/new [find: Title:] |

## Query-family coverage

- 2d: partial; journals 02, 08, 09, 10, 12
- object: partial; journals 01, 04, 05, 07, 09, 10, 11, 12
- cad: partial; journals 01, 04, 05, 10
- scene: partial; journals 01, 04, 06, 07, 09
- articulation: partial; journals 03, 11
- animation: partial; journals 02, 04, 07, 08, 09, 10, 11, 12
- simulation: partial; journals 03, 08
- benchmark: partial; journals 04, 06
- harness: partial; journals 02, 03, 05, 06, 10, 11, 12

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
- ShaderAgent publisher date check: Fresh primary open again blocked; publication date remains unresolved.
- COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design: Category lead; canonical submission history and full method await screening.
- Mundo: customizable executable scene world model: Secondary discovery; identity, primary source and event unverified.
- pixelcore agent graphics skill: Secondary toolkit signal; release identity/time and research scope unchecked.
- forma graphics toolkit: Secondary repository signal; activity is not a paper event.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
