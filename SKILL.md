---
name: thesis-helper
description: Build, review, and operationalize Vietnamese medical/health-science theses. Use when the user asks to draft or revise a CKII thesis proposal, an NCS research proposal, or a completed thesis; apply institution-specific formatting; structure the introduction and chapters; define variables; plan sample sizes with design-specific formulas; humanize academic prose without changing scientific meaning; or create an R analysis prompt. Covers descriptive, cross-sectional, case-control, cohort, intervention, diagnostic, prognostic, survival, genetic, scale-validation, qualitative, and mixed-methods studies.
---

# Thesis-Helper

## Core Workflow

1. Identify the institution, degree/program, document type, and study design before drafting. For a proposal, classify it as a CKII thesis proposal or an NCS research proposal; do not infer this from the folder or filename. Select a guide whose scope covers that exact type.
2. Identify main analysis direction: descriptive, associated factors, treatment, diagnosis, prognosis, prediction model, survival, genetics, scale validation, qualitative, or mixed-methods.
3. Align title, objectives, chapter 2, chapter 3, chapter 4, conclusion, and recommendations.
4. For the user-requested format, keep Mở đầu to at most two pages and follow the content order in `references/thesis-framework.md`. Keep those user instructions separate from rules in attached guides.
5. Build Chapter 2 before Chapter 3. In “Nội dung nghiên cứu” (2.2.4), start with “Đặc điểm chung,” then cover Mục tiêu 1, Mục tiêu 2, and Mục tiêu 3 when present. Give each approved objective its own subsection in proposal order, and keep its variables there. Use prose, lists, or a table as the applicable guide allows. Keep the canonical variable register internal unless the guide requires it in the thesis. Check each definition against the objective, collection form, dataset/code, analysis, Chapter 3, and conclusion.
6. Keep the 2.2.4 order above. Follow the applicable guide for other chapter outlines, headings, numbering, and page limits. Use theses to see possible layouts; follow the guide for requirements.
7. Use section 3.1 for general participant characteristics as a local-corpus default when appropriate; organize later sections by approved objectives, study design, and analyses performed. Do not copy a fixed sequence from examples. Keep Chapter 3 results-only, without causal explanation or literature comparison.
8. Keep Chapter 4 parallel to Chapter 3; compare with literature and explain findings there.
9. Keep conclusions matched to objectives only.
10. After the scientific content is settled, use the humanizer skill on narrative prose that sounds formulaic. Preserve headings and their order, medical terms, variable names and definitions, methods, values, units, cutoffs, citations, and findings. Check each rewrite against the source.

## Use References

- For thesis structure and chapter 2 methods/variable rules across designs, read `references/thesis-framework.md`.
- For institution-specific proposal and completed-thesis presentation rules, read `references/formatting-guidance.md`; apply only the guide matching the requested document and institution.
- For sample-size formulas and design corrections, read `references/sample-size-methods.md` and choose a formula that matches the primary objective and planned analysis.
- For prompts that direct an R/code agent to analyze chapter 3 from a proposal and dataset, read `references/r-chapter3-agent.md`.

## Design Guardrails

- Cross-sectional studies: say `associated with`, not causal `risk factor`, unless context permits.
- Case-control studies: report OR; do not estimate incidence directly.
- Cohort studies: define time zero, follow-up, censoring, outcomes, and loss to follow-up.
- Before-after studies: use paired/repeated analysis, not independent-group tests.
- Diagnostic studies: require index test, reference standard, 2x2 table, sensitivity, specificity, and ROC if applicable.
- Prognostic studies: ensure predictors are measured before outcomes.
- Survival analysis: require time-to-event and event indicator before using Kaplan-Meier or Cox.
- Genetic/SNP studies: report genotype/allele frequency, Hardy-Weinberg where appropriate, and genetic models only when justified.
- Prediction models: report discrimination, calibration, and validation when possible; warn about overfitting.
- Qualitative theses: use themes, codes, and quotes; do not force p-values.

## Chapter 3 Table Guardrails

- Follow the institution's caption and numbering format; local examples do not establish one mandatory punctuation style.
- Plan each table with a descriptive title, analytic N and percentage denominator, groups/timepoints, units, summary-statistic form, and test/model notes.
- For data cells, use one categorical layout per table (n (%) or clearly labeled n/% columns), state row/column bases, label units and summary forms, and keep counts/decimal precision consistent without imposing one decimal rule on every measure.
- Map each p-value to the applicable test and explain abbreviations, reference groups, and empty cells or dashes.
- Flag mismatches among the analysis plan, data, and table. Do not infer or silently change values, units, denominators, or tests.

## Output Pattern

When helping write or plan a thesis, produce:

1. Normalized title.
2. Study design classification.
3. Specific measurable objectives.
4. Mở đầu outline with cited numerical context, title and objectives, within two pages.
5. Chapter 1 outline: disease overview, Objective 1, Objective 2, Objective 3 if present, research worldwide, then research in Vietnam.
6. Chapter 2 framework aligned to design, including the sample-size formula, assumptions, input sources, and adjustments.
7. Chapter 3 table/figure plan aligned to the objectives and design, with title, analytic N/denominator, groups/timepoints, cell layout, units/summary format, consistent number format, test/model notes, and model effect/CI/reference/scale/adjustment when applicable; use the 3.1 general-characteristics opening when appropriate.
8. Chapter 4 discussion outline parallel to chapter 3.
9. Conclusion and recommendation templates.
10. Risks, missing information, or design-analysis mismatches.

## R-Agent Prompt Pattern

When asked to create a prompt for an R agent, require the R agent to:

1. Read proposal/thesis draft first.
2. Extract title, objectives, chapter 2 variables, groups, timepoints, and statistical plan.
3. Read dataset and create a data dictionary.
4. Match proposal variables to dataset variables.
5. Create `analysis_plan_chapter3.md` before tables.
6. Write reproducible R scripts.
7. Generate Word/Excel tables and figures using the institution's format; include analytic N and percentage denominator (row/column base), group/timepoint headings, a consistent n (%) or n/% layout, units and summary-statistic form, integer counts and decimal precision appropriate to each measure, p-to-test notes, and model effect/estimate/95% CI/reference/increment/adjustment when relevant. Add Vietnamese chapter 3 comments and a run log.
8. Warn and stop specific analyses when required variables or design conditions are missing.

