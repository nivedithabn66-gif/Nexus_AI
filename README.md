# SmartFactory AI – Machine Failure Prediction

An AI-powered predictive maintenance project that analyzes industrial machine operating data to identify potential machine failures. The system uses machine sensor measurements and machine learning models to support smarter maintenance decisions.

## 1. Project Overview

Unexpected machine failures can cause production delays, increased maintenance costs, and reduced productivity in industries.

**SmartFactory AI** uses machine learning to analyze machine operating conditions and classify whether a machine is likely to experience failure. It also provides an interactive Streamlit dashboard to explore predictions, model performance, and feature importance.

## 2. Problem Statement

To develop a machine learning-based system that predicts machine failure using operational and sensor data, helping industries identify potentially risky machine conditions and make informed maintenance decisions.

## 3. Dataset Details

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Total Records:** 10,000
- **Original Columns:** 14
- **Target Variable:** `Machine failure`
- **Problem Type:** Binary Classification

### Target Distribution

| Class | Records | Percentage |
|---|---:|---:|
| Normal | 9,661 | 96.61% |
| Failure | 339 | 3.39% |

The dataset contains machine operating measurements such as air temperature, process temperature, rotational speed, torque, and tool wear.

## 4. Project Workflow

1. Dataset collection and understanding
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Missing-value and outlier analysis
5. Feature engineering
6. Feature selection and dimensionality reduction using PCA
7. Model training and testing
8. Model evaluation and comparison
9. Threshold optimization
10. Streamlit dashboard development

## 5. Feature Engineering

Four additional engineered features were created:

| Feature | Description |
|---|---|
| `Temp_Diff` | Difference between process and air temperature |
| `Mechanical_Power` | Mechanical power calculated using torque and rotational speed |
| `Overstrain` | Interaction between tool wear and torque |
| `Wear_Stage` | Categorizes tool wear into Fresh, Moderate, and High stages |

### Feature Extraction and Comparison

The project explores different feature configurations:

- **14 Features:** Original processed feature set
- **7 Features:** PCA-based dimensionality reduction
- **4 Features:** Engineered feature set
- **11 Features:** 7 PCA components combined with 4 engineered features

## 6. Machine Learning Models

The project explores multiple model configurations:

- Logistic Regression – Baseline model
- CatBoost Classifier – Advanced classification model

Class weighting was used to address the imbalance between normal and failure records.

### CatBoost Model Configuration

- Iterations: 1,000
- Learning Rate: 0.03
- Depth: 6
- Evaluation Metric: PR-AUC
- Early Stopping: 100 rounds
- Random Seed: 42

## 7. Model Performance

The following results are from the original 14-feature CatBoost model on the independent test set at the default threshold of 0.5.

| Metric | Result |
|---|---:|
| Accuracy | 94.45% |
| Precision | 36.81% |
| Recall | 88.24% |
| F1-Score | 51.95% |
| ROC-AUC | 0.9732 |
| PR-AUC | 0.7829 |

### Threshold Optimization

A threshold of **0.6369** was selected using validation data to target at least 90% recall.

Independent test performance at this threshold:

| Metric | Result |
|---|---:|
| Accuracy | 96.35% |
| Precision | 47.79% |
| Recall | 79.41% |
| F1-Score | 59.67% |

Threshold selection involves a trade-off between detecting failures and reducing false alarms.

## 8. Feature Importance

The top five features in the original CatBoost model were:

1. Mechanical_Power
2. Rotational speed
3. Torque
4. Temp_Diff
5. Tool wear

These features together account for approximately 80.39% of the model's reported feature importance.

## 9. Streamlit Dashboard

The project includes an interactive dashboard developed using Streamlit.

### Dashboard Modules

- **Overview:** Project summary and dataset insights
- **Machine Prediction:** Enter machine operating values and obtain a failure-risk prediction
- **Model Analytics:** Explore model performance and feature importance
- **Prediction Records:** Review saved prediction results

The dashboard uses saved model and prediction files. It is not connected to live industrial sensors.

## 10. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CatBoost
- PCA
- Streamlit
- Joblib
- Git and GitHub

## 11. Project Files

```text
SmartFactory-AI/
│
├── app.py
├── requirements.txt
├── README.md
├── smartfactory_catboost_model.pkl
├── smartfactory_feature_importance.csv
├── SmartFactory_Machine_Predictions.csv
├── SmartFactory_PCA_Model_Comparison.csv
├── SmartFactory_4_Feature_Model.pkl
├── SmartFactory_11_Feature_Model.pkl
├── SmartFactory_All_Experiments_Comparison.csv
└── SmartFactory_Machine_Failure_Prediction.ipynb
```

*Include only the files that are actually present in your repository. Update the notebook filename to match yours.*

## 12. Team Contributions

The project work was divided among four members:

- **Member 1 – Data Collection & EDA:** Dataset understanding, data cleaning, preprocessing, and exploratory visualizations.
- **Member 2 – Feature Engineering & PCA:** Engineered features, categorical encoding, dimensionality reduction, and feature configurations.
- **Member 3 – Model Development:** Baseline and CatBoost model development, training, and optimization.
- **Member 4 – Evaluation & Deployment:** Performance evaluation, comparison, visualizations, Streamlit dashboard, and presentation.

## 13. Future Enhancements

- Integration with real-time industrial sensor data
- Continuous machine condition monitoring
- Model retraining with new operational data
- Improved failure detection and alert mechanisms
- Deployment on a cloud platform

## 14. Conclusion

SmartFactory AI demonstrates how machine learning can be applied to predictive maintenance using industrial machine data. By combining feature engineering, PCA, classification models, and an interactive dashboard, the project provides a foundation for data-driven machine maintenance decisions.

---

**Developed as an ML Hackathon Project**  
**Project:** SmartFactory AI – Machine Failure Prediction
