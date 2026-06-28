# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context
A subscription-based digital product company launched a new onboarding and activation campaign to improve user conversion and early engagement.

Users were divided into two groups:

- Control Group: Existing onboarding experience
- Treatment Group: New onboarding campaign experience

The objective of the experiment was to determine whether the new onboarding experience should be launched to all users.

---

## Business Problem Statement
The company needs to decide whether the new onboarding campaign improves user conversion and engagement sufficiently to justify a full launch.

The decision impacts product, marketing, revenue, and customer success teams.

The primary objective is to improve user conversion while ensuring customer experience and revenue quality are not negatively affected.

Before making a recommendation, experiment evidence and guardrail metrics must be evaluated.

---

## Dataset Description
The dataset contains user-level experiment data for both Control and Treatment groups.

The dataset includes:

- User ID
- Experiment Group
- Region
- Device Type
- Traffic Source
- Plan Type
- Landing Page Visit Information
- Trial Start Information
- Onboarding Completion Information
- Paid Conversion Information
- Revenue Information
- Refund Requests
- Support Tickets
- Engagement Score
- Days to Convert

Dataset file used:

campaign_experiment_data.xlsx

---

## North Star Metric
### Paid Conversion Rate

Paid Conversion Rate was selected as the North Star Metric because it directly measures business growth and recurring revenue generation.

Formula:

Paid Conversion Rate = Converted Users / Total Users

---

## Supporting Metrics

The following metrics support the North Star Metric:

- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate
- Average Revenue Per User
- Average Revenue Per Converted User
- Average Engagement Score

---

## KPI Tree Summary

### North Star Metric
- Paid Conversion Rate

### Primary KPI Drivers

#### Acquisition Quality
- Landing Page Visit Rate
- Traffic Source Quality

#### User Activation
- Trial Start Rate
- Onboarding Completion Rate

#### Monetization Performance
- Average Revenue Per User
- Average Revenue Per Converted User

### Guardrail Metrics
- Refund Rate
- Support Ticket Rate
- Days To Convert
- Engagement Score

---

## Experiment Analysis Approach

The following validation checks were performed:

- Missing value checks
- Group count validation
- Duplicate user ID checks
- Binary value validation
- Revenue outlier detection
- Segment distribution analysis

Control and Treatment groups were compared using business metrics and statistical testing techniques.

---

## Hypothesis Testing Summary

### Null Hypothesis (H0)
The treatment onboarding campaign does not improve paid conversion rate compared with the control group.

### Alternative Hypothesis (H1)
The treatment onboarding campaign improves paid conversion rate compared with the control group.

### Test Type
One-tailed hypothesis test.

### Significance Level
Alpha = 0.05

### Decision Rule
- If p-value is less than 0.05, reject the null hypothesis.
- If p-value is greater than or equal to 0.05, fail to reject the null hypothesis.

---

## Guardrail Metrics Considered

The following guardrail metrics were evaluated before making a recommendation:

- Refund Rate
- Support Ticket Rate
- Days To Convert
- Engagement Score
- Revenue Quality

These metrics ensure that conversion improvements do not negatively impact customer experience or business health.

---

## Final Recommendation

The treatment experience should be launched only if:

- Paid conversion improves significantly.
- Refund rates remain stable.
- Support ticket rates do not increase significantly.
- Revenue quality remains healthy.

If guardrail metrics deteriorate, additional testing should be conducted before a full rollout decision.

---

## Assumptions

- Users were randomly assigned to experiment groups.
- Revenue values are correctly recorded.
- The experiment duration was sufficient to capture user behavior.

---

## Limitations

- Long-term customer retention was not measured.
- The experiment focuses only on short-term business outcomes.
- Additional testing may be required for specific customer segments.

---

## Screenshots Included

- summary_metrics.png
- hypothesis_test_output.png
- kpi_tree_preview.png

---

## Repository Structure

part2_kpi_experiment/

├── data/
│   └── campaign_experiment_data.xlsx

├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md

├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md

├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png

└── README.md