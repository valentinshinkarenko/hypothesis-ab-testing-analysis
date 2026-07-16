# Hypothesis Testing & A/B Test Analysis

Two applied statistics case studies in Python: a two-sample t-test on user engagement (Yandex Books), and a full A/B test evaluation — validity checks, power analysis, and significance testing — for an e-commerce interface redesign (BitMotion Kit).

## Business questions

**Part 1 — Yandex Books**
- Do users in Saint Petersburg read/listen significantly more than users in Moscow?

**Part 2 — BitMotion Kit A/B test**
- Was the A/B test actually run correctly (balanced groups, no cross-test contamination)?
- Was the sample large enough to detect the expected effect?
- Did the new store interface produce a statistically significant lift in conversion?

## Data

Yandex Books user activity (`yandex_knigi_data.csv`, hours read/listened by city), and BitMotion Kit A/B test data (`ab_test_participants.csv`, `ab_test_events.csv` — registrations and purchases, Sept–Dec 2024). Full analysis: [`ab_hypothesis_testing.ipynb`](ab_hypothesis_testing.ipynb).

## Methodology

1. **Independence checks** — removed duplicate user records before running any test, since a t-test/z-test assumes independent observations.
2. **One-sided t-test** (`scipy.stats.ttest_ind`) for the engagement hypothesis — chosen because the hypothesis specifically claims one group is *greater than* the other, not merely *different*.
3. **A/B test integrity checks** — verified group balance, and explicitly identified and removed 887 users who were enrolled in more than one concurrent test (a common source of contaminated A/B results).
4. **Power analysis** (`statsmodels.stats.power.NormalIndPower`) — calculated the minimum required sample size for the target effect size, power, and confidence level *before* trusting the test's conclusion.
5. **7-day lifetime window** — restricted analysis to events within 7 days of registration, to keep the comparison window consistent across users.
6. **One-sided z-test for two proportions** (`statsmodels.stats.proportion.proportions_ztest`) for the conversion comparison — matching the test's actual one-directional hypothesis (B > A), rather than defaulting to a two-sided test.

## Key findings

- **Engagement hypothesis: not supported.** p = 0.338 — despite a common assumption that Saint Petersburg users are more engaged, the data does not support it at α = 0.05. Reporting a null result here, instead of overstating a small raw difference, is the point.
- **A/B test required cleanup before it could be trusted.** 887 of ~10,850 participants (~8%) were simultaneously enrolled in a competing test and had to be excluded to get a clean read.
- **Conversion lift is real.** Control (A): 27.81%, Test (B): 29.54%. A one-sided z-test gives p = 0.02826 — statistically significant at α = 0.05, supporting the case that the new interface improved conversion.

## Why this project

This is the clearest example in the portfolio of core fraud/risk-analyst discipline: checking whether a test or comparison is even valid before trusting its output (duplicate/overlap checks, adequate sample size), choosing the correct one-sided vs. two-sided test based on the actual hypothesis, and being willing to report "not significant" rather than overselling a pattern that doesn't hold up statistically.

## Stack

Python · pandas · scipy.stats (t-test) · statsmodels (power analysis, proportions z-test) · matplotlib / seaborn

## Reproducing

```bash
pip install -r requirements.txt
jupyter notebook ab_hypothesis_testing.ipynb
```

Note: Part 1 reads from a local `/datasets/yandex_knigi_data.csv` path (as provided in the original course environment) — point it at your own copy of that file, or adapt the path, to rerun that section. Part 2's data loads directly from a public URL.

## Author

Valentin Shinkarenko
