---
name: web-prototype-specs
description: Use when turning PRD, product requirements, architecture documents, existing design notes, page specs, state matrices, or prototype plans into reviewable web prototype specifications before implementation.
---

# Web Prototype Specs

## Overview

Use this skill to create a mature web prototype specification set from PRD and architecture inputs. The goal is not to generate more discussion notes; it is to create concise, settled, human-reviewable specs that can drive a clickable prototype and later implementation.

If `superpowers:brainstorming` is available and any decision is unresolved, use it before writing the affected artifact. Discuss one artifact at a time and ask one focused question at a time.

## Output Shape

Default target:

```text
docs/prototype/
  README.md
  00-control-sheet.md
  01-flow-contracts.md
  pages/
  objects/
  system/
  decisions/
  handoff/
```

Create `handoff/` only near the end, after prototype specs are stable enough to guide engineering.

When the next step is high-fidelity prototype code, also create an implementation readiness pack before or alongside `handoff/` as needed:

```text
docs/prototype/
  system/fixture-contracts.md
  system/interaction-map.md
  system/mock-asset-plan.md
  system/component-specimens.md
  system/verification-matrix.md
```

Do not create all readiness artifacts mechanically. Create the smallest set that removes implementation ambiguity for the current prototype.

Read `references/templates.md` before creating or normalizing any artifact.

## Language Policy

Write generated prototype documentation primarily in Chinese by default.

- Use Chinese for headings, prose, review questions, decisions, acceptance criteria, and non-goals.
- Keep technical identifiers in English when they are part of the product or implementation contract: file paths, route paths, state IDs, scene IDs, component names, API/domain names, code identifiers, and common UI state terms such as `default`, `loading`, `empty`, `read_failed`.
- Preserve source titles in their original language when citing documents.
- Use English only when the user explicitly asks for English output or when a term must remain stable for implementation.

## Input Modes

### Greenfield Mode

Use when the user provides only PRD and architecture documents.

1. Extract pages, flows, objects, constraints, and non-goals.
2. Build `00-control-sheet.md` first.
3. Discuss and create `01-flow-contracts.md`.
4. Create page and object specs incrementally using `Artifact Selection Order`.
5. Add system docs only when repeated rules appear across multiple artifacts.

### Consolidation Mode

Use when the user also provides existing prototype plans, page specs, flow notes, state matrices, or AI discussion documents.

Treat existing docs as raw material, not automatically as canonical truth:

- Extract settled product decisions into `pages/`, `objects/`, and `01-flow-contracts.md`.
- Move rationale, rejected options, and tradeoffs into `decisions/decision-log.md`.
- Move page-specific states back into the relevant page spec.
- Move object-specific states back into the relevant object spec.
- Keep only global vocabulary and scenario indexing in `system/`.

Do not ask the user to review all source docs. Produce a small canonical artifact and a short source trace for what was kept, moved, or left unresolved.

### Implementation Readiness Mode

Use when the prototype specs already exist and the user asks whether they are clear enough for high-fidelity prototype implementation, asks for implementation handoff, or asks to generate code next.

Audit the spec set against these code-readiness questions:

- Can every required route and representative scene page state be opened from deterministic scene config?
- Can every required overlay, open object, and object state be reached from its host scene through `interaction-map.md`, object-local state, or an object-state fixture variant without becoming an independent scene?
- Does every required scene have complete mock data, not just field-family descriptions, and do object-state fixture variants exist where implementation needs concrete values?
- Does every clickable CTA, menu item, object action, close action, submit action, and failure retry have a target route, scene, object state, or explicit in-memory state mutation?
- Are mock visual assets specified for canvas versions, thumbnails, result cards, empty states, Mark points, selection boxes, and token candidates?
- Are repeated components specified enough for a different implementer to produce the same visual hierarchy and states?
- Are `desktop`, `notebook`, and `mobile` review sizes, screenshots, and object degradation checks explicit?
- Is the prototype code stack or isolation strategy decided, or deliberately recorded as an open implementation decision?

If the answer to any question is no and implementation is the next step, produce the smallest readiness artifact that fixes the gap before claiming the specs are implementation-ready.

## Artifact Rules

Canonical specs must be:

- Settled: use "shall / must / does" wording, not option analysis.
- Compact: include only information needed to review the prototype or implement it.
- Local: page behavior belongs in page specs; object behavior belongs in object specs.
- Traceable: cite source docs or sections when useful.
- Reviewable: one artifact per review by default.

Do not put these in page or object specs:

- Long rationale.
- Alternative analysis.
- Future roadmap.
- "Could also" feature ideas.
- Full cross-product state tables.

Put rationale and rejected options in `decisions/decision-log.md`.

Implementation-readiness artifacts may be more concrete than page/object specs, but they must still be deterministic and bounded:

- Specify mock data, asset roles, interaction transitions, component variants, viewport checks, and verification surfaces.
- Do not introduce new product capabilities, routes, lifecycle stages, object states, backend APIs, database schema, or real service integrations.
- Do not hide unresolved product or visual decisions in handoff wording; record them in `00-control-sheet.md`.
- Prefer concrete examples, IDs, dimensions, and fixtures over broad prose when implementation depends on them.
- Name object-open examples as host scene plus object state, or as clearly labeled object-state fixture variants. Do not promote modal, panel, menu, dropdown, confirmation, or object failed/submitting variants into new scene IDs.

## State Placement

Use this placement by default:

| State type | Home |
| --- | --- |
| Page loading, empty, read failed, submitting | `pages/<page>.md` |
| Modal/panel/menu/card open, loading, failed, disabled | `objects/<object>.md` |
| Business lifecycle stage and route ownership | `01-flow-contracts.md` |
| Shared naming rules and semantics | `system/state-vocabulary.md` |
| Minimal representative page-state scene IDs and fixture field families | `system/scene-registry.md` |
| Complete deterministic scene fixtures and object-state fixture variants | `system/fixture-contracts.md` |
| Click/action to scene or local mutation mapping | `system/interaction-map.md` |
| Mock images, canvas versions, thumbnails, Mark/selection targets | `system/mock-asset-plan.md` |
| Reusable visual component variants and specimen states | `system/component-specimens.md` |
| Screenshot, smoke, responsive, and object open/close checks | `system/verification-matrix.md` |

Avoid a single large cross-page state matrix as the primary review artifact. Use global state docs only as vocabulary and indexing.

Use `scene-registry.md` to define the minimal review scenes and fixture field families. A scene is a stable, independently openable representative page-state entry. It is not a page split, object-open split, overlay split, or full interaction state machine.

When creating or normalizing `scene-registry.md`:

- Each scene should bind a route, page state, optional business lifecycle stage or status focus, fixture name, viewport, and the object interactions available from that host page.
- Do not create independent scenes only for modal, panel, menu, dropdown, confirmation, overlay-only, object `submitting`, object `failed`, or object `success` states.
- Keep object opening and closing behavior in `objects/*.md` and `interaction-map.md`; keep concrete object-open values in `fixture-contracts.md` as object-state fixture variants when code needs them.
- Keep object open/close verification in `verification-matrix.md` as object checks or screenshot groups, not as scene smoke requirements.
- Preserve historical scene IDs for continuity, but do not reuse removed object-only scene IDs for different page states.

Use `fixture-contracts.md` only when code needs complete representative values.

## Workflow

1. Identify source documents and classify them:
   - `source_of_truth`: PRD, architecture, approved decisions.
   - `raw_material`: prior prototype plans, AI discussions, exploratory notes.
   - `derived`: existing implementation, mock data, screenshots.
2. Create or update `00-control-sheet.md` with scope, artifact inventory, artifact selection order, current review target, and open questions. If there are no open questions, keep the control-sheet `未决问题` table explicitly empty or marked as none.
3. Choose the next artifact using `Artifact Selection Order`; within the highest-priority available group, choose the smallest reviewable artifact.
4. If unresolved decisions remain, discuss them using brainstorming. If any decision remains unresolved after discussion, record it in `00-control-sheet.md` under `未决问题` and in `当前评审对象 / 需要确认的决策`.
5. Write or normalize exactly that artifact.
6. Update `00-control-sheet.md` and, if needed, `decisions/decision-log.md`; mark the artifact `ready_for_review` and make it the current review target.
7. Run exactly one independent subagent review immediately after the artifact is created or normalized. In Codex, spawn only when the user has explicitly invoked this workflow/skill or explicitly requested independent subagent review. That explicit user request plus the authorization block in the subagent prompt is sufficient authorization; do not ask for extra permission before spawning. If this skill was selected implicitly and the user did not name this workflow/skill or subagent review, ask one concise permission question before spawning. If the platform truly has no subagent capability after a direct `spawn_agent` attempt, state that the review could not run and ask whether to proceed with a local fallback. Include the review output in the final response's human review notes and, when useful, in `00-control-sheet.md` under the independent review summary.
8. If the one-time independent review finds clear local authoring defects that do not require a product/design/source decision, fix them before presenting the artifact for human review. Do not run another independent review for the same artifact after those fixes.
9. Build a review package that merges generation-time known issues with the one-time independent review output and any local fixes, then present one focused question set for the current artifact. Do not ask the user to choose `approve`, `changes_requested`, or `question`; ask the concrete questions that must be answered for this object.
10. Stop and wait for the user's answers to those review questions.
11. Do not continue to the next artifact until the current `ready_for_review` artifact has passed review or all current review questions have been resolved and auto-approved.

Only process multiple artifacts in one pass when the user explicitly asks for batch migration. Even then, keep a clear changed-files list and open-question list.

Before writing a final handoff or saying the specs are ready for high-fidelity code, run the Implementation Readiness Mode audit. Record any gaps in `00-control-sheet.md` and either create the missing readiness artifact or explicitly mark the gap as a non-blocking implementation assumption.

## Artifact Selection Order

Use this order whenever choosing the next artifact. Do not pick an unrelated page or object only because it is small.

1. If the scope or flow gates are not settled, finish `00-control-sheet.md` and `01-flow-contracts.md` first.
2. Create or normalize primary/core-flow pages in user-journey order from `01-flow-contracts.md`.
3. Create or normalize objects required by the current or most recently reviewed core-flow page before moving to later flows when the object affects page review.
4. Create or normalize secondary/supporting pages directly reached from reviewed core-flow pages.
5. Create or normalize remaining reusable objects that do not block core-flow page review.
6. Create or normalize `system/state-vocabulary.md` only after repeated state semantics appear across multiple reviewed artifacts; create `system/scene-registry.md` after representative page/object specs exist and keep it to minimal representative page-state entries, not object-open variants; create `system/design-system.md` when shared visual or interaction rules recur.
7. When clickable high-fidelity code is next, create or normalize readiness artifacts in this order as needed: `fixture-contracts.md`, `interaction-map.md`, `mock-asset-plan.md`, `component-specimens.md`, `verification-matrix.md`.
8. Update `decisions/decision-log.md` as needed for rationale, rejected options, and superseded decisions. Create `handoff/` only near the end, after required readiness gaps are resolved or explicitly accepted.

Persist the order in `00-control-sheet.md` with enough fields to explain sequencing, such as `flow_priority`, `flow_order`, `depends_on`, and `selection_reason`. Keep this ledger in sync whenever an artifact changes status. The current review target should be the first non-reviewed artifact in that order unless it is blocked; if blocked, record the blocker in `未决问题`.

## Open Questions Placement

The source of truth for unresolved issues is `00-control-sheet.md`.

- Use `当前评审对象 / 需要确认的决策` for questions specific to the artifact currently under review.
- Use `未决问题` for unresolved decisions, missing source facts, or cross-artifact blockers.
- Do not add a `未决问题` section to page/object artifacts unless the artifact template explicitly requires it.
- Do not hide unresolved product or design decisions inside settled page/object requirements.

## Human Review Questions

After creating or normalizing a `ready_for_review` artifact, make the user-facing review request about the current object, not about process labels. Use the unified review package shape in `Review Package Presentation`.

Question rules:

- Ask only questions specific to the current artifact's responsibilities, boundaries, states, flows, object dependencies, acceptance criteria, or non-goals.
- Prefer 1-3 questions. Use more only when each question blocks review.
- Do not ask generic questions like "approve or changes_requested?"
- Do not ask the user to review all sources or all artifacts.
- If no human decision is needed, say no review questions remain and mark the artifact `reviewed` when the user has asked to continue.

Auto-approval rules:

- If the user answers all current review questions and the answers do not require artifact changes, update `00-control-sheet.md`, mark the artifact `reviewed`, and record the decision in `上次评审后的决策`.
- If the answers require local wording or scope changes, revise only the current artifact and `00-control-sheet.md`; when the questions are fully resolved, mark it `reviewed` automatically without asking the user to say "approve".
- If an answer reveals an unresolved product or design decision, record it in `00-control-sheet.md` under `未决问题`, keep the artifact `ready_for_review`, and ask the next focused clarification question.
- If the user explicitly says `approve`, treat it as confirmation of all displayed review questions only when there are no unanswered blockers.

## Independent Subagent Review

After writing or normalizing an artifact and updating `00-control-sheet.md`, start one independent subagent review. This review is a one-shot advisory pass for the current artifact review cycle.

Do not create an independent-review loop:

- Do not rerun the subagent review after fixing local authoring defects from the first review.
- Do not rerun the subagent review to confirm that a local fix worked.
- Do not rerun the subagent review because the first conclusion was `changes_requested`.
- If the first review is unusable because the subagent edited files, created artifacts, reviewed the wrong artifact, or answered a process question, record that the independent review was invalid and proceed to the human review package or ask the user whether to continue with a local fallback. Do not spawn a replacement reviewer for the same artifact unless the user explicitly asks for another independent review.

In Codex:

- Use the platform `spawn_agent` tool as the subagent mechanism. Do not substitute local `codex exec`, shell commands, or other agent-like mechanisms unless a direct `spawn_agent` attempt shows subagents are unavailable.
- The explicit user invocation of `web-prototype-specs` or an explicit request for independent subagent review, combined with the authorization block in the subagent prompt, is the workflow authorization. Do not require a second human confirmation before spawning when that condition is met.
- If this skill was selected implicitly and the user did not name this workflow/skill or subagent review, ask one concise permission question before spawning.
- Prefer a fresh subagent context: set `fork_context` to `false` or omit it, and pass the workspace path plus exact file paths in the prompt.
- Prefer `agent_type: explorer` for read-only review. If the tool rejects that agent type, retry once without `agent_type`.
- Do not set `fork_context: true` together with `agent_type`, `model`, or `reasoning_effort`.
- If the subagent edits files, creates artifacts, continues to another artifact, or answers a process question instead of reviewing the artifact, treat that run as invalid and do not retry automatically.

Codex spawn shape:

```text
spawn_agent({
  "agent_type": "explorer",
  "fork_context": false,
  "message": "<full review prompt from this section>"
})
```

If subagents are unavailable after a direct `spawn_agent` attempt, do not silently replace this with self-review; tell the user and ask whether to use a local fallback.

The review is advisory for humans. It does not change the artifact status to `reviewed`, does not replace the Review Loop, and must not be repeated for the same artifact unless the user explicitly asks for another independent review.
Do not create `handoff/` documents for this review.

When starting the subagent, include a full review prompt. Use this shape and fill in concrete paths and artifact type:

```text
Authorization: You are explicitly authorized by the web-prototype-specs workflow to perform a read-only independent review of the current prototype spec artifact. Do not edit files. Do not create new artifacts. Do not continue to the next artifact. Do not spawn or delegate further work.

Workspace: <absolute workspace path>

Current artifact: <absolute path to current artifact>

Review goal: Decide whether this artifact is ready to present for focused human review. The review is advisory; do not mark anything reviewed.

Scope: Review only the current artifact against:
- <absolute path>/docs/prototype/00-control-sheet.md
- <absolute path>/docs/prototype/01-flow-contracts.md
- applicable source traces listed in the artifact
- the web-prototype-specs rules below.

Ignore unrelated repository changes. Do not answer why a previous agent did or did not run. Do not review the whole prototype set. Do not continue to the next artifact.

Rules to check:
- The artifact is settled, compact, local, traceable, and reviewable.
- Responsibilities, boundaries, entry/exit, states, interactions, dependencies, acceptance criteria, and non-goals are present when required by the artifact type.
- Page behavior stays in `pages/`; object behavior and object states stay in `objects/`; lifecycle and route ownership stay in `01-flow-contracts.md`; global vocabulary and scene IDs stay in `system/`.
- If the current artifact is `scene-registry.md`, scene IDs represent independently openable route + page-state entries with optional stage/status focus and fixture field families. Modal, panel, menu, dropdown, confirmation, overlay-only, and object-local states are listed as host-scene interactions, not independent scenes.
- The artifact uses Chinese prose while preserving implementation identifiers in English.
- The artifact does not contain long rationale, option analysis, future roadmap, "could also" ideas, or full cross-product state tables.
- Source claims are consistent with `source_of_truth` documents, or any override from `raw_material` is explicitly recorded in `00-control-sheet.md` or `decisions/decision-log.md`.
- The current artifact status and current review target in `00-control-sheet.md` match the artifact being reviewed.
- If this is a handoff or implementation-readiness artifact, it makes deterministic fixtures, interactions, mock assets, component specimens, viewport checks, and verification expectations explicit enough for prototype code.

Blocking issue criteria:
- Contradiction with `source_of_truth`, `01-flow-contracts.md`, or an approved decision.
- A product/design decision is hidden inside settled requirements instead of recorded as an open question or decision.
- State placement violates the web-prototype-specs placement rules.
- `scene-registry.md` promotes an object-open, overlay-only, object `submitting`, object `failed`, or object `success` variant to an independent scene instead of referencing the host scene plus object state.
- A scene lacks a route, page state, fixture binding, or clear representative page-state purpose, or reuses a removed object-only scene ID for a different page state.
- Required sections or acceptance criteria are missing for the artifact type.
- The artifact includes out-of-scope implementation detail, roadmap, or rejected-option analysis.
- The artifact cannot be reviewed independently because it depends on unspecified behavior.
- A handoff claims implementation readiness while leaving fixture values, click transitions, mock assets, viewport checks, or repeated component variants unspecified.

Non-blocking suggestion criteria:
- Wording, compactness, or traceability improvements that do not change product meaning.
- Scene-registry or future artifact notes that should not block current review.
- Minor consistency improvements across labels or terminology.

Human confirmation criteria:
- Ask only for decisions that cannot be resolved from the current sources.
- Phrase each item as a concrete question with the smallest useful choices.

Output: Return only the advisory review in this exact shape:

Advisory conclusion: approve / changes_requested / question
Blocking issues:
- ...
Non-blocking suggestions:
- ...
Human confirmation needed:
- ...
Control sheet notes:
- ...
```

Use these conclusion rules:

- `approve`: no blocking issues and no human decision is needed before human review.
- `changes_requested`: clear authoring defects can be fixed locally, or the artifact contradicts settled sources.
- `question`: a product/design/source decision is needed before the artifact can be made settled.

If the reviewer finds clear authoring defects, revise the current artifact before presenting it for human review when the fix is local and does not require a product decision. After that revision, present the merged review package without running another independent review. If the reviewer raises a product/design question, record it in `00-control-sheet.md` and stop for human confirmation.

## Review Package Presentation

After the independent subagent review returns, present one unified review package. Do not show generation-time questions and subagent questions as two competing request lists.

Use `00-control-sheet.md` as the ledger:

- `当前评审对象 / 需要确认的决策` records questions known while creating the artifact.
- `最近独立评审` records the advisory subagent result.
- `未决问题` records unresolved decisions, missing source facts, and cross-artifact blockers.
- `上次评审后的决策` records resolved decisions after the user answers.

Merge by action type, not by source:

| Bucket | What goes here | User-facing handling |
| --- | --- | --- |
| `需要你确认的问题` | Product/design/source decisions from generation-time issues or subagent `Human confirmation needed` | Ask once, deduplicated, with concrete choices. |
| `我会直接修正的问题` | Local authoring defects from subagent `Blocking issues` that do not change product meaning | Fix before asking, mention briefly, and do not rerun independent review. |
| `暂不阻塞的建议` | Wording, scene-registry coverage, future artifact notes, traceability polish | Summarize only if useful; do not block review. |
| `无需操作` | Duplicate comments, already-recorded issues, or invalid subagent output | Do not ask the user. |

If the subagent finds a new product/design/source conflict, add it to `未决问题` and include it in the merged `需要你确认的问题`.
If a generation-time question and subagent question describe the same decision, keep one question and mention both sources only when that context helps the user decide.
If the subagent asks a process question or reviews the wrong artifact, treat that review as invalid and follow the one-shot invalid-review handling in Independent Subagent Review.

Use this final response shape after creating or normalizing a `ready_for_review` artifact:

```text
当前评审对象: `docs/prototype/...`

生成时已知问题:
- <创建 artifact 时已经记录的问题；无则写“无”。>

独立评审结论:
- Advisory conclusion: approve / changes_requested / question
- Blocking issues: <只列仍相关的阻塞项；无则写“无”。>
- Non-blocking suggestions: <只列有用建议；无则写“无”。>

我会直接修正的问题:
- <不改变产品含义的本地作者缺陷；无则写“无”。>

需要你确认的问题:
1. <合并后的最小阻塞问题，最好能用“是/否/改为...”回答>
2. <具体问题>

如果这些答案都确认且不引入新改动，我会自动把该工件标记为 `reviewed`。
```

If no human decision remains after local fixes, say no review questions remain and mark the artifact `reviewed` only when the user has asked to continue or previous displayed questions are already resolved. This applies when the one-time independent review was `approve`, or when it was `changes_requested` but all blocking items were local authoring defects that have already been fixed.

## Review Loop

Human review has priority. Treat generated artifacts as review candidates, not as automatically accepted specs.

The human-facing review loop uses concrete artifact questions. The `approve / changes_requested / question` labels are internal outcome categories only; do not require the user to use those words.

Use these control-sheet statuses:

| Status | Meaning |
| --- | --- |
| `todo` | Artifact has not been created or normalized. |
| `ready_for_review` | Artifact is ready for focused review. |
| `reviewed` | Artifact has passed human review, or passed independent AI review when no human feedback is available. |

When an artifact is `ready_for_review`:

1. If human answers are available, apply them first.
2. If all displayed review questions are answered and no artifact change is needed, mark the artifact `reviewed` and choose the next artifact using `Artifact Selection Order`.
3. If answers require changes, revise only the current artifact, update `00-control-sheet.md`, and either mark it `reviewed` automatically when all questions are resolved or present the remaining concrete questions.
4. If answers reveal an unresolved issue, record it in `00-control-sheet.md`; if it is a product or design decision, use brainstorming before rewriting the affected artifact.
5. If no human answers are available and the user asks to continue, use the existing one-time independent review result for the current artifact. Do not run another independent AI review for the same artifact unless the user explicitly asks for another one.

Independent AI review must check the current artifact against `00-control-sheet.md`, `01-flow-contracts.md`, applicable source traces, and these skill rules. Use the same review goal, rules, blocking criteria, and output shape from Independent Subagent Review, and run it at most once per artifact review cycle.

Review outcomes:

- `approve`: update `00-control-sheet.md`, mark the artifact `reviewed`, then continue to the next artifact.
- `changes_requested`: revise the current artifact first, update `00-control-sheet.md`, then present the merged human review package or continue only when the human-facing questions are resolved. Do not run another independent review automatically.
- `question`: stop and ask for confirmation; do not generate the next artifact.

## Review Gates

Use these gates in order:

1. Scope gate: pages, objects, flows, and non-goals are known.
2. Flow gate: core user paths and lifecycle stages are settled.
3. Page/object gate: each artifact is locally complete and concise.
4. State gate: local states are placed in page/object specs; shared vocabulary is minimal.
5. Prototype gate: scene registry can drive clickable prototype review through minimal representative page-state scenes, while object opening is delegated to object specs, interaction map, fixture variants, and object checks.
6. Fidelity gate: scene fixtures, object-state fixture variants, interaction transitions, mock assets, component specimens, viewport checks, and verification surfaces are explicit enough for high-fidelity code.
7. Handoff gate: implementation-facing notes and acceptance criteria are ready.

## Completion Criteria

The prototype specification set is complete when:

- Every required page has a page spec with responsibilities, entry/exit, layout, states, interactions, dependencies, acceptance criteria, and non-goals.
- Every reusable modal, panel, menu, card, or dropdown has an object spec.
- Core flows are described independently of implementation details.
- State design is local first and globally indexed second.
- Scene registry contains the minimal representative page-state scene package and does not split scenes solely for modal, panel, menu, confirmation, overlay, or object-local states.
- Decisions are separated from settled specs.
- If high-fidelity prototype code is next, deterministic scene fixtures, needed object-state fixture variants, interaction map, mock asset plan, component specimens, responsive verification, and stack/isolation assumptions are either documented or explicitly accepted as implementation assumptions.
- Handoff docs are generated only after the specs and required readiness artifacts have been reviewed.
