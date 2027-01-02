# Project Rules

This repository is a LaTeX paper project for the FSE 2027 Industry Papers track (long paper: 10 pages of text and figures plus 2 pages of references). It was originally prepared for SEIP 2027, which was not submitted.

## Shared Context

- Treat `AGENTS.md` as the single source of truth for shared working context, used by both Codex and Claude. `CLAUDE.md` imports it via `@AGENTS.md`, so edit `AGENTS.md` only.
- Keep instructions in repository-relative paths only. Do not add local absolute paths or machine-specific settings.
- When a durable project rule changes, update this file. Commit only when the user explicitly requests a commit; manuscript edits and shared-context updates do not authorize automatic commits.
- User-facing discussion can be in Korean, but manuscript text should be written in polished academic English unless explicitly requested otherwise.

## Repository Layout

- Main entry point: `paper.tex` (ACM `acmart` class, `sigconf` two-column format, `ACM-Reference-Format` bibliography style)
- ACM template files: `acmart.cls`, `ACM-Reference-Format.bst`
- Macros and reusable commands: `macros.tex`
- Bibliography: `refs.bib`
- Section files: `_*.tex`, `2_*.tex`, `3_*.tex`, `4_*.tex`, `discussion.tex`, and appendix files.
- Figures: `figures/`
- Tables: `tables/`
- Measurement data, analysis scripts, and reference papers (`data/`, `scripts/`, `references/`): archived in Git history; see Archived Data, Scripts, and References.

## Build and Verification

- Use the existing `Makefile` first when checking the paper build.
- If the build fails because of local LaTeX tooling, report the exact missing tool or package instead of rewriting unrelated files.
- Do not commit or intentionally edit generated LaTeX artifacts such as `.aux`, `.log`, `.fls`, `.fdb_latexmk`, `.synctex.gz`, or rebuilt PDFs unless the user explicitly requests it.
- The build must not depend on `data/`, `scripts/`, or `references/`. Embed plotted values in the figure's own `.tex` file, as `figures/fig_casestudy_12mp.tex` does, instead of reading external data files.

## Archived Data, Scripts, and References

- At the advisor's request, `data/`, `scripts/`, and `references/` were removed from the repository in commit `ae5ba4f`. Their last versions remain in Git history at its parent commit, `ae5ba4f~1` (`8c1a628`).
- When a task needs the raw measurement workbooks, the analysis scripts, or the advisor's reference papers, restore them into the working tree with `git restore --source=ae5ba4f~1 -- data scripts references`. To restore a single folder, name only that folder.
- The three folders are listed in `.gitignore`, so restored files stay local. Do not force-add them back unless the author explicitly requests it.
- Before rerunning an archived script, check its input paths. Some scripts read workbooks from the sibling `ML` repository (`../ML/data/0729_RQ2`, `../ML/data/0803_FULL`), and some still name folders removed by an earlier commit (`data/ablation_sampling`, `data/ablation_original`) or a machine-specific path.
- `scripts/export_casestudy.py` writes the case-study traces to `data/case_study/`, but the build does not read them. `figures/fig_casestudy_12mp.tex` embeds the same values, so update its tables after regenerating the traces.

## Collaboration Rules

- Use the advisor's three papers in `references/` (restored from Git history as described above) as the primary writing-style guide. When revising a section, consult the corresponding passages for how they introduce the subject, motivate choices, and present evidence.
- Use the advisor-authored Section 2 in the current manuscript (`_2_background.tex`) as the in-paper reference for terminology and for how experimental choices follow from the camera workflow.
- Before broad rewrites, inspect the relevant section files and preserve the author's intended argument.
- Before providing manuscript feedback or proposed revisions, self-review the surrounding text and section boundaries for causal continuity, repetition, terminology, and alignment with the author's intended argument. Present only the reviewed recommendation.
- Prefer small, reviewable edits over sweeping rewrites.
- Start macros for recurring prose terms with an uppercase letter (e.g., `\ParallelCapture` and `\BaseDuration`) and their mathematical counterparts with a lowercase letter (e.g., `\baseDuration`).
- End only prose term definitions with `\xspace` and use them without empty braces in running text. Keep a delimiter before a suffix, as in `\DraftSequence{}s`. Write `\ourtool`, `\Pacing`, and `\Admit` directly in prose and captions without math delimiters.
- For writing tasks, summarize what changed and name the edited files.
- Explain manuscript edits in Korean, including the before/after meaning and the reason for the change.
- Prefer topic sentences that state a paragraph's purpose or main point before introducing symbols and procedural details.
- Prioritize accuracy, causal continuity, and readability over brevity. The author suspended unsolicited page-fitting and line-saving work on 2026-10-24; retain the FSE page limit as the submission target, but resume trimming only when requested.
- Preserve the compact, number-free conclusion paragraph without adding future-work sentences. Number displayed equations only when referenced by number, and avoid introducing semicolons.
- For research-content tasks, distinguish clearly between facts found in the manuscript, in references, and in inference.
- Verify claims about cited papers' assumptions or limitations against their original sources.

## Manuscript Continuity from SEIP

- The FSE project continues the same manuscript and prior decisions. Treat SEIP submission and IEEEtran formatting notes as historical context.
- Preserve the advisor-approved Section 2 flow: Capture Reliability (`2_1_release_process.tex`), Camera Usability with draft sequence and parallel capture (`2_2_camera_usability.tex`), Capture Timeout Risk with the motivating table (`2_3_capture_timeout_risk.tex`), and Goal (`2_4_research_goal.tex`).
- `2_1_release_process.tex` is advisor-authored. Preserve its wording and validation-to-timeout argument whenever possible, and revise surrounding transitions before condensing it.
- In the draft-quality motivation, explain the product workflow and its effect on users before the multi-frame deployment barrier. The background-deferral example should convey prolonged exposure to the draft image while post-processing is pending. Describe added multi-frame capability through its image-quality purpose rather than internal selection or rollout decisions.
- The post-processing evolution and Filter/Watermark adoption history are author-provided industrial context. Do not recast them as measured annual trends or quantitative image-quality results.
- Causal reminders can serve different roles across sections. In particular, Section 2.1 defines timeout-clock start, while Section 2.3 uses that fact to explain why queue waiting consumes budget; do not remove the causal explanation solely as repetition.
- Keep the advisor-requested Control objective discussion in `3_1_overview.tex`. Its priority order is deadline safety, capture responsiveness, then optional-stage retention.
- Use the current manuscript for notation and implementation status. Older session suggestions, old page counts, and obsolete algorithm line numbers are historical evidence, not instructions to restore a previous draft.

## Evaluation Context

- Base Section 4's numerical prose on the printed tables in `tables/`. Investigate data-provenance discrepancies when an audit is requested, rather than changing table values from historical notes alone.
- Describe the experimental load axis as `CPU load condition`, with `normal` and `CPU stress` as its levels. Use `under normal conditions` in prose for the normal level. Historical data filenames containing `memory` remain provenance identifiers rather than manuscript condition labels.
- Count watchdog-fallback captures as not executing the affected optional stage. Do not claim that Full always retains more optional work than Pacing only.
- Lead RQ1 with the full 30-capture results in Table 3, in the order of deadline safety, stage execution, and pacing cost. Summarize the first five captures as supporting evidence after those results.
- RQ3 audits the controller's admission decisions by capture condition and stage group. Keep duration-statistic comparisons and the withdrawn point-estimate-only ablation out of this evaluation.

## Local Session Archive

- The local SEIP context export is under `.codex-seip-context/2026-10-29/`. Start with `INDEX.md` and `HANDOFF.md`, then consult the relevant conversation or memory files for provenance. An earlier `.codex-seip-context/2026-10-28/` export, when present, remains historical. `AGENTS.md` is the source of active shared rules.
- Preserve any newer Claude FSE memory snapshot rather than replacing it with historical SEIP memory. Archived notes about local tooling, old section filenames, trimming, and withdrawn experiments do not override the current rules or manuscript.
- The archive is ignored by Git and may contain private conversation history. Keep it local unless the author explicitly requests sharing or committing it.

## Camera Workflow Context

- The configured draft-stage sequence remains unchanged during continuous capture. Mode, filter, and watermark settings that alter it can change only after all draft sequences in the draft queue have completed.
- Runtime admission may skip configured optional stages. Distinguish the configured stage sequence from the stages actually executed.
- The draft pipeline supports multiple kinds of multi-frame composition. Portrait is the initial application, not an architectural restriction. Implementation or integration alone does not establish commercial release status.
- `MFC` denotes multi-frame composition in post-processing. The lightweight version that this work enables in the draft sequence is `L-MFC` (stage symbol \(M\)). Define it at its first use in the introduction and again in Section 2.2, where its relation to MFC is explained, and spell it out in the abstract. Write `\LMFC` in running text so that the hyphen cannot break across lines.
- The timeout clock starts at request acceptance, so waiting in the draft queue consumes timeout budget. One draft worker executes sequences in capture order; accepted captures cannot be rejected, and running native stages cannot be preempted.
- Pacing delays delivery of `captureAvailable` and the next capture opportunity; current draft processing proceeds independently of that callback delay. Admission-disabled optional groups remain disabled until the draft queue drains.
- Explain Pacing from the next capture's timeout budget. The projected workload \(B+2R\) covers the work ahead of capture \(i+1\) and its own draft sequence. The remaining time of the most recently enqueued capture is a queue-pressure threshold. Capture \(i+1\) receives its own deadline upon acceptance. Avoid presenting the second reserve as a way to increase delay.
