# Agentic Graphics daily report
Date: 2026-12-11 | Timezone: America/Chicago | As of: 2026-12-11T14:00:21-06:00
partial browser-based same-day search; source coverage incomplete
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- December 11 covers local midnight through 14:00:21 America/Chicago, the actual start clock; later retrieval does not extend event eligibility.
- One live pass used 10 search batches, 30 queries and 24 primary opens in 87 seconds; an additional find-only call read already-opened pages. No time padding or recall guarantee.
- Nine query families and five source families were attempted. Seven arXiv category surfaces were reached; CV recent exposed only the first 50 of 208 December 11 listings. Selected passages do not imply complete category screening.
- Dated Hugging Face and OpenReview search pages were inaccessible. HF main feed, official workshop and official repository were reached. Announcements, curation dates and schedules are not publication dates.
- Seven candidates were freshly screened. Six identities are new-to-us catch-up; WorldSmith adds a newly verified revision to a known identity. Remaining leads and prior exclusions retain provenance without invented fresh checks.
- The October 15 frozen snapshot remains unrefreshed. Tools labels are provisional and memory terminology is inconsistent; unknown cells remain explicit.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## Seven-day catch-up (7)

### [FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation](https://arxiv.org/abs/2612.16979)
core | Medium | new_relative_to_snapshot
Application: 2D Graphics; operations: Generation, Editing
A multimodal controller builds editable figures and repairs them using structural checks and a separate visual critic.
Scope: A multimodal controller builds editable figures and repairs them using structural checks and a separate visual critic.
Limits: Selected method passages; publication-readability evaluation is separate from internal critic feedback. Training and memory reach remain unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Authors scientific figures. ([source](https://arxiv.org/html/2612.16979v1), Abstract) |
| input_form | Language | Receives scientific requirements. ([source](https://arxiv.org/html/2612.16979v1), Section 3.3) |
| output | Graphics Artifact | Exports editable SVG. ([source](https://arxiv.org/html/2612.16979v1), Section 3.3) |
| model_type | VLM | Multimodal policy inspects previews. ([source](https://arxiv.org/html/2612.16979v1), Abstract) |
| model_training | Unclear |  |
| planning | PO-2 | Fixed phases constrain model-directed construction. ([source](https://arxiv.org/html/2612.16979v1), Supplement S6.1) |
| workflow | Graph-Structured | Calls follow dependencies and write order. ([source](https://arxiv.org/html/2612.16979v1), Section 3.2) |
| update_strategy | Local Patch, Regeneration, Candidate Selection | Patches objects, rebuilds components, selects exportable candidates. ([source](https://arxiv.org/html/2612.16979v1), Section 3.3) |
| verifier | Critic, Programmatic | Separate critic complements deterministic checks. ([source](https://arxiv.org/html/2612.16979v1), Section 3.3) |
| feedback_assessment | Score, Diagnosis | Ratings and localized defects guide repair. ([source](https://arxiv.org/html/2612.16979v1), Section 3.3) |
| feedback_observation | Visual, Structural Scene State, Runtime | Previews, object checks and diagnostics inform updates. ([source](https://arxiv.org/html/2612.16979v1), Abstract; Section 3.3) |
| memory_time | Short-Term Memory | Scene versions persist across calls. ([source](https://arxiv.org/html/2612.16979v1), Section 3.2) |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Policy calls drawing and chart tools. ([source](https://arxiv.org/html/2612.16979v1), Abstract; Section 3.2) |
| graphics_software | Agent-Ready | Runtime exposes scene tools and structured state. ([source](https://arxiv.org/html/2612.16979v1), Supplement S6.1) |
| tools | Graphics Operations, Static Validator | Drawing calls and geometry checks. ([source](https://arxiv.org/html/2612.16979v1), Section 3.3; Supplement S6.1) |
| resources | Assets | Retains reusable icon bindings. ([source](https://arxiv.org/html/2612.16979v1), Section 3.2; Supplement S6.1) |
| representation | Layouts, Pixels | Native objects and rendered previews coexist. ([source](https://arxiv.org/html/2612.16979v1), Section 3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-10T15:54:43+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 15:54:43 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-10T09:54:43-06:00", "primary_url": "https://arxiv.org/abs/2612.16979", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance](https://arxiv.org/abs/2612.17010)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation
Contact plans connect semantic action choices to agent-directed motion refinement.
Scope: Contact plans connect semantic action choices to agent-directed motion refinement.
Limits: Selected passages; user-study preferences are offline evaluation, not in-loop human verification. Model adaptation and memory were not established.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Synthesizes human-scene motion. ([source](https://arxiv.org/html/2612.17010v1), Abstract) |
| input_form | Language, 3D Representation | Uses action descriptions and scenes. ([source](https://arxiv.org/html/2612.17010v1), Section 3; Figure 2) |
| output | Graphics Artifact, Structured Specification | Produces motion through explicit contact plans. ([source](https://arxiv.org/html/2612.17010v1), Section 3) |
| model_type | LLM | Language agent constructs contact plans. ([source](https://arxiv.org/html/2612.17010v1), Figure 2) |
| model_training | Unclear |  |
| planning | PO-2 | Agent proposes plans within fixed refinement stages. ([source](https://arxiv.org/html/2612.17010v1), Sections 3.1–3.2) |
| workflow | Unclear |  |
| update_strategy | Replanning, Local Patch | Revises failed hypotheses and redrafts keyframes. ([source](https://arxiv.org/html/2612.17010v1), Section 3.1; Section 3.2) |
| verifier | Programmatic | Geometric feasibility screens contact hypotheses. ([source](https://arxiv.org/html/2612.17010v1), Section 3.1; Appendix D.1) |
| feedback_assessment | Binary, Diagnosis | Failed checks return reasons for replanning. ([source](https://arxiv.org/html/2612.17010v1), Appendix D.1) |
| feedback_observation | Visual, Structural Scene State | Visual and numerical diagnostics guide tools. ([source](https://arxiv.org/html/2612.17010v1), Section 3.2) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Director configures fitting and optimization tools. ([source](https://arxiv.org/html/2612.17010v1), Section 3.2) |
| graphics_software | Unclear |  |
| tools | Solver Validator, Graphics Operations | Optimization and local redrafting modify poses. ([source](https://arxiv.org/html/2612.17010v1), Section 3.2) |
| resources | Unclear |  |
| representation | Geometry, Dynamic State | Contact geometry constrains motion keyframes. ([source](https://arxiv.org/html/2612.17010v1), Sections 3.1–3.2) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-10T16:10:41+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 16:10:41 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-10T10:10:41-06:00", "primary_url": "https://arxiv.org/abs/2612.17010", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/05.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Agentic Design of Architectural Brick Models](https://arxiv.org/abs/2612.14831)
core | Medium | new_relative_to_snapshot
Application: Static / Object, Static / Scene; operations: Generation, Editing
Construction knowledge and reference-specific diagnostics guide editable architectural brick assemblies.
Scope: Construction knowledge and reference-specific diagnostics guide editable architectural brick assemblies.
Limits: BAS evidence includes illustrative revision pairs and retrospective scoring; this does not establish universal automated validation or physical buildability. Static flexible parts are not simulated dynamics.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling | Builds architectural brick assemblies. ([source](https://arxiv.org/html/2612.14831v1), Section 3.1) |
| input_form | Language, Image | Uses descriptions, photographs and maps. ([source](https://arxiv.org/html/2612.14831v1), Section 3.1) |
| output | Graphics Artifact, Structured Specification | Outputs identified parts and transforms. ([source](https://arxiv.org/html/2612.14831v1), Section 3.1) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch | Coordinator requests deficient-feature revisions. ([source](https://arxiv.org/html/2612.14831v1), Section 4) |
| verifier | Unclear |  |
| feedback_assessment | Score, Diagnosis | BAS diagnoses proportions and features. ([source](https://arxiv.org/html/2612.14831v1), Section 4) |
| feedback_observation | Visual, Structural Scene State | Renders and geometric measurements inform revision. ([source](https://arxiv.org/html/2612.14831v1), Section 4) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Documentation & Rules | Curated construction techniques guide design. ([source](https://arxiv.org/html/2612.14831v1), Abstract; Section 3.1) |
| representation | Geometry | Part instances carry transforms and connections. ([source](https://arxiv.org/html/2612.14831v1), Section 3.1) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-09T11:48:22+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 9 Dec 2026 11:48:22 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-09T05:48:22-06:00", "primary_url": "https://arxiv.org/abs/2612.14831", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Programmatic Discovery of Physical Dynamics](https://arxiv.org/abs/2612.11280)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Physical simulation and effects; operations: Generation, Reconstruction
AutoSim searches executable physics programs using measured predictions and an inspectable program archive.
Scope: AutoSim searches executable physics programs using measured predictions and an inspectable program archive.
Limits: Graphics scope rests on fluid/smoke reconstruction; the paper also covers broader science. Today’s secondary release stories do not establish a new paper event.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Simulation | Learns fluid and smoke dynamics programs. ([source](https://arxiv.org/html/2612.11280v2), Introduction) |
| input_form | Unclear |  |
| output | Program | Generates executable simulator source. ([source](https://arxiv.org/html/2612.11280v2), Section 3.1) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Graph-Structured | Search branches from retained programs. ([source](https://arxiv.org/html/2612.11280v2), Section 3.1) |
| update_strategy | Local Patch, Candidate Selection | Chooses parents and modifies source. ([source](https://arxiv.org/html/2612.11280v2), Section 3.1) |
| verifier | Programmatic | External evaluator measures executions. ([source](https://arxiv.org/html/2612.11280v2), Sections 3.1–3.3) |
| feedback_assessment | Score, Binary | Errors and executability guide subsequent calls. ([source](https://arxiv.org/html/2612.11280v2), Sections 3.1–3.3) |
| feedback_observation | Runtime | Stores failed executions and diagnostics. ([source](https://arxiv.org/html/2612.11280v2), Section 3.1) |
| memory_time | Short-Term Memory | Archive retains analyses during each search. ([source](https://arxiv.org/html/2612.11280v2), Section 3.2) |
| memory_reach | Global Memory | Selection, modification and analysis access shared records. ([source](https://arxiv.org/html/2612.11280v2), Sections 3.1–3.2) |
| action_type | Code/Script, Tool/Function Call | Writes programs and inspects command-line records. ([source](https://arxiv.org/html/2612.11280v2), Sections 3.1–3.2) |
| graphics_software | Unclear |  |
| tools | Execution Utilities | Executes candidates and queries stored results. ([source](https://arxiv.org/html/2612.11280v2), Section 3.2; Appendix A.2) |
| resources | Documentation & Rules, Examples & Trajectories | Receives dataset descriptions and available solver source. ([source](https://arxiv.org/html/2612.11280v2), Section 3.2) |
| representation | Code, Dynamic State | Programs predict evolving physical fields. ([source](https://arxiv.org/html/2612.11280v2), Sections 3.1–3.3) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-07T15:17:47+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 7 Dec 2026 15:17:47 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-07T09:17:47-06:00", "primary_url": "https://arxiv.org/abs/2612.11280", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}, {"type": "revision", "value": "2026-12-09T00:43:16+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 9 Dec 2026 00:43:16 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-08T18:43:16-06:00", "primary_url": "https://arxiv.org/abs/2612.11280", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Coding2Anything: Code as an Interface for Generation](https://arxiv.org/abs/2612.11844)
enabling_or_adjacent | Medium | new_relative_to_snapshot
Application: Cross-category; operations: Other
A cross-domain survey compares code-mediated production and separates execution success from task completion.
Scope: A cross-domain survey compares code-mediated production and separates execution success from task completion.
Limits: Survey context, not one authoring system; system-axis labels are not applicable. Canonical abstract and official companion read, not the full survey.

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

Events: [{"type": "first_submission", "value": "2026-12-06T15:49:13+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sun, 6 Dec 2026 15:49:13 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-06T09:49:13-06:00", "primary_url": "https://arxiv.org/abs/2612.11844", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}, {"type": "revision", "value": "2026-12-10T03:49:36+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 03:49:36 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-09T21:49:36-06:00", "primary_url": "https://arxiv.org/abs/2612.11844", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Code as Pixels: Language Model Programs for Better Image Diffusion](https://arxiv.org/abs/2612.17346)
core | Medium | new_relative_to_snapshot
Application: 2D Graphics; operations: Generation, Editing
An editing agent revises Python programs and diffusion settings to correct image structure.
Scope: An editing agent revises Python programs and diffusion settings to correct image structure.
Limits: Sparse method excerpts establish agent-controlled repair, but not training, memory or verifier roles; those fields remain unclear.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Image, Language | Uses source images and editable prompts. ([source](https://arxiv.org/html/2612.17346v1), Method, hyperparameter adjustment) |
| output | Program, Rendered Media | Runs Python edits and renders images. ([source](https://arxiv.org/html/2612.17346v1), Method, program revision and post-render refinement) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch, Regeneration | Rewrites scripts or fixes local rendered defects. ([source](https://arxiv.org/html/2612.17346v1), Method, program revision and post-render refinement) |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Unclear |  |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Python scripts perform image edits. ([source](https://arxiv.org/html/2612.17346v1), Method, program revision) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Pixels | Programs transform image pixels. ([source](https://arxiv.org/html/2612.17346v1), Method, program revision) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-12-10T18:59:58+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Thu, 10 Dec 2026 18:59:58 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-10T12:59:58-06:00", "primary_url": "https://arxiv.org/abs/2612.17346", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609)
core | Medium | new_relative_to_snapshot
Application: Static / Object, Static / Scene, Dynamic / Animation and temporal scene; operations: Generation, Reconstruction, Editing
One Blender-centered agent framework supports asset editing, rig animation and scene construction.
Scope: One Blender-centered agent framework supports asset editing, rig animation and scene construction.
Limits: Fresh canonical abstract/history only. November v1 is known; December v2 is newly verified. No claim about the technical delta between versions.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Animation | Edits assets and animates rigs. ([source](https://arxiv.org/abs/2611.38609), Abstract) |
| input_form | Unclear |  |
| output | Program, Graphics Artifact | Authors Blender programs and explicit assets. ([source](https://arxiv.org/abs/2611.38609), Abstract) |
| model_type | VLM | Vision-language agent authors and inspects. ([source](https://arxiv.org/abs/2611.38609), Abstract) |
| model_training | Off-the-Shelf | No task-specific agent training. ([source](https://arxiv.org/abs/2611.38609), Abstract) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch | Editing uses local mesh operations. ([source](https://arxiv.org/abs/2611.38609), Abstract) |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Visual | Rendered results guide revision. ([source](https://arxiv.org/abs/2611.38609), Abstract) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script, Tool/Function Call | Writes code and invokes specialists. ([source](https://arxiv.org/abs/2611.38609), Abstract) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Programs, assets and renders coexist. ([source](https://arxiv.org/abs/2611.38609), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-28T07:31:15+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sat, 28 Nov 2026 07:31:15 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-28T01:31:15-06:00", "primary_url": "https://arxiv.org/abs/2611.38609", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/10.json", "prior_event_status": "already_seen"}, {"type": "revision", "value": "2026-12-06T07:33:32+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Sun, 6 Dec 2026 07:33:32 UTC", "raw_source_timezone": "UTC", "local_value": "2026-12-06T01:33:32-06:00", "primary_url": "https://arxiv.org/abs/2611.38609", "authority": "primary", "version": "v2", "evidence": "arXiv submission history reports v2 at the preserved UTC timestamp.", "locator": "Submission history, v2", "raw_evidence_archive": "retrieval/10.json", "prior_event_status": "not_seen_in_supplied_history"}]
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
| 2D Graphics | [FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation](https://arxiv.org/abs/2612.16979) [late_discovery]; [Code as Pixels: Language Model Programs for Better Image Diffusion](https://arxiv.org/abs/2612.17346) [late_discovery] |
| Static / Object | [Agentic Design of Architectural Brick Models](https://arxiv.org/abs/2612.14831) [late_discovery]; [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery]; [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Static / CAD | None verified in this run |
| Static / Scene | [Agentic Design of Architectural Brick Models](https://arxiv.org/abs/2612.14831) [late_discovery]; [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery] |
| Dynamic / Articulated assets | [OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback](https://github.com/gaoypeng/opentopos) [unresolved] |
| Dynamic / Animation and temporal scene | [CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance](https://arxiv.org/abs/2612.17010) [late_discovery]; [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) [late_discovery] |
| Dynamic / Physical simulation and effects | [Programmatic Discovery of Physical Dynamics](https://arxiv.org/abs/2612.11280) [late_discovery] |
| Datasets and Benchmarks | None verified in this run |
| Cross-category | [Coding2Anything: Code as an Interface for Generation](https://arxiv.org/abs/2612.11844) [late_discovery]; [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) [unresolved]; [Agentic Graphics (SIGGRAPH Asia course)](https://dl.acm.org/doi/10.1145/3829341.3850004) [unresolved]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Execution and event comparison

No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Coverage is bounded by indexing, blocked pages and selective primary reading. Seven records supply seven-day catch-up evidence, including a newly verified WorldSmith revision; its previously reported v1 is separately identified.

Window: 2026-12-11T00:00:00-06:00 through 2026-12-11T14:00:21-06:00. Retrieval: 10 batches, 30 queries, 24 attempted opens, 87 seconds.

| Paper | Disposition | Chicago event(s) |
|---|---|---|
| FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation | new_to_us_catch_up | first_submission 2026-12-10T09:54:43-06:00 (not_seen_in_supplied_history) |
| CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance | new_to_us_catch_up | first_submission 2026-12-10T10:10:41-06:00 (not_seen_in_supplied_history) |
| Agentic Design of Architectural Brick Models | new_to_us_catch_up | first_submission 2026-12-09T05:48:22-06:00 (not_seen_in_supplied_history) |
| Programmatic Discovery of Physical Dynamics | new_to_us_catch_up | first_submission 2026-12-07T09:17:47-06:00 (not_seen_in_supplied_history); revision 2026-12-08T18:43:16-06:00 (not_seen_in_supplied_history) |
| Coding2Anything: Code as an Interface for Generation | new_to_us_catch_up | first_submission 2026-12-06T09:49:13-06:00 (not_seen_in_supplied_history); revision 2026-12-09T21:49:36-06:00 (not_seen_in_supplied_history) |
| Code as Pixels: Language Model Programs for Better Image Diffusion | new_to_us_catch_up | first_submission 2026-12-10T12:59:58-06:00 (not_seen_in_supplied_history) |
| WorldSmith: Unified Agentic 3D and 4D Content Creation | new_to_us_catch_up | first_submission 2026-11-28T01:31:15-06:00 (already_seen); revision 2026-12-06T01:33:32-06:00 (not_seen_in_supplied_history) |

## Previously reported events

These events were freshly reverified but are not new discoveries. A known identity with a new revision remains in catch-up for that revision.

- [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609): v1 first_submission at 2026-11-28T01:31:15-06:00; already_seen.

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven category surfaces reached, selectively inspected; CV recent first 50 of 208 Dec 11 listings. Canonical histories for seven candidates, selected method passages only. |
| hugging_face | partial | Dated Dec 11 URL inaccessible; main feed reached and displays Dec 11. Curation dates are not paper events. |
| openreview | blocked | Search page blocked; domain searches returned older PDF snippets, without canonical forum histories. |
| official_venues | partial | Official SIGGRAPH Asia workshop reached; schedule and indexed proceedings leads do not establish new publication events. No exhaustive venue sweep. |
| project_author_lab | partial | Official Coding2Anything repository reached; other project results remain leads. Repository activity is not a paper event. |

## Exact retrieval ledger

Post-return recording times are actual clock reads, not per-page retrieval times. Full requests and evidence are retained.

| Journal | Recorded at | Operation | Query or URL |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-12-11T20:01:12+00:00 | search_query | agent graphics SVG CAD Blender scene generation December 11 2026 arxiv |
| [01](retrieval/01.json) | 2026-12-11T20:01:12+00:00 | search_query | agentic graphics new papers December 2026 procedural modeling |
| [01](retrieval/01.json) | 2026-12-11T20:01:12+00:00 | search_query | agent animation simulation articulated assets December 2026 |
| [01](retrieval/01.json) | 2026-12-11T20:01:12+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-12-11T20:01:12+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-12-11T20:01:12+00:00 | open | https://huggingface.co/papers/date/2026-12-11 |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | search_query | agent SVG diagram slide poster "2026-12-11" |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | search_query | agent CAD geometry "December 2026" new paper |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | search_query | agent graphics benchmark tool feedback program synthesis recent |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | find | https://arxiv.org/list/cs.GR/new [find: agent] |
| [02](retrieval/02.json) | 2026-12-11T20:01:19+00:00 | find | https://arxiv.org/list/cs.CV/recent [find: agent] |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | search_query | site:openreview.net agent graphics SVG CAD 2026 |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | search_query | site:sa2026.conference-schedule.org agent graphics |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | search_query | "Coding2Anything" |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | open | https://openreview.net/search?term=agentic%20graphics |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | open | https://huggingface.co/papers |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | find | https://arxiv.org/list/cs.AI/new [find: graphics] |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | find | https://arxiv.org/list/cs.HC/new [find: visual] |
| [03](retrieval/03.json) | 2026-12-11T20:01:27+00:00 | find | https://arxiv.org/list/cs.RO/new [find: generation] |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | search_query | site:arxiv.org "agent" "11 Dec 2026" graphics |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | search_query | site:arxiv.org "Agentic Design of Architectural Brick Models" |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | search_query | site:openreview.net "SOLA" "animated" |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | open | https://arxiv.org/abs/2612.16979 |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | open | https://arxiv.org/abs/2612.17010 |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | find | https://arxiv.org/list/cs.MM/new [find: agent] |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | find | https://arxiv.org/list/eess.IV/new [find: agent] |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | find | https://huggingface.co/papers [find: Dec 11] |
| [04](retrieval/04.json) | 2026-12-11T20:01:38+00:00 | find | https://arxiv.org/list/cs.CV/recent [find: Total] |
| [05](retrieval/05.json) | 2026-12-11T20:01:44+00:00 | search_query | agent articulated joint asset generation "2026-12-11" |
| [05](retrieval/05.json) | 2026-12-11T20:01:44+00:00 | search_query | agent particle physics simulation "December 11" 2026 |
| [05](retrieval/05.json) | 2026-12-11T20:01:44+00:00 | search_query | "BlenderGym" "2026" "December" |
| [05](retrieval/05.json) | 2026-12-11T20:01:44+00:00 | open | https://arxiv.org/html/2612.16979v1 |
| [05](retrieval/05.json) | 2026-12-11T20:01:44+00:00 | open | https://arxiv.org/html/2612.17010v1 |
| [05](retrieval/05.json) | 2026-12-11T20:01:44+00:00 | find | https://arxiv.org/abs/2612.16979 [find: Submission history] |
| [05](retrieval/05.json) | 2026-12-11T20:01:44+00:00 | find | https://arxiv.org/abs/2612.17010 [find: Submission history] |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | search_query | agent SVG poster scientific figure "December 2026" FigArchitect |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | search_query | agent scene reconstruction BIM "2026-12-11" |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | search_query | site:openreview.net "graphics" "2027" agent |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | open | https://arxiv.org/abs/2612.14831 |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | open | https://arxiv.org/abs/2612.11280 |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | find | https://arxiv.org/html/2612.16979v1 [find: 3.2] |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | find | https://arxiv.org/html/2612.17010v1 [find: 3.1] |
| [06](retrieval/06.json) | 2026-12-11T20:01:52+00:00 | find | https://arxiv.org/list/cs.GR/new [find: Title:] |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | search_query | agent 3D object procedural modeling Blender material latest arxiv |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | search_query | agent animation cutscene temporal world cinematography December 2026 |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | search_query | site:openaccess.thecvf.com "agent" "CAD" 2026 |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | open | https://arxiv.org/html/2612.14831v1 |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | open | https://arxiv.org/html/2612.11280v2 |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | open | https://siga26.agentic-graphics.com/ |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | find | https://arxiv.org/abs/2612.14831 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | find | https://arxiv.org/abs/2612.11280 [find: Submission history] |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | find | https://arxiv.org/html/2612.16979v1 [find: The agent] |
| [07](retrieval/07.json) | 2026-12-11T20:02:00+00:00 | find | https://arxiv.org/html/2612.17010v1 [find: ### 3.2] |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | search_query | site:arxiv.org graphics agent "11 December 2026" |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | search_query | site:openreview.net agent procedural scene generation 2026 |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | search_query | agent CAD program repair manufacturing visual feedback |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | open | https://arxiv.org/abs/2612.11844 |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | open | https://github.com/OpenDCAI/Coding2Anything |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | open | https://arxiv.org/abs/2612.17346 |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | find | https://arxiv.org/html/2612.16979v1 [find: persistent] |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | find | https://arxiv.org/html/2612.17010v1 [find: feasibility] |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | find | https://arxiv.org/html/2612.14831v1 [find: revision] |
| [08](retrieval/08.json) | 2026-12-11T20:02:08+00:00 | find | https://arxiv.org/html/2612.11280v2 [find: AutoSim] |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | search_query | agent graphics memory replanning tools December 2026 |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | search_query | "Unified Agentic 3D and 4D Content Creation" |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | search_query | site:openreview.net "agentic" "graphics" December |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | open | https://arxiv.org/html/2612.17346v1 |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | open | https://arxiv.org/abs/2611.38609 |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | find | https://arxiv.org/abs/2612.11844 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | find | https://arxiv.org/abs/2612.17346 [find: Submission history] |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | find | https://arxiv.org/html/2612.16979v1 [find: runtime] |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | find | https://arxiv.org/html/2612.17010v1 [find: agent-directed] |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | find | https://arxiv.org/html/2612.14831v1 [find: BAS] |
| [09](retrieval/09.json) | 2026-12-11T20:02:17+00:00 | find | https://arxiv.org/html/2612.11280v2 [find: ### 3.1] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | search_query | site:huggingface.co/papers "Dec 11" "2026" graphics |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | search_query | site:arxiv.org agent rendering CAD SVG "11 Dec 2026" |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | search_query | site:sa2026.conference-schedule.org "agent" "simulation" |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/abs/2611.38609 [find: Submission history] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/abs/2611.38609 [find: Abstract] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/abs/2612.11844 [find: Abstract] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/html/2612.17346v1 [find: Abstract] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/html/2612.16979v1 [find: policy] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/html/2612.17010v1 [find: diagnostics] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/html/2612.14831v1 [find: coordinator] |
| [10](retrieval/10.json) | 2026-12-11T20:02:29+00:00 | find | https://arxiv.org/html/2612.11280v2 [find: archive] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/html/2612.17346v1 [find: We propose] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/html/2612.17346v1 [find: program] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/html/2612.16979v1 [find: critic] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/html/2612.11280v2 [find: knowledge base] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/html/2612.14831v1 [find: ## 3] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/abs/2612.14831 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/abs/2612.11280 [find: Authors:] |
| [11](retrieval/11.json) | 2026-12-11T20:02:38+00:00 | find | https://arxiv.org/abs/2612.17346 [find: Authors:] |

## Query-family coverage

- 2d: partial; journals 01, 02, 03, 04, 06, 08, 10, 11
- object: partial; journals 01, 03, 04, 07, 09, 11
- cad: partial; journals 01, 02, 03, 07, 08, 10
- scene: partial; journals 01, 03, 06, 08, 09
- articulation: partial; journals 01, 05
- animation: partial; journals 01, 04, 07, 09, 10
- simulation: partial; journals 01, 05, 07, 08, 09, 10, 11
- benchmark: partial; journals 02, 03, 05
- harness: partial; journals 02, 03, 05, 06, 08, 09, 10, 11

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
- How Mazda and OpenAI are rethinking automotive design with Astra: Official search result describes iterative CAD/simulation work and gives December 9 as a date only. Research paper identity and timezone-resolved release event unestablished; retain as a signal.
- WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis: Primary RO listing title only; graphics auditing scope and canonical submission history remain unchecked.
- AppCards visualization application proposal (listing lead): Primary HC excerpt describes agent-ready specifications for visualization applications. Canonical identity, event and method remain unchecked.
- Qwen-SVG: Official repository and report link reached; paper method and timezone-resolved release event unverified.
- Meshy Agent Desktop App: Syndicated commercial announcement; official research identity and primary event not checked.
- RobotArena∞ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring: RO category lead; graphics scope and canonical history not checked.
- Spatial++: Investigations in Embodied Interaction Configurations for Co-Creating with Real-Time Generative AI: HC category lead; canonical history and graphics authoring scope unchecked.
- SOLA: Text-Based Animated Vector Graphics Generation with Agentic Orchestration: Older OpenReview PDF search lead; canonical forum identity/history not verified.
- SparseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control: Secondary search excerpt only; canonical identity/date and animation scope unchecked.
- PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation: Secondary paper excerpt only; primary history and scene-generation controller unchecked within cap.
- AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation: Secondary abstract lead; primary history and whether the method is agentic remain unchecked.
- PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents: Secondary discovery only; canonical submission history and method not checked within cap.
- 3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications: GR listing and HF title lead; canonical history and survey scope remain unchecked.
- MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents: MM listing lead; graphics-specific benchmark relevance and canonical history not checked.
- StruC: Structured SVG Generation via Contour Latent Flow: GR listing and HF lead; enabling/agentic scope and canonical history unchecked.
- Hard-CAD: Contract-based diagnostics for generated CAD geometry: Publisher search lead only; canonical date and diagnostics method await primary open.

## Previously reported identity signals

These search-returned identities match supplied history. Their events were not freshly reverified and are not new discoveries.

- SimWorlds: A Multi-Agent System for Dynamic 3D Scene Creation (arXiv 2607.01766).
- Procedura: Agentic 3D Modeling with Procedural Control (arXiv 2608.26238).
- BlenderFORGE: Framework for Optimizing Reactive 3D-Graphics Editing Ability of MLLMs (arXiv 2611.10768).
- SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video (arXiv 2611.25340).
- Looking Right Is Not Being Right: Evaluating the Geometry of Agent-Built 3D Scenes (arXiv 2611.26937).
- Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors (arXiv 2612.02439).
- HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation (arXiv 2612.11499).
- Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering (arXiv 2612.14084).

## Known source rediscoveries

- 1st Workshop on Agentic Graphics at SIGGRAPH Asia 2026: Official schedule reached; December 1 workshop timing is not a new paper publication event.

## Historical exclusions

Preserved in run.json historical_dispositions with original provenance; not treated as fresh evidence.

## Validation

Audit passed. Bundle validation and 20 daily-helper tests executed once for this unchanged batch: [shared validation](shared-validation/validation.json). No publication or corpus mutation.
