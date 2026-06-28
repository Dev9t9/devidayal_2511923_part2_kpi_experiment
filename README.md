# Part 2 — KPI Framework, Business Experiment Analysis & Decision Recommendation

A/B analysis of a new onboarding & activation campaign for a subscription digital product,
ending in a data-backed launch recommendation.

## 1. Business context
The company launched a new onboarding/activation campaign and ran it as an experiment against
the existing experience. Users were split into a **Control** group (existing onboarding) and a
**Treatment** group (new campaign). Leadership must decide whether to launch the new experience
to everyone.

## 2. Business problem statement
- **Decision to make:** launch the new onboarding to all users, reject it, continue testing, or
  launch only for selected segments.
- **Who it impacts:** Growth/Product (own activation), Support (absorb ticket volume), Finance
  (care about revenue quality and refunds).
- **Metric to improve:** 30-day paid conversion rate.
- **Risks to monitor:** support-ticket load, refund rate, and revenue *quality* (not just count
  of conversions), plus any segment that gets worse.
- **Evidence required before recommending:** a statistically significant conversion lift **and**
  guardrail metrics that do not deteriorate materially.

## 3. Dataset description
`data/campaign_experiment_data.xlsx` — 1,408 raw user rows, 16 columns: identifiers and
signup date; the segment fields `region`, `device_type`, `traffic_source`, `plan_type`; funnel
flags `visited_landing_page`, `started_trial`, `completed_onboarding`, `converted_to_paid`
(binary 0/1); and outcome fields `revenue_30d`, `support_tickets_30d`, `refund_requested`,
`days_to_convert`, `engagement_score`. A second sheet documents the business context.

## Tools used
- Microsoft Excel — `COUNTIF`/`COUNTIFS`, `AVERAGEIFS`, pivot-style summary formulas, charts.
- Two-proportion z-test for the A/B significance test; markdown for documentation.

## 4. Data cleaning & preparation (Task 4)
Documented checks (full detail in `analysis/experiment_analysis.xlsx`, sheet
`data_quality_checks`):
- **Duplicates:** 8 exact duplicate rows found and removed → **1,400 clean rows**. No remaining
  `user_id` is duplicated after removal.
- **Group counts:** Control 690 / Treatment 710 — well balanced (≈49% / 51%).
- **Missing values:** `device_type` (18) and `traffic_source` (24) filled as **"Unknown"**;
  `engagement_score` (14) left blank and excluded from averages; `days_to_convert` is blank for
  non-converters by design (structural, not an error).
- **Invalid binary values:** all five 0/1 flag columns validated — **0 invalid values**.
- **Revenue outliers:** `revenue_30d` is zero-inflated (only the 72 converters have revenue > 0).
  Among converters, 4 genuine high-value outliers (> 2,341) were **kept but flagged**
  (`revenue_outlier_flag`) rather than deleted; no negative revenue exists.
- **Segment distribution:** region/device/traffic/plan are balanced across groups (balance table
  in the checks sheet).

## 5. North Star metric selected
**30-day paid conversion rate** — closest controllable metric to revenue; funnel steps feed it
and revenue metrics flow from it. Supporting metrics: landing/trial/onboarding rates, ARPU,
engagement, days-to-convert.

## 6. KPI tree summary
North Star → three primary drivers (**Funnel Activation**, **Conversion Value**, **Conversion
Speed & Engagement**), each with sub-drivers, plus four **guardrails** (support-ticket rate,
refund rate, revenue quality, segment-level decline). Image: `outputs/kpi_tree.png`.

## 7. Experiment analysis approach
Computed Control vs Treatment for 11 metrics (`outputs/experiment_summary.xlsx`, all live
formulas), broke 4 metrics down by segment (region, device, traffic source, plan type), then
ran a two-proportion z-test on the North Star metric and on the main guardrail.

## 8. Hypothesis test summary
Two-proportion z-test on paid conversion: Control 3.19% vs Treatment 7.04%, **z = 3.26,
p = 0.0011**, 95% CI on the difference [+1.56, +6.15] pp → reject the null of no effect. The
lift is real, not noise. Detail: `analysis/hypothesis_test_notes.md`;
evidence: `screenshots/hypothesis_test_output.png`.

## 9. Guardrail metrics considered
- **Support-ticket rate:** 14.8% → 24.8% (+67.7%, p < 0.001) — **materially worse** (binding risk).
- **Revenue quality:** revenue per converted user −52.7% (more, smaller customers); ARPU still
  +4.4%, so portfolio economics stay positive.
- **Refund rate:** 0% → 0.42% — small but new.
- **Engagement +10.4%, days-to-convert −27.8%** — both positive.

## 10. Final recommendation
**Launch as a controlled, segment-aware rollout, conditional on scaling support capacity.**
Launch to the winning segments (Mobile/Tablet; Paid Search/Referral/Organic; Free/Premium),
**hold Social traffic** (where conversion *declines* −22%), and gate full rollout on fixing the
support-load increase. Avoid a blind 100% launch on the conversion number alone. Full reasoning:
`outputs/recommendation_memo.md`.

## 11. Assumptions & limitations
- A "support ticket" is counted as any user with `support_tickets_30d > 0`.
- Categorical missing values imputed as "Unknown"; missing engagement excluded from averages.
- Only a 30-day window — no retention/LTV view yet.
- Small converted counts (22 vs 50) and small segment cells make some segment lifts directional.
- Control revenue-per-converter is inflated by a few outliers, so that gap is somewhat overstated.

## 12. Repository structure
```
part2_kpi_experiment/
├── data/campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx      (cleaned data + data quality checks)
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx       (Control vs Treatment + 4 segment breakdowns)
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```

## 13. Screenshots included
- `screenshots/summary_metrics.png` — Control vs Treatment summary table.
- `screenshots/hypothesis_test_output.png` — z-test inputs, output, p-value, decision.
- `screenshots/kpi_tree_preview.png` — KPI tree image.
