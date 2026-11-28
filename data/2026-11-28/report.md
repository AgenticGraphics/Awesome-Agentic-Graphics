# Agentic Graphics daily report
Date: 2026-11-28 | Timezone: America/Chicago | As of: 2026-11-28T20:03:14+00:00
browser-based same-day search; documented source coverage
Taxonomy: survey-taxonomy-snapshot-2026-10-15 | Snapshot: bundled_snapshot_not_live_refreshed

## Coverage limits
- Today covers November 28, 2026 midnight through 14:03:14 America/Chicago, frozen at the actual start clock.
- No qualifying same-day Agentic Graphics paper was verified in the browsed source set. Indexing lag, inaccessible pages and selective reading limit this statement.
- The 10 search-batch and 24 primary-open caps were reached before the approximate six-minute allowance; one final find-only call completed evidence excerpts. Actual elapsed time is recorded without padding.
- All nine query families and five source families were attempted with broad, dated, category and known-alias queries; coverage remains partial.
- Seven arXiv categories reached. New pages show November 26 listings; CV recent shows only entries 1–50 of 1468. Keyword finds and selected passages are not full category screening.
- HF November 28 dated page was inaccessible. Root redirected to November 27; restricted fallback search also returned November 27 and older pages.
- OpenReview direct search was inaccessible. Restricted queries returned older papers. SIGGRAPH Asia overview reached; ACM/CVF searches did not provide proceedings-wide coverage.
- Seven candidates freshly screened, including one known event recheck and two abstract-only records. Others remain pending. No empirical reproduction.
- November 21–27 is the separate seven-day catch-up lane. Primary submission times are not announcement dates or formal-publication dates.
- Only direct earlier main reports and supplied website records inform identity/event dedup; prior evidence archives are not current evidence.
- Unclear preserves uninspected fields. Offline benchmark scores are not in-loop verifiers; persistence within a production is not cross-run memory.
- Frozen October 15 snapshot remains bundled_snapshot_not_live_refreshed. Tools are provisional; source memory wording remains inconsistent.
- Batch family annotations express retrieval intent, not relevance of every returned result. No recall guarantee.

No qualifying same-day Agentic Graphics paper was verified in the browsed source set.
Coverage is limited to the sources and queries below; unpublished or unindexed papers may be missing.

## Execution and event comparison
Window: 2026-11-28T00:00:00-06:00 through 2026-11-28T14:03:14-06:00. Same-day new: 0; updates: 0. Retrieval: 10 batches / 30 queries / 24 attempted opens in 95 seconds.
The helper groups verified older events under late_discovery; the table separates new-to-us catch-up from previously reported events.

| Paper | Discovery status | Verified Chicago events |
|---|---|---|
| VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation | new_to_us_catch_up | v1 first_submission 2026-11-25T05:59:44-06:00 (not_seen_in_supplied_history) |
| ProxyGenBench: Benchmarking Proxy-Guided Video Generation | new_to_us_catch_up | v1 first_submission 2026-11-25T08:31:23-06:00 (not_seen_in_supplied_history) |
| Tracking Any Point with Agentic Visual Reasoning | new_to_us_catch_up | v1 first_submission 2026-11-25T12:59:58-06:00 (not_seen_in_supplied_history) |
| ReVAgent: Multi-Agent Reasoning-Intensive Video Generation | new_to_us_catch_up | v1 first_submission 2026-11-23T01:11:19-06:00 (not_seen_in_supplied_history) |
| StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation | new_to_us_catch_up | v1 first_submission 2026-11-25T06:43:37-06:00 (not_seen_in_supplied_history) |
| Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models | new_to_us_catch_up | v1 first_submission 2026-11-25T12:01:22-06:00 (not_seen_in_supplied_history) |
| 3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets | previously_reported_event_reverified | v1 first_submission 2026-11-22T22:16:51-06:00 (already_seen) |

## already_reported (0)

## same_day_new (0)

## same_day_updates (0)

## late_discovery (7)

### [VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation](https://arxiv.org/abs/2611.34237)
core | High | new_relative_to_snapshot
Application: 2D Graphics, Dynamic / Animation and temporal scene; operations: Generation, Editing
Coding agents inspect draft audiovisual output through separate perception workers and repair rendering code.
Scope: Coding agents inspect draft audiovisual output through separate perception workers and repair rendering code.
Limits: Selected method passages; audio evidence exceeds the visual-only observation labels. No cross-run memory claim.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation, Visualization | Authors code-driven audiovisual scenes. ([source](https://arxiv.org/html/2611.34237v1), Section 1, lines 86–98) |
| input_form | Language, Image, Video | Briefs and reference media guide production. ([source](https://arxiv.org/html/2611.34237v1), Sections 1 and 3.3) |
| output | Program, Rendered Media | Produces editable rendering code and video. ([source](https://arxiv.org/html/2611.34237v1), Section 1) |
| model_type | Hybrid | Coding agent delegates perception to a VLM. ([source](https://arxiv.org/html/2611.34237v1), Figure 1(b), line 86) |
| model_training | Off-the-Shelf | No model-weight changes. ([source](https://arxiv.org/html/2611.34237v1), Section 3, line 125) |
| planning | PO-2 | Generated beats follow a staged preview protocol. ([source](https://arxiv.org/html/2611.34237v1), Sections 1 and 3.4, lines 96,182–184) |
| workflow | Sequential | Preview precedes assembly, repair and delivery. ([source](https://arxiv.org/html/2611.34237v1), Section 3.4) |
| update_strategy | Local Patch, Regeneration | Observed repairs include local diffs and whole-script rewrites. ([source](https://arxiv.org/html/2611.34237v1), Section 4.2, lines 226–228) |
| verifier | Critic, Programmatic | Separate perception worker and deterministic stream probes. ([source](https://arxiv.org/html/2611.34237v1), Appendix A, Table 4) |
| feedback_assessment | Binary, Diagnosis | Requirement verdicts and grounded defect findings. ([source](https://arxiv.org/html/2611.34237v1), Appendix A, Table 4) |
| feedback_observation | Visual, Runtime | Frame inspection and local decode diagnostics. ([source](https://arxiv.org/html/2611.34237v1), Appendix A, Table 4) |
| memory_time | Short-Term Memory | Production ledger survives context compaction. ([source](https://arxiv.org/html/2611.34237v1), Tool reference, status, line 381) |
| memory_reach | Local Memory | Local planning ledger carries production state. ([source](https://arxiv.org/html/2611.34237v1), Section 3.4, line 184) |
| action_type | Code/Script, Tool/Function Call | Rendering programs plus MCP perception calls. ([source](https://arxiv.org/html/2611.34237v1), Section 1, line 98) |
| graphics_software | Agent-Adapted | MCP adds an authoring feedback interface. ([source](https://arxiv.org/html/2611.34237v1), Section 1, line 98) |
| tools | Perception models, Static Validator | Perception workers and deterministic media checks. ([source](https://arxiv.org/html/2611.34237v1), Appendix A, Table 4) |
| resources | Unclear |  |
| representation | Code, Pixels | Source revisions and rendered frames. ([source](https://arxiv.org/html/2611.34237v1), Sections 1 and 4.2) |

artifact_links: [{"url": "https://github.com/Kling-Keye/VibeVideoAgent", "role": "official repository; reached; artifact date not inferred", "raw_evidence_archive": "retrieval/11.json"}]

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T11:59:44+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 11:59:44 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-25T05:59:44-06:00", "primary_url": "https://arxiv.org/abs/2611.34237", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/04.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: [{"field": "feedback_observation", "evidence": "Audio and audiovisual synchronization are in-loop observations.", "proposed_extension": "Audio / audiovisual temporal evidence", "recommendation": "monitor", "primary_url": "https://arxiv.org/html/2611.34237v1", "locator": "Appendix A, Table 4"}]

### [ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457)
enabling_or_adjacent | High | new_relative_to_snapshot
Application: Datasets and Benchmarks, Dynamic / Animation and temporal scene; operations: Generation
A proxy-video benchmark documents agent-assisted construction and repair of Blender scenes.
Scope: A proxy-video benchmark documents agent-assisted construction and repair of Blender scenes.
Limits: Evaluated video generators are not thereby agents. Taxonomy describes Appendix A.5 construction, not the offline checklist evaluator. Fresh identity resolves the prior misattributed simulation-world lead.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Animation | Constructs animated Blender proxy scenes. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, lines 423–431) |
| input_form | Language | Story brief expands into a timed storyboard. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, line 426) |
| output | Program, Graphics Artifact, Rendered Media | Blender code, scenes and proxy animations. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, lines 423–431) |
| model_type | LLM | Construction uses LLM-assisted authoring. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, line 423) |
| model_training | Unclear |  |
| planning | PO-2 | Generated storyboard within prescribed fidelity pipelines. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, lines 426–429) |
| workflow | Sequential | Brief, storyboard, construction and repair precede rendering. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5) |
| update_strategy | Local Patch | Agent incrementally repairs scene code. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, line 431) |
| verifier | Unclear |  |
| feedback_assessment | Unclear |  |
| feedback_observation | Visual, Structural Scene State, Runtime | Harness returns previews, scene information and errors. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, line 431) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Code/Script | Agent generates bpy programs. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, line 431) |
| graphics_software | Agent-Adapted | Harness executes code and returns construction feedback. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, line 431) |
| tools | Execution Utilities, Graphics Operations | Harness executes Blender scene-building programs. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, line 431) |
| resources | Unclear |  |
| representation | Code, Geometry, Pixels | Programs construct geometry and rendered proxies. ([source](https://arxiv.org/html/2611.34457v1), Appendix A.5, lines 429–431) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T14:31:23+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 14:31:23 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-25T08:31:23-06:00", "primary_url": "https://arxiv.org/abs/2611.34457", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Tracking Any Point with Agentic Visual Reasoning](https://arxiv.org/abs/2611.34943)
enabling_or_adjacent | High | new_relative_to_snapshot
Application: Cross-category, Datasets and Benchmarks; operations: Other
AgenTAP tests point-correspondence hypotheses using chosen visual tools; useful perception infrastructure rather than an authoring system.
Scope: AgenTAP tests point-correspondence hypotheses using chosen visual tools; useful perception infrastructure rather than an authoring system.
Limits: No graphics authoring demonstrated in the inspected passages. Tracking metrics and annotation adjudication are offline evaluation, not agent verifiers.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Unclear |  |
| input_form | Image, Video | Inspects video views and image regions. ([source](https://arxiv.org/html/2611.34943v1), Section 5, lines 188–194) |
| output | Structured Specification | Predicts point coordinates and visibility. ([source](https://arxiv.org/html/2611.34943v1), Section 5, line 193) |
| model_type | VLM | VLM determines final point correspondence. ([source](https://arxiv.org/html/2611.34943v1), Section 5, lines 193–194) |
| model_training | Off-the-Shelf | No correspondence-specific VLM fine-tuning. ([source](https://arxiv.org/html/2611.34943v1), Section 5, line 194) |
| planning | Unclear |  |
| workflow | Unclear |  |
| update_strategy | Local Patch | Revises location and visibility predictions. ([source](https://arxiv.org/html/2611.34943v1), Figure 3, line 188) |
| verifier | Self | Agent verifies its own correspondence hypothesis. ([source](https://arxiv.org/html/2611.34943v1), Figure 3; Section 5) |
| feedback_assessment | Unclear |  |
| feedback_observation | Visual | Inspects regions and compares local detail. ([source](https://arxiv.org/html/2611.34943v1), Section 5, line 193) |
| memory_time | Unclear |  |
| memory_reach | Unclear |  |
| action_type | Tool/Function Call | Agent selects visual inspection tools. ([source](https://arxiv.org/html/2611.34943v1), Section 5, line 193) |
| graphics_software | Unclear |  |
| tools | Perception models | Optional expert models propose candidate locations. ([source](https://arxiv.org/html/2611.34943v1), Section 5, line 194) |
| resources | Unclear |  |
| representation | Pixels | Tests hypotheses against image evidence. ([source](https://arxiv.org/html/2611.34943v1), Section 5, line 193) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T18:59:58+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 18:59:58 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-25T12:59:58-06:00", "primary_url": "https://arxiv.org/abs/2611.34943", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/06.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: [{"field": "task", "evidence": "Pixel correspondence estimation supports perception but does not map cleanly to authoring task labels.", "recommendation": "monitor", "primary_url": "https://arxiv.org/html/2611.34943v1", "locator": "Section 5"}]

### [ReVAgent: Multi-Agent Reasoning-Intensive Video Generation](https://arxiv.org/abs/2611.30163)
core | High | new_relative_to_snapshot
Application: 2D Graphics, Dynamic / Animation and temporal scene; operations: Generation
Shared executable solution records guide scene specifications; a verifier routes keyframe defects back for revision.
Scope: Shared executable solution records guide scene specifications; a verifier routes keyframe defects back for revision.
Limits: Selected sections only. The offline instructional-quality judge is separate from the production verifier. Uninspected model adaptation remains Unclear. Returned author links name seven authors, while the page summary says nine; retain the listed names without inventing the missing ones.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation, Visualization | Renders mathematical and algorithmic explanations. ([source](https://arxiv.org/html/2611.30163v1), Sections 3.3–3.4) |
| input_form | Language | Original textual problem guides generation. ([source](https://arxiv.org/html/2611.30163v1), Sections 3.1–3.2) |
| output | Structured Specification, Rendered Media | Scene specifications render to MP4. ([source](https://arxiv.org/html/2611.30163v1), Sections 3.3–3.4) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | PO-2 | Generated ordered scenes inside three fixed stages. ([source](https://arxiv.org/html/2611.30163v1), Section 3.3; introduction line 48) |
| workflow | Graph-Structured | Verification routes defects to responsible agents. ([source](https://arxiv.org/html/2611.30163v1), Section 3.1, line 112) |
| update_strategy | Local Patch | Responsible agents revise detected defects. ([source](https://arxiv.org/html/2611.30163v1), Section 3.1, line 112) |
| verifier | Critic | Dedicated agent checks candidate keyframes. ([source](https://arxiv.org/html/2611.30163v1), Section 3.5, line 140) |
| feedback_assessment | Binary, Diagnosis | Passing candidates accepted; defects routed for revision. ([source](https://arxiv.org/html/2611.30163v1), Section 3.1, line 112) |
| feedback_observation | Visual, Structural Scene State | Verifier receives keyframes and scene specifications. ([source](https://arxiv.org/html/2611.30163v1), Section 3.5, line 140) |
| memory_time | Short-Term Memory | Solution records reused across production stages. ([source](https://arxiv.org/html/2611.30163v1), Introduction, line 65) |
| memory_reach | Global Memory | Solving, planning and verification share records. ([source](https://arxiv.org/html/2611.30163v1), Introduction, line 65) |
| action_type | Code/Script, Structured Specification | Solver program and explicit scene specifications. ([source](https://arxiv.org/html/2611.30163v1), Sections 3.2–3.4) |
| graphics_software | Unclear |  |
| tools | Execution Utilities, Graphics Operations | Executor runs solutions; renderer draws scenes. ([source](https://arxiv.org/html/2611.30163v1), Sections 3.2 and 3.4) |
| resources | Unclear |  |
| representation | Code, Layouts, Pixels | Programs, arranged graphics and keyframes. ([source](https://arxiv.org/html/2611.30163v1), Sections 3.2–3.4) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-23T07:11:19+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 23 Nov 2026 07:11:19 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-23T01:11:19-06:00", "primary_url": "https://arxiv.org/abs/2611.30163", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/07.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290)
core | High | new_relative_to_snapshot
Application: Dynamic / Animation and temporal scene; operations: Generation, Editing
Review findings drive targeted visual-reference regeneration, with confirmed story and asset states shared across shots.
Scope: Review findings drive targeted visual-reference regeneration, with confirmed story and asset states shared across shots.
Limits: Selected method passages. Persistent production records support within-run memory, not proven cross-run reuse. Generator training is not agent adaptation.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Animation | Coordinates long-video production. ([source](https://arxiv.org/html/2611.34290v1), Section 3, lines 172–178) |
| input_form | Language, Image | Screenplay and visual references guide generation. ([source](https://arxiv.org/html/2611.34290v1), Section 3, lines 178–189) |
| output | Rendered Media | Produces revised video clips. ([source](https://arxiv.org/html/2611.34290v1), Introduction, lines 97–98) |
| model_type | Unclear |  |
| model_training | Unclear |  |
| planning | Unclear |  |
| workflow | Graph-Structured | Chief coordinates task dependencies across sets. ([source](https://arxiv.org/html/2611.34290v1), Section 3, line 175) |
| update_strategy | Regeneration, Replanning | Reference regeneration and fresh repair-round plans. ([source](https://arxiv.org/html/2611.34290v1), Section 3, lines 189,235–236) |
| verifier | Critic | Candidate review uses an independent context. ([source](https://arxiv.org/html/2611.34290v1), Section 3, line 236) |
| feedback_assessment | Diagnosis | Review identifies missing state attributes. ([source](https://arxiv.org/html/2611.34290v1), Introduction, lines 94–98) |
| feedback_observation | Visual | Review anchors judgments to video frames. ([source](https://arxiv.org/html/2611.34290v1), Appendix A, lines 347–348) |
| memory_time | Short-Term Memory | Production records outlive temporary task contexts. ([source](https://arxiv.org/html/2611.34290v1), Hierarchical Story and Asset Memory, lines 238–240) |
| memory_reach | Local Memory, Global Memory | Set-local and shared global memories. ([source](https://arxiv.org/html/2611.34290v1), Hierarchical Story and Asset Memory, lines 238–240) |
| action_type | Unclear |  |
| graphics_software | Unclear |  |
| tools | Perception models | Image generation/editing constructs repair references. ([source](https://arxiv.org/html/2611.34290v1), Section 3, line 189) |
| resources | Assets | Task contexts read applicable reference assets. ([source](https://arxiv.org/html/2611.34290v1), Section 3, line 235) |
| representation | Pixels | Reference images and candidate clips. ([source](https://arxiv.org/html/2611.34290v1), Section 3, line 189; Appendix A) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T12:43:37+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 12:43:37 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-25T06:43:37-06:00", "primary_url": "https://arxiv.org/abs/2611.34290", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813)
core | Medium | new_relative_to_snapshot
Application: Datasets and Benchmarks, 2D Graphics; operations: Generation
Evaluates coding agents that render answer videos from a first frame and prompt against video models under the same scoring protocol.
Scope: Evaluates coding agents that render answer videos from a first frame and prompt against video models under the same scoring protocol.
Limits: Abstract-only screening. One attempt per instance does not prove absence of internal tool iterations; the final rule-based evaluator is not an in-loop verifier.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Visualization | Programs render visual task solutions. ([source](https://arxiv.org/abs/2611.34813), Abstract) |
| input_form | Image, Language | First frame and natural-language prompt. ([source](https://arxiv.org/abs/2611.34813), Abstract) |
| output | Program, Rendered Media | Coding agent writes a program rendering video. ([source](https://arxiv.org/abs/2611.34813), Abstract) |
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
| action_type | Code/Script | Answers are rendered by generated programs. ([source](https://arxiv.org/abs/2611.34813), Abstract) |
| graphics_software | Unclear |  |
| tools | Unclear |  |
| resources | Unclear |  |
| representation | Code, Pixels | Executable solution and output frames. ([source](https://arxiv.org/abs/2611.34813), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-25T18:01:22+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Wed, 25 Nov 2026 18:01:22 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-25T12:01:22-06:00", "primary_url": "https://arxiv.org/abs/2611.34813", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/09.json", "prior_event_status": "not_seen_in_supplied_history"}]
Taxonomy deltas: []

### [3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets](https://arxiv.org/abs/2611.30013)
core | Medium | new_relative_to_snapshot
Application: Dynamic / Articulated assets, Dynamic / Animation and temporal scene, Datasets and Benchmarks; operations: Generation
Agent-written skeleton and motion programs run through a deterministic rigging and kinematic executor.
Scope: Agent-written skeleton and motion programs run through a deterministic rigging and kinematic executor.
Limits: Previously reported event, freshly rechecked from abstract/history only. No fresh full-method classification; deterministic execution is not automatically verification.

| Taxonomy field | Values | Evidence |
|---|---|---|
| task | Modeling, Animation | Rigs assets and generates coordinated motion. ([source](https://arxiv.org/abs/2611.30013), Abstract) |
| input_form | Language, 3D Representation | Instructions animate arbitrary 3D assets. ([source](https://arxiv.org/abs/2611.30013), Abstract) |
| output | Program, Graphics Artifact | Skeleton and motion programs create animation. ([source](https://arxiv.org/abs/2611.30013), Abstract) |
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
| action_type | Code/Script | Agent writes parametric programs. ([source](https://arxiv.org/abs/2611.30013), Abstract) |
| graphics_software | Unclear |  |
| tools | Graphics Operations | Executor performs rigging and kinematic solving. ([source](https://arxiv.org/abs/2611.30013), Abstract) |
| resources | Unclear |  |
| representation | Code, Geometry | Programs control articulated assets. ([source](https://arxiv.org/abs/2611.30013), Abstract) |

next_action: "Review full method and survey suitability before corpus inclusion."

Events: [{"type": "first_submission", "value": "2026-11-23T04:16:51+00:00", "precision": "timestamp", "timezone": "UTC", "raw_source_value": "Mon, 23 Nov 2026 04:16:51 UTC", "raw_source_timezone": "UTC", "local_value": "2026-11-22T22:16:51-06:00", "primary_url": "https://arxiv.org/abs/2611.30013", "authority": "primary", "version": "v1", "evidence": "arXiv submission history reports v1 at the preserved UTC timestamp.", "locator": "Submission history, v1", "raw_evidence_archive": "retrieval/08.json", "prior_event_status": "already_seen"}]
Taxonomy deltas: []

## date_unresolved (0)

## unresolved (10)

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

## excluded (0)

## Application index
| Application | Papers |
|---|---|
| 2D Graphics | [VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation](https://arxiv.org/abs/2611.34237) [late_discovery]; [ReVAgent: Multi-Agent Reasoning-Intensive Video Generation](https://arxiv.org/abs/2611.30163) [late_discovery]; [Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813) [late_discovery] |
| Static / Object | None verified in this run |
| Static / CAD | None verified in this run |
| Static / Scene | None verified in this run |
| Dynamic / Articulated assets | [3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets](https://arxiv.org/abs/2611.30013) [late_discovery] |
| Dynamic / Animation and temporal scene | [VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation](https://arxiv.org/abs/2611.34237) [late_discovery]; [ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457) [late_discovery]; [ReVAgent: Multi-Agent Reasoning-Intensive Video Generation](https://arxiv.org/abs/2611.30163) [late_discovery]; [StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290) [late_discovery]; [3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets](https://arxiv.org/abs/2611.30013) [late_discovery] |
| Dynamic / Physical simulation and effects | None verified in this run |
| Datasets and Benchmarks | [ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457) [late_discovery]; [Tracking Any Point with Agentic Visual Reasoning](https://arxiv.org/abs/2611.34943) [late_discovery]; [Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813) [late_discovery]; [3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets](https://arxiv.org/abs/2611.30013) [late_discovery] |
| Cross-category | [Tracking Any Point with Agentic Visual Reasoning](https://arxiv.org/abs/2611.34943) [late_discovery]; [NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation](https://arxiv.org/abs/2608.24212) [unresolved]; [PhotoGuider: Composition-Aware Cropping and 360° View Framing with Explainable Photographic Assessments](https://arxiv.org/abs/2611.02897) [unresolved]; [SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments](https://arxiv.org/abs/2610.34745) [unresolved]; [Agentic AI for Scientific Visualization: Tool-Calling Pipelines for Automated Chart and Diagram Generation in Research Writing](https://www.scitepress.org/PublishedPapers/2026/152298/) [unresolved]; [FLASH: A "Generate Once, Synthesize Many" Framework for Synthetic Anomaly Generation in Industrial Anomaly Detection](https://arxiv.org/abs/2609.37314) [unresolved]; [Agent-Guided Immersive World Generation with Alpha-Textured Proxies](https://immersegen.github.io/) [unresolved]; [HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization](https://arxiv.org/abs/2606.26614) [unresolved]; [Exploring LLM Agent Designs and Interaction Modalities for Scientific Visualization](https://arxiv.org/abs/2604.27996) [unresolved]; [DramaAgent: Agentic Storytelling Video Generation](https://aclanthology.org/2026.aacl-long.163/) [unresolved]; [ShaderAgent: Self-Evolving Agentic Procedural Material Generation](https://github.com/VAST-AI-Research/ShaderAgent) [unresolved] |

## Source ledger

| Source | Status | Limits |
|---|---|---|
| arxiv | partial | Seven category pages, seven canonical paper pages and five method pages reached. Selected excerpts only; CV first 50/1468; new category headings November 26. |
| hugging_face | partial | November 28 dated page blocked; root redirects to November 27; fallback search returned November 27 and older pages. Listing dates are not submission dates. |
| openreview | partial | Direct search blocked; site queries returned older papers, without verified target-day event. |
| official_venues | partial | SIGGRAPH Asia overview reached; ACM/CVF queries executed. No comprehensive proceedings reading. |
| project_author_lab | partial | Official VibeVideoAgent repository reached and README read. Other project/repository search signals not fully verified. |

## Exact retrieval ledger

Times below are actual post-return recording times; exact per-page retrieval times are not exposed. Full requests, returned evidence and call-start times are in the linked journals.

| Journal | Recorded at (UTC) | Operation | Executed query / URL / find |
|---|---|---|---|
| [01](retrieval/01.json) | 2026-11-28T20:03:50+00:00 | search_query | agentic graphics 3D CAD November 28 2026 |
| [01](retrieval/01.json) | 2026-11-28T20:03:50+00:00 | search_query | "agent" "SVG" "November" "2026" |
| [01](retrieval/01.json) | 2026-11-28T20:03:50+00:00 | search_query | "VibeVideoAgent" |
| [01](retrieval/01.json) | 2026-11-28T20:03:50+00:00 | open | https://arxiv.org/list/cs.GR/new |
| [01](retrieval/01.json) | 2026-11-28T20:03:50+00:00 | open | https://arxiv.org/list/cs.CV/recent |
| [01](retrieval/01.json) | 2026-11-28T20:03:50+00:00 | open | https://huggingface.co/papers/date/2026-11-28 |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | search_query | agent articulated asset rig generation November 2026 arxiv |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | search_query | agent physical simulation world construction "2611" |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | search_query | site:openreview.net graphics agent 2026 |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | open | https://arxiv.org/list/cs.RO/new |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | open | https://huggingface.co/papers |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | open | https://openreview.net/search?term=graphics%20agent |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | find | https://arxiv.org/list/cs.GR/new [find: agent] |
| [02](retrieval/02.json) | 2026-11-28T20:03:57+00:00 | find | https://arxiv.org/list/cs.CV/recent [find: Showing] |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | search_query | agent 3D object procedural Blender material research November 2026 |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | search_query | site:dl.acm.org 2026 "ShaderAgent" |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | search_query | site:openreview.net "graphics" "agent" "2026" |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | open | https://arxiv.org/list/cs.AI/new |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | open | https://asia.siggraph.org/2026/ |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | open | https://arxiv.org/abs/2611.34237 |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | find | turn1view1 [find: Nov] |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | find | turn1view1 [find: 2611] |
| [03](retrieval/03.json) | 2026-11-28T20:04:06+00:00 | find | https://arxiv.org/list/cs.RO/new [find: simulation] |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | search_query | agent animation cutscene cinematography November 2026 arxiv |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | search_query | agent CAD program repair constraint solver November 2026 |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | search_query | "2611.34457" |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | open | https://arxiv.org/list/cs.HC/new |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | open | https://arxiv.org/list/cs.MM/new |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | open | https://arxiv.org/list/eess.IV/new |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | find | https://arxiv.org/abs/2611.34237 [find: Submission history] |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | find | https://arxiv.org/list/cs.CV/recent [find: Agent] |
| [04](retrieval/04.json) | 2026-11-28T20:04:15+00:00 | find | https://arxiv.org/list/cs.AI/new [find: world] |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | search_query | agent graphics benchmark world auditing verification November 2026 |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | search_query | "agent" "CAD" "2026-11-28" |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | search_query | "agent" "graphics" "2026-11-27" arxiv |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | open | https://arxiv.org/html/2611.34237v1 |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | open | https://arxiv.org/abs/2611.34457 |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | open | https://arxiv.org/abs/2611.34943 |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | find | https://arxiv.org/list/cs.HC/new [find: agent] |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | find | https://arxiv.org/list/cs.MM/new [find: agent] |
| [05](retrieval/05.json) | 2026-11-28T20:04:22+00:00 | find | https://arxiv.org/list/eess.IV/new [find: agent] |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | search_query | site:openreview.net agentic 3D scene generation |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | search_query | site:openaccess.thecvf.com "agent" "2026" graphics |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | search_query | site:huggingface.co/papers/date/2026-11-28 |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | open | https://arxiv.org/html/2611.34457v1 |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | open | https://arxiv.org/html/2611.34943v1 |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | open | https://arxiv.org/abs/2611.30163 |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: 3 Method] |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: protocol] |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | find | https://arxiv.org/abs/2611.34457 [find: Submission history] |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | find | https://arxiv.org/abs/2611.34943 [find: Submission history] |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | find | https://arxiv.org/abs/2611.34457 [find: Abstract] |
| [06](retrieval/06.json) | 2026-11-28T20:04:38+00:00 | find | https://arxiv.org/abs/2611.34943 [find: Abstract] |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | search_query | "StateWeaver" "arxiv" |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | search_query | "Solve Vision with Code" arxiv |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | search_query | graphics agent memory replanning tool interface feedback program synthesis |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | open | https://arxiv.org/html/2611.30163v1 |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | open | https://github.com/Kling-Keye/VibeVideoAgent |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | open | https://arxiv.org/abs/2611.30013 |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: Findings] |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: Planning] |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | find | https://arxiv.org/html/2611.34457v1 [find: agent] |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: 3.] |
| [07](retrieval/07.json) | 2026-11-28T20:04:47+00:00 | find | https://arxiv.org/abs/2611.30163 [find: Submission history] |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | search_query | "agent" "poster" "November 2026" paper |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | search_query | "agent" "simulation" "2026-11-28" |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | search_query | "BlenderAlchemy" "2026" agent new research |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | open | https://arxiv.org/abs/2611.34290 |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | open | https://arxiv.org/html/2611.34290v1 |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | open | https://arxiv.org/abs/2611.34813 |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: Method] |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: Agent] |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: ### 3] |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: Local] |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | find | https://arxiv.org/abs/2611.30013 [find: Submission history] |
| [08](retrieval/08.json) | 2026-11-28T20:04:55+00:00 | find | https://github.com/Kling-Keye/VibeVideoAgent [find: training] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | search_query | agent SVG diagram chart slide poster editable visual feedback research |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | search_query | agent physical simulation particle effects deformable world arxiv recent |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | search_query | site:openreview.net "agent" "2026-11-28" |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/abs/2611.34290 [find: Submission history] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/abs/2611.34813 [find: Submission history] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/abs/2611.34813 [find: Abstract] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/html/2611.34290v1 [find: ### 3] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/html/2611.34290v1 [find: Active States] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: solver agent] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: reviewer] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: ## 3] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: toolkit] |
| [09](retrieval/09.json) | 2026-11-28T20:05:04+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: Coder] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | search_query | "agent" "CAD" "November 27" "2026" research |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | search_query | "agent" "articulated" "November 28" "2026" |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | search_query | "agentic graphics" "2026-11-28" |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: ### 3.3] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: ### 3.4] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: ### 3.5] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.34290v1 [find: memory] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.34290v1 [find: review] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: ### 2] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: tools] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/abs/2611.34813 [find: 500-instance] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/abs/2611.30013 [find: Abstract] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: persistent] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.34237v1 [find: ledger] |
| [10](retrieval/10.json) | 2026-11-28T20:05:14+00:00 | find | https://arxiv.org/html/2611.34457v1 [find: A.5] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: revision] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: tool] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.34290v1 [find: readiness] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.34290v1 [find: task context] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: crop] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: fine-tuning] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.34943v1 [find: visibility] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/abs/2611.30013 [find: We propose] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/abs/2611.34813 [find: rather than] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/abs/2611.34290 [find: Authors] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/abs/2611.30163 [find: Authors] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/abs/2611.34237 [find: Authors] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/abs/2611.34813 [find: Authors] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://arxiv.org/html/2611.30163v1 [find: error] |
| [11](retrieval/11.json) | 2026-11-28T20:05:24+00:00 | find | https://github.com/Kling-Keye/VibeVideoAgent [find: ## VibeVideoAgent] |

## Query-family coverage

- 2d: partial; journals 01, 07, 08, 09.
- object: partial; journals 03, 08.
- cad: partial; journals 01, 04, 05, 10.
- scene: partial; journals 01, 04, 06, 10.
- articulation: partial; journals 02, 10.
- animation: partial; journals 04, 07, 08, 11.
- simulation: partial; journals 02, 03, 08, 09.
- benchmark: partial; journals 02, 05, 06, 07, 11.
- harness: partial; journals 03, 04, 05, 06, 07, 09, 11.

## Previously reported identity signals

These resurfaced in current searches; prior dates are historical context, not fresh checks.

- 2611.33705: Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos
- 2605.15187: Articraft: An Agentic System for Scalable Articulated 3D Asset Generation
- 2608.26238: Procedura: Agentic 3D Modeling with Procedural Control
- 2611.10768: BlenderFORGE: Framework for Optimizing Reactive 3D-Graphics Editing Ability of MLLMs
- 2604.25318: Cutscene Agent: An LLM Agent Framework for Automated 3D Cutscene Generation
- 2607.21522: GS-Agent: Creating 4D Physical Worlds With Generative Simulation
- 2609.33208: WorldAgent: Verification-Guided Agentic Physical World Construction
- 2609.36593: Text2Sim: Agentic Physics-Based Simulation Generation with Distilled Expertise
- 2609.36024: CoDimRecon: Agentic Reconstruction of Sim-Ready 3D Scenes with Deformable Curves, Surfaces, and Volumes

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
- PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics: HF listing lead; agentic scope and primary date unverified.
- Where is the Interface for the AI Harness?: HC listing lead; transferable graphics scope and canonical history not checked.
- SlidesWeaver first-submission date anomaly: Primary history reports September 8 v1 under a November identifier. Retained v2 revision separately; first event needs versioned metadata confirmation.
- Blueprint procedural house workflow: Secondary repository signal only; no verified research or artifact event.
- VaneCraft: Controllable CAD Generation and Interactive Editing of Fluid Rotors: Secondary search signal; canonical identity, scope and primary event unverified.
- LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing: HF listing only; primary identity, agentic scope and event date not checked.
- OpenTopos: Towards Agentic 3D Procedural Generation Without Human Feedback: Repository search signal only; research and artifact event not verified.
- WorldPhy: fine-grained physical plausibility benchmark: Category excerpt only; canonical identifier, event and agentic scope remain unverified.
