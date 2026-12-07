# E-commerce Customer Churn Analytics

## Project overview

Which customers are most likely to churn, and where should an e-commerce business focus its retention efforts?

I built a Python workflow to predict customer churn, used SHAP to explain the model’s predictions, and created an interactive Power BI dashboard to prioritise retention efforts by predicted churn risk and customer lifetime value.

![Power BI Executive Summary showing churn risk and customer value at risk](Dashboard%20Screenshots/Page%201_Executive%20Summary.png)

[View the Python notebook](Google%20Colab%20Notebook.ipynb) · [Browse all five dashboard pages](Dashboard%20Screenshots) · [Get the Power BI file](Power%20BI%20Dashboard.pbix)

## Dataset

The project uses 50,000 synthetic customer records from the [E-commerce Customer Behavior Dataset on Kaggle](https://www.kaggle.com/datasets/dhairyajeetsingh/ecommerce-customer-behavior-dataset). The dataset includes customer demographics, online engagement, purchase behaviour, service interactions, and churn status. The observed churn rate was **28.9%**.

## Analysis approach

1. Cleaned the data, handled missing values, and explored how customer behaviour differed between churned and retained customers.
2. Trained and evaluated Logistic Regression, Random Forest, and XGBoost using an 80/20 train–test split.
3. Used SHAP to explain the selected model’s predictions and checked how model performance varied across demographic groups.
4. Built a five-page Power BI dashboard covering the executive summary, at-risk customers, key churn factors, model performance, and retention strategy.

## Key findings

**Random Forest was selected** for its balance of precision and recall. It had the highest test F1 score of the three models.

| Test metric | Random Forest |
| --- | ---: |
| ROC-AUC | 0.880 |
| Precision | 67.5% |
| Recall | 75.4% |
| F1 score | 0.712 |

**Customer service call frequency contributed most to the model’s predictions** in the SHAP analysis. Cart abandonment, age, total purchases, and days since the last purchase also ranked among the top contributors.

## Retention recommendation

Give customers with **high predicted churn risk and high lifetime value** first priority for retention efforts. Use the dashboard to explore at-risk segments and choose actions to test, such as service follow-ups or re-engagement campaigns.

[View the Retention Strategy page](Dashboard%20Screenshots/Page%205_Retention%20Strategy.png)

## Limitations

- **Single train–test split.** Model performance was measured on one 80/20 split. Repeated cross-validation would give a more reliable estimate.
- **Manual hyperparameter selection.** Random Forest and XGBoost settings were chosen manually. A systematic search could improve recall or F1 score.
- **Synthetic data.** The simulated data may miss churn patterns linked to seasonality, promotions, or platform outages.
- **Static model.** The model reflects customer behaviour at one point in time. Periodic retraining on fresh data could help it adapt as behaviour changes.
- **Default 0.50 threshold.** Testing other cut-offs could help identify more customers likely to churn while keeping unnecessary outreach manageable.
