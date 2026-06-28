# Hypothesis Test Notes — Paid Conversion Rate

## Metric being tested
**30-day paid conversion rate** = `converted_to_paid` users ÷ total users in the group.
This is the North Star metric for the experiment (see README and KPI tree).

## Why this metric
The campaign's stated objective is to improve user conversion and early engagement. Paid
conversion is the single metric that sits closest to revenue while still being directly
influenced by the onboarding experience being tested. Funnel steps (landing, trial,
onboarding) are supporting metrics that *feed* this number, and revenue metrics are
*downstream* of it. Testing the conversion rate therefore tests the campaign's core promise.

## Hypotheses
- **Null hypothesis (H₀):** The new campaign has no effect on paid conversion rate.
  `p_treatment = p_control`.
- **Alternate hypothesis (H₁):** The new campaign changes the paid conversion rate.
  `p_treatment ≠ p_control`.

## Test design
- **Test type:** Two-proportion z-test (the metric is a binary convert / did-not-convert outcome compared across two independent groups).
- **Tails:** **Two-tailed.** We did not assume in advance that the campaign could only help — a redesign can also hurt conversion, so we test for a difference in either direction. (The observed effect then turns out strongly positive.)
- **Significance level:** **α = 0.05.**
- **Decision rule:** Reject H₀ if **p-value < 0.05**.

## Test inputs
| Input | Control | Treatment |
|---|---|---|
| Converted users | 22 | 50 |
| Total users | 690 | 710 |
| Conversion rate | 3.19% | 7.04% |

Pooled proportion p̂ = 0.0514 · Pooled standard error = 0.01181

## Test output
| Output | Value |
|---|---|
| Absolute difference (T − C) | **+3.85 percentage points** |
| Relative lift | **+120.9%** |
| z-statistic | **3.264** |
| **p-value (two-tailed)** | **0.0011** |
| 95% CI on the difference | **[+1.56, +6.15] pp** (does not contain 0) |

A screenshot of this output is saved at `screenshots/hypothesis_test_output.png`.

## Decision
p = 0.0011 < 0.05 → **Reject H₀.** The difference in paid conversion between Treatment and
Control is statistically significant. The 95% confidence interval excludes zero and lies
entirely in positive territory, so the direction of the effect is reliable, not just its
existence.

## Interpretation logic (connection to the business decision)
Passing this test is a **necessary but not sufficient** condition for launch. It confirms the
campaign genuinely lifts conversion (more than doubling it) rather than the lift being random
noise. However, a conversion win can still be a bad business decision if it is paid for by
worse guardrail metrics. So the decision flow is:

1. **Does conversion improve significantly?** → Yes (this test). Proceed.
2. **Do guardrails stay healthy?** → Evaluated separately (see `recommendation_memo.md`,
   Guardrail Analysis). Support-ticket rate and revenue-per-converted-user are the concerns.
3. **Is the effect consistent across segments?** → Mostly yes, with one segment (Social
   traffic) showing a decline.

The hypothesis test therefore green-lights the metric, and the final recommendation is then
governed by the guardrail and segment review — not by this p-value alone.

## Secondary test (guardrail) — support ticket rate
Because the support-ticket increase is the main risk, we ran the same two-proportion z-test on
support-ticket rate (share of users with ≥1 ticket): Control 14.8% vs Treatment 24.8%,
**z = 4.69, p < 0.001**. The increase in support load is also statistically significant — this
is a real effect, not noise, and is the central caveat to the launch decision.
