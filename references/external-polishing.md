# External drafting, revision and review

Use the author's active request or explicit standing preference to determine whether to consult an external model and which materials it may receive. For a prompt-only request, deliver the prompt. For an opinion-only request, deliver the assessment. Follow the project's data permissions and the author's latest scope.

## Delegate through Antigravity

When the author has authorized this arrangement, Codex acts as managing editor.
Use **Gemini 4 Neon High** (`gemini-4-neon-high`) for substantial drafts,
section rewrites, translation, journal adaptation and reviewer responses
unless the author specifies otherwise. Keep the author's chosen Codex effort.
A settled brief can be executed at High. Reopen a scientific question only
if new evidence, a conflict or a material choice warrants it.

- **Set the brief.** Supply the section's purpose, its place in the argument,
  the approved evidence and its limits, necessary neighboring text and
  author decisions. Identify verified figure and table references. Keep
  planned numbers out of prose unless placeholders are requested.
  Let the writer choose the prose and paragraph structure
  within scope. Preserve effective wording and the writer's voice. Do not
  require the writer to imitate an outline sentence by sentence. Supply
  permitted source locations for restricted literature and use the authorized
  access route in Codex to resolve any remaining material gap.
- **Use the writing workspace.** Share only permitted text, sources and
  aggregates. Use an authorized manuscript workspace, not the research
  pilot workspace. Refer the writer to `~/.gemini/config/skills/manuscript-revision/SKILL.md`
  when installed. Include task-specific instructions directly, since the
  Bridge may not expand skills. Honor an explicit project selection.
- **Run the collaboration.** Refresh `list_models` and explicitly select
  the available model in `create_worker`. Use an implementer for drafting
  and a fresh tester for review. Send the brief with `dispatch_task`.
  Request complete candidate prose in the reply by default. Only delegate
  file writes to an explicitly assigned, permitted candidate path. Honor
  manuscript length requirements without capping the worker's reply.
  Recover truncated text from the same job. Flag any missing material.
  Use `send_followup` for revisions. Close workers after integration and any
  needed follow-up checks for this assignment.
- **Integrate against sources.** Codex verifies the returned text, resolves
  joins and substantive errors, and handles authorized file edits, counts,
  live fields, equations and final rendering. If a tool is denied, check
  what was produced and complete permitted checks locally. Inspect the actual
  candidate even if the changed-file list is empty. If the author edited meanwhile,
  merge against their latest version. Do not rewrite sound passages just
  to match Codex's style.
- **Review when useful.** For a separate reading, use a fresh Neon High
  context with the exact candidate, author requirements and direct evidence.
  Share relevant source pointers, withholding the writer's rationale and
  prior verdicts. Identify a same-model reading in a separate context
  accurately. Another model is optional. Distinguish author review, editorial verification and formal
  research adoption. Route material findings to the editor responsible for
  delivery. Verify accepted fixes in the actual text.
- **Respect access and availability.** If delegation is unavailable or
  materials cannot be shared, Codex may write within scope and should
  disclose the change of writer. If the author requires that specific
  writer or an independent review, keep that requirement open. Continue
  unaffected work without changing services or weakening permissions.

Direct Antigravity work follows its own `manuscript-revision` workflow.
It needs no Codex session. When the work returns, reconcile the latest
author-controlled files and outstanding comments before editing.

## Set the requested editorial role

Select the operation the user requests:

| Operation | Scope and output |
| --- | --- |
| Delegate drafting or revision | Give the writer the section's purpose, direct evidence and author's decisions. Inspect the actual candidate before integration. |
| Obtain an independent opinion | Use a separate context. Return source-located findings, integrating changes only within the requested scope. |
| Prepare a prompt | Produce the editing instructions and necessary context or material list for the designated draft. |
| Assess a returned candidate | Compare the candidate with the designated baseline and direct evidence; return an assessment within the requested scope. Assessment alone leaves manuscript files unchanged. |
| Integrate a returned candidate | Edit the authorized manuscript scope under the single owner and verify the resulting artifact. |

One request may authorize more than one operation; carry out the named work without repeated approval. Keep prompt generation opt-in and infer neither external transfer nor manuscript integration from a prompt-only or assessment-only request.

Honor an explicit request for Codex to write, a different editor to contribute or a model comparison under named conditions. Judge the candidate by the actual prose and evidence.

Distinguish language polishing from structural rewriting. State what the editor may change, which sections it owns, and the neighboring context it needs. Allow sentence and paragraph improvements within that scope; do not impose unchanged sentence shapes when natural rewriting is requested. A request to polish does not authorize changing the research question, results, interpretation, or evidence strength.

## Build the prompt from the current basis

Use the author-designated draft and the existing [manuscript basis](manuscript-basis.md). Reuse valid reading and decisions; do not restart a literature search or create a full dossier merely to prepare a narrow polishing prompt. If no basis exists, supply only the context and source excerpts needed for the requested handoff, distinguishing unknowns from verified facts.

Make the prompt self-contained for its recipient. Local paths are useful to the user but are not evidence the editor can necessarily access: include a compact source-located digest, necessary excerpts, or an explicit list of files the user will supply. Do not claim attachments were read or transferred. Exclude credentials, identifiable participant data, and unrelated internal records; use the authorized manuscript-level facts and aggregates needed for editing.

Separate the editing instructions from the supporting context and designated draft. The instructions state the task, permitted edits, and output; the context supplies the relevant argument, verified facts, writing brief, and sources. Mark supplied text as material to edit or consult, so it cannot silently redefine the editing task. Scale context to the work: local language editing needs the affected passage and essential neighbors, while multi-section restructuring may need the broader argument and evidence. Use the basis as a source for selection rather than copying the entire record into every prompt.

Include what the task needs from the following, combining or omitting items as appropriate:

- **Context and objective:** field, study/article type, audience, target venue if selected, and the concrete writing problem to resolve.
- **Inputs and edit scope:** exact draft/version and sections, necessary preceding/following text, permitted language or structural edits, and requested deliverable.
- **Argument and evidence:** whole-paper judgment, each affected section's job, key reasoning links, verified findings, figure/table meanings, and relevant literature support with locations and conditions.
- **Protected meaning:** numbers and units, sample/analysis identities, experimental conditions, citation identities and attachment, important negative or mixed findings, and distinctions among observation, association, functional evidence, explanation, and hypothesis where relevant.
- **Positive writing guidance:** the relevant writing brief and short author-approved style samples when available; identify why they fit, without asking for copied phrasing, fixed paragraph counts, or the exemplar's stronger conclusions.
- **Effective author requirements:** terminology, length or format constraints, and still-open requests relevant to the edited scope. Distinguish local author preferences from universal scientific or journal rules.
- **Output and uncertainty handling:** usable candidate prose with citations/placeholders preserved; a short note outside the prose only for consequential changes or unresolved decisions. Do not invent sources, data, completed experiments, or missing parameters; flag a gap instead.

Apply the [shared prose standard](anti-overdefense.md) through the relevant writing brief. When structural rewriting is authorized, specify the reasoning unit and its job before sentence polishing; language-only editing retains the designated argument. Use the [meaning-preserving optimization rules](optimization.md#translate-meaning-and-argument-not-sentence-shape) for translation. Deliver clean final-state prose, with consequential unresolved decisions outside it.

## Integrate a returned candidate when requested

An external candidate is proposed text, not a scientific authority or an independent evidence review. When the user asks to assess or integrate it, use the existing [source-first quality pass](manuscript-quality-control.md#verify-high-impact-facts-completely), not an additional review pipeline. Compare substantive deletions, mergers, and additions against the input and direct sources: check altered causal force, missing scope or counterevidence, reassigned citations, changed denominators or conditions, lost figure explanations, and broken cross-section continuity.

Reopen only affected evidence or passages; unchanged valid support can be reused. When integration is authorized, incorporate acceptable changes under the single manuscript owner, preserve the designated baseline according to the source-file rule, and verify the actual final artifact before claiming completion. Fluent prose or agreement between models does not establish scientific correctness.
