# Recommendation Memo — New Onboarding & Activation Campaign

**To:** Product & Growth Leadership
**From:** Business Analytics
**Re:** Launch decision for the new onboarding/activation campaign
**Data:** A/B experiment, 1,400 users after cleaning (Control 690, Treatment 710)

---

## 1. Executive summary
The new campaign **more than doubles 30-day paid conversion** (3.19% → 7.04%, +120.9%,
p = 0.0011) and improves every funnel step and engagement. This is a strong, statistically
significant win on the North Star metric. **However, it is not a clean win:** support-ticket
rate rises sharply (14.8% → 24.8%, p < 0.001), revenue per converting customer falls ~53%, and
one acquisition channel (Social traffic) actually converts *worse* under the new experience.

**Recommendation: launch — but as a controlled, segment-aware rollout, conditional on scaling
support capacity.** Roll out to the segments where the campaign clearly wins, hold it back for
Social traffic, and fix the support-load problem before a full rollout. Do not launch blindly
to 100% on the conversion number alone.

## 2. Business problem
Leadership must decide whether to launch the new onboarding experience to all users. The
decision affects the growth/product teams (who own activation), the support team (who absorb
ticket volume), and finance (who care about revenue *quality*, not just conversion counts).
The metric to improve is paid conversion; the risks to monitor are refunds, support load, and
revenue quality. Evidence required before recommending: a statistically significant conversion
lift **and** guardrails that do not deteriorate materially.

## 3. North Star metric
**30-day paid conversion rate.** It is the metric closest to revenue that the onboarding
experience can directly move. Funnel steps feed it; revenue metrics flow from it. Optimised
blindly it could be gamed (e.g. pushing low-intent users to convert and then refund), which is
exactly why the guardrails below are part of the decision.

## 4. KPI tree explanation
The North Star decomposes into three primary drivers (see `outputs/kpi_tree.png`):
- **Funnel Activation Rate** — landing-page visit, trial start, onboarding completion.
- **Conversion Value** — revenue per converted user and ARPU.
- **Conversion Speed & Engagement** — days-to-convert and engagement score.

Four **guardrails** sit beneath the tree and can veto a launch even when conversion rises:
support-ticket rate, refund rate, revenue quality (ARPC), and segment-level decline.

## 5. Experiment result summary
| Metric | Control | Treatment | Lift |
|---|---|---|---|
| Landing page visit rate | 63.6% | 72.4% | +13.8% |
| Trial start rate | 25.1% | 29.0% | +15.7% |
| Onboarding completion rate | 15.7% | 21.1% | +35.0% |
| **Paid conversion rate ★** | **3.19%** | **7.04%** | **+120.9%** |
| ARPU | 51.97 | 54.25 | +4.4% |
| Avg revenue per converted user | 1,630.10 | 770.41 | −52.7% |
| Refund rate | 0.00% | 0.42% | new |
| Support ticket rate | 14.8% | 24.8% | +67.7% |
| Avg engagement score | 57.0 | 62.9 | +10.4% |
| Avg days to convert | 8.9 | 6.4 | −27.8% |

The funnel improves at every stage and compounds into the large conversion gain. ARPU is still
slightly positive, so total revenue per user does not fall even though each new customer is
smaller.

## 6. Hypothesis test interpretation
Two-proportion z-test on paid conversion: **z = 3.26, p = 0.0011**, 95% CI on the difference
[+1.56, +6.15] pp (excludes zero). We reject the null hypothesis of no effect: the conversion
improvement is real and unlikely to be chance. Full detail in
`analysis/hypothesis_test_notes.md`.

## 7. Guardrail analysis
- **Support-ticket rate (breach):** up 14.8% → 24.8%, a +67.7% relative jump, statistically
  significant (z = 4.69, p < 0.001). More converts is good, but this is a real operational cost
  and a customer-experience risk. **This is the binding constraint on launch.**
- **Revenue quality (caution):** revenue per converted user falls ~53% (1,630 → 770). The
  campaign brings in *more, smaller* customers. ARPU still rises (+4.4%), so the portfolio
  economics remain positive, but the mix shifts toward lower-value users. (Control's figure is
  also inflated by a few very large outliers, so the true gap is somewhat narrower.)
- **Refund rate (minor):** rises from 0% to 0.42% — small in absolute terms but worth watching
  as a leading indicator of low-quality conversions.
- **Engagement & speed (positive):** engagement +10.4% and days-to-convert −27.8% both move the
  right way, suggesting the new converts are activating, not just being pushed.

**Net:** one guardrail (support load) is materially breached; the others are acceptable or
positive. The breach is fixable (support staffing / self-serve help) rather than fundamental.

## 8. Segment-level insight
Paid-conversion lift by segment (see `outputs/experiment_summary.xlsx`):
- **Strong wins:** Mobile (+187%) and Tablet (+293%); Paid Search (+384%), Referral (+345%),
  Organic (+211%); Free (+204%) and Premium (+127%) plans; North/East/South regions (+135–155%).
- **Weak / negative:** **Social traffic −22%** (it already converted well under Control and the
  new experience *hurts* it); **Basic plan +7%** (essentially flat); West region only +51%.

This is the clearest argument against a blind 100% launch: the campaign is not universally
better, and Social traffic should keep the existing experience.

## 9. Final recommendation
**Launch as a controlled, segment-aware rollout — conditional on support readiness.**
1. **Launch now** to the clear-win segments: Mobile/Tablet, Paid Search / Referral / Organic
   traffic, and Free/Premium plans. This covers the large majority of signups.
2. **Hold (keep Control)** for **Social traffic**, where the new experience reduces conversion.
3. **Gate full rollout** on scaling support capacity so the +68% ticket load does not degrade
   CX; revisit Basic-plan and West-region treatment after the first cohort.

This is preferred over a blind "Launch to all" (ignores the guardrail breach and the Social
decline) and over "Do not launch" (would waste a genuine, significant 2× conversion gain).

## 10. Risks and limitations
- **Support cost** could erode the value of the extra conversions if not resourced.
- **Revenue-quality dilution:** monitor that lower per-user revenue does not worsen over a
  longer window than 30 days.
- **Single 30-day window:** no view of retention, churn, or LTV yet.
- **Small converted counts** (22 vs 50) and small segment cells (e.g. Tablet n≈56) make some
  segment lifts directional rather than precise.
- **Outlier sensitivity:** Control ARPC is inflated by a few large-revenue users.

## 11. Next steps
1. Stand up the segment-targeted rollout (exclude Social) and a support-capacity plan.
2. Instrument refund, ticket, and revenue-quality dashboards as live guardrails.
3. Run a follow-up test on Social traffic to find a variant that works there.
4. Extend measurement to 60–90 days to confirm retention and LTV before scaling to 100%.
