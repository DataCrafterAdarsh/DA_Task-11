============================================================
            A/B TESTING – CUSTOMER CONVERSION
============================================================

PROJECT OVERVIEW
------------------------------------------------------------
This project performs A/B testing using hypothesis testing
in Python to evaluate whether sending emails to potential
customers improves conversion rates.

------------------------------------------------------------
OBJECTIVE
------------------------------------------------------------
To determine whether email campaigns have a statistically
significant impact on customer conversion.

------------------------------------------------------------
DATASET
------------------------------------------------------------
File Name:
- customer_conversion_testing_dataset.csv

Target Variable:
- Conversion (Target)
  1 = Converted
  0 = Not Converted

------------------------------------------------------------
A/B GROUP DEFINITION
------------------------------------------------------------
The dataset did not contain predefined experimental groups.
Groups were created based on the EmailSent feature.

Control Group:
- EmailSent = 0 (No email sent)

Test Group:
- EmailSent = 1 (Email sent)

------------------------------------------------------------
METHODOLOGY
------------------------------------------------------------
1. Data cleaning and column standardization
2. Creation of control and test groups
3. Calculation of conversion rates
4. Hypothesis formulation
5. Statistical test selection
6. Hypothesis testing
7. Confidence interval estimation
8. Visualization of results
9. Business interpretation

------------------------------------------------------------
HYPOTHESIS
------------------------------------------------------------
H0 (Null Hypothesis):
Email campaigns do not affect customer conversion.

H1 (Alternative Hypothesis):
Email campaigns affect customer conversion.

Significance Level:
- Alpha (α) = 0.05

------------------------------------------------------------
STATISTICAL TEST USED
------------------------------------------------------------
Test Name:
- Chi-Square Test of Independence

Reason:
- Binary outcome variable
- Two independent groups

------------------------------------------------------------
KEY RESULTS
------------------------------------------------------------
- Test group showed a higher conversion rate
- p-value < 0.05
- Null hypothesis rejected

------------------------------------------------------------
BUSINESS RECOMMENDATION
------------------------------------------------------------
Email campaigns positively impact customer conversion.
It is recommended to continue and optimize email marketing
strategies with better personalization and follow-up timing.

------------------------------------------------------------
FILES IN THIS REPOSITORY
------------------------------------------------------------
- task11_abtest.ipynb
- customer_conversion_testing_dataset.csv
- ab_test_summary.csv
- final_recommendation.txt
- README.md

------------------------------------------------------------
TOOLS & LIBRARIES
------------------------------------------------------------
- Python
- pandas
- numpy
- scipy
- matplotlib
- statsmodels

------------------------------------------------------------
FINAL OUTCOME
------------------------------------------------------------
This project demonstrates the ability to perform A/B testing,
apply statistical reasoning, and convert analytical results
into actionable business decisions.

============================================================
