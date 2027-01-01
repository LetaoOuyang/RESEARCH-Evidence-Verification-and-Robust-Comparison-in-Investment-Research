<p align="center"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Evidence-Verification-and-Robust-Comparison-in-Investment-Research/main/assets/cover-mobile.webp"><img src="assets/cover.webp" alt="Cover: Evidence Verification and Robust Comparison in Investment Research" width="100%"></picture></p>

# Evidence Verification and Robust Comparison in Investment Research

**Letao (Theodore) Ouyang** · Researcher · Duke University × Leading Global Alternative Asset Manager · September 2023 – September 2026

<p><a href="manuscript/evidence-verification-and-robust-comparison-in-investment-research.md" title="Article"><img src="assets/readme/article.svg" alt="Article" width="20%" height="48" align="top"></a><a href="paper/paper.pdf" title="PDF"><img src="assets/readme/pdf.svg" alt="PDF" width="14%" height="48" align="top"></a><a href="reproduce/README.md" title="Reproduce"><img src="assets/readme/reproduce.svg" alt="Reproduce" width="27%" height="48" align="top"></a><a href="reproduce/run_all.py" title="Code"><img src="assets/readme/code.svg" alt="Code" width="17%" height="48" align="top"></a><a href="reproduce/results.md" title="Results"><img src="assets/readme/results.svg" alt="Results" width="22%" height="48" align="top"></a></p>

In a [worked example](docs/derivations.md#d9-the-exact-plan-for-affine-scores), my verification plan cuts worst-case regret from 1.7 to **1.1 score points** in four analyst hours. Spending those four hours on the single most influential field leaves 1.4 points. Combining three smaller checks leaves **21% less regret**. Individually, each guarantees no improvement.

<p><a name="research-map"></a><a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=investment-evidence" title="Explore this study in the Research Atlas"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Evidence-Verification-and-Robust-Comparison-in-Investment-Research/main/assets/readme/research-map-mobile.svg"><img src="assets/readme/research-map.svg" alt="Which checks can change the decision? A common benchmark error moves both firms’ scores equally. Compare the firms together so the error cancels. Rechecking the top contributor removed no regret in the example. Measure how far each fact can move the gap. Two checks saved nothing alone. Together they saved 0.3 score points. Choose a set of checks within the time budget. Three smaller checks left 1.1 points of worst-case regret. The largest field alone left 1.4." width="100%" align="top"></picture></a><br>
<a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=investment-evidence&amp;step=R7#path" title="Trace the decision in the interactive atlas"><img src="assets/readme/atlas.svg" alt="Explore the interactive atlas · Choosing checks" width="54%" height="66" align="top"></a><a href="#argument-network" title="Full research map · 36 steps and 37 connections"><img src="assets/readme/outline.svg" alt="Full research map · 36 steps and 37 connections" width="46%" height="66" align="top"></a></p>

<details>
<summary>How can two checks be worth zero alone and 0.3 together?</summary>

In my worked example, checking either the second or the third field alone guarantees no reduction in worst-case regret. Checking both cuts it by **0.3 points**. I compare sets of checks that fit the analyst’s four-hour budget. A ranking of individual fields would miss that pair.

</details>

## Which facts are worth checking?

An audited financial metric can have a large SHAP attribution and nothing left to verify. A self-reported ESG metric near the sector mean can have almost no attribution and enough unresolved error to reverse a ranking.

I value a check by the reduction in worst-case regret it guarantees. For a choice between two companies, regret is the score gap if the analyst advances the lower-scoring company and zero otherwise. The calculation requires no estimate of how likely a disclosure is to be wrong.

For a fixed affine score with interval bounds on the errors, a field's *swing* is the most it can move the score difference. Let $`m`$ be the current margin, $`h`$ the total swing and $`s_J`$ the combined swing of the fields checked. I derived the exact worst-case regret remaining after the analyst learns their values and chooses again.

```math
R_J = \max\{0,\ h - \max(s_J, |m|)\}.
```

Verification removes uncertainty, but what it reveals can narrow the lead by just as much. Only swing beyond the absolute margin guarantees an improvement. In the four-hour example, swings of 0.5, 0.4 and 0.3 together clear a 0.6-point margin. Maximizing the swing removed within budget gives a knapsack problem.

<p align="center"><a href="reproduce/verification_plan.py"><img src="assets/verification-plan.svg" alt="In the four-hour example, worst-case regret falls from 1.7 points to 1.4 by checking the largest swing or to 1.1 by checking three fields together." width="100%"></a></p>

## Which rankings does the evidence support?

I bound each score difference across every retained near-optimal model and every admissible joint resolution of the evidence. A strictly positive lower bound certifies the ordering. With the models held fixed, narrowing the evidence set can only extend the [certified partial order](docs/derivations.md#d4-one-event-certifies-every-pair).

In [one comparison](docs/derivations.md#d5-support-functions-and-the-cancellation-of-shared-errors), a sector benchmark error in $`[-1, 1]`$ affects both companies equally. Subtracting separate company intervals gives a difference bound of $`[-1.4, 2.6]`$. Modeling the shared error once cancels it from the difference and certifies a **0.6-point lead**.

I also report [how many simultaneous misstatements a ranking survives](docs/derivations.md#d6-misstatement-tolerance). In a six-field example, the two largest swings total 0.7 against a 1.0-point lead. The three largest can erase it. The ranking therefore survives any two misstatements within the stated bounds.

## How the argument was built

The [research route](docs/research-route.md) traces how shared errors shaped the comparison bounds and how complementary checks led to a budgeted plan. The [literature review](docs/literature.md) places the work alongside research on model multiplicity, robust optimization and minimax regret. The [bibliography](docs/bibliography.md) lists 172 sources.

<p><a name="argument-network"></a><a href="assets/route.webp"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Evidence-Verification-and-Robust-Comparison-in-Investment-Research/main/assets/readme/network.svg"><img src="assets/route.webp" alt="Which checks can change the decision? The full network links 36 steps of the argument. The accompanying research notes explain each connection." width="100%"></picture></a></p>

[Read the reasoning behind each connection](docs/research-route.md) · [Explore the interactive map](https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=investment-evidence&view=map#path)

## From operating reports to rankings

I implemented the framework through a Duke University collaboration with a leading global alternative asset manager overseeing more than $300 billion. I converted operating reports, audited statements and sustainability disclosures into scoring rules with source and version records. Each factual correction triggered rescoring, updated peer rankings and a [check that attribution changes reconciled with the score change](docs/derivations.md#d10-corrections-propagate-through-attributions). Subsequent research reused the framework.

The [48 checks](reproduce/results.md) reconstruct five examples from public inputs. The partner’s identity, data and operating figures are covered by a nondisclosure agreement.

<details>
<summary>Proofs and design notes</summary>

- [Common bias and when to stop collecting](docs/derivations.md#d2-common-bias-the-bias-aware-interval-and-when-to-stop-collecting)
- [Derivations](docs/derivations.md)
- [Design notes](docs/design-notes.md)

</details>

## Citation

Letao (Theodore) Ouyang, [*Evidence Verification and Robust Comparison in Investment Research*](https://www.theodoreoy.com/experience/evidence-verification-and-robust-comparison-in-investment-research/) (Duke University, 2026). See [CITATION.cff](CITATION.cff).

<p align="center"><sub><a href="mailto:theodore.oy2025@gmail.com">theodore.oy2025@gmail.com</a> · <a href="mailto:10@alumni.duke.edu">10@alumni.duke.edu</a></sub></p>

© Letao (Theodore) Ouyang. All rights reserved.
