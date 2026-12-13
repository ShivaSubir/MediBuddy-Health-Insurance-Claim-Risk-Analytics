MediBuddy Health Insurance Claim Risk Analytics

Programming & Data Processing: Python (Pandas, NumPy)

Data Visualization: Matplotlib, Seaborn

Machine Learning: Scikit-Learn (ColumnTransformer, StandardScaler, OneHotEncoder, GradientBoostingRegressor, GridSearchCV)

Business Intelligence: Microsoft Power BI Desktop (DAX Measures, Dynamic Slicers, Dual Axis Charts, Matrix Visuals, Page Navigator)

In order to identify important medical cost drivers, assess underwriting and wellness discount opportunities, and forecast individual insurance claim expenses, an end-to-end data analytics and machine learning project analyzed 1,338 health insurance policies (a total of ₹17.76 million in claims).

Project Objectives:

  • Data Integration & Feature Engineering: Create clinical BMI categories (Underweight, Normal,
    Overweight, Obese) and combine personal demographic data with policy claim pricing data on      Policy No.

  • Business Risk Analysis: Respond to eight fundamental underwriting questions about age           progression, smoking habits, gender, regional distribution, family dependents, and wellness     discounts based on BMI.

  • Interactive BI Dashboard: Create a two-page Power BI dashboard that is executive-ready.

  • Predictive Modeling: To precisely predict claim amounts (charges in INR), train, cross-         validate, and hyperparameter-tune a Gradient Boosting Regressor pipeline.

Key Analytical Insights:

  • Baseline Portfolio Spend: MediBuddy spent an average of ₹13,270.42 (median: ₹9,382.03) per      insurance cover across all 1,338 policies, making ₹13.27K the benchmark for the core            portfolio.

  • Smoking Status (Primary Cost Driver): The average claim amount for smokers (274 policies,       20.5%) is ₹32,050.23, which is roughly 3.8 times higher than the average claim amount for       non-smokers (₹8,434.27 across 1,064 policies). This makes smoking status the single best        indicator of high claim costs.

  • BMI & Preventive Wellness Discounts: Normal BMI (18.5–24.9) policyholders receive               ₹10,404.90 per claim, while obese policyholders (BMI > 30) average ₹15,491.54 (rising to        ₹41,355.87 for obese smokers). This is in favor of offering free yearly health examinations     or 5%–10% renewal savings to candidates who maintain a healthy BMI.

  • Age Progression: From age 18 to age 64, medical claims increase linearly and gradually for      both groups (~₹3K → ₹16K for non-smokers and ~₹25K → ₹48K for smokers), supporting              structured age-banded premium tiers.

  • Gender Neutrality: Male and female policy counts are about equal (676 and 662), and the         median claims are almost the same (₹9,369.62 vs. ₹9,412.96), indicating that gender should      not limit eligibility for policies.

  • Regional Consistency: There is no need for distinct regional strategies because average         claims in the Southeast (₹14,735.41), Northeast (₹13,406.38), Northwest (₹12,417.58), and       Southwest (₹12,346.94) are still comparatively close.

  • Impact on Dependents: Standard family-floater pricing tiers are supported by claim averages     that exhibit a little, non-linear fluctuation across 0 to 5 children (peaking moderately at     3 children: ₹15,355.32 before dropping at 4–5 children due to small sample sizes).

Machine Learning Model Performance:

   Five-fold cross-validation (GridSearchCV) was used to optimize a Scikit-Learn preprocessing     and regression pipeline:

     • GradientBoostingRegressor algorithm

     • Learning_rate=0.05, max_depth=3, n_estimators=100, and subsample=0.8 are the optimal            hyperparameters.

     • Test R2 score: 0.8782, which explains 87.82% of the variance in claims

     • ₹2,520.52 is the test mean absolute error (MAE).

     • ₹4,348.25 is the test's root mean squared error (RMSE).

Power BI Dashboard Overview:

  Page 1 - Executive Summary:

    • KPI Cards: Smoker Average Claim (₹32.05K), Non-Smoker Average Claim (₹8.43K), Average           Claim per Policy (₹13.27K), and Total Policies (1,338).
    
    • Visuals: Policies & Avg Claim by Smoking Status (Line & Clustered Column Chart), BMI vs.        Claim Amount by Smoking Status (Scatter Chart), and Avg Claim by Gender (Bar Chart).
    
  Page 2 - Demographics & Policy Insights:
  
    • Interactive Slicers: BMI Category, Region, Smoker, and Gender.

    • Visuals: BMI Category & Smoking Risk Matrix, Age Progression by Smoking Status (Line            Chart), Policies & Average Claim by Dependents (Combo Chart), and Average Claim by Region       (Bar Chart).
