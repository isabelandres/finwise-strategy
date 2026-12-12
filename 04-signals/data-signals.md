# The Signals · FinWise

> Module 4 · Pick the Metric the Hypothesis Needs. The data pattern you found and the indicators you'll steer by.

## Leading indicators

**Biggest drop-off from Module 1:** Revenue

- **Onboarding completion:** Trial users who complete onboarding are much more likely to import their financial data and run a financial model before the trial ends, instead of dropping off before seeing core value.
- **Time to first value:** Trial users who reach first value faster are far more likely to run a financial model and spot cash-flow needs before the trial expires, rather than leaving after a single look.

_____

## Lagging indicators

- **Trial-to-paid:** Steady growth in onboarding completion and time to first value shows that trial users are reaching real product value, which should lift trial-to-paid conversion and reduce the 60% first-year churn over time

_____

## The data pattern

**Metric patterns:**

- **Trial-to-Paid Conversion Rate:** Ceiling
- **Financial Modeling Feature Usage %:** Unclear
- **Get Started Import Feature Usage %:** Ceiling
- **Average Session Duration:** Cliff
- **Average Sessions Per User:** Ceiling

**Leading indicator tested:** Time to first value against Trial-to-Paid Conversion Rate: it did not move with conversion.

**What I observed:** 1. I tested both leading indicators using the closest available proxies in FinWise's dataset: Import Data (%) as a proxy for Onboarding Completion, and Avg Session (m) as a proxy for Time to First Value, since neither metric is tracked directly.
2. Neither proxy moves consistently with Trial-to-Paid Conversion Rate: conversion stays locked in a narrow low band (~1.87%–2.09%) while Import Data (%) fluctuates between ~30% and ~45% and Avg Session (m) swings from ~5 to ~14 minutes without matching conversion movements (such as the June 2024 conversion dip or the summer drop in session duration).
3. Because neither early data import nor session length tracks trial-to-paid conversion cleanly, conversion likely depends on deeper value realization or trial-to-paid friction later in the journey rather than those two signals alone.

**Updated hypothesis:** I now believe FinWise's biggest growth opportunity is moving trial users past basic onboarding and early first value into deeper core usage—such as building or training their first financial model—rather than focusing only on initial setup or session time, and the leading indicator I would focus on is Financial Modeling Feature Usage (%) (or completing a first model) because it represents a deeper step in the product journey that we need to test against trial-to-paid conversion.

_____
