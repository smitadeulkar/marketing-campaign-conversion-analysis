# 📊 Marketing Campaign Conversion Analysis

A data-driven marketing analytics project focused on understanding customer conversion behavior, evaluating campaign effectiveness, and predicting term deposit subscriptions using statistical analysis and machine learning.

## 🎯 Business Problem

Banks use direct marketing campaigns to promote term deposits, but inefficient targeting and low conversion rates can reduce campaign effectiveness and increase operational costs.

The goal of this project is to identify the key factors influencing customer conversion and generate actionable insights that can improve marketing performance and campaign ROI.

## 🔍 Project Objectives

- Analyze customer demographics and campaign interactions
- Identify factors influencing customer conversion
- Evaluate the impact of communication methods and outreach frequency
- Perform statistical hypothesis testing and A/B testing
- Build predictive machine learning models for conversion prediction
- Generate business recommendations for campaign optimization

## 📂 Dataset

The dataset contains customer demographic information, campaign interaction details, and previous marketing outcomes from a bank direct marketing campaign.

### Target Variable
- `y` → Indicates whether the customer subscribed to a term deposit

### Dataset Source
https://archive.ics.uci.edu/dataset/222/bank+marketing

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SciPy
- Statsmodels

## 📈 Analysis Workflow

### 1️⃣ Data Preparation

- Encoded categorical variables
- Created customer behavior and campaign segmentation features
- Performed feature engineering
- Prepared data for predictive modeling
- Prevented data leakage by excluding call duration from modeling

### 2️⃣ Exploratory Data Analysis (EDA)

The analysis explored:

- Conversion trends across communication channels
- Customer conversion behavior by age group
- Monthly campaign performance trends
- Campaign outreach frequency impact
- Customer segmentation patterns
- Correlation analysis

### Key EDA Findings

- Cellular communication achieved the highest conversion rates
- Customers aged 65+ showed stronger conversion performance
- Increasing campaign calls negatively impacted conversion rates
- Campaign performance varied across months, indicating seasonal trends

### 3️⃣ Statistical Analysis

Performed hypothesis testing to validate campaign insights:

| Test               | Purpose                                    |
|--------------------|--------------------------------------------|
| Chi-Square Test    | Contact method vs conversion               |
| Independent T-Test | Call duration comparison                   |
| ANOVA Test         | Monthly campaign interaction analysis      |
| A/B Testing        | Cellular vs telephone campaign performance |

### Statistical Insights

- Contact method significantly influenced customer conversion outcomes
- Converted customers were associated with longer interaction durations
- Campaign interaction behavior varied significantly across months
- Cellular communication outperformed telephone outreach in conversion performance

### 4️⃣ Predictive Modeling

Implemented and compared multiple machine learning models:

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Precision-Recall Analysis
- Confusion Matrix

## 🏆 Best Model Performance

### XGBoost

| Metric    | Score |
|-----------|-------|
| Accuracy  | 0.896 |
| Precision | 0.648 |
| Recall    | 0.245 |
| F1 Score  | 0.355 |
| ROC-AUC   | 0.807 |

### Model Insights

- XGBoost achieved the strongest overall classification performance
- Previous campaign success (`poutcome_success`) emerged as the most influential predictor of conversion
- Communication method and campaign timing significantly impacted conversion prediction
- Recall for converted customers remained relatively low due to dataset imbalance

## 📌 Business Recommendations

- Prioritize cellular communication channels in future campaigns
- Optimize outreach frequency to reduce customer fatigue
- Focus targeting efforts on high-converting customer segments
- Schedule campaigns during stronger-performing seasonal periods
- Use predictive modeling to improve campaign targeting and resource allocation

## ⚠️ Limitations

- The dataset contains class imbalance, which affected model sensitivity toward converted customers
- Call duration was excluded from predictive modeling to avoid data leakage
- External economic and behavioral factors were not included in the dataset
- Customer behavior patterns may evolve over time

## ✅ Conclusion

The analysis identified communication strategy, outreach frequency, customer demographics, and prior campaign interactions as important factors influencing customer conversion outcomes.

The results demonstrate how statistical analysis and machine learning can support more effective marketing strategies, customer targeting, and campaign optimization.