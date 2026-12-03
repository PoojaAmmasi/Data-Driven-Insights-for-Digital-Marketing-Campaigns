# Data-Driven Insights for Digital Marketing Campaigns

**Author:** Pooja Ammasi  
**Role:** Digital Marketing Account Manager / Consultant (Project Simulation)  
**Tools:** Microsoft Excel, Power BI Desktop  
**Domain:** Digital Marketing & E-Commerce Analytics

---

## Project Overview

- **Objective:** Analyze Google Analytics 4 (GA4) digital marketing and website performance data, build an interactive Power BI dashboard, and provide actionable recommendations to improve traffic quality, user engagement, and purchase performance.
- **Dataset Scope:** 9 GA4 export reports covering `62,316` users, `92,314` sessions, `$5,069.81` recorded revenue, `18` purchase users, `$281.66` average order value, and a `41.5%` overall engagement rate.
- **Methodology:** Cleaned and standardized raw exports, created calculated KPI columns in Excel, performed exploratory analysis using PivotTables, validated report totals, and developed a multi-page interactive Power BI dashboard.

---

## Key Analytical Findings

- **Channel Volume vs. Revenue:** Direct accounts for `78.9%` of users but generates only `$1,003.59` in revenue. Organic Search contributes `55.5%` of total revenue, while Referral records a `72.8%` engagement rate.
- **Paid Search Performance:** Paid Search records the highest revenue per user at approximately `$0.46`, but its engagement rate is `0%` across `1,760` sessions. Only `$9.70` in cost is recorded, so campaign cost and tracking data need further validation.
- **Landing Page Performance:** The homepage (`/`) accounts for `59.8%` of landing-page report sessions. The `/search` page records approximately `$28.99` revenue per session, an unusually high value that should be validated. A further `23.4%` of landing-page report sessions have the landing page recorded as `(not set)`.
- **Funnel & Audience Insights:** The GA4 audience segment `Added to cart & no purchase` contains `746` users, indicating a remarketing opportunity. Revenue is concentrated in the `35–44` age group (`59.8%`) and female users (`60.9%`). The Engaged Users audience accounts for approximately `95.5%` of recorded revenue. These audience patterns should be interpreted cautiously because demographic data is incomplete and purchase volume is low.

---

## Strategic Recommendations

- **Strengthen Organic Search & Referral:** Invest in relevant SEO content and evaluate referral sources to identify opportunities for attracting quality traffic.
- **Audit Tracking & Attribution:** Review campaign tagging, Google Ads cost imports, Direct channel cost allocation, and `(not set)` landing-page records before making advertising budget decisions.
- **Improve Purchase Journey:** Investigate product discovery and checkout steps, display shipping costs clearly, and test remarketing campaigns for the `746` users in the `Added to cart & no purchase` audience.
- **Test Audience Strategies:** Use the observed age, gender, and engagement patterns as starting points for controlled marketing experiments rather than treating them as proven targeting rules.

---

## Project Limitations

- Only `18` users are recorded with a purchase event, limiting the strength of conversion conclusions.
- Age and gender information is unavailable for a substantial proportion of users.
- GA4 reports have different scopes, and aggregate event counts do not establish a validated sequential user funnel.
- Recorded marketing cost allocation requires validation; therefore, the calculated revenue-to-cost ratio should not be treated as confirmed ROAS or profit.

---

## Repository Structure

```text
digital-marketing-ga4-analysis/
├── README.md
├── Digital_Marketing_GA_DataSet.xlsx
├── Digital_marketing_analysis.pbix
└── Digital_Marketing_Campaign_Insights_Report.docx
```
