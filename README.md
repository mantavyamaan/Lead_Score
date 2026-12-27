# Lead Scoring Model

You can access my models here:

[Lead Score](https://mantavyamaan.github.io/Lead_Score/lead-score-console.html)

[Simplified Lead Score](https://mantavyamaan.github.io/Lead_Score/simplified-lead-score-console.html)

## Overview

The Lead Scoring Model is a multi-dimensional scoring framework designed to evaluate, rank, and prioritize sales leads based on their likelihood of conversion and long-term business value.

Unlike traditional lead scoring systems that rely on a few simple metrics, this model combines financial qualification, buying intent, engagement behaviour, organizational fit, competition, and historical performance into a single standardized score ranging from **0–100**.

The objective is to help sales teams:

- Prioritize high-quality leads
- Reduce time spent on low-value prospects
- Improve conversion rates
- Allocate sales resources efficiently
- Create a consistent and explainable decision-making process

The model is entirely transparent, modular, and customizable, making it suitable for organizations with different sales strategies and customer segments.

---

# Objectives

The primary goals of this project are:

- Build an objective lead qualification framework
- Eliminate subjective sales decisions
- Standardize lead evaluation across teams
- Improve pipeline quality
- Predict purchase readiness
- Increase sales efficiency
- Maximize expected revenue from sales efforts

---

# Model Architecture

The model evaluates every lead across multiple independent dimensions.

Each dimension captures one important aspect of a lead's quality.

These dimensions are individually normalized before being combined into an overall score.

The architecture follows the pipeline below:

Raw Lead Data
↓

Feature Engineering
↓

Dimension-wise Scores (0 to 1 each)
↓

Weighted Aggregation (Choquet integral)
↓

Hard Gates & Modifiers
↓

Final Lead Score (0–100)

---

# Core Evaluation Dimensions

The full model scores every lead on ten dimensions:

| Dimension | What it looks at |
|-----------|------------------|
| Financial Qualification | Budget against price, how firmly it is confirmed, funding source, budget year, procurement |
| Need & Product Fit | Industry and solution fit, features they need and we have, compliance, custom work, how happy they are with what they use now |
| Authority & Decision Structure | Seniority and say of the contact, stakeholders met and on our side, access to senior people |
| Timeline & Urgency | Days to the decision, trigger events, next step, competing priorities |
| Engagement Behaviour | Email, meetings, calls, website, downloads, pricing visits and demo requests, how recent they are and whether activity is rising |
| Company & Market Fit | Segment, size, revenue, technology, region, growth, financial health |
| Lead Source Quality | How well the channel and campaign convert, inbound or outbound |
| Competitive Landscape | Number of competitors, past win rate, incumbent, switching cost, differentiation |
| Relationship & Trust | Earlier business, executive sponsor, sentiment, references, bad experiences |
| Strategic & Lifetime Value | Lifetime value against acquisition cost, expansion, brand value, churn risk |

The simplified model looks at the five that matter most for closing a deal: Money, Fit, Power, Momentum and Edge. Its score has no upper limit.

---

# Feature Engineering

The model turns raw counts and ratings into features between 0 and 1. Examples include:

- Budget to price ratio
- Engagement per channel, with diminishing returns
- Momentum of the weekly activity
- Days since the last contact
- Win, conversion and expansion rates with a confidence adjustment

---

# Statistical Components

Several mathematical techniques are incorporated to improve reliability and robustness.

## Normalization

Since different variables exist on different scales, all scores are normalized before aggregation.

This ensures:

- Fair comparison
- Stable weighting
- Consistent interpretation

---

## Confidence Adjustment

Historical rates (win rate, source conversion, confirmed budgets, feature coverage and so on) are replaced by the 5th percentile of their Beta posterior, a careful lower estimate. 9 out of 10 counts as 0.64, and 90 out of 100 as 0.84.

Benefits include:

- Prevents overconfidence from small sample sizes
- Produces more reliable estimates
- Reduces noisy predictions

If there is no history yet, only the stated value counts.

---

## Exponential Decay

Values that lose importance with time or distance fall off smoothly, for example:

- The more days since the last contact, the less the engagement counts
- The further away the decision or the budget year, the lower the score

This allows the score to reflect current buying intent.

---

## Weighted Aggregation

Inside a dimension, a Huber robust average keeps a single unusual value from dominating the score.

The ten dimensions are combined with a Choquet integral: each has its own weight, and nine pairs strengthen or partly repeat each other. Budget together with a near deadline is worth more than the two alone, for example.

---

# Gates and Modifiers

Seven hard gates set the score to zero, whatever the rest looks like: no financial ability, a contact who opted out, a duplicate or existing customer, sanctions, a restricted region, a prohibited industry, and a product that can't do the job.

Five modifiers between 0.5 and 1 then take points off for incomplete data, stretched sales capacity, complex contracts, payment risk and complex execution. They never add points.

---

# Final Lead Score

The final score is standardized onto a **0–100 scale**.

Interpretation, as on the page:

| Score | Interpretation |
|--------|----------------|
| 90–100 | Exceptional |
| 75–90 | Strong |
| 55–75 | Qualified |
| 30–55 | Developing |
| 0–30 | Cold |

Organizations may customize these thresholds according to business needs.

---

# Advantages

- Transparent scoring methodology
- Fully explainable decisions
- Modular architecture
- Easy to customize
- CRM compatible
- Scalable to large datasets
- Reduces subjective bias
- Supports sales prioritization
- Improves pipeline efficiency
- Encourages data-driven decision making

---

# Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Jupyter Notebook

---

# Possible Future Improvements

- Machine Learning based weight optimization
- Gradient Boosting / XGBoost integration
- Logistic Regression calibration
- Real-time CRM integration
- Auto-learning feature weights
- Explainable AI (SHAP values)
- Time-series behavioural modelling
- Dynamic score recalibration
- Industry-specific scoring profiles

---

# Business Impact

This Lead Scoring Model enables organizations to prioritize opportunities based on measurable business signals rather than intuition.

The framework combines financial capability, organizational fit, engagement behaviour, buying readiness, historical performance, and deal risk into a single interpretable score, enabling sales teams to improve efficiency, focus on high-value prospects, and increase overall conversion performance while maintaining a transparent and explainable scoring methodology.

