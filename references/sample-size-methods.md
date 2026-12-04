# Sample-size methods

## Source and selection

Prioritize formulas from the user-provided PDF “Phương pháp chọn mẫu và tính toán cỡ mẫu” (HSS 1.0 material, printed pages 22–67) when its design and assumptions match the study. This is a technical reference, not an institutional regulation. Choose the formula from the primary objective and planned analysis; do not use a formula simply because its inputs are available.

Use prior studies or pilot data to source expected proportions, standard deviations, event rates, and effect sizes. Define the meaningful difference or precision before calculating. For several objectives that use one shared sample, calculate each valid requirement and use the largest required sample rather than adding them.

## Notation

- `Z_(1-alpha/2)` is the normal quantile for a two-sided test or confidence interval; `Z_(1-beta)` is the quantile for target power.
- `sigma` is a standard deviation; `sigma_d` is the standard deviation of paired differences.
- `p`, `p1`, and `p2` are expected proportions; `pbar = (p1+p2)/2`.
- `d` is an absolute precision or difference; `epsilon` is a relative precision; `n0` is the unadjusted sample size.
- State whether `n` is per group, number of pairs, number of clusters, or total enrollment. Round required counts up.

For a two-sided alpha of 0.05, `Z_(1-alpha/2) = 1.96`. For a justified one-sided alpha of 0.05, `Z_(1-alpha) = 1.645`. For 80% power, `Z_(1-beta) = 0.842`.

## Estimating a mean or proportion

Use precision formulas for descriptive objectives that estimate a mean, proportion, or difference with a prespecified margin:

- One mean, absolute precision: `n0 = Z^2 * sigma^2 / d^2`.
- One mean, relative precision: `n0 = Z^2 * sigma^2 / (epsilon * mu)^2`, where `mu` is the expected mean.
- One proportion, absolute precision: `n0 = Z^2 * p * (1-p) / d^2`.
- One proportion, relative precision: `n0 = Z^2 * (1-p) / (epsilon^2 * p)`.
- Difference between two independent means with equal group sizes: `n_per_group = Z^2 * (sigma1^2 + sigma2^2) / d^2`. If both groups share standard deviation `sigma`, this is `2 * Z^2 * sigma^2 / d^2`.
- Paired mean difference: `n_pairs = Z^2 * sigma_d^2 / d^2`.
- Difference between two independent proportions with equal group sizes: `n_per_group = Z^2 * [p1*(1-p1) + p2*(1-p2)] / d^2`.

## Hypothesis tests

Use a hypothesis-testing formula when the objective tests a prespecified effect and power is part of the design:

- One mean: `n = [(Z_(1-alpha/2) + Z_(1-beta)) / ES]^2`, where `ES = abs(mu_a-mu_0) / sigma`.
- One proportion: `n = [Z_(1-alpha/2)*sqrt(p0*(1-p0)) + Z_(1-beta)*sqrt(pa*(1-pa))]^2 / (pa-p0)^2`.
- Two independent means with equal allocation: `n_per_group = 2 * [(Z_(1-alpha/2) + Z_(1-beta)) / ES]^2`, where `ES = abs(mu1-mu2) / sigma`.
- Paired means: `n_pairs = [(Z_(1-alpha/2) + Z_(1-beta)) / ES_d]^2`, where `ES_d = abs(delta) / sigma_d`.
- Two independent proportions: `ES = abs(p1-p2) / sqrt(pbar*(1-pbar))`; then `n_per_group = 2 * [(Z_(1-alpha/2) + Z_(1-beta)) / ES]^2`. This is the standardized approximation used in the attached reference.

For a case-control study with equal group sizes, let `p1` be exposure prevalence among cases and `p2` among controls. The attached reference gives:

`n_per_group = [Z_(1-alpha/2)*sqrt(2*p2*(1-p2)) + Z_(1-beta)*sqrt(p1*(1-p1)+p2*(1-p2))]^2 / (p1-p2)^2`.

For a cohort study with equal group sizes, let `p1` and `p2` be outcome risks in the exposed and unexposed groups. With `pbar = (p1+p2)/2`, the reference gives:

`n_per_group = [Z_(1-alpha/2)*sqrt(2*pbar*(1-pbar)) + Z_(1-beta)*sqrt(p1*(1-p1)+p2*(1-p2))]^2 / (p1-p2)^2`.

## Diagnostic accuracy

Let `Se` be expected sensitivity, `Sp` expected specificity, `P` disease prevalence, and `d` the desired absolute precision:

- Total sample for sensitivity: `n_total = Z_(1-alpha/2)^2 * Se*(1-Se) / (d^2 * P)`.
- Total sample for specificity: `n_total = Z_(1-alpha/2)^2 * Sp*(1-Sp) / (d^2 * (1-P))`.

Calculate both and use the larger total when both sensitivity and specificity are primary requirements.

## Special designs and adjustments

Use the dedicated method in the attached reference for matched binary data (McNemar, printed pages 44–45), survival (page 50), equivalence (pages 55–58), non-inferiority (pages 59–61), and cluster trials (pages 62–63). Do not substitute an independent-samples formula. The reference's regression section (page 64) gives 10–30 observations per model parameter as a rule of thumb; treat it as a rough screen, not the sole justification. Use model-specific power or simulation when the planned model requires it.

- Finite population: the reference prints `n_fpc = n0*N / (n0+N)` when the sampling fraction is large. Check the exact correction convention required by the guide or software before using it.
- Cluster sampling: `DEFF = 1 + (m-1)*ICC`, where `m` is average cluster size. `n_clustered ≈ n_simple_random * DEFF` is a planning approximation; a cluster-specific calculation is needed for few clusters or highly unequal cluster sizes.
- Nonresponse or loss to follow-up: `n_enroll = ceil(n_required / (1-r))`, where `r` is the expected loss fraction.
- Unequal two-group allocation: if `N_equal` is the total required for 1:1 allocation and `k = n2/n1`, the reference gives `N_adjusted = N_equal*(k+1)^2/(4*k)`. Allocate `N_adjusted/(1+k)` to group 1 and `k*N_adjusted/(1+k)` to group 2.

Apply each justified adjustment once, and state the population or design feature it addresses.

## Reporting checklist

Report the primary objective, outcome, formula and source page, assumptions, source of each input, alpha, power or precision, allocation ratio, and whether `n` is per group or total. Show the unadjusted and final sample sizes, corrections, and rounding. Run a sensitivity analysis across plausible inputs instead of presenting one unsupported effect estimate. Do not use post-hoc observed power to justify a completed study.

