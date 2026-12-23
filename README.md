# What Actually Drives Employee Engagement? A Mediation Analysis of Pay and Benefits

**Tools:** Excel, JASP (structural equation modeling) | **Team project**, Mahindra University, HR Analytics

## Overview
Companies often respond to low engagement with pay raises. This project tests whether compensation and overtime pay actually drive employee engagement, directly or through benefits, using structural equation modeling on an HR dataset of about 690 employees across 5 departments.

## Question
Do compensation and overtime pay raise engagement directly, or only through the benefits employees receive?

## Data
- About 690 employee records (5 departments) with salary, benefits, overtime hours, engagement, satisfaction and work-life balance scores.
- Source: `[add dataset source / licence]`.

## Hypotheses
| Effect | Null | Alternative |
|---|---|---|
| Direct | Overtime / compensation has no positive effect on engagement | Overtime / compensation has a positive direct effect |
| Indirect | Overtime / compensation has no positive effect on engagement through benefits | Overtime / compensation has a positive effect through benefits |

## Method
1. **Excel:** derived overtime hours, hours worked, hourly salary, overtime pay and total compensation; fixed data types; exported to CSV.
2. **JASP:** descriptive statistics and a correlation matrix across compensation, benefits, salary, engagement, satisfaction, overtime and work-life balance.
3. Standardized overtime, compensation, benefits and engagement (z-scores).
4. Ran a mediation model (SEM): predictors are compensation and overtime pay, mediator is benefits, outcome is engagement.
5. Repeated the model for each of the five departments as a robustness check.

## Results
| Effect | Estimate | p-value | Reading |
|---|---|---|---|
| Compensation → Engagement (direct) | 0.435 | 0.033 | Higher base pay raises engagement |
| Overtime pay → Engagement (direct) | slightly negative | 0.152 | Not significant |
| Overtime pay → Benefits → Engagement (indirect) | 0.112 | 0.032 | Positive when overtime is tied to benefits |
| Compensation → Benefits → Engagement (indirect) | -0.427 | 0.032 | Higher pay with benefits was linked to lower engagement |
| Total effect, overtime pay | n/a | 0.798 | Not significant |
| Total effect, compensation | n/a | 0.867 | Not significant |

The model explains **0.7%** of the variance in engagement, so most of what drives engagement is outside the variables tested. The predictors explain 95.5% of the variance in benefits.

## Recommendations
- **Revisit the benefits structure.** Benefits had a significant negative link to engagement, so more pay on top of the current benefits is unlikely to help.
- **Tie overtime to tangible benefits** rather than treating overtime pay alone as a lever.
- **Keep base salaries competitive**, since compensation had a significant direct effect.
- **Look beyond pay**, such as mentorship, culture and work-life balance initiatives.

## Limitations
- Total effects were not significant, and the model did not meet the criteria for full or partial mediation. Treat the findings as indicative, not causal.
- Very low explained variance in engagement (0.7%).
- Benefits are largely determined by compensation and overtime (R² 95.5%), which may limit how cleanly the two can be separated.
- Department-level runs showed the same pattern, so the department split added no new information.
- JASP data-type limits meant some columns had to be cleaned in Excel first.

## Files
- `HR Analytics Project 1.xlsx`: data, process explanation, dashboard, insights and recommendations.

## Authors
`Haritha Kirana Kumar & Prathiba Reddy`
