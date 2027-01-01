# Reproduce the worked examples

<p><a href="../manuscript/evidence-verification-and-robust-comparison-in-investment-research.md" title="Article"><img src="../assets/readme/guide/article.svg" alt="Article" width="23%" height="42" align="top"></a><a href="../paper/paper.pdf" title="PDF"><img src="../assets/readme/guide/pdf.svg" alt="PDF" width="16%" height="42" align="top"></a><a href="results.md" title="Generated results"><img src="../assets/readme/guide/results.svg" alt="Generated results" width="27%" height="42" align="top"></a><a href="../docs/derivations.md" title="Derivations D1–D10"><img src="../assets/readme/guide/proofs.svg" alt="Derivations D1–D10" width="34%" height="42" align="top"></a></p>

The [published report](results.md) records **48 of 48 checks passing** across the five worked examples and the supporting calculations. Run the following command from the repository root with Python 3.12 or later. Only the standard library is required.

```bash
python reproduce/run_all.py
```

For a shorter run, use `python reproduce/run_all.py --quick`. This reduces the coverage simulation from 200,000 to 50,000 repetitions and the model retention simulation from 4,000 to 1,000.

Both commands print the report and overwrite [`results.md`](results.md). A quick run marks the report `quick run`. The runner exits with status `0` if every check passes and `1` if any check fails.

The [GitHub Actions workflow](../.github/workflows/reproduce.yml) runs `python -I reproduce/run_all.py` with Python 3.12 on pushes to `main`, pull requests and manual runs.

## Reading the report

[`run_all.py`](run_all.py) compares the calculations with reference values and conditions encoded in the script. `Where` identifies the corresponding article section or example. A blank `Recomputed` cell denotes a Boolean check. Numerical comparisons use a tolerance specific to each check.

For example, the published sampling estimate of coverage at 100 records is 48.5575%, against an analytical value of 48.40%. The runner accepts a difference of up to four Monte Carlo standard errors.

## The four-hour verification plan

[Example 4 and its proof](../docs/derivations.md#d9-the-exact-plan-for-affine-scores) consider a choice between two companies with affine score difference $`\Delta=m+\sum_j a_j u_j`$. Each unresolved error satisfies $`|u_j|\le d_j`$, giving field $`j`$ a swing of $`s_j=|a_j|d_j`$. [`verification_plan.py`](verification_plan.py) uses a margin of 0.6 score points and five fields.

| Field | 1 | 2 | 3 | 4 | 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Swing (score points) | 0.9 | 0.5 | 0.4 | 0.3 | 0.2 |
| Verification cost (hours) | 4 | 1 | 2 | 1 | 1 |

The total swing is 2.3 and initial worst-case regret is 1.7. Only field 1 guarantees a reduction on its own. Fields 2 and 3 together guarantee the same 0.3-point reduction as field 1.

**Exact search.** Checking fields $`J`$ with combined swing $`s_J`$ reveals a margin $`m'\in[m-s_J,m+s_J]`$. After the analyst chooses again, regret is $`\max(0,h-s_J-|m'|)`$. The worst observation brings the margin as close to zero as possible. This reduces the search to one dimension. The runner checks the closed form against that search on 300 random instances, allowing a maximum absolute discrepancy of $`10^{-9}`$.

**Budget allocation.** Checking field 1 leaves 1.4 points of regret. Checking fields 2, 3 and 4 removes 1.2 points of swing and leaves 1.1 points of regret. The relative reduction is $`(1.4-1.1)/1.4 \approx 21.43\%`$.

Ordering by swing per hour solves the fractional knapsack relaxation. Exhaustive search over affordable subsets confirms that this ordering also finds the optimum for indivisible checks in Example 4. When a check leaves a fraction $`\lambda_j`$ of the original error allowance, D9 uses the swing actually removed, $`(1-\lambda_j)s_j`$, in the budget calculation.

## Other checks by article section

**Attribution and common bias (§1, Example 1).** [`diligence.py`](diligence.py) checks the linear sensitivity formula against the vertices of the error box. With shared bias 0.2 and independent normal errors of standard deviation 1, a nominal 95% interval has coverage of 48.40% at 100 records and 0.000637% at 1,000. Once verification establishes $`|b|\le 0.2`$, the bias-aware half-width at 100 records is 0.3645, compared with 0.396 for the widened interval. [D2](../docs/derivations.md#d2-common-bias-the-bias-aware-interval-and-when-to-stop-collecting) derives the approximate threshold of 68 records where the bias and sampling terms are equal.

**Model retention and selection (§2).** `rashomon_inclusion()` checks how often the empirical Rashomon set retains the best candidate and how often every retained model falls within $`4t_n`$ of its population loss. [D3](../docs/derivations.md#d3-the-empirical-rashomon-set-keeps-the-best-model) gives the assumptions behind the 0.9 probability threshold used in the simulation. Selecting five of twenty companies requires 75 certificates across the selection boundary, out of 190 pairs overall.

**Comparison bounds (§3, Examples 2 and 5).** `diligence.py` reproduces the shared-benchmark comparison, tests box and ellipsoid support functions against direct search on 2,000 random cases and checks the Taylor bound on 50,000 random points. `verification_plan.py` enumerates every subset of the six unresolved fields in Example 5 to confirm a misstatement tolerance of two.

**Single queries (§4, Example 3).** `query_values()` enumerates eight scenarios from two models and four evidence configurations. At equal cost, checking $`z_1`$ eliminates all 0.61 points of worst-case regret. Checking $`z_2`$ or rechecking the verified field with a large SHAP attribution leaves 0.61 points.

**Corrections (§5).** `shapley_efficiency_holds()` enumerates every coalition in 500 nonlinear examples. With the model and background fixed, it checks that attribution changes sum to the score change, as shown in [D10](../docs/derivations.md#d10-corrections-propagate-through-attributions).
