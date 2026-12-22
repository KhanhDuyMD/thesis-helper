---
name: thesis-helper
description: Build, review, and operationalize Vietnamese medical/health-science theses. Use when the user asks to draft or revise a CKII thesis proposal, an NCS research proposal, or a completed thesis; apply institution-specific formatting; structure the introduction and chapters; define variables; plan sample sizes with design-specific formulas; humanize academic prose without changing scientific meaning; or create an R analysis prompt. Covers descriptive, cross-sectional, case-control, cohort, intervention, diagnostic, prognostic, survival, genetic, scale-validation, qualitative, and mixed-methods studies.
---

# Thesis-Helper

## Core Workflow

0. Check first whether the request is for a **luận văn** (master's, CKII, BSNT thesis) or a **luận án** (doctoral dissertation, NCS). Decide from the degree/program or the user's own words, not from a folder or filename; if it is unclear, ask before drafting. For a luận văn, follow the workflow below unchanged. For a luận án, also apply “Luận án requirements”.
1. Identify the institution, degree/program, document type, and study design before drafting. For a proposal, classify it as a CKII thesis proposal or an NCS research proposal; do not infer this from the folder or filename. Select a guide whose scope covers that exact type.
2. Identify main analysis direction: descriptive, associated factors, treatment, diagnosis, prognosis, prediction model, survival, genetics, scale validation, qualitative, or mixed-methods.
3. Align title, objectives, chapter 2, chapter 3, chapter 4, conclusion, and recommendations.
4. For the user-requested format, keep Mở đầu to at most two pages for a luận văn (2–3 pages for a luận án) and follow the content order in `references/thesis-framework.md`. Keep those user instructions separate from rules in attached guides.
5. Build Chapter 2 before Chapter 3. In “Nội dung nghiên cứu” (2.2.4), start with “Đặc điểm chung,” then cover Mục tiêu 1, Mục tiêu 2, and Mục tiêu 3 when present. Give each approved objective its own subsection in proposal order, and keep its variables there. Use prose, lists, or a table as the applicable guide allows. Keep the canonical variable register internal unless the guide requires it in the thesis. Check each definition against the objective, collection form, dataset/code, analysis, Chapter 3, and conclusion.
6. Keep the 2.2.4 order above. Follow the applicable guide for other chapter outlines, headings, numbering, and page limits. Use theses to see possible layouts; follow the guide for requirements.
7. Use section 3.1 for general participant characteristics as a local-corpus default when appropriate; organize later sections by approved objectives, study design, and analyses performed. Do not copy a fixed sequence from examples. Keep Chapter 3 results-only, without causal explanation or literature comparison.
8. Keep Chapter 4 parallel to Chapter 3; compare with literature and explain findings there.
9. Keep conclusions matched to objectives only.
10. After the scientific content is settled, edit Vietnamese prose with `references/write-natural-vietnamese/guide.md`; use the humanizer skill only for English prose that sounds formulaic. Preserve headings and their order, medical terms, variable names and definitions, methods, values, units, cutoffs, citations, and findings. Check each rewrite against the source.

## Luận án requirements

User-specified; apply only to a luận án, including its NCS research proposal. They replace the luận văn page limits.

- Mở đầu: 2–3 pages.
- Chapter 1: 20–24 pages.
- Chapter 2: 14–16 pages.
- “Nội dung nghiên cứu” (2.2.4): support definitions, classifications, cutoffs, and assessment criteria with a specific source beside each one: a published document, professional guideline, regulation, or legal document. For regulations and legal documents, give the type, number, issuing body, and date, and check that the version is still in force. Never invent a source; mark a missing one as needing confirmation.
- Reach the page ranges with substantive, sourced content, not padding or repetition.

## Writing style (luận văn and luận án)

Read `references/write-natural-vietnamese/guide.md` before writing or editing Vietnamese prose. Where it conflicts with this file or the institution's guide, those take precedence (for example, the Chapter 1 rule on cautionary sentences).

- Link sentences and paragraphs with Vietnamese connectives and transition phrases, often at the start of a sentence or paragraph (for example “Bên cạnh đó”, “Tuy nhiên”, “Do đó”, “Ngoài ra”, “Cụ thể”, “Mặt khác”). Match each connective to the real logical relation and vary them.
- Avoid very short paragraphs; merge related points into one developed paragraph. Variable definitions in 2.2.4 keep their one-variable-per-paragraph layout.
- Chapter 1: do not write hedging or cautionary sentences (for example “cần thận trọng khi diễn giải”, “cần thêm nghiên cứu để khẳng định”). State each finding directly, limited to what its source shows.
- Chapters 1 and 2: do not refer to the study being carried out (for example “nghiên cứu của chúng tôi”, “trong nghiên cứu này”, “đề tài này”). In Chapter 2, state the methods directly.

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
4. Mở đầu outline with cited numerical context, title and objectives, within two pages (luận văn) or 2–3 pages (luận án).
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

## Revision workflow for an existing Vietnamese medical thesis

- Treat the newest user-supplied version as the source of truth. Inspect all Word comments, anchors, and tracked changes before editing. Apply each requested change to its actual scope and check dependent sections. Do not silently accept unrelated tracked changes. Remove comments and their OOXML parts only after addressing them or documenting blockers; verify zero remaining comments. Save a new version, preserve unaffected content, render the document, update page references and inspect changed layouts.
- Respect the approved objectives, population, site, timeline, sample size, and institution-specific guide. Distinguish mandatory formatting rules from local preferences. Never invent research findings, source metadata, ethical approvals, or study parameters.
- Mở đầu and Chapter 1: develop connected, substantive paragraphs from disease burden and biological mechanisms to clinical manifestations, diagnostics, outcomes, and the research gap. Include domestic epidemiology where supported; distinguish hospital case series from population rates. Use meaningful transitions rather than repetitive linking phrases. Avoid overstating certainty or inserting generic caveats after every finding. Prefer natural Vietnamese clinical terminology, avoid starting sentences with abbreviations, and introduce full terms before abbreviations. If studying several biomarkers or variants, justify selection by evidence and complementary biological pathways, without claiming interaction or causality unless directly demonstrated.
- Place each citation immediately after the claim it supports, before the sentence-ending period if the required style permits. Prefer primary research for numerical findings and verify numerator, denominator, population, endpoint, timepoint, units, and effect measure against the original source. For the Vietnamese numbered-citation style used by the local template, use at most four sources per cluster in the review and one or two direct sources per variable definition. Do not force these limits when another institution explicitly requires a different style. Never fabricate references or DOI. Use original published figures with accurate source, figure number and permission/license as applicable; if unavailable, insert a clearly marked placeholder with the original source link rather than generating a substitute. Distinguish illustrations of general pathways from direct evidence about a specific variant.
- Chapter 2: describe the general study population concisely, then distinguish eligibility criteria by objective and group. Put age near the end of each inclusion list when requested. Exclude conditions that materially interfere with measurement or participation, not stable comorbidities being studied. Distinguish pre-enrollment exclusion, withdrawal, missing outcomes, and post-treatment adverse events. Do not remove valid earlier observations or intervention-related adverse events simply because follow-up is incomplete.
- State each study design in one short sentence. In the research-content section, list common variables first, then group-specific variables and objective-specific outcomes. Use one variable per paragraph, without dot bullets when the local template requests that format. Define each variable once (measurement, unit, categories, cutoff, timing, source). At later timepoints or objectives, repeat only the variable name, not its definition or a repetitive section cross-reference. Keep laboratory quality-control criteria in the measurement/QC procedure, not as clinical outcome variables unless explicitly studied. Synchronize variables with case-report forms, tables, follow-up schedules, and analysis.
- Use Chapter 3 table shells for proposals, not simulated findings. Verify numbering, units, denominator, group/timepoint, caption, and corresponding planned analysis. Preserve original tables, images, fields and references unless edits require changes.
- Final audit: check cross-references, headings, citations, sample calculations, figure/table lists, page numbering, comments, and consistency with approved objectives. State any unverified sources, unresolved methodological issues, page-limit overruns, or decisions not explicitly approved.

## Sample-size presentation in the proposal

Use a consistent Vietnamese sequence for each objective or shared design:
1. Name the design-appropriate formula and cite the statistical source.
2. Show the equation in LaTeX for text outputs or editable Word Equation (OMML) for DOCX, not an image or table.
3. Begin with “Trong đó:” and give every symbol its own line. Define n and whether it is per group or total. Explicitly define the arithmetic mean of two proportions if used. Explain the chosen type I error alpha, type II error beta (for power-based designs), confidence level or power, and the corresponding standard-normal quantiles. For example, alpha = 0.05 gives the two-sided quantile at 0.975 of 1.96; beta = 0.20 gives the quantile at 0.80 of 0.842. For precision-based estimation, explain the chosen absolute margin and confidence level; beta is not required.
4. Cite an actual, relevant prior study and report directly observed inputs, including numerator/denominator if available. Use decimal proportions (0 to 1, with Vietnamese decimal commas in the rendered prose), not percentages in the substitution. Calculate from unrounded values and distinguish observed data from investigator-selected design parameters.
5. Substitute the sourced values, give the computed sample size, round up, then state the final enrollment for each group. Use a consistent format across objectives. Only apply a loss-to-follow-up adjustment if its rationale is explicit and supported; do not invent an attrition rate or convert allele frequency to carrier frequency using an unapproved equilibrium assumption. Never tune inputs merely to obtain a predetermined sample size.
6. For a shared case-control sample with equal allocation and an approved two-independent-proportions comparison, the usual normal approximation is n = [Z_(1-alpha/2)*sqrt(2*pbar*(1-pbar)) + Z_(1-beta)*sqrt(p1*(1-p1)+p0*(1-p0))]^2/(p1-p0)^2, where p1 and p0 are participant-level exposure proportions and pbar=(p1+p0)/2. Use observed carrier/genotype counts for genetic comparisons. Do not count two correlated alleles as two independent participants. For a descriptive treatment-success proportion, n=Z_(1-alpha/2)^2*p*(1-p)/d^2 estimates overall precision, not subgroup-comparison or paired-change power.
7. If the user explicitly requests one calculation for shared objectives, identify the justified reference comparison and acknowledge that its sample size does not automatically establish adequate power for different hypotheses or within-case subtype analyses. If multiple requirements are necessary, use the largest justified requirement; a feasibility-constrained enrollment below it must be labeled as such. Do not insert FDR or Bonferroni into the sample-size calculation unless the multiplicity strategy is prespecified and requested. Keep the analysis-stage multiplicity plan separate. Do not erase mathematical assumptions inherent in the selected method.

## Privacy when publishing reusable skills

Generalize principles, not identifiable case materials. Do not commit uploaded manuscripts, reviewer identities, patient data, author names, institution-specific recruitment details, private correspondence, or unpublished study material to a repository. Use synthetic examples and public references only. If a named auxiliary agent is unavailable, state that limitation rather than claiming delegation.
