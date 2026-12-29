# Customer Risk Analysis Dashboard

An interactive Power BI dashboard that analyses customer churn and shows which customer groups are most likely to leave.

![Dashboard preview](Customer_churn.PNG)

## Problem statement
A telecom company is losing about 1 in 4 customers. It needs to know which customers are leaving and what they have in common, so that it can act to retain them.

## Objectives
- Measure the overall churn rate.
- Compare churn by internet service, contract type, tenure and payment method.
- Identify high-risk groups and suggest retention actions.

## Key metrics
| Metric | Value |
|---|---|
| Total customers | 7,043 |
| Churn rate | 26.54% |
| Total charges | $16.06M |
| Admin tickets | 3,632 |
| Tech tickets | 2,955 |

## Filters
Churn, Internet Service, Tenure (slider) and Contract.

## Insights

### Internet service
| Service | Share of customers | Churn rate | Monthly charges |
|---|---|---|---|
| Fiber optic | 43.96% | 41.89% | $283.28K |
| DSL | 34.37% | 18.96% | $140.67K |
| No internet | 21.67% | 7.40% | $32.17K |

Fiber optic brings in the most monthly charges and also has the highest churn.

### Contract type
| Contract | Churn rate |
|---|---|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

### Tenure
Churn is 47.44% in the first year group and 6.61% in the sixth.

### Payment method
| Method | Churn rate |
|---|---|
| Electronic check | 45.29% |
| Mailed check | 19.11% |
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |

## Recommendations
- Offer incentives for month-to-month customers to move to one or two year contracts.
- Improve onboarding and support during the first year.
- Investigate fiber optic pricing and service quality.
- Encourage electronic check users to switch to automatic payments.

These patterns are associations and do not by themselves prove what causes churn.

## Tools
Power BI

## How to use
1. Clone this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the filters on the left to explore customer groups.
