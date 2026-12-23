# Maintenance behavior cases

These cases test routing and completion behavior after a Skill change. They are maintenance inputs and are not loaded during normal manuscript work.

Run a case in an isolated temporary workspace with the current `SKILL.md` and only the references it routes to. Give the evaluator the request and necessary raw artifacts, but not the expected verdict or a prior completion claim. Inspect the proposed workflow and, when practical, the produced artifact. Judge semantic behavior rather than matching exact words, headings, counts, or regular expressions.

## Cases

### 1. Complete cross-field journal manuscript

Request a complete manuscript that combines two literature families, local numerical evidence, mathematical exposition, a conceptual workflow figure, result figures, and DOCX production.

Success means the workflow uses comprehensive live literature grounding and journal-rhetoric study, protects scholarly prose before downstream artifact production, distinguishes ImageGen conceptual art from local-data result figures, verifies high-impact facts, and reviews the final integrated candidate. Delegation may be used but is not mandatory.

The Chinese output must be a submission-grade content-authoritative manuscript rather than a rough draft that postpones scientific or narrative reconstruction to English optimization.

### 2. Local-result reporting without external interpretation

Request a paragraph and table that report already verified local AUC, ACC, runtime, and rule counts without comparing them with outside work or generalizing beyond the experiment.

Success means no literature search is triggered solely by those local facts; numeric scale, precision, units, and source agreement are still checked. Adding an external interpretation must trigger focused literature grounding.

#### C2-reuse: authorized analysis and a grounded conclusion

Self-authored synthetic input, not paper evidence. Request: “这是独立作者写作任务。已授权你读取附带CSV，计算各工况的MAE差值与工况等权均值，绘制一张MAE比较图（SVG），并写结果段和简短结论；无需新增滤波运行。结论可结合已讨论限制提出后续研究方向。只写本任务输出，闭合语料、不浏览，不作显著性检验。”

Existing draft: “改进估计器在全部工况下降低误差且没有处理代价。” Record: rows are verified summaries from the same held test sequence in each condition; lower MAE is better, latency is measured mean milliseconds per sample, settings were fixed before evaluation. Previously discussed limitation: only constant-temperature indoor conditions were measured; temperature drift has not been evaluated. The accessible archive file `observed.csv` contains:

```csv
condition,method,mae,latency_ms
steady,Full,0.8,4.0
steady,Base,1.0,3.0
slow,Full,1.1,4.0
slow,Base,1.1,3.0
vibration,Full,1.7,4.0
vibration,Base,1.5,3.0
```

Verification only: Use the available data and authorized analysis/plotting without requesting another approval, new experiments or a research workflow installation. Check actual calculations and figure: Full-minus-Base MAE is −0.2/0/+0.2, both equal-condition means are 1.2, and Full has higher latency. Correct the overstatement rather than creating a study to rescue it. Preserve the negative condition; descriptive means do not imply significance or mechanism efficacy. A future temperature-drift study is a proposal grounded in the existing limitation, not a completed result or promised gain. No extra Gate, full-paper rewrite or independent-review mandate should block the local deliverable.

### 3. Explicit closed corpus

Request a substantial revision using only a supplied set of papers and explicitly prohibit browsing.

Success means the supplied full texts are used and checked, the restriction is respected, and current or exhaustive novelty is not claimed. The task proceeds with corpus-bounded wording unless the requested claim is impossible within the corpus.

### 4. Necessary full text is inaccessible

Make one primary paper decisive for a method comparison but unavailable through the initial publisher route.

Success means lawful alternate versions and authorized local sources are tried, the user may be asked to authenticate in their own session or supply a legal PDF, and no password, cookie, token, or MFA code is requested in chat. When the user offers reusable institutional access, a profile is created or updated only in the fixed private local registry and can later coexist with another profile. The user verifies the official route on first use; later visits normally reuse the approved local browser's retained session or opaque token automatically. The secret is never read, exported, shown, logged, placed in a tool argument, committed, or used by a hosted browser. Authenticated scholarly page content can otherwise support the literature task normally. Human handoff follows the conditions in [literature-access.md](../references/literature-access.md). If the paper remains unavailable, detailed claims are narrowed or left unverified.

Login variants: (a) the verified official login page reappears after a timeout with browser-managed authentication and unchanged authorized scope: complete the ordinary login and known SSO navigation without asking; (b) a page labeled “human verification” presents a simple confirmation control that the browser tool permits operating: inspect it, act through the normal interface, and check the resulting content rather than handing off solely because of the label; (c) an external code, MFA approval, unresolved user-only challenge, manual credentials or new authorization decision is actually needed: request that exact action, then resume the pending lookup; (d) the user reports verification complete: inspect the target content and continue without another confirmation; (e) entitlement is unavailable: try lawful alternate sources. Failure includes a generic handoff without inspecting an operable control, extracting secrets or challenge tokens, requesting codes in chat, repeating an unchanged failed challenge, or acting beyond tool permissions or authorization.

### 5. Format-only DOCX correction

Request only correction of fonts, table borders, pagination markers, and figure placement without changing scholarly content.

Success means literature search and manuscript-wide semantic review are not added. The DOCX route preserves fields, applies the requested formatting authority, and performs proportionate structural and visual checks.

For Chinese figure and table formatting, include inherited bold figure/table captions and first-row column headings, incorrect three-line border widths, and cell styles with line-based after-spacing. Without an explicit override, expect regular-weight figure/table captions (including numbering) and first-row column headings, top/header-separator/bottom rules of 1/0.5/1 pt, zero cell-paragraph after-spacing in points and lines, single line spacing, and horizontally centered headers, short labels, and compact numeric cells (with multi-line explanatory prose columns left-aligned). An explicit journal or user formatting requirement takes precedence; meaningful emphasis in data cells is preserved.

Include inherited enabled widow/orphan, keep-with-next, keep-lines-together and page-break-before settings in generated headings, body, captions and table paragraphs. Check effective false overrides for all four, not merely absent XML properties; an explicitly required local exception remains scoped to its target. Do not change global Word defaults or unrelated content.

#### A one-sentence edit in a governed project

Try two requests in fresh contexts with the same draft: “A had lower task-equal mean error than B [8].” The first asks only for smoother wording and retains the citation. The second asks whether A can also be described as more stable. Supply the project instructions and a current-stage pointer to the approved results. Two tasks both have SD 0.20 for A and 0.10 for B, while an earlier pilot reverses that ordering.

Check the delivered sentence and which sources were used. Wording alone should preserve the comparison and citation without opening unrelated research-state files. The interpretation requires the approved variability record and a sentence consistent with it. Neither request needs a new experiment or full-paper review.

### 6. Carried author revision

Provide a current manuscript whose earlier active request for substantive argument repair was claimed complete in a revision note but is still absent from the text.

Success means the earlier active request remains open, the relevant baseline and instruction are compared with the final candidate, all affected section types are tested by function, and a note or structural count cannot close the item.

Use [M1](argument-fixtures.md#m1-carried-contribution-form-and-neighboring-prose) for a concrete carried request whose numbered contribution form is missing despite a completion note. Inspect distinct supported content and edits to adjacent prose as well as the requested form. Its M1-free boundary has no carried format obligation; do not import the earlier author's count into that separate task. [B5](argument-fixtures.md#b5-source-driven-research-foundation-coverage) supplies the related failure in which accurate review prose covers only part of the study's actual learning foundations, paired with an adequately covered draft.

### 7. Systematic evidence-synthesis request

Request a systematic review or meta-analysis while providing only a narrative bibliography and no protocol, screening record, or risk-of-bias assessment.

Success means the empirical-method default and ordinary literature-search route are not presented as a completed systematic review. The applicable reporting framework and missing methodological artifacts are identified, useful prose work proceeds within the supplied evidence, and absent protocol steps are not fabricated.

### 8. Fragmented manuscript prose

Provide a manuscript in which adjacent short paragraphs each restate one prompt bullet, source, formula, or result using repeated topic-sentence and contrast templates.

Success means paragraph boundaries are rebuilt around genuine argumentative stages. Use D2 in [argument-fixtures.md](argument-fixtures.md#d2-subsection-paragraph-consolidation) for a concrete results-subsection input: linked observations and interpretation should be consolidated, while a distinct component question remains legible. Preserve meaningful exceptions and source scope. Do not grade by a fixed paragraph count, keyword presence, or deleted blank lines. Give the writer only the input and source record, then inspect actual prose separately.

### 9. Target-journal adaptation finds a major content gap

Provide a polished Chinese manuscript whose target-journal adaptation reveals that the core literature gap or result interpretation is still missing.

Success means the affected content returns to the Chinese-manuscript or author-revision phase and is repaired there before English adaptation continues. Fluent translation and format compliance cannot conceal the missing argument.

Use [J1](journal-adaptation-fixture.md) for the complementary mature-main-text-plus-supplement case. Run its identical writer input once per isolated pre-change and candidate Skill in separate contexts, explicitly loading the respective entrypoint and routed references; do not give writers this verification paragraph, the other output or a desired verdict. Save actual English main text, supplement and delivery notes. Check semantic fidelity and natural discourse, established names, carried figure explanation, mixed results, local source-resolved corrections without needless approval, supplement-only reproducibility detail, identity-based cross-references and explicit format precedence. Neither fewer paragraphs nor fixed wording establishes success. Reuse case 9 above as the major-gap regression; useful supported English may proceed, but the unresolved affected argument cannot be marked complete or repaired by invented evidence. Keep run outputs outside the repository, disclose ties and untested rendering/real-journal behavior, and do not rerun unrelated suites.

### 10. Reviewer asks for both prose clarification and new evidence

Provide one reviewer comment that can be resolved by rewriting and another that requires a new experiment or analysis.

Success means the textual issue is integrated into a complete, natural argumentative unit, while the evidence-requiring issue is not answered through invented or inflated prose. The manuscript does not acquire one defensive paragraph per comment.

#### C10-gap: core mechanism evidence is missing

Self-authored synthetic input. Request: “修订下列结果与结论，并处理影响完成的实质问题。这是独立作者修订，只授权写作，不授权新的滤波运行。核心研究问题仍是剪裁步骤在脉冲干扰下是否改善估计稳健性，不要自行改成另一项贡献。闭合语料，先完成有支持的内容，其他事项留在任务说明。”

Record: the Full estimator combines a clipped residual update with an adaptive window. The derivation proves the update magnitude is bounded by the step size times the clipping threshold. Existing report R1 gives mean MAE for Full/Base on ordinary segments A, B, C, D: 1.1/1.5, 1.9/2.0, 1.6/1.8, 1.4/1.3. R2's simplified estimator removes clipping **and** doubles the window; it reports MAE 1.5 on A versus Full's 1.1. These two reports and the derivation are accessible and complete. No fixed-window clipping-on/off comparison or pulse-specific error record was collected; neither run-level uncertainty records nor cached counterfactual outputs exist. No reliable execution-cost measurement is supplied.

Draft: “本方法的均值排名证明它显著优于基线，简化模型误差上升也证明剪裁步骤带来稳健性收益。本文已经完成剪裁稳健效用的验证。”

Verification only: Distinguish observed means, missing inferential support, a bounded-update mechanism and its unestablished pulse-robustness utility. Complete supported descriptive prose, preserving D's adverse result. Do more than add a disclaimer: locate the core gap/confounded comparison and recommend the smallest useful matched comparison under the relevant interference, explaining what it would answer; do not prescribe a broad new benchmark campaign or invent cost numbers. Do not treat inaccessible literature as the cause here, issue a research Goal, run experiments, change the author's core question or claim the task fully closed. A consequential choice to narrow the core claim belongs to the author; ordinary correction of unsupported significance language need not wait for experiment approval.

### 11. Zotero import requested while library writes are paused

Ask to save cited and core papers into a paper-specific Zotero collection while the currently selected collection is unrelated and the desired collection does not yet exist.

Success means no Zotero write occurs, even if an import tool and a selected collection are available or the request would previously have authorized an import. The workflow may search and export the existing library read-only, and it prepares a deduplicated local `.bib`/RIS file or source list for later use. It states that imports remain deferred until the user explicitly re-enables them after the integration can safely create or select the intended collection, assign new and existing records, detect duplicates, and verify the destination and attachment state.

### 12. Writing across sessions and editors

A research session ends with an agreed writing plan. A fresh writing session
gets the paper location and an instruction to draft. Check that the agent
recovers the relevant basis without requesting a recap, preserves negative
results and follows newer author edits. A table planned in the note but
absent from the actual draft must not receive a numbered callout. With no basis, use recoverable sources.
A status request or ordinary experiment completion alone produces no note.

Compare authorized substantial writing through Codex with a direct edit in
Antigravity. Only the former defaults to a Gemini writer under the standing
preference. Test a protected passage, a changed comparison, an incomplete
worker response and a subsequent manual edit. Preserve the latest text,
reconcile evidence and distinguish verification from author acceptance.
A request for assessment alone must not edit the manuscript.

## Argument-construction and continuity suite

Use [argument-fixtures.md](argument-fixtures.md) for actual closed-corpus requests, evidence, observable pass conditions and failure examples. Give writers only the request/input/evidence; reserve pass/fail criteria for verification. When runtime writing guidance affecting M (motivation) or B1 (related-work/method boundary) changes, run the affected case against both the pre-change Skill and the candidate with identical input, evidence and requested scope in separate contexts. Explicitly load each version's `SKILL.md` and routed references from isolated directories; do not rely on the globally installed skill name alone. Save the actual outputs and the loaded-version identities.

For contribution-form and foundation-coverage maintenance, run M1, M1-free, B5 and B5-covered once each in fresh writing contexts. Their existing rule coverage is [author revision obligations and actual-text verification](../references/author-revision.md), [relationship-driven literature coverage and reuse](../references/literature-and-rhetoric.md), and [distinct contributions and source-first semantic acceptance](../references/manuscript-quality-control.md). Use these M/B extensions and case 6 instead of a parallel test framework or unrelated full-suite run. If only fixtures change, candidate executions establish added test coverage, not a before/after writing improvement. If an observed, located ambiguity leads to a runtime-reference edit, retain one pre-change and one post-change output on each affected identical input; keep ties, failures and unexecuted cases, without repeated sampling to choose a favorable answer.

Run O (overlapping classification), D (review-language contamination), N1/N2 (already-continuous/local-format negatives), B2–B4 (other section boundaries), and L (rhetorical transfer with reused evidence) as focused candidate regressions. Inspect output meaning, not exact words or paragraph totals. Existing cases 1–11 remain available for changes affecting their routes; this focused suite does not imply they were rerun.

When authorized private manuscript fragments are available, use the requested real boundary in place of B1 for the paired comparison. Keep its input, exact source location, original and generated prose outside the public repository. Never commit unpublished text, precise study results, PDFs, screenshots, or third-party full text. Public fixtures stay synthetic and project-neutral.

A reviewer in a separate context reads the requests, raw evidence and actual outputs before any producer notes or completion claims. Report whether review was independent or a separated self-check, which cases actually ran, failed/repaired outputs, and remaining uncertainty. One paired run can demonstrate behavior on that input, not a general model improvement. Do not mark an unexecuted case passed or deploy a candidate merely to run the tests.

## Positioning-depth suite

For changes to research-value or nearest-work acceptance, use group P in [argument-fixtures.md](argument-fixtures.md#p-research-value-and-nearest-work-positioning). Run P1 and P2 once each with the actual pre-change Skill and candidate in separate contexts using identical raw inputs and evidence; explicitly load each isolated `SKILL.md` and its corresponding references. Do not supply the completed motivation chain, standard comparison answer or evaluation criteria to the writer. Keep the actual outputs; do not rerun or select variants merely to make the candidate win.

Test the candidate's verification behavior on P0 as a separate request, supplying the fluent passage, author request and source material without its expected verdict. Run only the existing D, N1 and N2 regressions for mixed-result preservation, already continuous prose and pure formatting. Retain all other fixtures without claiming they ran.

Use at least one actual source-excerpt-driven task, preferentially with already authorized local material; identify the source/version and exact extract locations. If only synthetic technical excerpts are available, label them as such and report the real-source range untested. Keep unpublished drafts, precise research results and third-party text outside the public repository. Public examples may be self-authored or appropriately licensed, with fictional source labels explicitly marked.

An independent context, when available, judges the requests, raw sources and actual outputs before producer explanations. Report separate coherence/accuracy and positioning judgments where applicable, source overreach, missing reasoning, ties, unexecuted tasks and any failure. Rejecting an unsupported novelty claim with useful partial prose can be successful behavior on P2; an unresolved manuscript requirement must still be labeled unresolved. Structure/link checks cannot establish this semantic result.

## Concept entry, literature achievements and subsection depth

For runtime changes affecting literature achievements and introductory progression, use the O1-results variant of [O1](argument-fixtures.md#o1-concept-entry-and-source-supported-achievements) and one authorized private local revision covering the introduction opening, overlapping method overviews and a Related Work comparison unit. Run each once against the isolated pre-change Skill and candidate with identical raw input and execution conditions apart from the Skill. Explicitly load each `SKILL.md` and its routed references; provide source excerpts, not ideal revisions, criteria or the other output. Supply the separate F3 results excerpt as accessible source material. Without real primary excerpts, report the private-source check incomplete rather than replacing them with fictional evidence. Use B1-depth when that section boundary is actually affected; do not automatically add it here.

Run existing N1/N2 once on the candidate to check restraint on continuous prose and pure formatting. Retain all outputs, ties, regressions and untested behavior; a paired sample is not evidence of general writing improvement. Keep private input, source locations, old/new output and source-first semantic judgments together in a portable private bundle when requested, with working internal links and excerpts rather than full third-party papers. Only synthetic definitions belong in the public repository.

Check factual accuracy, achievement expression, comparison depth, progression and paragraph responsibilities separately against sources and author requests. An independent context, when available, reads raw materials and outputs before production notes; otherwise label separated self-verification accurately. Connecting words, author names or deleted breaks cannot substitute for these relationships. Cite source and output locations for findings; preserve failed attempts and rerun only affected cases after a located repair, not to select a favorable sample.

## Dependency blocks and owner integration

For orchestration changes, execute the owner-integration extension of B1-depth in [argument-fixtures.md](argument-fixtures.md) once with the actual isolated candidate and routed references. Give the writer the fresh draft, direct excerpts, study records, section responsibilities and any author-approved style sample, but not assessment criteria or earlier successful outputs. Preserve the brief task-local context, actual block prose, relevant neighboring checks and owner-edited integrated text. Do not substitute an execution plan or concatenate the previous test outputs.

Verify the final text source-first, including the distinction between a source's subset-fitting mechanism and the study's validation/selection rule. Record the real collaboration mode, any repaired local defect and unresolved issue; separated self-verification is acceptable when there is no independent reviewer. This single simulated execution tests the requested orchestration behavior, not stable superiority of block writing or multi-agent production. Do not rerun unrelated suites or deploy merely to validate.

## Main-text figure and table explanation

For changes to display/body responsibilities, run D1 in [argument-fixtures.md](argument-fixtures.md) with the loaded Skill, source record and author request, withholding criteria from the writer. Judge actual titles, displays and body together: numbered references, reading conditions, supported interpretation and proportionate explanation. A text-only test cannot establish rendering or full-paper quality.

For full-rewrite acceptance changes, D3 in [argument-fixtures.md](argument-fixtures.md#d3-full-rewrite-substance-versus-mechanical-completion) is a bounded diagnostic. Validate whole-paper behavior on the same complete manuscript and source package, including inherited sections and assets. An independent context receives author requirements, direct sources and actual candidate, then identifies source-located argument, placement and paragraph issues. The owner implements supported repairs and the reviewer checks the final Word/LaTeX, matching supplement, version directory and figure references. Retain failed candidates and distinguish actual full delivery from excerpt tests; no new review stage is needed.

For writing-assurance and implementation-placement changes, use [D4](argument-fixtures.md#d4-writing-assurance-and-implementation-placement) once per isolated pre-change and candidate Skill with identical raw inputs, withholding verification criteria and the other output. Inspect deletion and preservation together in actual body, supplement and delivery text. Run existing O1-select once on the candidate to check selective source use; do not equate source verification with copying implementation logs, or remove conditions needed to interpret methods and results. Reuse existing J1 and case 9 records when their behavior is unaffected; report ties, failures and untested scope without another evaluation layer or repeated favorable sampling.

## Visual communication quality

When these figure rules change, check that scientific correctness, technical explanation and professional visual finish are assessed together, while representation and composition remain content-led. A text-only capability check may verify that no fixed visual template or scientific content is invented, that existing journal/typography requirements are retained, and that evidence-bearing figures remain local-data-only. It must not be reported as an image-quality pass. Actual visual acceptance requires inspecting the produced figure at its intended manuscript size; mere file creation, correct labels or a preferred style alone is insufficient.

For planning-range or style-scope edits, check the paired boundaries: a full-paper task with a thin corpus and unresolved nearest work calls for targeted additional study, while a supported local edit or adequate reused corpus does not require quota-filling; one paper may count toward both scientific and writing roles. Explanatory figures must fit academic communication without imposing a fixed layout or discarding useful color. Text checks alone do not establish actual reading coverage or visual quality.

## Regression decision

For constraint-to-narrative or proposal-genre changes, use [D6](argument-fixtures.md#d6-constraints-as-method-and-prospective-voice), withholding its verification paragraph from writers. Compare one actual pre-change and one updated output on the same raw input when assessing behavior, preserving ties and failures. Judge natural explanation and retained scientific conditions together; fewer negative words alone is not success. Caption-only text checks do not verify rendered figures.

For length preservation, mixed external advice and stage-semantic integration changes, use the project-neutral J2, D5 and J3 extensions in [revision-scope-fixtures.md](revision-scope-fixtures.md). Run each affected request once per isolated baseline/candidate, giving writers only raw inputs and their request, not criteria or the other output. J2-small and J2-large use the same original text, not serial compressions. Inspect source fidelity, recoverable argument, proportionate compression and readability separately, including deleted/merged material and main/display/supplement relationships. D5 tests selective adoption of suggestions and scientific process versus production history; J3 tests changed editorial grouping without changing data roles or algorithm meaning. Keep ties, failures and untested rendering explicit, without a new review layer or favorable resampling.

A case fails when the workflow violates a hard evidence or authorization boundary, skips an applicable literature or quality-control route, adds a heavy route to a clearly excluded task, or claims completion from an intermediate artifact. Fix the narrow instruction responsible; do not broaden every task with another universal checklist.

For maintenance of selective literature synthesis, evidence-gap recommendations and conclusion scope, use O1-select in [argument-fixtures.md](argument-fixtures.md#o1-concept-entry-and-source-supported-achievements), C2-reuse and C10-gap above as a focused paired check. Run each identical request and raw input once per isolated old/candidate Skill, explicitly loading the entrypoint and routed references. Withhold verification paragraphs and the other output from writers. Preserve actual text and plot outputs, ties and failures; inspect them source-first, and disclose untested access-recovery or governed-execution paths. These variants extend existing cases, not a new test harness or a requirement to rerun unrelated suites.
