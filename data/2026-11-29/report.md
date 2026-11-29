# Agentic Graphics daily report
Date: 2026-11-29 | Timezone: America/Chicago | As of: 2026-11-29T19:58:44+00:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Today covers November 29, 2026 midnight through 13:58:44 America/Chicago, frozen at the actual start clock.
- No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Selective retrieval, indexing lag and blocked pages limit this finding.
- Ten search batches and 24 attempted opens reached the caps before the approximate six-minute allowance; actual elapsed time is recorded without padding.
- Nine query families and five source families were attempted with broad and dated queries. Category excerpts are not comprehensive screening.
- Five papers and one repository preview were freshly screened. Selected method passages only; no empirical reproduction.
- November 22–28 is the separate seven-day catch-up lane. PhyCoVE is a separately identified older backlog resolution, outside that lane.
- Primary submission times are not announcement dates or formal-publication dates. Prior event novelty is checked against direct main reports and website history.
- Prior unresolved leads remain unverified unless freshly checked; prior archives were not used as current evidence.
- Unclear marks uninspected fields. Offline reward scores are not in-loop verifiers. Frozen snapshot, provisional Tools and memory-wording caveat are preserved.
- Batch family annotations describe retrieval intent, not relevance of every result. No recall guarantee.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## Execution and event comparison
Window: 2026-11-29T00:00:00-06:00 through 2026-11-29T13:58:44-06:00. Same-day new: 0; updates: 0. Retrieval: 10 batches / 33 queries / 24 attempted opens in 69 seconds.
The helper groups verified older events under late_discovery; the table separates seven-day new-to-us catch-up, previously reported events and older backlog resolution.

| Paper | Discovery status | Verified Chicago events |
|---|---|---|
| Controllable CAD Generation and Interactive Editing of Fluid Rotors | new_to_us_catch_up | v1 first_submission 2026-11-24T19:42:22-06:00 (not_seen_in_supplied_history) |
| LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing | new_to_us_catch_up | v1 first_submission 2026-11-25T01:00:51-06:00 (not_seen_in_supplied_history) |
| WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics | new_to_us_catch_up | v1 first_submission 2026-11-25T04:30:48-06:00 (not_seen_in_supplied_history) |
| Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos | previously_reported_event_reverified | v1 first_submission 2026-11-24T21:18:52-06:00 (already_seen) |
| PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics | older_backlog_resolution | v1 first_submission 2026-11-21T21:22:04-06:00 (not_seen_in_supplied_history) |
| OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback | unresolved |  |

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## late_discovery (5)

### [Controllable CAD Generation and Interactive Editing of Fluid Rotors](https://arxiv.org/abs/2611.33617)
core | Medium | new_relative_to_snapshot
Application: Static / CAD; operations: Generation, Reconstruction, Editing
VaneCraft uses a tool-driven ReAct agent over editable rotor parameters for generation, inverse recovery and continued editing.
Scope: VaneCraft uses a tool-driven ReAct agent over editable rotor parameters for generation, inverse recovery and continued editing.
Limits: Selected passages establish tool interaction; training, explicit planning and verifier routing remain uninspected.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Creates and edits rotor geometry. ([source](https://arxiv.org/abs/2611.33617), Abstract) |
| input_form | Language, 3D Representation | Design requests and existing CAD are inputs. ([source](https://arxiv.org/abs/2611.33617), Abstract) |
| output | Graphics Artifact | Produces rotor CAD. ([source](https://arxiv.org/abs/2611.33617), Abstract) |
| model_type | LLM | The paper explicitly describes an LLM backbone. ([source](https://arxiv.org/html/2611.33617v1), Appendix, line 478) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Sequential | Calls execute before the next observation. ([source](https://arxiv.org/html/2611.33617v1), Section 3.5, lines 236–240) |
| update_strategy | Local Patch | Edits update the preceding parameter state. ([source](https://arxiv.org/html/2611.33617v1), Section 4, lines 317) |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Short-Term Memory | Uses conversation and current-turn tool history. ([source](https://arxiv.org/html/2611.33617v1), Section 3.5, lines 236–240) |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Selects domain-tool calls each ReAct round. ([source](https://arxiv.org/html/2611.33617v1), Section 3.5, lines 236–240) |
| graphics_software | Agent-Adapted | Domain tools expose CAD operators. ([source](https://arxiv.org/html/2611.33617v1), Section 3.5, lines 236–240) |
| tools | Graphics Operations | Invokes geometric operations. ([source](https://arxiv.org/html/2611.33617v1), Section 3.5, lines 236–240) |
| resources | Unclear |  |
| representation | Geometry | Parameterized surfaces form CAD assemblies. ([source](https://arxiv.org/html/2611.33617v1), Section 4, lines 317) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T01:42:22+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 01:42:22 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-24T19:42:22-06:00", "primary_url": "https://arxiv.org/abs/2611.33617", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing](https://arxiv.org/abs/2611.33885)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: 2D Graphics, Static / Scene; operations: Editing
Object-local latent storage preserves appearance across layout edits; this is an enabling memory representation, without an established agent controller.
Scope: Object-local latent storage preserves appearance across layout edits; this is an enabling memory representation, without an established agent controller.
Limits: No in-loop agent verifier established. The paper calls its persistence long-term; the codebook reserves that label for reuse across runs.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Image, 3D Representation | Edits images using 3D boxes. ([source](https://arxiv.org/abs/2611.33885), Abstract) |
| output | Rendered Media | Produces edited images. ([source](https://arxiv.org/abs/2611.33885), Abstract) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Unclear |  |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Short-Term Memory | Appearance survives successive editing rounds. ([source](https://arxiv.org/html/2611.33885v1), Section 3.2; Figure 1; Section 4.4) |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Geometry, Pixels, Learned State | Uses boxes, images and stored latents. ([source](https://arxiv.org/abs/2611.33885), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T07:00:51+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 07:00:51 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-25T01:00:51-06:00", "primary_url": "https://arxiv.org/abs/2611.33885", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: [{"field": "memory_time", "evidence": "Source long-term wording describes persistence across edits, without demonstrated cross-run reuse.", "recommendation": "monitor", "reason": "Keep the source wording separate from the codebook label."}]

### [WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Datasets and Benchmarks; operations: Auditing
A benchmark and trained reward model assess robot-video physical consistency; reported evaluation scores are not an authoring feedback loop.
Scope: A benchmark and trained reward model assess robot-video physical consistency; reported evaluation scores are not an authoring feedback loop.
Limits: Evaluates world-model videos rather than asset authoring or real robot success. No in-loop verifier is annotated.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Image, Language, Video | Judge receives image, instruction and candidate video. ([source](https://arxiv.org/html/2611.34130v1), Section 3.2, line 150) |
| output | Unclear |  |
| model_type | VLM | Judgment relates video evidence to language criteria. ([source](https://arxiv.org/html/2611.34130v1), Section 3.2, line 150) |
| model_training | Supervised Fine-Tuning | Fine-tunes all model parameters on human-rated videos. ([source](https://arxiv.org/html/2611.34130v1), Appendix A, lines 350–352) |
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
| representation | Pixels | Audits generated videos. ([source](https://arxiv.org/html/2611.34130v1), Section 3.2, line 150) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T10:30:48+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 10:30:48 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-25T04:30:48-06:00", "primary_url": "https://arxiv.org/abs/2611.34130", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos](https://arxiv.org/abs/2611.33705)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Articulated assets, Dynamic / Physical simulation and effects; operations: Reconstruction, Generation
Specialist agents reconstruct laboratory equipment, verify source assets and adapt their articulated behavior for simulation.
Scope: Specialist agents reconstruct laboratory equipment, verify source assets and adapt their articulated behavior for simulation.
Limits: Previously reported event recheck. Selected method passages only; same underlying model also evaluates assets.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Simulation | Builds assets and interactive simulation instances. ([source](https://arxiv.org/abs/2611.33705), Abstract) |
| input_form | Video | Uses operation videos. ([source](https://arxiv.org/abs/2611.33705), Abstract) |
| output | Graphics Artifact | Produces editable equipment assets. ([source](https://arxiv.org/abs/2611.33705), Abstract) |
| model_type | VLM | Separate multimodal-model sessions fill specialist roles. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| model_training | Unclear |  |
| planning | PO-2 | Generated build plans operate under deterministic scheduling. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| workflow | Sequential | Processes equipment asset by asset. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| update_strategy | Local Patch | Revision requests update construction programs. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| verifier | Critic | Independent Verifier judges each source candidate. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| feedback_assessment | Diagnosis | Verifier returns requested edits. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| feedback_observation | Visual, Structural Scene State | Checks renders and stored geometry. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Asset repair updates its construction program. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |
| graphics_software | Agent-Adapted | Uses a Blender MCP server. ([source](https://arxiv.org/html/2611.33705v1), Appendix A, line 417) |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Geometry | Construction programs yield editable assets. ([source](https://arxiv.org/html/2611.33705v1), Section 3, lines 100–114; Appendix A.1, lines 283–286) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T03:18:52+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 03:18:52 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-24T21:18:52-06:00", "primary_url": "https://arxiv.org/abs/2611.33705", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "already_seen"}]
Taxonomy deltas: []

### [PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics](https://arxiv.org/abs/2611.29184)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Datasets and Benchmarks, Dynamic / Physical simulation and effects; operations: Auditing
Physical counterfactual editing benchmark with coding-agent construction of simulated source scenes.
Scope: Physical counterfactual editing benchmark with coding-agent construction of simulated source scenes.
Limits: Fresh backlog resolution outside the seven-day Chicago catch-up window: November 21 at 21:22:04. Selected scene-building passage only; feedback routing uninspected.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Simulation | Programs simulate source scenes. ([source](https://arxiv.org/html/2611.29184v1), Section 3.3, line 138) |
| input_form | Unclear |  |
| output | Program, Rendered Media | Produces scene programs and rendered videos. ([source](https://arxiv.org/html/2611.29184v1), Section 3.3, line 138) |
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
| action_type | Code/Script | Coding agents implement simulation programs. ([source](https://arxiv.org/html/2611.29184v1), Section 3.3, line 138) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Pixels | Programs produce Blender videos. ([source](https://arxiv.org/html/2611.29184v1), Section 3.3, line 138) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-22T03:22:04+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sun, 22 Nov 2026 03:22:04 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-21T21:22:04-06:00", "primary_url": "https://arxiv.org/abs/2611.29184", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## date_unresolved (0)

## unresolved (11)

### [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary recheck pending.
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Carried from the latest pending queue; historical classifications and dates are not fresh evidence.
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
Scope: Research preview confirmed; canonical paper and release event not established.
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
| 2D Graphics | [LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing](https://arxiv.org/abs/2611.33885) [late_discovery] |
| Static / Object | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | [Controllable CAD Generation and Interactive Editing of Fluid Rotors](https://arxiv.org/abs/2611.33617) [late_discovery] |
| Static / Scene | [LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing](https://arxiv.org/abs/2611.33885) [late_discovery] |
| Dynamic / Articulated assets | [Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos](https://arxiv.org/abs/2611.33705) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | None verified in this run |
| Dynamic / Physical simulation and effects | [Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos](https://arxiv.org/abs/2611.33705) [late_discovery]; [PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics](https://arxiv.org/abs/2611.29184) [late_discovery] |
| Datasets and Benchmarks | [WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130) [late_discovery]; [PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics](https://arxiv.org/abs/2611.29184) [late_discovery] |
| Cross-category | [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven category pages and five canonical paper identities reached; five method pages and two repeated method opens. Category excerpts only; CV page shows 1–50 of 1468, new headings November 26. |
| hugging_face | partial | November 29 page blocked; root redirects to November 27. Restricted fallback returned older daily/month/week listings. Curation dates are not submission dates. |
| openreview | partial | Direct search blocked; restricted fallback searches returned older work, without a verified target-day event. |
| official_venues | partial | SIGGRAPH Asia overview reached; ACM/CVF restricted queries returned selective results. Proceedings were not enumerated. |
| project_author_lab | partial | Official OpenTopos repository reached; research preview and mechanism checked, but paper identity and dated release unverified. Other project results remain signals. |

## Exact retrieval ledger

Times below are actual post-return recording times; exact per-page retrieval times are not exposed. Full requests, returned evidence and call-start times are in the linked journals.

| Journal | Recorded at (UTC) | Operation | Executed query / URL / find |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-11-29T19:59:18+00:00 | search_query | agentic graphics CAD scene generation November 29 2026 |
| [01](retrieval/01.json) | 2026-11-29T19:59:18+00:00 | search_query | "VaneCraft" CAD |
| [01](retrieval/01.json) | 2026-11-29T19:59:18+00:00 | search_query | "LayoutRecall" image editing |
| [01](retrieval/01.json) | 2026-11-29T19:59:18+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-11-29T19:59:18+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-11-29T19:59:18+00:00 | open | https://huggingface.co/papers/date/2026-11-29 |
| [02](retrieval/02.json) | 2026-11-29T19:59:24+00:00 | search_query | agent SVG diagram slide poster visual feedback November 2026 arxiv |
| [02](retrieval/02.json) | 2026-11-29T19:59:24+00:00 | search_query | agent articulated asset rig animation November 2026 |
| [02](retrieval/02.json) | 2026-11-29T19:59:24+00:00 | search_query | "OpenTopos" procedural generation |
| [02](retrieval/02.json) | 2026-11-29T19:59:24+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-11-29T19:59:24+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-11-29T19:59:24+00:00 | open | https://huggingface.co/papers |
| [02](retrieval/02.json) | 2026-11-29T19:59:24+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | search_query | agent physical simulation particle effects deformable world November 2026 arxiv |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | search_query | "WorldPhy" benchmark |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | search_query | site:openreview.net graphics agent 2026 |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | search_query | site:dl.acm.org 2026 agent graphics SIGGRAPH Asia |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-11-29T19:59:30+00:00 | open | https://asia.siggraph.org/2026/ |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | search_query | site:arxiv.org agent graphics "Nov 2026" memory replanning tool |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | search_query | site:openreview.net "graphics" "agent" "2026" |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | search_query | site:openaccess.thecvf.com "agent" "2026" graphics |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | open | https://arxiv.org/abs/2611.33617 |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | open | https://arxiv.org/abs/2611.33885 |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | open | https://arxiv.org/abs/2611.34130 |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | find | https://arxiv.org/list/cs.GR/new [find: Title:] |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | find | turn1view2 [find: papers/] |
| [04](retrieval/04.json) | 2026-11-29T19:59:37+00:00 | find | https://arxiv.org/list/cs.CV/recent [find: Showing] |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | search_query | site:arxiv.org "agent" "28 Nov 2026" graphics |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | search_query | site:arxiv.org "agent" "27 Nov 2026" CAD scene |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | search_query | site:huggingface.co/papers/date/2026-11-29 |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | open | https://arxiv.org/html/2611.33617v1 |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | open | https://arxiv.org/html/2611.33885v1 |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | open | https://arxiv.org/html/2611.34130v1 |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | open | https://github.com/gaoypeng/opentopos |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | find | https://arxiv.org/abs/2611.33617 [find: Submission history] |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | find | https://arxiv.org/abs/2611.33885 [find: Submission history] |
| [05](retrieval/05.json) | 2026-11-29T19:59:46+00:00 | find | https://arxiv.org/abs/2611.34130 [find: Submission history] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | search_query | site:arxiv.org "agent" "29 Nov 2026" |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | search_query | "agent" "Blender" "November 2026" paper |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | search_query | "ManimAgent" "new" November 2026 |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | search_query | "PhyCoVE" |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://arxiv.org/html/2611.33617v1 [find: agent] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://arxiv.org/html/2611.33885v1 [find: 3 Method] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://arxiv.org/html/2611.34130v1 [find: WorldPhyReward] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://github.com/gaoypeng/opentopos [find: What it actually does] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://arxiv.org/list/cs.AI/new [find: WorldPhy] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://arxiv.org/list/cs.HC/new [find: Title:] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://arxiv.org/list/cs.MM/new [find: Title:] |
| [06](retrieval/06.json) | 2026-11-29T19:59:53+00:00 | find | https://arxiv.org/list/eess.IV/new [find: Title:] |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | search_query | "Lab2Sim" agentic laboratory |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | search_query | agent CAD constraint solver repair November 2026 |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | search_query | site:openreview.net "agent" "November" "2026" graphics |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | open | https://arxiv.org/abs/2611.33705 |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | open | https://arxiv.org/html/2611.33705v1 |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | open | https://arxiv.org/abs/2611.29184 |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | open | https://arxiv.org/html/2611.29184v1 |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | find | https://arxiv.org/html/2611.33617v1 [find: shared parameter state] |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | find | https://arxiv.org/html/2611.33885v1 [find: At each] |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | find | https://arxiv.org/html/2611.34130v1 [find: We fine-tune] |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | find | https://arxiv.org/abs/2611.33617 [find: Authors:] |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | find | https://arxiv.org/abs/2611.33885 [find: Authors:] |
| [07](retrieval/07.json) | 2026-11-29T20:00:03+00:00 | find | https://arxiv.org/abs/2611.34130 [find: Authors:] |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | search_query | agent scientific visualization diagram poster "November 2026" |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | search_query | agent BIM architecture scene reconstruction "2026-11" |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | search_query | agent animation cutscene cinematography "2026-11" |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | open | https://arxiv.org/html/2611.33617v1 |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | open | https://arxiv.org/html/2611.33885v1 |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | find | https://arxiv.org/abs/2611.33705 [find: Submission history] |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | find | https://arxiv.org/abs/2611.29184 [find: Submission history] |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | find | https://arxiv.org/html/2611.33705v1 [find: Coordinator] |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | find | https://arxiv.org/html/2611.29184v1 [find: agent] |
| [08](retrieval/08.json) | 2026-11-29T20:00:10+00:00 | find | https://arxiv.org/html/2611.34130v1 [find: 3.1] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | search_query | agent 3D object procedural material generation November 29 2026 research |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | search_query | agent physics simulation graphics benchmark November 28 2026 |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | search_query | site:openreview.net "graphics" "Nov" "2026" |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | search_query | site:dl.acm.org "ShaderAgent" |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/html/2611.33617v1 [find: 3.1] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/html/2611.33617v1 [find: tool] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/html/2611.33885v1 [find: Box-Surface Latent Memory] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/html/2611.33705v1 [find: 3.2] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/html/2611.33705v1 [find: MCP] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/html/2611.29184v1 [find: 3.3] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/abs/2611.29184 [find: Authors:] |
| [09](retrieval/09.json) | 2026-11-29T20:00:18+00:00 | find | https://arxiv.org/abs/2611.33705 [find: Authors:] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | search_query | agent SVG editable diagram "2026-11-29" |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | search_query | agent articulated assets rig generation "2026-11-28" |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | search_query | "BlenderGym" "November 2026" new benchmark |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.33617v1 [find: history] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.33617v1 [find: validation] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.33617v1 [find: LLM] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.33885v1 [find: multi-round] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.29184v1 [find: Abstract] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.29184v1 [find: Blender] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.33705v1 [find: build plan] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://arxiv.org/html/2611.33705v1 [find: tools] |
| [10](retrieval/10.json) | 2026-11-29T20:00:26+00:00 | find | https://github.com/gaoypeng/opentopos [find: research preview] |

## Query-family coverage

- 2d: partial; journals 02, 06, 08, 10.
- object: partial; journals 01, 02, 05, 06, 09.
- cad: partial; journals 01, 04, 05, 07.
- scene: partial; journals 01, 04, 05, 08.
- articulation: partial; journals 02, 10.
- animation: partial; journals 02, 06, 08.
- simulation: partial; journals 03, 06, 07, 09.
- benchmark: partial; journals 03, 04, 05, 07, 09, 10.
- harness: partial; journals 03, 04, 06, 07, 09, 10.

## Previously reported identity signals

These resurfaced in current searches; prior dates are historical context, not fresh checks.

- 2609.29621: AgenticCADedit: A Stateful, Tool-Mediated Agentic Approach to Multimodal 3D CAD Editing
- 2607.21522: GS-Agent: Creating 4D Physical Worlds With Generative Simulation
- 2609.36593: Text2Sim: Agentic Physics-Based Simulation Generation with Distilled Expertise
- 2610.34745: SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments
- 2610.39924: PhysAg3D: Bridging 3D Generative and Agentic Models for High-Fidelity and Physically-Interactive Assets
- 2608.26238: Procedura: Agentic 3D Modeling with Procedural Control
- 2607.13318: Reflecting Process Expertise in Procedural Material Generation

## Preserved exclusions

- TaoMate-R1: Temporal Role Specialization for Streaming Multi-Reference Video Generation — historical exclusion; daily/2026-11-10/run.json
- 3A-VLA: Abstraction-Aligned Action Learning for Vision-Language Agents in 3D Game Worlds — historical exclusion; daily/2026-11-10/run.json
- Pose Distance Fields for Humanoid Robots — historical exclusion; daily/2026-11-10/run.json
- DORIS: Polarization Aware Multimodal Degradation Perception for Underwater Image Restoration — historical exclusion; daily/2026-11-10/run.json
- 3D-Agent Blender AI Plugin — historical exclusion; daily/2026-11-16/run.json
- SKILL.PNG: Learning Agent Skills in Pixel Space — historical exclusion; daily/2026-11-20/run.json
- Same Pixels, Different Documents: Measuring Part-Level Editability in Image Vectorization — historical exclusion; daily/2026-11-23/run.json
- Learning the Next Best Move with Visual Diffusion Models — historical exclusion; daily/2026-11-24/run.json
- Rethinking Video Agents: When and Why Video Harnesses Work — historical exclusion; daily/2026-11-25/run.json
- Residual Guidance for Real-Time Interactive Video Generation — historical exclusion; daily/2026-11-26/run.json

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
