# Agentic Graphics daily report
Date: 2026-12-12 | Timezone: America/Chicago | As of: 2026-12-12T14:00:21-06:00
partial browser-based same-day search; source coverage incomplete
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- December 12 covers local midnight through 14:00:21 CST, the actual execution start; later retrieval does not extend eligibility.
- One live retrieval pass: 10 search batches, 30 queries, 24 primary-open attempts and 87.654 seconds, including a find-only follow-up. Search/open caps ended retrieval before the six-minute ceiling; no padding.
- All nine query families and five source families were attempted, but selected excerpts and unexhausted category pagination limit coverage.
- Target HF page and PAGen project failed; OpenReview returned a loading shell. Venue schedules, curation dates, indexing dates and repository activity are not paper publication events.
- Six candidates were freshly screened. Their verified events fall within the separate seven-day catch-up lane; no older backlog was newly resolved. Remaining leads and historical exclusions preserve provenance without fresh-check claims.
- Frozen October 15 snapshot retained. Tools labels remain provisional, memory wording inconsistent, and uncertain cells explicit. No recall guarantee or empirical reproduction.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (6)

### [PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents](https://arxiv.org/abs/2612.17240)
core | Medium | new_relative_to_snapshot
Application: Static / Scene, Dynamic / Articulated assets; operations: Reconstruction, Editing
Interaction specifications connect contact optimization, agent-directed scene repair and separate visual review.
Scope: Interaction specifications connect contact optimization, agent-directed scene repair and separate visual review.
Limits: Selected primary passages; training, memory and software readiness remain unclear. Reposing does not establish temporal animation authoring.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Reconstructs editable people and objects. ([source](https://arxiv.org/html/2612.17240v1), Section 3) |
| input_form | Image | Starts from one photograph. ([source](https://arxiv.org/html/2612.17240v1), Section 3) |
| output | Graphics Artifact | Delivers separate meshes and reposable bodies. ([source](https://arxiv.org/html/2612.17240v1), Appendix A; Figure S2) |
| model_type | VLM | Multimodal agents inspect images and renders. ([source](https://arxiv.org/html/2612.17240v1), Sections 3.2–3.4) |
| model_training | Unclear |  |
| planning | PO-2 | Fixed stages precede agent-selected repairs. ([source](https://arxiv.org/html/2612.17240v1), Section 3; Appendix A, Editing agent) |
| workflow | Sequential | Submits one candidate at a time. ([source](https://arxiv.org/html/2612.17240v1), Appendix A, Editing agent) |
| update_strategy | Local Patch | Revises pose, objects and appearance. ([source](https://arxiv.org/html/2612.17240v1), Section 3.5) |
| verifier | Programmatic, Critic | Geometry tests complement separate reviewer calls. ([source](https://arxiv.org/html/2612.17240v1), Section 3.4; Appendix A, Review) |
| feedback_assessment | Diagnosis | Reviewer names unresolved checks and next actions. ([source](https://arxiv.org/html/2612.17240v1), Section 3.5) |
| feedback_observation | Visual, Structural Scene State | Multi-view renders and contact measurements guide repair. ([source](https://arxiv.org/html/2612.17240v1), Sections 3.4–3.5) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Agent invokes command-line scene tools. ([source](https://arxiv.org/html/2612.17240v1), Appendix A, Editing agent) |
| graphics_software | Unclear |  |
| tools | Graphics Operations, Solver Validator, Static Validator | Tools edit scenes, solve contacts and measure relations. ([source](https://arxiv.org/html/2612.17240v1), Appendix A, Editing agent) |
| resources | Unclear |  |
| representation | Geometry, Pixels | Meshes coexist with rendered review evidence. ([source](https://arxiv.org/html/2612.17240v1), Appendix A, Review) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-10T18:20:54+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 18:20:54 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-10T12:20:54-06:00", "primary_url": "https://arxiv.org/abs/2612.17240", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: [{"field": "feedback_assessment", "evidence": "Section 3.4 reports pass/fail/uncertain verdicts; the third value is not forced into Binary.", "primary_url": "https://arxiv.org/html/2612.17240v1", "locator": "Section 3.4", "recommendation": "monitor"}]

### [PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation](https://arxiv.org/abs/2612.10313)
core | Medium | new_relative_to_snapshot
Application: Static / Scene; operations: Generation, Editing
Navigation rollouts diagnose scene difficulty and guide constrained local edits before scenes train the policy.
Scope: Navigation rollouts diagnose scene difficulty and guide constrained local edits before scenes train the policy.
Limits: Project page was inaccessible. Navigation-policy optimization is not evidence of language-controller training; static scene construction is not dynamic authoring.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Generates and edits indoor scenes. ([source](https://arxiv.org/html/2612.10313v1), Section 3) |
| input_form | Language | Receives natural-language navigation tasks. ([source](https://arxiv.org/html/2612.10313v1), Section 3.1) |
| output | Structured Specification, Graphics Artifact | Scene graphs guide scene construction. ([source](https://arxiv.org/html/2612.10313v1), Section 3.1) |
| model_type | LLM | LLM proposes constrained scene edits. ([source](https://arxiv.org/html/2612.10313v1), Section 3.3) |
| model_training | Unclear |  |
| planning | PO-2 | Fixed stages contain generated editing plans. ([source](https://arxiv.org/html/2612.10313v1), Sections 3.1–3.3) |
| workflow | Sequential | Proposals execute in a prescribed order. ([source](https://arxiv.org/html/2612.10313v1), Section 3.3) |
| update_strategy | Local Patch, Candidate Selection | Edits selected regions and retains validated candidates. ([source](https://arxiv.org/html/2612.10313v1), Section 3.3) |
| verifier | Programmatic, Environment | Collision checks and policy rollouts determine retention. ([source](https://arxiv.org/html/2612.10313v1), Section 3.3) |
| feedback_assessment | Binary, Diagnosis | Validation failures and execution diagnosis guide edits. ([source](https://arxiv.org/html/2612.10313v1), Sections 3.2–3.3) |
| feedback_observation | Structural Scene State, Runtime | Geometry and rollout traces inform proposals. ([source](https://arxiv.org/html/2612.10313v1), Sections 3.2–3.3) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Structured Specification | Proposals specify targets, operations and bounds. ([source](https://arxiv.org/html/2612.10313v1), Section 3.3) |
| graphics_software | Unclear |  |
| tools | Graphics Operations, Static Validator | Editing tools and collision queries validate candidates. ([source](https://arxiv.org/html/2612.10313v1), Section 3.3) |
| resources | Unclear |  |
| representation | Geometry | Checks compare exported geometry and scene states. ([source](https://arxiv.org/html/2612.10313v1), Section 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T04:27:57+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 04:27:57 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-06T22:27:57-06:00", "primary_url": "https://arxiv.org/abs/2612.10313", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Editing
A coding agent changes measured motion tracks; a video generator realizes edits and a fresh agent session diagnoses revisions.
Scope: A coding agent changes measured motion tracks; a video generator realizes edits and a fresh agent session diagnoses revisions.
Limits: Selected passages only. Final VLM evaluation scores are not in-loop scores. User approval gates revision but is not treated as a human quality judgment. Agent adaptation and memory remain unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Edits actions and physical events in videos. ([source](https://arxiv.org/html/2612.17336v1), Section 1) |
| input_form | Video, Language | Receives a video and edit prompt. ([source](https://arxiv.org/html/2612.17336v1), Figure 3) |
| output | Program, Rendered Media | Writes track-transforming code and generates edited video. ([source](https://arxiv.org/html/2612.17336v1), Section 1) |
| model_type | VLM | Agent inspects frames and generated video. ([source](https://arxiv.org/html/2612.17336v1), Figure 3; Section 3, Review & revision) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Sequential | Track construction precedes generation and review. ([source](https://arxiv.org/html/2612.17336v1), Figure 3) |
| update_strategy | Local Patch | Revises target tracks after review. ([source](https://arxiv.org/html/2612.17336v1), Section 1) |
| verifier | Self, Critic | Self-checks tracks; a fresh session reviews video. ([source](https://arxiv.org/html/2612.17336v1), Figure 3; Section 3, Review & revision) |
| feedback_assessment | Diagnosis | Review identifies video failures for revision. ([source](https://arxiv.org/html/2612.17336v1), Section 1) |
| feedback_observation | Visual | Reviews video with track overlays. ([source](https://arxiv.org/html/2612.17336v1), Section 3, Review & revision) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Programs transform source into target tracks. ([source](https://arxiv.org/html/2612.17336v1), Section 1) |
| graphics_software | Unclear |  |
| tools | Perception models | SAM and AllTracker measure source motion. ([source](https://arxiv.org/html/2612.17336v1), Section 1) |
| resources | Unclear |  |
| representation | Code, Pixels | Track programs control generated video. ([source](https://arxiv.org/html/2612.17336v1), Section 1; Figure 3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-10T18:59:33+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 18:59:33 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-10T12:59:33-06:00", "primary_url": "https://arxiv.org/abs/2612.17336", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [StruC: Structured SVG Generation via Contour Latent Flow](https://arxiv.org/abs/2612.15910)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: 2D Graphics; operations: Reconstruction, Generation
A learned contour representation reconstructs editable SVG structure; useful as an enabling representation, with no demonstrated agent controller.
Scope: A learned contour representation reconstructs editable SVG structure; useful as an enabling representation, with no demonstrated agent controller.
Limits: Representation-only adjacent work. Training contour VAEs and flows is not LLM/VLM controller adaptation.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Image | Conditions contour flows on a raster image. ([source](https://arxiv.org/html/2612.15910v1), Figure 2) |
| output | Graphics Artifact | Assembles editable SVG paths and fills. ([source](https://arxiv.org/html/2612.15910v1), Abstract; Figure 2) |
| model_type | Not Applicable |  |
| model_training | Not Applicable |  |
| planning | Not Applicable |  |
| workflow | Not Applicable |  |
| update_strategy | Not Applicable |  |
| verifier | Not Applicable |  |
| feedback_assessment | Not Applicable |  |
| feedback_observation | Not Applicable |  |
| memory_time | Not Applicable |  |
| memory_reach | Not Applicable |  |
| action_type | Not Applicable |  |
| graphics_software | Not Applicable |  |
| tools | Not Applicable |  |
| resources | Not Applicable |  |
| representation | Layouts, Learned State | Layered contours are encoded in structured latents. ([source](https://arxiv.org/html/2612.15910v1), Figure 2; Section 3.5) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-09T23:44:46+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 9 Dec 2026 23:44:46 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-09T17:44:46-06:00", "primary_url": "https://arxiv.org/abs/2612.15910", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Cross-category; operations: Other
A survey organizes executable 3D programs and compares representations, agent systems and evaluation coverage.
Scope: A survey organizes executable 3D programs and compares representations, agent systems and evaluation coverage.
Limits: Survey context rather than one implemented controller. All 18 system cells are Not Applicable; cited systems are not merged into this record.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Not Applicable |  |
| input_form | Not Applicable |  |
| output | Not Applicable |  |
| model_type | Not Applicable |  |
| model_training | Not Applicable |  |
| planning | Not Applicable |  |
| workflow | Not Applicable |  |
| update_strategy | Not Applicable |  |
| verifier | Not Applicable |  |
| feedback_assessment | Not Applicable |  |
| feedback_observation | Not Applicable |  |
| memory_time | Not Applicable |  |
| memory_reach | Not Applicable |  |
| action_type | Not Applicable |  |
| graphics_software | Not Applicable |  |
| tools | Not Applicable |  |
| resources | Not Applicable |  |
| representation | Not Applicable |  |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-10T17:42:03+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 17:42:03 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-10T11:42:03-06:00", "primary_url": "https://arxiv.org/abs/2612.17181", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents](https://arxiv.org/abs/2612.17174)
scope_dependent | Medium | new_relative_to_snapshot
Application: 2D Graphics, Cross-category; operations: Generation, Other
A multimodal skill-routing benchmark includes a planner-driven visual-card creation pipeline; its principal task is retrieval.
Scope: A multimodal skill-routing benchmark includes a planner-driven visual-card creation pipeline; its principal task is retrieval.
Limits: Cells describe only visual-card construction. Router training and retrieval rankings do not establish authoring-model adaptation or in-loop feedback. Card-verification details were not established in the selected passages.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Visual cards summarize skills. ([source](https://arxiv.org/html/2612.17174v1), Section 3.1) |
| input_form | Document | Card planning starts from skill documents and schemas. ([source](https://arxiv.org/html/2612.17174v1), Section 3.1) |
| output | Structured Specification, Rendered Media | Visual plans guide generated card images. ([source](https://arxiv.org/html/2612.17174v1), Section 3.1) |
| model_type | VLM | MLLM planner writes visual specifications. ([source](https://arxiv.org/html/2612.17174v1), Section 3.1) |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Sequential | Schema parsing precedes planning and card generation. ([source](https://arxiv.org/html/2612.17174v1), Section 3.1) |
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
| representation | Layouts, Pixels | Plans arrange content into rendered visual cards. ([source](https://arxiv.org/html/2612.17174v1), Section 3.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-10T17:38:29+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 17:38:29 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-10T11:38:29-06:00", "primary_url": "https://arxiv.org/abs/2612.17174", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

## date_unresolved (0)

## unresolved (13)

### [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)
unresolved | Low | new_relative_to_snapshot
Application: Cross-category; operations: Unclear
Primary verification pending.
Scope: Carried unresolved from latest queue; fresh primary check pending.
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
| 2D Graphics | [StruC: Structured SVG Generation via Contour Latent Flow](https://arxiv.org/abs/2612.15910) [late_discovery]; [MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents](https://arxiv.org/abs/2612.17174) [late_discovery] |
| Static / Object | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents](https://arxiv.org/abs/2612.17240) [late_discovery]; [PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation](https://arxiv.org/abs/2612.10313) [late_discovery] |
| Dynamic / Articulated assets | [PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents](https://arxiv.org/abs/2612.17240) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336) [late_discovery] |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | None verified in this run |
| Cross-category | [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181) [late_discovery]; [MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents](https://arxiv.org/abs/2612.17174) [late_discovery]; [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) [unresolved]; [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is limited by inaccessible pages, selected primary excerpts and indexing lag. Six recent records retain catch-up evidence: three core systems, two adjacent works and one scope-dependent card-generation pipeline.

Window: 2026-12-12T00:00:00-06:00 through 2026-12-12T14:00:21-06:00. Retrieval: 10 batches, 30 queries, 24 attempted opens, 87.654 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents | new_to_us_catch_up | first_submission 2026-12-10T12:20:54-06:00 (not_seen_in_supplied_history) |
| PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation | new_to_us_catch_up | first_submission 2026-12-06T22:27:57-06:00 (not_seen_in_supplied_history) |
| Agentic Video Motion Editing with Point Tracks | new_to_us_catch_up | first_submission 2026-12-10T12:59:33-06:00 (not_seen_in_supplied_history) |
| StruC: Structured SVG Generation via Contour Latent Flow | new_to_us_catch_up | first_submission 2026-12-09T17:44:46-06:00 (not_seen_in_supplied_history) |
| 3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications | new_to_us_catch_up | first_submission 2026-12-10T11:42:03-06:00 (not_seen_in_supplied_history) |
| MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents | new_to_us_catch_up | first_submission 2026-12-10T11:38:29-06:00 (not_seen_in_supplied_history) |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven categories reached; only selected listing and method excerpts screened. CV recent pagination was not exhausted. Listing/announcement days are not submission days. |
| hugging_face | partial | December 12 page inaccessible; December 11 reached. Curated dates establish discovery leads only. |
| openreview | partial | Conference page returned a loading shell. Searches surfaced older PDFs; no fresh forum/version chronology verified. |
| official_venues | partial | SIGGRAPH Asia StructSVG schedule reached; searches did not establish a primary publication timestamp. Broader proceedings not exhaustively reviewed. |
| project_author_lab | partial | PAGen official project page inaccessible; official project and repository search snippets reached. No repository activity promoted to a paper event. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-12T20:01:12.874Z | search_query | "agentic" graphics "December 12, 2026" |
| [01](retrieval/01.json) | 2026-12-12T20:01:12.874Z | search_query | "agent" "SVG" "December 2026" |
| [01](retrieval/01.json) | 2026-12-12T20:01:12.874Z | search_query | "agentic" "3D" "December 2026" generation |
| [01](retrieval/01.json) | 2026-12-12T20:01:12.874Z | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-12T20:01:12.874Z | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-12T20:01:12.874Z | open | https://huggingface.co/papers/date/2026-12-12 |
| [02](retrieval/02.json) | 2026-12-12T20:01:18.104Z | search_query | agentic CAD geometry modeling arxiv December 2026 |
| [02](retrieval/02.json) | 2026-12-12T20:01:18.104Z | search_query | agent articulated assets animation simulation arxiv December 2026 |
| [02](retrieval/02.json) | 2026-12-12T20:01:18.104Z | search_query | site:openreview.net graphics agent SVG 2026 |
| [02](retrieval/02.json) | 2026-12-12T20:01:18.104Z | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-12T20:01:18.104Z | open | https://arxiv.org/list/cs.HC/new |
| [02](retrieval/02.json) | 2026-12-12T20:01:18.104Z | open | https://openreview.net/group?id=NeurIPS.cc/2026/Conference |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | search_query | "agentic" graphics benchmark harness "2026-12-11" |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | search_query | site:arxiv.org "graphics" "12 Dec 2026" |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | search_query | site:arxiv.org "PRIMA" "2612.17240" |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | open | https://arxiv.org/list/cs.RO/new |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | find | https://arxiv.org/list/cs.GR/new [find: Title:] |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | find | https://arxiv.org/list/cs.CV/recent [find: agent] |
| [03](retrieval/03.json) | 2026-12-12T20:01:25.161Z | find | https://arxiv.org/list/cs.HC/new [find: Title:] |
| [04](retrieval/04.json) | 2026-12-12T20:01:31.713Z | search_query | site:huggingface.co/papers "Dec 12, 2026" |
| [04](retrieval/04.json) | 2026-12-12T20:01:31.713Z | search_query | site:openreview.net "agentic" "graphics" |
| [04](retrieval/04.json) | 2026-12-12T20:01:31.713Z | search_query | site:sa2026.conference-schedule.org "agent" graphics |
| [04](retrieval/04.json) | 2026-12-12T20:01:31.713Z | open | https://huggingface.co/papers/date/2026-12-11 |
| [04](retrieval/04.json) | 2026-12-12T20:01:31.713Z | open | https://sa2026.conference-schedule.org/presentation/?id=papers_2622&sess=sess149 |
| [04](retrieval/04.json) | 2026-12-12T20:01:31.713Z | open | https://arxiv.org/abs/2612.17240 |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | search_query | site:arxiv.org agent graphics "12 Dec 2026" |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | search_query | site:arxiv.org SVG figure agent "11 Dec 2026" |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | search_query | "PRIMA" "Human-Object-Scene" reconstruction |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | open | https://arxiv.org/html/2612.17240v1 |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | open | https://arxiv.org/abs/2612.15910 |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | open | https://arxiv.org/html/2612.15910v1 |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | find | https://arxiv.org/abs/2612.17240 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | find | https://arxiv.org/list/cs.GR/new [find: Abstract:] |
| [05](retrieval/05.json) | 2026-12-12T20:01:40.626Z | find | https://huggingface.co/papers/date/2026-12-11 [find: 3D] |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | search_query | "agent" "Blender" "December 2026" paper |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | search_query | "agentic" simulation animation "2026-12-12" |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | search_query | "Worlds at Anchor" "Agentic Video Motion Editing" |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | open | https://arxiv.org/abs/2612.10313 |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | open | https://arxiv.org/html/2612.10313v1 |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | open | https://doublebeta25.github.io/PAGen/ |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | find | https://arxiv.org/html/2612.17240v1 [find: 3.4] |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | find | https://arxiv.org/abs/2612.15910 [find: Submission history] |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | find | https://arxiv.org/html/2612.15910v1 [find: Abstract] |
| [06](retrieval/06.json) | 2026-12-12T20:01:50.249Z | find | https://sa2026.conference-schedule.org/presentation/?id=papers_2622&sess=sess149 [find: Description] |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | search_query | "3D Coding" "Foundations" "2612.17181" |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | search_query | agent graphics verifier memory planning benchmark |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | search_query | "Agentic Video Motion Editing with Point Tracks" |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | open | https://arxiv.org/abs/2612.17181 |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | open | https://arxiv.org/html/2612.17181v1 |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | open | https://arxiv.org/abs/2612.17174 |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | find | https://arxiv.org/abs/2612.10313 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | find | https://arxiv.org/html/2612.10313v1 [find: 3.] |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | find | https://arxiv.org/html/2612.17240v1 [find: Visual Review and Acceptance] |
| [07](retrieval/07.json) | 2026-12-12T20:01:58.646Z | find | https://arxiv.org/html/2612.15910v1 [find: flow] |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | search_query | site:arxiv.org "agent" "graphics" "11 Dec 2026" |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | search_query | site:openreview.net "2026" "CAD" agent |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | search_query | "Worlds at Anchor" arxiv |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | open | https://arxiv.org/abs/2612.17336 |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | open | https://arxiv.org/html/2612.17336v1 |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | open | https://arxiv.org/html/2612.17174v1 |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | find | https://arxiv.org/abs/2612.17181 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | find | https://arxiv.org/abs/2612.17174 [find: Submission history] |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | find | https://arxiv.org/html/2612.17181v1 [find: Abstract] |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | find | https://arxiv.org/html/2612.10313v1 [find: Editing] |
| [08](retrieval/08.json) | 2026-12-12T20:02:08.784Z | find | https://arxiv.org/html/2612.17240v1 [find: Editing agent.] |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | search_query | "ManimAgent" new agent animation 2026 |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | search_query | "SceneSmith" agent scene December 2026 |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | search_query | "Agentic Graphics" "December 12" research |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | find | https://arxiv.org/abs/2612.17336 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | find | https://arxiv.org/html/2612.17336v1 [find: coding agent] |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | find | https://arxiv.org/html/2612.17336v1 [find: review] |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | find | https://arxiv.org/html/2612.17174v1 [find: Abstract] |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | find | https://arxiv.org/html/2612.17181v1 [find: survey] |
| [09](retrieval/09.json) | 2026-12-12T20:02:18.095Z | find | https://arxiv.org/html/2612.10313v1 [find: Planning] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | search_query | site:arxiv.org "agentic" graphics "2026-12-12" |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | search_query | site:dl.acm.org agent graphics SVG 2026 December |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | search_query | site:github.com "agentic" "graphics" "2026-12-12" |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/abs/2612.17181 [find: Abstract:] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/abs/2612.17174 [find: Abstract:] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/html/2612.17174v1 [find: graphics] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/html/2612.17174v1 [find: router] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/html/2612.17336v1 [find: This session] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/html/2612.17336v1 [find: off-the-shelf] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/html/2612.10313v1 [find: Given a] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/list/cs.RO/new [find: agent] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/list/cs.MM/new [find: Title:] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/list/eess.IV/new [find: Title:] |
| [10](retrieval/10.json) | 2026-12-12T20:02:29.808Z | find | https://arxiv.org/list/cs.AI/new [find: graphics] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/html/2612.17174v1 [find: We introduce] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/html/2612.17174v1 [find: image] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/html/2612.17181v1 [find: We present] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/html/2612.17336v1 [find: approval] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/abs/2612.17240 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/abs/2612.10313 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/abs/2612.17336 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/abs/2612.17181 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-12T20:02:39.606Z | find | https://arxiv.org/html/2612.10313v1 [find: Diagnosis] |

## Query-family coverage

- 2d: partial; journals 01, 04, 05, 07, 10
- object: partial; journals 01, 05, 06, 10
- cad: partial; journals 02, 08, 10
- scene: partial; journals 01, 04, 05, 06, 08, 09, 10, 11
- articulation: partial; journals 02, 03, 05, 10
- animation: partial; journals 02, 03, 06, 07, 08, 09, 10, 11
- simulation: partial; journals 02, 03, 06, 10
- benchmark: partial; journals 03, 07, 08, 09, 10, 11
- harness: partial; journals 03, 04, 07, 08, 09, 10, 11

## Pending queue

Unless explicitly marked as a fresh venue check or new discovery lead in run.json, these are carried historical observations, not fresh access claims.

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
- StructSVG: Tree-Graph Guided Multi-Agent Text-to-SVG Generation: Venue description reached again; canonical manuscript identity and primary publication history remain unresolved.
- Designing in Context: A Scene-Contextual 2D-to-3D Generative AI Pipeline for Conversational XR Space Design: Publisher search excerpt only; primary manuscript, date and scope not screened.
- Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation: Primary category passage establishes a visual-program lead; canonical history and full scope not checked before the open cap.
- How Mazda and OpenAI are rethinking automotive design with Astra: Official search result describes iterative CAD/simulation work and gives December 9 as a date only. Research paper identity and timezone-resolved release event unestablished; retain as a signal.
- WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis: Primary RO listing title only; graphics auditing scope and canonical submission history remain unchecked.
- AppCards visualization application proposal (listing lead): Primary HC excerpt describes agent-ready specifications for visualization applications. Canonical identity, event and method remain unchecked.
- Qwen-SVG: Official repository and report link reached; paper method and timezone-resolved release event unverified.
- Meshy Agent Desktop App: Syndicated commercial announcement; official research identity and primary event not checked.
- RobotArena∞ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring: RO category lead; graphics scope and canonical history not checked.
- Spatial++: Investigations in Embodied Interaction Configurations for Co-Creating with Real-Time Generative AI: HC category lead; canonical history and graphics authoring scope unchecked.
- SOLA: Text-Based Animated Vector Graphics Generation with Agentic Orchestration: Older OpenReview PDF search lead; canonical forum identity/history not verified.
- SparseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control: Secondary search excerpt only; canonical identity/date and animation scope unchecked.
- AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation: Secondary abstract lead; primary history and whether the method is agentic remain unchecked.
- Hard-CAD: Contract-based diagnostics for generated CAD geometry: Publisher search lead only; canonical date and diagnostics method await primary open.
- Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors: Search-returned primary abstract is a lead; canonical history, revision and whether agents denote cameras rather than controllers require checking.
- ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns: MM listing only; primary history and agentic scope unchecked.
- Descript: Creating and Composing Reusable Image-Based Palettes from Hand-Crafted Material: HC title lead; agentic scope and canonical history not screened.
- A Ray-Tracing GPU Simulator Calibrated Through LLM Agents: Secondary listing lead; canonical identity/date and graphics-versus-hardware simulation scope unchecked.
- LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction: Mirror search lead only; primary method and history unverified.

## Previously reported identity signals

These search-returned identities match supplied history. Their events were not freshly reverified and are not new discoveries.

- Training and Agentic Inference Strategies for LLM-based Manim Animation Generation (arXiv 2604.18364).
- ManimAgent: Self-Evolving Multimodal Agents for Visual Education (arXiv 2606.30296).
- Embodied CAD: Solver-Grounded LLM Agents for Parametric B-Rep Assembly Modeling (arXiv 2606.31252).
- AgentsCAD: Automated Design for Manufacturing of FDM Parts via Multi-Agent LLM Reasoning and Geometric Feature Recognition (arXiv 2607.02448).
- CADForge: Agentic Single-View CAD Reconstruction with Explicit Geometry Reasoning (arXiv 2610.04262).
- Parametric CAD Bench v3: Evaluating Agentic Parametric CAD Authoring from Text and Engineering Drawings (arXiv 2611.02659).
- Mining and Simulating Engineer Workflows for Agentic CAD Modeling (arXiv 2611.38444).
- AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly (arXiv 2611.40798).
- ArticuLatent: Grounding Articulation in Generative Latent Space (arXiv 2612.04937).

## Known source rediscoveries

- SceneSmith and ManimAgent: Alias searches returned known corpus/project identities; no newly verified event claimed.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
