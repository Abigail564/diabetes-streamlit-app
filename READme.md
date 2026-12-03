# Diabetes Risk Predictor Streamlit App

Machine Learning Classification Application deployed using Streamlit Community Cloud. It predicts diabetes risk using a scikit-learn classification pipeline trained on the Pima Indians Diabetes dataset.

## Live Demo
Access the deployed app here: https://diabetes-app-app-9xhyndlsoalxun6qizcwgw.streamlit.app

## Run locally

    pip install -r requirements.txt
    streamlit run classification_app.py

## Repository Structure
- `classification_app.py`: Main Streamlit app script containing user inputs and model inference.
- `classification_model.joblib`: Trained scikit-learn pipeline (SimpleImputer + StandardScaler + LogisticRegression).
- `requirements.txt`: Python dependencies required for execution and deployment.
- `README.md`: Project documentation and setup instructions.

## Dataset & Model Details
- **Dataset**: Pima Indians Diabetes dataset (768 records, 8 clinical features).
- **Preprocessing**: Zeros in Glucose, BloodPressure, SkinThickness, Insulin and BMI are treated as missing values and filled with the column median; features are standardized using `StandardScaler`.
- **Model**: Logistic Regression with `class_weight='balanced'`.
- **Test Set Performance**: Accuracy 73.4%, Precision 60.3%, Recall 70.4%, F1 65.0%, ROC-AUC 0.813.
