# User_Behavior_ML_Project
User Behavior Predictive Modeling:
Project Overview:
This project implements a Supervised Machine Learning pipeline to predict user purchasing behavior. By analyzing demographic and engagement data, the model identifies patterns that determine whether a user is likely to make a purchase.

The goal is to demonstrate an end-to-end ML workflow: from data ingestion and splitting to model training, evaluation, and serialization.

Project Structure:
Plaintext
User_Behavior_ML_Project/
├── raw_assets/           # Source dataset (CSV)
├── experiments/          # Jupyter Notebooks for model training
├── performance_metrics/  # Confusion Matrix and ROC Curve exports
├── saved_models/         # Trained model serialization (.pkl)
└── README.md             # Project documentation
Technical Stack:
Language: Python 3.14

Libraries: * scikit-learn: For Random Forest classification and data splitting.

pandas: For data manipulation and feature engineering.

matplotlib & seaborn: For performance visualization.

joblib: For model persistence (saving/loading).

The Machine Learning Workflow:
1. Data Preparation
We utilized a feature set consisting of Age, Time Spent on App, and Daily Logins. The dataset was split using an 80/20 ratio to ensure unbiased evaluation on unseen data.

2. Model Selection
A Random Forest Classifier was chosen for its robustness and ability to handle non-linear relationships. The model consists of 100 decision trees to ensure high predictive accuracy.

3. Evaluation Metrics
We evaluated the model using two primary metrics:

Confusion Matrix: To visualize True Positives vs. False Positives.

ROC Curve (AUC): To measure the model's ability to distinguish between classes.

Results:
The model achieved a high AUC (Area Under Curve), suggesting it is highly effective at identifying potential customers based on their engagement habits. All performance charts can be found in the performance_metrics/ directory.

Model Deployment:
The final trained model is saved as user_model.pkl in the saved_models/ folder. This allows for future deployment into a web or mobile application without needing to retrain the model.

