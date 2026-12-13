# HR Analytics, HR Metrics and HRIS

> **Asked in:** HR interviews, especially at private companies ("which HR metrics do you track?") · her Excel and SPSS skills are on her resume, so expect a practical question

## In simple words

HR analytics turns people data into decisions: why people leave, where hiring is slow, whether training works. HRIS (Human Resource Information System) is the software that holds the data.

## 1. Levels of analytics

| Level | Question | HR example |
|---|---|---|
| Descriptive | What happened? | Last year's attrition was 18% |
| Diagnostic | Why did it happen? | Attrition was highest under two managers and in the first 6 months |
| Predictive | What will happen? | Which new joiners are likely to leave in 6 months |
| Prescriptive | What should we do? | Assign buddies and 30-day check-ins to high-risk joiners |

## 2. Core HR metrics and formulas

| Metric | Formula |
|---|---|
| **Attrition / turnover rate** | Separations in period ÷ average headcount × 100. Average headcount = (opening + closing) ÷ 2. |
| **Annualised attrition** | Monthly attrition × 12 (rough) |
| **Retention rate** | Employees at start still employed at end ÷ employees at start × 100 |
| **Early attrition** | Leavers within 90 days or 1 year ÷ hires in that cohort × 100 |
| **Absenteeism rate** | Days absent ÷ total scheduled working days × 100 |
| **Time-to-fill** | Days from requisition to offer acceptance |
| **Cost-per-hire** | Total hiring cost ÷ hires |
| **Offer acceptance rate** | Offers accepted ÷ offers made × 100 |
| **Training hours per employee** | Total training hours ÷ headcount |
| **Training ROI** | (Benefit − cost) ÷ cost × 100 |
| **Revenue per employee** | Revenue ÷ headcount |
| **HR-to-employee ratio** | HR staff ÷ total employees (often expressed per 100 employees) |
| **eNPS (employee Net Promoter Score)** | % promoters (9–10) − % detractors (0–6) on "would you recommend this employer?" |
| **Span of control** | Direct reports per manager |
| **Diversity ratio** | For example, women ÷ total headcount × 100 |
| **Compa-ratio** | Actual pay ÷ midpoint of band |

**Worked example:** opening headcount 200, closing 220, separations 21. Average headcount = 210. Attrition = 21 ÷ 210 × 100 = **10%**.

## 3. Tools

- **Excel:** pivot tables, VLOOKUP / XLOOKUP, COUNTIFS / SUMIFS, conditional formatting, charts, simple dashboards. Know how to build an attrition pivot by department and month.
- **Statistical:** SPSS (she used it), R, Python.
- **BI dashboards:** Power BI, Tableau.
- **HRIS / HRMS:** SAP SuccessFactors, Workday, Oracle HCM, Darwinbox (Indian), Keka, Zoho People, greytHR. **ESS / MSS:** employee and manager self-service portals. She saw SAP / ERP / ESS / EPMS at IOCL.
- **Modules of an HRMS:** core HR (employee master), payroll, time and attendance, leave, recruitment / ATS, performance, learning (LMS), analytics.

## 4. Statistics she should be able to explain (from her dissertation)

- **Mean, median, standard deviation.**
- **Correlation (r):** strength and direction of a linear relationship, from −1 to +1. Correlation is not causation.
- **Regression:** predicts one variable from others. **R²** is the share of variance explained (her model: about 0.61).
- **p-value:** the probability of a result at least this extreme if there were no real effect. p < .05 is the usual threshold.
- **Cronbach's alpha:** internal consistency of a scale. Above 0.7 is acceptable. Very high values (above 0.95, like her .98) can suggest redundant items.
- **Likert scale:** for example 1 = strongly disagree to 5 = strongly agree.
- **Sampling:** random versus convenience; a convenience sample limits generalisation.

## 5. Data privacy

- **Digital Personal Data Protection (DPDP) Act, 2023:** consent, purpose limitation, data minimisation, the rights of the data principal, duties of the data fiduciary. HR holds sensitive personal data, so access controls and need-to-know apply. Her survey work avoided collecting confidential data.

## 6. Interview questions with model answers

**Q. Which HR metrics would you track first in a new role?**
"Attrition (overall and early), time-to-fill, offer acceptance, absenteeism and training hours. Together they show whether we're hiring well, keeping people and developing them. I'd break each down by department and manager, because averages hide problems."

**Q. How would you build an attrition dashboard in Excel?**
"Start from the employee master with join date, exit date, department, manager and reason. Use a pivot to count exits by month and department, compute average headcount, and chart the attrition rate. Then add slicers for department and tenure band."

**Q. Your survey found a strong correlation between training and performance. Can you say training caused better performance?**
"No. Correlation shows they move together. Better performers may simply get more training. To claim cause, I'd need a comparison group or before-and-after data with controls."

**Q. What is eNPS?**
"Employees rate from 0 to 10 how likely they are to recommend the company as a workplace. eNPS is the percentage of 9–10 scores minus the percentage of 0–6 scores, so it ranges from −100 to +100."

## 7. Quick self-test

1. Opening headcount 300, closing 260, 28 exits. Attrition %?
2. What does R² = 0.61 mean?
3. eNPS: 40% promoters, 25% passives, 35% detractors. Score?
4. Which Indian law governs personal data protection?
5. Cronbach's alpha measures ____.

<details><summary>Answers</summary>

1. Average = 280; 28 ÷ 280 × 100 = 10%. 2. The predictors explain 61% of the variance in the outcome. 3. 40 − 35 = +5. 4. Digital Personal Data Protection Act, 2023. 5. Internal consistency (reliability) of a scale.
</details>
