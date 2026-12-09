# Telecommunications Customer Churn – Stage 3

### Predictive Analytics | Customer Segmentation | ANN Evaluation

**Author:** Vatsal Sadhu  
**Role:** Data Analyst  
**Project:** ACS Work Integrated Learning (WIL)

---

## 1. Project Overview

This project extends the Stage 2 K-Means customer
segmentation analysis by integrating Artificial Neural
Network (ANN) predictions to identify customer churn
patterns and support targeted retention strategies.

## 2. Business Objectives

- Identify customers at higher risk of churn.
- Evaluate actual versus predicted churn outcomes.
- Integrate customer segmentation with ANN predictions.
- Identify key churn and retention factors.
- Translate analytical findings into business insights.

## 3. Tools and Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- K-Means Clustering
- Artificial Neural Networks (ANN)
- Matplotlib and Seaborn
- Google Colab
- GitHub

## 4. Analytical Workflow

1. Import and validate Stage 2 results.
2. Reconstruct customer-level segmentation.
3. Validate reconstructed cluster profiles.
4. Integrate ANN test predictions using row identifiers.
5. Evaluate predictive model performance.
6. Compare actual and predicted churn by segment.
7. Rank churn and retention factors.
8. Export analytical findings and visualisations.

## 5. Key Performance Metrics

| Metric | Result |
|---|---:|
| Total customer records | 7,043 |
| Customer segments | 4 |
| Test predictions | 1,409 |
| ANN Accuracy | 71.26% |
| Precision | 47.43% |
| Recall | 76.47% |
| F1 Score | 0.5855 |
| ROC-AUC | 0.8082 |

## 6. Customer Segment Analysis

| Segment | Actual Churn | Predicted Churn |
|---|---:|---:|
| Cluster 2 | 49.9% | 87.7% |
| Cluster 0 | 22.8% | 43.5% |
| Cluster 1 | 14.5% | 13.8% |
| Cluster 3 | 5.3% | 0.5% |

Cluster 2 represents the highest-priority segment
for retention analysis. However, the ANN substantially
overpredicts churn within this segment.

## 7. Key Churn and Retention Factors

| Rank | Feature | Permutation Importance |
|---|---|---:|
| 1 | Customer Tenure | 0.2062 |
| 2 | Monthly Charges | 0.1157 |
| 3 | Senior Citizen | 0.0072 |
| 4 | Phone Service | 0.0067 |
| 5 | Dependents | 0.0032 |

Customer tenure and monthly charges demonstrated
the strongest predictive contribution.

Short-tenure customers with higher monthly charges
showed higher modelled churn risk.

## 8. Business Recommendations

- Improve early customer engagement and onboarding.
- Investigate affordable and flexible service plans.
- Prioritise high-risk customer segments.
- Monitor customer satisfaction proactively.
- Consider false positives and intervention costs
  before offering retention incentives.

## 9. Limitations

- Feature importance does not establish causation.
- Model scores are not necessarily calibrated probabilities.
- Shared feature patterns across training and testing
  data may affect performance estimates.
- Original row identifiers do not establish customer identity.
- Model accuracy alone is insufficient for evaluating churn.

## 10. My Individual Contribution

As a Data Analyst, I reconstructed and validated
customer segmentation, integrated ANN predictions,
evaluated model performance, ranked predictive
factors and developed actionable analytical insights.

Data engineering and ANN model development were
completed by other members of the project team.

## 11. Skills Demonstrated

- Data Analysis
- Data Validation
- Predictive Analytics
- Customer Segmentation
- Model Performance Evaluation
- Data Visualisation
- Business Intelligence
- Technical Documentation
- Cross-functional Collaboration
---

## 12. Analytical Visualisations

### 12.1 Historical Customer Churn by Segment

![Historical Customer Churn](Stage3_Churn_by_Segment.png)

**Key Insight:** Cluster 2 recorded the highest
historical churn rate of 48.60%, making it the
highest-priority segment for retention analysis.

---

### 12.2 ANN Model Performance

![ANN Confusion Matrix](Stage3_ANN_Confusion_Matrix.png)

**Key Insight:** The ANN correctly identified 286
of 374 actual churners, achieving a recall of 76.47%.
However, 317 false positives highlight the importance
of balancing retention costs with prediction accuracy.

---

### 12.3 Actual vs Predicted Churn by Segment

![Actual vs Predicted Churn](Stage3_Actual_vs_Predicted_Churn.png)

**Key Insight:** The ANN identifies Cluster 2 as the
highest-risk segment but classifies 87.7% of its
test records as churners, compared with an actual
churn rate of 49.9%.

---

### 12.4 Key Customer Churn Drivers

![Churn Driver Importance](Stage3_Churn_Driver_Importance.png)

**Key Insight:** Customer tenure and monthly charges
are the strongest predictive factors in the ANN model.
These findings support investigating early customer
engagement and affordable service plans.

Predictive importance does not establish causation.

---

## 13. Project Conclusion

This project demonstrates how customer segmentation
and predictive modelling can be integrated to support
data-driven business decisions.

The analysis highlights the importance of evaluating
model performance beyond accuracy, understanding
customer behaviour and translating analytical
findings into practical retention opportunities.

---

**Author:** Vatsal Sadhu  
**Role:** Data Analyst  
**Project:** ACS Work Integrated Learning (WIL)

---

*Developed as part of the ACS Work Integrated
Learning programme.*
