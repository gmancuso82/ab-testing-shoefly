## A/B Testing Analysis - ShoeFly.com

### Overview

This project analyzes the results of an A/B test conducted on ShoeFly.com to evaluate whether a new website experience improved click-through rates (CTR).
The goal was to compare user engagement between a control group (A) and a treatment group (B) and determine which version performed better.

### Objective 

- Measure click-through rate (CTR) for each experimental group

- Compare performance between control and treatment

- Calculate relative lift

- Evaluate business impact

### Dataset 

The dataset contains:

- experimental_group (A or B)
- is_click (True/False)
- user_id

Each row represents a user exposed to one version of the site.

### Tools Used

- Python
- Pandas
- Jupyter Notebook
- Matplotlib (for visualization)

### Methodology

- Grouped users by experimental group
- Calculated total users per group
- Computed click-through rate (CTR)
- Compared conversion performance
- Calculated percentage lift between groups

CTR = (Number of Clicks) / (Total Users)

### Results

Example structure (replace with your actual numbers):

- Group A CTR: X%
- Group B CTR: Y%
- Relative Lift: Z%

### Key Insights


- The treatment group showed improved engagement.
- Even small increases in CTR can translate to significant revenue impact at scale.
- Further testing could validate long-term performance.

### Final Recommendation

Ad A achieved a higher click-through rate (37.5%) compared to Ad B (30.8%).

Throughout the week, Ad A consistently maintained stronger engagement, indicating that its messaging or design resonated more effectively with users.

Based on the observed performance difference, I recommend deploying Ad A as the primary advertisement.

Further testing with statistical significance analysis would help confirm the robustness of this result.

### Statistical Significance Testing

A two-proportion z-test was conducted to compare click-through rates between Ad A and Ad B.

- Z-statistic: (your value)
- P-value: 0.0043
- Significance level (α): 0.05

Because the p-value is less than 0.05, we reject the null hypothesis and conclude that the difference in performance between Ad A and Ad B is statistically significant.

### Final Recommendation

Ad A achieved a significantly higher click-through rate (37.5%) compared to Ad B (30.8%).

Given both the magnitude of the lift and the statistical significance of the result, I recommend deploying Ad A as the primary advertisement.