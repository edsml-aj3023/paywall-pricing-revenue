# Paywall Pricing & A/B Test Analysis

## Overview
This repository contains an exploratory data analysis, A/B test evaluation, and pricing simulation for a subscription-based women's health and cycle-tracking app. The dataset (`data/paywall_test.csv`) is **synthetic** and models 40,000 user visits across the US, UK, and India, capturing user goals (`cycle_tracking`, `pregnancy`, `trying_to_conceive`), platform (`ios`, `android`), paywall experiment variants (`default_plan`, `discount_shown`), local price tiers, and 12-month subscription outcomes.



## Methodology
1. **Data Integrity & Experiment Validation:** Verified row uniqueness, missing values, local price point mappings, and confirmed a clean ~50/50 randomisation split across `default_plan` and `discount_shown` within every country, platform, and user goal segment.
2. **Baseline & Segment Performance:** Measured overall conversion rate, 12-month revenue, ARPU, and ARPPU across traffic sources and user segments.
3. **Treatment & Retention Analysis:** Evaluated how the four A/B test combinations affected plan mix (monthly vs. annual), subscriber retention (`months_of_access`), and 12-month revenue.
4. **Break-Even & Price Elasticity Modelling:** Calculated the exact conversion lift required for discounts to break even on revenue, and fitted logistic regression models (`statsmodels`) to simulate conversion, annual plan share, and 12-month ARPU across candidate annual price points by country.



## Key Findings
* Discounts Hurt 12 Month Revenue: Showing a discount raises conversion from 21.50% to 29.41%, but lowers average 12 month revenue per user from 8.07 to 7.52. The ranges do not overlap (7.80 to 8.34 vs 7.30 to 7.75), so the drop is real. Conversion would have needed to reach 31.55% to break even.
* Defaulting to Annual Looks Promising but Is Not Proven: Annual default shows 7.94 against 7.66 for monthly, but the ranges overlap (7.70 to 8.18 vs 7.40 to 7.92), so this needs a larger or longer test.
* Price Sensitivity Varies by Market:
  * US: Revenue rose from 10.53 at 36 to 11.55 at 60 and was still rising at the highest price tested. Test prices above 60.
  * UK: No clear difference between 30, 40 and 50 (8.71, 8.44, 8.70, with overlapping ranges). Price changes alone are unlikely to move revenue much here.
  * India: 12 gave the highest revenue (2.86 vs 2.64 at 20), but the ranges overlap, and 12 was the lowest price tested.

---

## Recommendations
1. Remove the blanket paywall discount. This is the one result that holds up.
2. Test annual as the default plan with more users before rolling it out.
3. US: test annual prices above 60. UK: price changes in this range make little difference, so test other levers. India: test prices below 12.