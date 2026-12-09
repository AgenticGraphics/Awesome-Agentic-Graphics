# Agentic Graphics daily report
Date: 2026-12-09 | Timezone: America/Chicago | As of: 2026-12-09T14:00:21-06:00
partial browser-based same-day search; source coverage incomplete
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- December 9 covers midnight through 14:00:21 America/Chicago, the actual execution start. Later retrieval does not extend event eligibility.
- One live retrieval pass reached 10 search batches and 24 attempted primary opens in 74 seconds, below the six-minute allowance; no padding. Partial excerpts and indexing delays limit recall.
- All seven arXiv category surfaces were reached and selectively inspected; CV recent exposed only the first 50 of 221 entries for December 9. Listing announcements are not submission dates.
- The dated Hugging Face page and OpenReview search URL were inaccessible. The HF main feed, official venue and project pages were reached. Venue schedules and dated company blogs do not establish paper publication events.
- Six candidates were freshly screened. Five are seven-day catch-up, one is older backlog. Additional plausible leads remain pending; prior unresolved items and exclusions retain historical provenance without fresh verification.
- Frozen October 15 snapshot retained. Tools labels are provisional; the source memory wording remains inconsistent. Offline metrics and model names were not used to infer in-loop verifiers or adaptation.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (5)

### [Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation
A shared geometric twin retains object changes between generated participant views; enabling state representation, not verified LLM orchestration.
Scope: A shared geometric twin retains object changes between generated participant views; enabling state representation, not verified LLM orchestration.
Limits: Selected passages only; human participants are the multi-agent setting. No LLM controller established. Known geometry is required.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Generates interacting participants’ videos. ([source](https://arxiv.org/html/2612.13701v1), Abstract) |
| input_form | 3D Representation | Starts from meshes in a digital twin. ([source](https://arxiv.org/html/2612.13701v1), Section 3.1) |
| output | Rendered Media | Produces participants’ egocentric videos. ([source](https://arxiv.org/html/2612.13701v1), Section 3.1) |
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
| resources | Assets | Assumes known object meshes. ([source](https://arxiv.org/html/2612.13701v1), Section 3.1) |
| representation | Geometry, Dynamic State, Pixels | Twin stores changing object poses alongside video. ([source](https://arxiv.org/html/2612.13701v1), Sections 3.1–3.2) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-08T18:59:59+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 8 Dec 2026 18:59:59 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-08T12:59:59-06:00", "primary_url": "https://arxiv.org/abs/2612.13701", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models](https://arxiv.org/abs/2612.13168)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene, Static / Scene; operations: Generation, Editing
An agent builds visual conditions for frozen video models using a persistent world and selected historical observations.
Scope: An agent builds visual conditions for frozen video models using a persistent world and selected historical observations.
Limits: Selected method passages; persistence is within a rollout, not verified cross-run reuse. Verifier role and software readiness remain unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Generates successive instructed video segments. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |
| input_form | Image, Language | Receives an initial image and instructions. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |
| output | Rendered Media | Returns consecutive video segments. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |
| model_type | Unclear |  |
| model_training | Off-the-Shelf | Agent and generator weights stay fixed. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |
| planning | Unclear |  |
| workflow | Sequential | Observations condition the following segment. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |
| update_strategy | Local Patch | Adds supported surface patches preserving prior geometry. ([source](https://arxiv.org/html/2612.13168v1), Section 3.5) |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Visual | Generated observations return to the harness. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |
| memory_time | Short-Term Memory | Past observations persist across segments. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Perception models | VLM/SAM3 selects visible support. ([source](https://arxiv.org/html/2612.13168v1), Section 3.5) |
| resources | Unclear |  |
| representation | Geometry, Pixels | Renderable world and image evidence guide generation. ([source](https://arxiv.org/html/2612.13168v1), Section 3.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-08T13:27:38+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 8 Dec 2026 13:27:38 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-08T07:27:38-06:00", "primary_url": "https://arxiv.org/abs/2612.13168", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](https://arxiv.org/abs/2612.10470)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Articulated assets; operations: Generation, Editing
Language models plan articulated assets, write asset programs, and judge results against requirements.
Scope: Language models plan articulated assets, write asset programs, and judge results against requirements.
Limits: Selected method and supplement passages only. Simulator verification is reported, but precise loop-verifier assignments remain Unclear; offline scoring is separate.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Creates articulated object assets. ([source](https://arxiv.org/html/2612.10470v1), Section 3; L189) |
| input_form | Language | Planner reads descriptions and acceptance requirements. ([source](https://arxiv.org/html/2612.10470v1), Supplement, planner requirements; L421) |
| output | Program, Graphics Artifact | Asset programs materialize articulated geometry. ([source](https://arxiv.org/html/2612.10470v1), Section 3; L189; L347) |
| model_type | LLM | Language models plan, code and judge. ([source](https://arxiv.org/html/2612.10470v1), LLM-use statement; L347) |
| model_training | Unclear |  |
| planning | PO-2 | Generated acceptance plans operate under prescribed simulation rules. ([source](https://arxiv.org/html/2612.10470v1), Supplement; L421–431) |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Models write asset programs. ([source](https://arxiv.org/html/2612.10470v1), LLM-use statement; L347) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Documentation & Rules | Planner and coder read simulation rules. ([source](https://arxiv.org/html/2612.10470v1), Supplement; L429–431) |
| representation | Code, Geometry | Dimensions and joint axes are editable program values. ([source](https://arxiv.org/html/2612.10470v1), Introduction; L189) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T07:01:27+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 07:01:27 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T01:01:27-06:00", "primary_url": "https://arxiv.org/abs/2612.10470", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Physical simulation and effects, Dynamic / Animation and temporal scene; operations: Generation, Reconstruction, Editing
A VLM revises reconstruction and simulation plans before a frozen video model completes unsimulated dynamics.
Scope: A VLM revises reconstruction and simulation plans before a frozen video model completes unsimulated dynamics.
Limits: Selected passages; bounded correction loops and limited simulator coverage. Project lists code as coming soon.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Simulation, Animation | Coordinates simulated dynamics and video. ([source](https://arxiv.org/html/2612.05419v1), Sections 3.1–3.2) |
| input_form | Image, Language | Receives image and prompt. ([source](https://arxiv.org/html/2612.05419v1), Section 3.2) |
| output | Rendered Media | Produces simulation-conditioned video. ([source](https://arxiv.org/html/2612.05419v1), Section 3.1) |
| model_type | VLM | Vision-language agent supervises reconstruction. ([source](https://genintel.github.io/InterPlay/), Abstract) |
| model_training | Off-the-Shelf | Framework is training-free. ([source](https://genintel.github.io/InterPlay/), Abstract) |
| planning | PO-2 | Agent chooses objects within a defined pipeline. ([source](https://arxiv.org/html/2612.05419v1), Section 3.2) |
| workflow | Graph-Structured | Simulation can return once to reconstruction. ([source](https://arxiv.org/html/2612.05419v1), Appendix A.4) |
| update_strategy | Local Patch, Replanning | Changes parameters and revises scene plans. ([source](https://arxiv.org/html/2612.05419v1), Section 3.4; Appendix A.4) |
| verifier | Self, Programmatic | Agent reviews; invalid corrections are rejected. ([source](https://arxiv.org/html/2612.05419v1), Appendix A.4) |
| feedback_assessment | Diagnosis, Binary | Diagnoses defects; validates corrections. ([source](https://arxiv.org/html/2612.05419v1), Appendix A.4) |
| feedback_observation | Visual, Structural Scene State | Uses rendered frames and object diagnostics. ([source](https://arxiv.org/html/2612.05419v1), Appendix A.4) |
| memory_time | Short-Term Memory | Earlier corrections and effects remain visible. ([source](https://arxiv.org/html/2612.05419v1), Appendix A.4) |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call, Structured Specification | Tools execute the structured scene plan. ([source](https://arxiv.org/html/2612.05419v1), Section 3.1) |
| graphics_software | Agent-Adapted | Pipeline exposes reconstruction/simulation correction tools. ([source](https://arxiv.org/html/2612.05419v1), Sections 3.1–3.4) |
| tools | Graphics Operations, Perception models, Static Validator | Reconstructs objects and checks proposed corrections. ([source](https://arxiv.org/html/2612.05419v1), Section 3.3; Appendix A.4) |
| resources | Unclear |  |
| representation | Geometry, Dynamic State, Pixels | Reconstructs meshes, simulates and renders. ([source](https://arxiv.org/html/2612.05419v1), Sections 3.1–3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-03T10:24:03+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 3 Dec 2026 10:24:03 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-03T04:24:03-06:00", "primary_url": "https://arxiv.org/abs/2612.05419", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [PaperAvocado: Text-to-SVG Generation for Academic Illustrations](https://arxiv.org/abs/2612.11037)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: 2D Graphics; operations: Generation
A container-tree representation and deterministic port compiler produce editable diagrams in one pass; an enabling representation rather than an inference agent.
Scope: A container-tree representation and deterministic port compiler produce editable diagrams in one pass; an enabling representation rather than an inference agent.
Limits: No test-time visual refinement. Offline judges are explicitly hidden from models; do not classify them as in-loop verifiers.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Creates academic methodology diagrams. ([source](https://arxiv.org/html/2612.11037v2), Introduction) |
| input_form | Language | Generates from methodology descriptions. ([source](https://arxiv.org/html/2612.11037v2), Abstract) |
| output | Graphics Artifact | Compiler emits editable SVG. ([source](https://arxiv.org/html/2612.11037v2), Figure 2) |
| model_type | LLM | Uses language-model code generation. ([source](https://arxiv.org/html/2612.11037v2), Introduction) |
| model_training | Supervised Fine-Tuning | Policy initialization uses supervised training. ([source](https://arxiv.org/html/2612.11037v2), Figure 2) |
| planning | Unclear |  |
| workflow | Sequential | Single-pass prediction then deterministic compilation. ([source](https://arxiv.org/html/2612.11037v2), Figure 2) |
| update_strategy | Not Applicable |  |
| verifier | Not Applicable |  |
| feedback_assessment | Not Applicable |  |
| feedback_observation | Not Applicable |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Layouts, Code | Container-tree lowered into SVG. ([source](https://arxiv.org/html/2612.11037v2), Figure 2) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T13:18:14+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 13:18:14 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T07:18:14-06:00", "primary_url": "https://arxiv.org/abs/2612.11037", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}, {"type": "revision", "value": "2026-12-08T10:45:22+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 8 Dec 2026 10:45:22 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-08T04:45:22-06:00", "primary_url": "https://arxiv.org/abs/2612.11037", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## Older backlog (outside seven-day catch-up) (1)

### [RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957)
core | Medium | new_relative_to_snapshot
Application: Datasets and Benchmarks, Static / Scene, Dynamic / Articulated assets; operations: Reconstruction, Auditing
Benchmarks coding agents that reconstruct robot-ready simulations; the generation contract requires repeated visual critique and refinement.
Scope: Benchmarks coding agents that reconstruct robot-ready simulations; the generation contract requires repeated visual critique and refinement.
Limits: November 30 Chicago submission is outside the seven-day catch-up lane. Final readiness metrics are offline evaluation, distinct from required self-critique.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Simulation | Constructs worlds for robot interaction. ([source](https://arxiv.org/html/2612.00957v1), Abstract) |
| input_form | Image, Video | Inputs include room videos and object references. ([source](https://arxiv.org/html/2612.00957v1), Abstract) |
| output | Graphics Artifact, Structured Specification | Builds simulator assets in MJCF or USD. ([source](https://arxiv.org/html/2612.00957v1), Introduction; L60) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch | Fixes discrepancies and checks regressions. ([source](https://arxiv.org/html/2612.00957v1), Scene contract; L2092–2099) |
| verifier | Self | Contract requires render-critique-refine rounds. ([source](https://arxiv.org/html/2612.00957v1), Scene contract; L2079–2107) |
| feedback_assessment | Diagnosis | Agent identifies visible discrepancies. ([source](https://arxiv.org/html/2612.00957v1), Scene contract; L2092–2099) |
| feedback_observation | Visual | Compares source/render contact sheets. ([source](https://arxiv.org/html/2612.00957v1), Scene contract; L2092–2099) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Structured Specification | Writes declarative MJCF or USD simulator descriptions. ([source](https://arxiv.org/html/2612.00957v1), Introduction; L60) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Geometry, Pixels, Code | Editable simulator files are rendered and inspected. ([source](https://arxiv.org/html/2612.00957v1), Introduction; scene contract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-01T04:45:23+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Tue, 1 Dec 2026 04:45:23 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-30T22:45:23-06:00", "primary_url": "https://arxiv.org/abs/2612.00957", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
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
| 2D Graphics | [PaperAvocado: Text-to-SVG Generation for Academic Illustrations](https://arxiv.org/abs/2612.11037) [late_discovery] |
| Static / Object | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models](https://arxiv.org/abs/2612.13168) [late_discovery]; [RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957) [late_discovery] |
| Dynamic / Articulated assets | [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](https://arxiv.org/abs/2612.10470) [late_discovery]; [RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701) [late_discovery]; [WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models](https://arxiv.org/abs/2612.13168) [late_discovery]; [InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419) [late_discovery] |
| Dynamic / Physical simulation and effects | [InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419) [late_discovery] |
| Datasets and Benchmarks | [RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957) [late_discovery] |
| Cross-category | [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is limited to documented queries, selected primary passages and access failures. Five newly verified papers belong to seven-day catch-up; RoboSimReady is an older-backlog resolution. No newly checked event matched supplied prior history.

Window: 2026-12-09T00:00:00-06:00 through 2026-12-09T14:00:21-06:00. Retrieval: 10 batches, 29 queries, 24 attempted opens, 74 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models | new_to_us_catch_up | first_submission 2026-12-08T12:59:59-06:00 (not_seen_in_supplied_history) |
| WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models | new_to_us_catch_up | first_submission 2026-12-08T07:27:38-06:00 (not_seen_in_supplied_history) |
| RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation | new_to_us_catch_up | first_submission 2026-12-07T01:01:27-06:00 (not_seen_in_supplied_history) |
| InterPlay: Bridging Physical Simulation and Flexible Video Generation | new_to_us_catch_up | first_submission 2026-12-03T04:24:03-06:00 (not_seen_in_supplied_history) |
| PaperAvocado: Text-to-SVG Generation for Academic Illustrations | new_to_us_catch_up | first_submission 2026-12-07T07:18:14-06:00 (not_seen_in_supplied_history); revision 2026-12-08T04:45:22-06:00 (not_seen_in_supplied_history) |
| RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction? | older_backlog_resolution | first_submission 2026-11-30T22:45:23-06:00 (not_seen_in_supplied_history) |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven category surfaces and six canonical histories reached; selected method passages only, with CV listing truncation and no exhaustive enumeration. |
| hugging_face | partial | December 9 daily URL blocked; root feed reached, with selected finds only. Curation dates are not paper events. |
| openreview | blocked | Search URL failed; domain searches returned older submissions. No new primary event verified. |
| official_venues | partial | SIGGRAPH Asia StructSVG presentation reached; official CVF and ACM queries performed. Presentation time is not publication time; proceedings not exhaustively checked. |
| project_author_lab | partial | InterPlay official project reached. AutoSim and Mazda signals retained pending further primary history/research-identity verification. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-09T20:01:11+00:00 | search_query | agentic graphics SVG poster diagram agents December 9 2026 arxiv |
| [01](retrieval/01.json) | 2026-12-09T20:01:11+00:00 | search_query | LLM agent 3D modeling CAD scene generation December 2026 |
| [01](retrieval/01.json) | 2026-12-09T20:01:11+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-09T20:01:11+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-09T20:01:11+00:00 | open | https://huggingface.co/papers/date/2026-12-09 |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | search_query | site:arxiv.org agent simulation articulated asset "Dec" "2026" |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | search_query | agent animation motion video authoring December 2026 InterPlay |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | search_query | site:openreview.net graphics agent tool benchmark 2026 |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | open | https://huggingface.co/papers |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | find | turn0view0 [find: agent] |
| [02](retrieval/02.json) | 2026-12-09T20:01:18+00:00 | find | turn0view1 [find: agent] |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | search_query | site:arxiv.org "2026-12-09" "agent" graphics |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | search_query | site:arxiv.org "Dec 2026" "SVG" agent |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | search_query | site:openreview.net "2026" "CAD" agent generation |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | open | https://arxiv.org/abs/2612.13701 |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | open | https://arxiv.org/abs/2612.13168 |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | find | turn0view0 [find: Title:] |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | find | turn1view3 [find: December] |
| [03](retrieval/03.json) | 2026-12-09T20:01:27+00:00 | find | turn1view1 [find: Title:] |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | search_query | site:sa2026.conference-schedule.org agent graphics SVG |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | search_query | site:arxiv.org agent graphics "9 Dec 2026" |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | search_query | site:arxiv.org agent graphics "8 Dec 2026" |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | open | https://arxiv.org/abs/2612.10470 |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | open | https://arxiv.org/abs/2612.05419 |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | open | https://arxiv.org/abs/2612.11037 |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | find | turn2view3 [find: Submission history] |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | find | turn2view4 [find: Submission history] |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | find | turn2view0 [find: agent] |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | find | turn2view1 [find: agent] |
| [04](retrieval/04.json) | 2026-12-09T20:01:34+00:00 | find | turn2view2 [find: agent] |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | search_query | "Twin-in-the-Loop" "WorldRehearsal" |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | search_query | "agent" "graphics" "December 9, 2026" |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | search_query | "RoboSimReady" |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | open | https://arxiv.org/html/2612.13701v1 |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | open | https://arxiv.org/html/2612.13168v1 |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | open | https://arxiv.org/abs/2612.00957 |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | find | turn3view0 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | find | turn3view1 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | find | turn3view2 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | find | turn1view0 [find: graphics] |
| [05](retrieval/05.json) | 2026-12-09T20:01:44+00:00 | find | turn1view3 [find: Twin] |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | search_query | site:huggingface.co/papers "2026-12-09" graphics |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | search_query | site:arxiv.org "agent" "9 Dec" "2026" simulation |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | search_query | "ManimAgent" "December" "2026" |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | open | https://arxiv.org/html/2612.10470v1 |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | open | https://arxiv.org/html/2612.05419v1 |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | open | https://arxiv.org/html/2612.11037v2 |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | find | turn4view0 [find: 3 Method] |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | find | turn4view1 [find: 3 Method] |
| [06](retrieval/06.json) | 2026-12-09T20:01:51+00:00 | find | turn4view2 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | search_query | site:openaccess.thecvf.com 2026 agent graphics generation |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | search_query | site:dl.acm.org "StructSVG" |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | search_query | "VIGA" "December 2026" graphics |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | open | https://arxiv.org/html/2612.00957v1 |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | open | https://sa2026.conference-schedule.org/presentation/?id=papers_2622&sess=sess149 |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | open | https://genintel.github.io/InterPlay/ |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | find | turn4view0 [find: Abstract] |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | find | turn4view1 [find: agent] |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | find | turn5view0 [find: agent] |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | find | turn5view1 [find: refinement] |
| [07](retrieval/07.json) | 2026-12-09T20:02:00+00:00 | find | turn5view2 [find: Abstract] |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | search_query | agentic graphics CAD Blender SVG new paper December 2026 benchmark |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | search_query | "WorldRehearsal" |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | search_query | "Twin-in-the-Loop" |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | find | turn5view2 [find: port] |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | find | turn5view0 [find: 3.1] |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | find | turn5view1 [find: 3.1] |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | find | turn6view0 [find: critique] |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | find | turn4view0 [find: training] |
| [08](retrieval/08.json) | 2026-12-09T20:02:07+00:00 | find | turn4view1 [find: 3.2] |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | search_query | "agentic" "graphics" "2026-12-09" paper |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | search_query | "simulation" "agent" "9 December 2026" paper |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | search_query | "CAD" "agent" "9 December 2026" |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | find | turn5view0 [find: closed-loop] |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | find | turn5view0 [find: planner] |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | find | turn5view1 [find: The agent] |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | find | turn5view2 [find: We propose] |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | find | turn4view0 [find: We introduce] |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | find | turn4view1 [find: assessment] |
| [09](retrieval/09.json) | 2026-12-09T20:02:14+00:00 | find | turn6view0 [find: Coding agents] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | search_query | site:arxiv.org "Programmatic Discovery of Physical Dynamics" |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | search_query | site:openai.com Mazda Astra engineering December 2026 |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | search_query | site:arxiv.org "agent" "SVG" "Dec 2026" revision |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn5view0 [find: refinement loop] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn5view0 [find: code] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn4view1 [find: VLM] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn4view1 [find: uncertain] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn5view2 [find: single-pass] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn4view0 [find: LLM] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn6view1 [find: Description] |
| [10](retrieval/10.json) | 2026-12-09T20:02:23+00:00 | find | turn1view3 [find: PaperAvocado] |

## Query-family coverage

- 2d: partial; journals 01, 03, 04, 06, 07, 08, 10
- object: partial; journals 01, 04, 07, 08
- cad: partial; journals 01, 03, 08, 09, 10
- scene: partial; journals 01, 03, 04, 05
- articulation: partial; journals 02, 04, 09
- animation: partial; journals 02, 03, 06
- simulation: partial; journals 02, 04, 05, 06, 09, 10
- benchmark: partial; journals 02, 05, 07, 08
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
- StructSVG: Tree-Graph Guided Multi-Agent Text-to-SVG Generation: Official presentation page freshly reached; it describes tree/graph-guided SVG generation. Publication event and canonical manuscript remain unresolved; the December 4 presentation is not a publication date.
- Designing in Context: A Scene-Contextual 2D-to-3D Generative AI Pipeline for Conversational XR Space Design: Publisher search excerpt only; primary manuscript, date and scope not screened.
- Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation: Primary category passage establishes a visual-program lead; canonical history and full scope not checked before the open cap.
- Programmatic Discovery of Physical Dynamics (AutoSim): Canonical search result describes iterative simulator programming, but the primary history and method were not opened. Fresh screening pending.
- How Mazda and OpenAI are rethinking automotive design with Astra: Official search result describes iterative CAD/simulation work and gives December 9 as a date only. Research paper identity and timezone-resolved release event unestablished; retain as a signal.
- WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis: Primary RO listing title only; graphics auditing scope and canonical submission history remain unchecked.
- AppCards visualization application proposal (listing lead): Primary HC excerpt describes agent-ready specifications for visualization applications. Canonical identity, event and method remain unchecked.

## Previously reported identity signals

These search-returned identities match supplied history. Their events were not freshly reverified and are not new discoveries.

- See it. Say it. Sorted: Agentic System for Compositional Diagram Generation (arXiv 2508.15222).
- NaLA: A 3D Native LLM Layout Agent for High-quality 3D Scene Generation (arXiv 2606.29395).
- Embodied CAD: Solver-Grounded LLM Agents for Parametric B-Rep Assembly Modeling (arXiv 2606.31252).
- Parametric CAD Bench v3: Evaluating Agentic Parametric CAD Authoring from Text and Engineering Drawings (arXiv 2611.02659).
- From Point Clouds to Engineering Models: Benchmarking Agentic 3D Reconstruction in the Built Environment (arXiv 2611.28197).
- DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation (arXiv 2612.06105).

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
