# OTT Platform Business Analytics

### Analyse OTT Platform Viewing Patterns to Support Data-Driven Content Decisions

An end-to-end Data Analytics Capstone Project focused on analysing OTT platform viewing behaviour, content performance, customer engagement, subscription retention, churn, ratings and feedback.

The project uses five datasets and applies **Excel, Python, SQL, Power BI, Statistical Analysis and Machine Learning** to generate meaningful business insights.

---

## 1. Project Overview

OTT platforms generate large amounts of data through user profiles, content libraries, viewing activity, subscriptions and customer feedback.

The objective of this project is to analyse these datasets to understand:

- Viewer preferences and content engagement.
- Platform-wise content and viewing performance.
- Customer behaviour across demographics.
- Device-wise and time-based viewing patterns.
- Subscription renewal and customer churn.
- Ratings, feedback and content popularity.

The project follows a complete data analytics lifecycle, from data cleaning and business problem definition to analysis, dashboard development, statistical validation and predictive modelling.

## 2. Business Problem

OTT platforms need to understand viewer behaviour and content performance to improve customer engagement and retention.

However, data is distributed across multiple datasets. Analysing these datasets together helps answer important business questions and supports better decisions about content strategy, platform performance and subscription management.

## 3. Project Objectives

The project focuses on six major business objectives and 30 business questions.

### Objective 1: Content Performance & Engagement
1. Which genres have the highest average watch duration?
2. Which genres have the highest average completion percentage?
3. Do Movies and TV Shows differ in engagement?
4. Does content age affect viewing engagement?
5. Which content titles have stronger popularity and engagement?

### Objective 2: Platform & Content Portfolio Performance
1. Which platform has the highest title count?
2. Which platform generates the highest viewing activity?
3. Which platform has the highest average completion?
4. Which platform has the highest average watch duration?
5. Which genres perform best on each platform?

### Objective 3: Customer & Demographic Viewing Behaviour
1. Which age group has the highest viewing activity?
2. Which region has the strongest engagement?
3. How does viewing behaviour differ by gender?
4. Which age group has the highest average watch duration?
5. Which regions have the highest completion rates?

### Objective 4: Device & Time-Based Viewing Patterns
1. Which device is used most frequently?
2. Which device has the highest average watch duration?
3. Which device has the highest completion percentage?
4. Which time of day has the highest viewing activity?
5. Does viewing behaviour vary across devices and time slots?

### Objective 5: Subscription Retention & Churn
1. Which subscription type has the highest renewal rate?
2. Which subscription type has the highest churn rate?
3. Is engagement level associated with renewal and churn?
4. How do Premium and Basic plans differ in retention?
5. Is monthly fee associated with renewal and churn?

### Objective 6: Ratings, Feedback & Content Success
1. Which content has the highest average rating?
2. Which content has the highest number of likes?
3. What is the distribution of Positive, Neutral and Negative feedback?
4. Is rating associated with completion?
5. Does higher rating have a higher rewatch rate?

## 4. Datasets

The project uses five cleaned datasets containing **63,797 records**.

| Dataset | Records | Description |
|---|---:|---|
| User Profile | 2,000 | User demographics, region, subscription and engagement |
| Content Library | 17,797 | Content details, genres, platforms, ratings and duration |
| Viewing Activity | 30,000 | Viewing sessions, watch duration, completion and devices |
| Ratings & Feedback | 12,000 | User ratings, likes and feedback categories |
| Subscription & Retention | 2,000 | Subscription plans, monthly fees, renewal and churn |

## 5. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis, PivotTables and business summaries |
| Python | Data cleaning, EDA, statistical analysis and modelling |
| Pandas & NumPy | Data manipulation and numerical analysis |
| Matplotlib | Data visualisation |
| SciPy | Statistical hypothesis testing |
| Statsmodels | Regression analysis and diagnostics |
| Scikit-learn | Feature selection and model evaluation |
| MySQL | SQL queries, joins, CTEs and window functions |
| Power BI | Interactive dashboards and KPI reporting |
| Git & GitHub | Version control and project documentation |

## 6. Project Workflow

The project follows these phases:

1. Project Kick-off and Topic Selection
2. Data Familiarisation and Cleaning
3. Business Problem Definition and Objective Identification
4. Excel Business Analysis
5. Python Exploratory Data Analysis
6. SQL Business Analysis
7. Power BI Dashboard Development
8. Statistical Validation
9. Machine Learning – Simple Linear Regression
10. Business Insights and Recommendations
11. Final Documentation and Presentation

## 7. Data Cleaning & Preparation

The following activities were performed:

- Checked missing values and data types.
- Standardised text fields and platform names.
- Investigated duplicate identifiers.
- Validated relationships between datasets.
- Normalised content identifiers to support joins.
- Created derived analytical features.
- Investigated potential outliers using the IQR method.

**Data validation highlights:**
- Total records: 63,797
- Viewing-to-content relationship validation: 100%
- Repeated Session IDs identified: 490
- Potential IQR outlier candidates: 5,500

## 8. Key Business Findings

### Overall KPIs

| Metric | Result |
|---|---:|
| Total Users | 2,000 |
| Total Content Titles | 17,797 |
| Total Viewing Sessions | 30,000 |
| Average Watch Duration | 181.00 minutes |
| Average Completion | 52.36% |
| Average Rating | 3.01 |
| Renewal Rate | 55.60% |
| Churn Rate | 44.40% |
| Rewatch Rate | 49.78% |

### Platform Performance

| Platform | Viewing Sessions | Avg. Completion | Avg. Watch Duration |
|---|---:|---:|---:|
| NetStream | 14,174 | 51.22% | 204.16 min |
| AmazePrime | 13,812 | 53.02% | 149.26 min |
| DizPlay+ | 2,014 | 55.83% | 235.63 min |

### Audience and Viewing Behaviour

- The 50+ age group recorded the highest session volume, with 7,635 sessions.
- The 36–50 age group had the highest average watch duration at 188.32 minutes.
- Smart TV was the most-used device, with 7,800 sessions.
- Evening recorded the highest session volume, with 7,554 sessions.
- Night recorded the highest average watch duration at 190.54 minutes.

### Subscription Retention

| Subscription Type | Renewal Rate | Churn Rate |
|---|---:|---:|
| Free Trial | 29.07% | 70.93% |
| Basic | 57.58% | 42.42% |
| Premium | 81.03% | 18.97% |

Free Trial users showed the highest observed churn, while Premium users recorded the highest renewal rate.

### Ratings and Feedback

| Feedback Category | Responses | Percentage |
|---|---:|---:|
| Positive | 4,836 | 40.30% |
| Negative | 4,730 | 39.42% |
| Neutral | 2,434 | 20.28% |

## 9. Statistical Validation

Statistical tests were performed using a 5% significance level (α = 0.05).

| Analysis | Statistical Method | p-value | Result |
|---|---|---:|---|
| Movie vs TV Show Completion | Welch's t-test | 9.32 × 10⁻¹⁸ | Significant |
| Free Trial vs Paid Churn | Two-Proportion Z-test | 5.75 × 10⁻⁶⁶ | Significant |
| Content Age vs Completion | Pearson Correlation | 0.8965 | Not Significant |
| Engagement Level vs Churn | Chi-Square Test | 0.7152 | Not Significant |
| Rating vs Completion | Pearson Correlation | 0.3339 | Not Significant |
| Rating vs Rewatch | Pearson Correlation | 0.5051 | Not Significant |

These tests help validate selected differences and relationships. Statistical association does not establish causation.

## 10. Machine Learning – Simple Linear Regression

**Business Question:** Can content duration predict viewer watch duration?

- Independent Variable (X): `Duration_Minutes`
- Dependent Variable (Y): `Watch_Duration_Minutes`
- Feature Selection: SelectKBest with f_regression
- Data Splitting: Approximately 70% Training, 15% Validation and 15% Testing.

### Regression Equation

`Predicted Watch Duration = 1.1354 + 0.5049 × Duration_Minutes`

### Model Evaluation

| Metric | Result |
|---|---:|
| Training R² | 71.97% |
| Validation R² | 75.17% |
| Testing R² | 74.23% |
| MAE | 88.61 minutes |
| RMSE | 218.46 minutes |

The model explains approximately 74.23% of the variation in watch duration on the test dataset. It provides a baseline prediction and does not establish a causal relationship.

## 11. Power BI Dashboard

The Power BI dashboard is organised into five pages:

1. **Executive Overview** – Overall KPIs and platform performance.
2. **Viewing & Engagement Analysis** – Watch duration, completion, device and time-based patterns.
3. **Content Performance & Insights** – Content types, genres, ratings and popularity.
4. **Customer & Retention Analysis** – Demographics, subscription plans, renewal and churn.
5. **Business Insights** – Key findings and business recommendations.

The dashboard uses KPI cards, charts, slicers and interactive filters to support data exploration.

## 12. Business Recommendations

1. Improve Free Trial conversion through better onboarding and customer engagement.
2. Evaluate content using watch duration, completion, popularity and ratings together.
3. Monitor platform performance using both viewing volume and engagement measures.
4. Use device and time-based viewing patterns to improve the viewer experience.
5. Monitor subscription renewal and identify customer churn risks.
6. Use feedback and ratings with appropriate minimum sample-size thresholds.
7. Expand predictive modelling with additional content and customer features.

## 13. Limitations

- The analysis is based on the supplied datasets.
- Observational results do not prove causation.
- Small sample sizes can affect title- and genre-level rankings.
- The regression model uses one main predictor and has prediction errors.
- Additional variables may improve future model performance.

## 14. Conclusion

This project demonstrates an end-to-end data analytics approach to understanding OTT platform performance and viewer behaviour.

By integrating five datasets and applying Excel, Python, SQL, Power BI, statistical testing and machine learning, the project identifies meaningful patterns in content engagement, customer behaviour, platform performance and subscription retention.

The findings can help support data-driven decisions related to content strategy, customer engagement and retention.

---

**Key Skills Demonstrated:** Data Cleaning | Exploratory Data Analysis | Excel | Python | SQL | MySQL | Power BI | Statistical Analysis | Hypothesis Testing | Linear Regression | Data Visualisation | Business Insights

**Project Type:** Data Analytics Capstone Project
