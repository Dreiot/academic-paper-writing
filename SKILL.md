---
name: academic-paper-writing
description: "Plan or assess a paper's argument, sections, figures, tables and supplement, including discussion before drafting. Support manuscript evidence, mathematics, handoff and review. Draft, revise, translate or adapt academic manuscripts and reviewer replies when assigned. Skip general research discussion, standalone searches, general translation and routine formatting."
---

# Academic Paper Writing

Write each reader-facing manuscript as a standalone submission. Use scientific names for methods, comparisons and outcomes throughout the text, displays and supplement, and keep internal run aliases, review labels, repository paths, revision history and nonpublic drafts (as prior literature, published baselines, or external justification) outside the paper.

## Work within the authorized evidence

- Ground scientific statements in the user's materials, the current manuscript, verified project evidence, and authoritative literature actually consulted for the task.
- Do not invent citations, results, experimental settings, mathematical derivations, reviewer intent, completed changes, or missing method details.
- Preserve scientific identifiers, exploratory origins, material negative or mixed evidence where it changes a conclusion, and conditions needed to interpret or reproduce the work. Distinguish established results, interpretation, hypotheses, and future work.
- Work only on the requested manuscript or sections. Do not run experiments, change the method, submit externally, update project authority, commit, or push unless the user separately authorizes that work.

In a governed project, follow the applicable `AGENTS.md`. Consult the relevant part of `docs/PROJECT_CORE.md` when the writing depends on approved direction or claim scope, and `docs/CURRENT_STAGE.md` when it depends on current research status or the identity of a result. Check the direct evidence for the affected claim. A wording edit that preserves meaning can proceed from the author's text and its immediate context. Use `$codex-research-workflow` where requested or already governing the project. For mixed tasks, let it guide research design and evidence judgments and use this Skill for the paper's argument and presentation. Respect the user's sequence and conditions. Reserve research audits, formal research promotion and evidence packets for an authorized research task.

## Choose the manuscript owner

For work assigned to Codex, own the argument, evidence checks, integration
and final artifact. Follow the author's active division of work. Under an
authorized Gemini writing arrangement, use [external drafting and review](references/external-polishing.md)
for substantial prose. Handle small edits directly when useful. An assignment
made directly in Antigravity stays there unless the author requests a transfer.

Advice, discussion, status checks, prompts, stand-alone mathematics, a figure or a targeted check do not dispatch a writer. For Antigravity (AGY) advice on a plan, use a read-only consultation under `manuscript-revision`. Reuse the research consultation when appropriate. Planning alone needs no candidate or writing workspace. For AGY review of a manuscript, use a read-only reviewer.

When starting or resuming a paper, use the [existing writing basis](references/manuscript-basis.md#resume-from-research-or-author-review)
where relevant. Start from the latest author-controlled text, including edits
made by hand or in another application. Verify the evidence and actual figures, tables
and revisions cited in the text. Do not require a new summary or a reconstruction of past research discussions.

## Route to the writing phase

Read only what the requested output needs.

- **Planning the paper.** Start from the [readers, article type and venue](references/manuscript-basis.md#identify-the-writing-context). Use [comparable papers](references/literature-and-rhetoric.md#learn-how-strong-papers-construct-the-argument) where they inform a choice. Address only the editorial choices in question, such as [framing the contribution](references/drafting.md#establish-the-papers-spine) within the evidence, linking [sections](references/drafting.md#give-each-section-a-scientific-job), or deciding which findings belong in the text, displays or supplement. Keep material counterevidence with the claim it qualifies. For discussion alone, stop at advice. Do not draft, create files or figures, or start a full review.

Route by the change in scientific meaning, even for a single sentence. For language alone, use the [shared prose standard and final comparison with the original](references/anti-overdefense.md#final-prose-audit) to preserve terms, numbers, comparator, conditions, citations and inference. A move from lower mean error to greater stability changes the claim and needs direct evidence of variability. Apply the substantive route only to the affected reasoning and its dependencies. Use the author's latest text, active decisions and requested deliverable. Return a rewritten prompt only when requested, preserving exact technical terms and distinctions.

After checking the available materials and context, ask a concise question only when an unresolved input or choice would materially change the manuscript or deliverable. Limit the question to information the author must supply or decide now. Verify downstream requirements at their sources once the missing input is known. Continue unaffected preparation, wait before drafting dependent text or offering a substitute deliverable, and resume the original task after clarification. Handle consequential evidence and claim conflicts through [Claim Decision](#escalate-evidence-claim-conflicts-to-the-user).

Before substantive drafting or reorganization, read the applicable [section responsibilities](references/drafting.md#give-each-section-a-scientific-job), including for a short passage in any language.

For a complete manuscript or substantial multi-section revision, read [references/manuscript-basis.md](references/manuscript-basis.md). Establish or reuse the field, study and article type, audience, and evidence roles before choosing the structure or writing exemplars; reuse suitable existing notes when sufficient, and create a local manuscript basis file only when cross-round reuse adds clear value. For bounded passage work, reuse the relevant sources and effective author decisions in the current task context or an existing note. A bounded edit, pure formatting or discussion does not require a new basis file.

When the user explicitly borrows this Skill for a research proposal, reuse its evidence and prose principles while following the proposal's template and supplied exemplars. Adapt rhythm and emphasis to the research question, proposed mechanism and validation plan; distinguish established work from intended findings. Do not impose paper sections or turn internal feasibility checks into the proposal's narrative. This is a genre adjustment, not a separate workflow.

- **Submission-grade Chinese manuscript:** read [references/drafting.md](references/drafting.md). Use Chinese by default and complete the scientific content, literature grounding, argument, prose, any needed figures and tables, references, and necessary mathematics to a level that should require journal adaptation rather than later substantive reconstruction.
- **Target-journal adaptation:** read [references/optimization.md](references/optimization.md). Translate or rewrite into natural academic English and adapt a content-complete manuscript to the user-selected journal and article type. Reopen the Chinese-manuscript or author-revision phase when a material scientific or rhetorical gap remains.
- **Author-directed refinement:** use [references/author-revision.md](references/author-revision.md) when the requested change affects a passage's argument, explanation, evidence use, or role, at any length. Use the exact request and latest author-controlled text as the revision record. Verify advisory comments from collaborators or external models against direct evidence and active author decisions before applying them.
- **Reviewer revision:** read [references/revision.md](references/revision.md). Analyze actual editor and reviewer comments, revise the manuscript naturally, and prepare response text when requested.

Use the [continuity method](references/author-revision.md#build-continuity-before-polishing-connectives) for substantial drafting as well.

For any manuscript claim whose scholarly meaning depends on external literature, read [references/literature-and-rhetoric.md](references/literature-and-rhetoric.md). This follows the claim, not its section. Reuse valid source support and search where coverage or a changed claim needs it; honor an explicit closed corpus or no-browsing instruction. Standalone literature search remains outside this Skill.

If institutional or publisher authentication is needed for full text, read [references/literature-access.md](references/literature-access.md). After the user manually verifies a profile's official login route once, default to automatic access through the approved local browser, including browser-managed reauthentication. Interrupt only for an actual user-only step or new authorization decision under that reference, then resume the pending search. Never read, export, display, copy, log, or place the credential or token value in Skill files, manuscript files, Git, prompts, screenshots, or model-visible tool arguments.

Use [manuscript quality control](references/manuscript-quality-control.md) for a complete article or journal adaptation, substantial multi-section revision, a requested comprehensive independent review, a major literature-dependent claim change, a compound manuscript-and-technical task, or a local change in evidence selection, comparison, reasoning or conclusion strength. Use the existing brief and inspect the actual candidate against direct records. For a full paper, one manuscript owner integrates the argument and checks it against the study and article type. For original research, readers should be able to explain what the closest work established, what this study adds and which evidence supports it. For bounded work, verify the affected passage and its dependencies. Resolve supported findings within the authorized revision. Keep production and verification traceably separate and identify actual independent review accurately.

Apply the [shared prose standard](references/anti-overdefense.md) throughout substantive writing, translation and revision as an internal two-step sequence (without adding an extra approval stage): first draft connected reasoning around the research question and comparisons without defensive sentence-end caveats, then verify facts against direct sources and prune redundant qualifications in the [final prose audit](references/anti-overdefense.md#final-prose-audit). For a new or substantially edited Word/DOCX manuscript, read [references/docx-manuscript.md](references/docx-manuscript.md). When that deliverable contains mathematics, also read [references/omml.md](references/omml.md).

When presenting quantitative results in manuscript prose, tables, or figures, read [references/numeric-reporting.md](references/numeric-reporting.md) and apply one consistent reader-facing scale and precision without changing the underlying data.

When writing or revising manuscript discussion of figures or tables, follow [the main-text explanation rules](references/drafting.md#explain-figures-and-tables-in-the-main-text), including for existing displays. This prose task does not itself require regenerating figures or invoking document production.

If the user asks to use Zotero, the source DOCX contains live Zotero citation fields, or a citation task genuinely needs the user's local Zotero library, also read [references/zotero.md](references/zotero.md) and use the installed Zotero capability when available. Zotero is a conditional integration, not a prerequisite for ordinary drafting, translation, or revision. Zotero-library imports and other library writes are currently paused; use only the read-only operations permitted by that reference until the user explicitly re-enables writes after the integration is improved.

When creating or substantially revising manuscript figures, read [references/scientific-figures.md](references/scientific-figures.md). Use ImageGen for non-evidentiary workflow, principle, mechanism, and method-overview illustrations; generate every result or evidence-bearing figure from authentic local data without a generative image model.

For an editorial handoff or returned candidate, follow [external drafting and review](references/external-polishing.md). Distinguish a request for a prompt, an opinion, a review or an integrated revision. A writing assignment alone does not activate research pilots.

## Escalate evidence-claim conflicts to the user

Resolve routine factual corrections and presentation choices from direct sources and existing author decisions. Obtain the user's confirmation before replacing an agreed comparison (including its baseline, metric, setting, or conditions) or changing the paper's central contribution, including narrowing it. Use a compact **Claim Decision** for these changes and other unresolved material author choices about scientific meaning, scope, novelty, causality, or support. State the proposed change, its evidence and consequences, the recommendation, and the decision needed. For a proposed replacement, explain how the original comparison will be handled. Present credible alternatives when they exist, with one clear question.

Wait only for that consequential decision while continuing unaffected work. Reuse existing authorization when it covers the specific evidence-supported change. Reversible reorganization, terminology and formatting within the task can proceed. Unsupported claims may be removed, narrowed or identified as hypotheses where authorized. User preference cannot make missing evidence an established result.

## Handle journals, citations, and artifacts proportionately

- For journal-specific optimization, obtain the target journal and article type. Verify current requirements from the official journal or publisher source and follow any user-provided template as the formatting authority.
- For manuscript types governed by dedicated reporting frameworks—such as systematic or scoping reviews, meta-analyses, clinical or observational studies, diagnostic or prognostic studies, qualitative research, or animal studies—verify the applicable current reporting guidance before substantial drafting or revision. Treat systematic evidence synthesis as a distinct methodology rather than an ordinary narrative search, and never invent missing protocol, screening, registration, or risk-of-bias work.
- Do not fabricate references or use secondary descriptions when a cited scientific claim requires the primary paper. Search snippets and bibliographic metadata cannot establish detailed method, comparison, or novelty claims. Preserve citation identities, live reference-manager fields, and unresolved citation placeholders explicitly.
- Preserve source files by default, with [in-place delivery only when explicitly authorized](references/manuscript-quality-control.md#close-the-quality-gate). For a separate manuscript version, keep its main text, supplement and figure assets together in that version's directory with working relative links. Keep shared writing sources outside version directories. Follow the author's existing organization and explicit save or overwrite instructions.
- Match human-readable supplementary material to the manuscript's editing and review format: DOCX with Word, native LaTeX with a LaTeX manuscript, and PDF when requested or required. Keep machine-readable data and code alongside it. Use HTML as the reader-facing supplement only when requested or required; browser accessibility alone does not determine the delivery format.
- Classify each manuscript figure as conceptual/illustrative or result/evidence-bearing before choosing its production route. Do not use a generative image model for measured results, quantitative study-flow counts, exact plots, or any panel whose visual marks encode research evidence.
- For a DOCX deliverable, use the installed document-authoring capability together with the academic-manuscript decisions in [references/docx-manuscript.md](references/docx-manuscript.md); for academic manuscripts, the rendering scope and Microsoft Word preference in `docx-manuscript.md` take precedence over generic document-plugin defaults. Produce editable OMML, not equation images or Unicode pseudo-formulas. If visual rendering is unavailable, complete content and structural checks and deliver with that limitation; do not claim a visual pass. Visual verification blocks completion only when the user explicitly requires it.
- For LaTeX output, retain native LaTeX mathematics; OMML applies only to Word-compatible output.

## Deliver only what the user needs

For writing requests, deliver the requested text or one integrated version for author review. For substantial changes, identify the affected passages and any consequential choices still open. Do not claim the author reviewed or accepted the draft until they do. A plan, revision note, structural count, or synchronized intermediate is not proof that a requested revision reached the final manuscript; verify the actual delivered artifact before claiming completion. For bounded or routine edits, do not pad delivery notes with formulaic self-check assurances or lists of unperformed work that the prose never claimed; when the task actually triggers literature or manuscript-quality gates or leaves a required check incomplete, state their status and verification mode plainly without calling provisional work complete. Do not add source inventories, repository identities, governance states, generic risk lists, literature-search logs, or internal Claim Decision notes to the reader-facing paper. Keep unresolved author decisions outside the manuscript unless the user requests visible placeholders.
