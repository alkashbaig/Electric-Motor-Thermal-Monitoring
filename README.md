# Electric Motor Thermal Monitoring & Predictive Maintenance

A machine learning project that predicts electric motor stator winding temperature using electrical, mechanical, and environmental operating parameters.

## Project Overview

Electric motors are widely used in industrial applications, where excessive temperature can affect performance, efficiency, and reliability.

This project explores machine learning techniques to predict stator winding temperature based on motor operating conditions. The objective is to support thermal monitoring and provide a foundation for predictive maintenance applications.

## Objectives

- Analyze electric motor operating parameters.
- Perform Exploratory Data Analysis (EDA).
- Engineer meaningful electrical and mechanical features.
- Develop machine learning regression models.
- Compare model performance using evaluation metrics.
- Build a foundation for an interactive thermal monitoring application.

## Dataset

**Dataset:** Electric Motor Temperature

**Source:** [Kaggle – Electric Motor Temperature](https://www.kaggle.com/datasets/wkirgsn/electric-motor-temperature)

- Total records: 1,330,816
- Total columns: 13
- Number of motor profiles: 69
- Target variable: `stator_winding`

The dataset contains electrical, mechanical, and thermal measurements collected under different motor operating conditions.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Joblib
- Kaggle Notebooks

## Project Workflow

1. Data loading and inspection
2. Exploratory Data Analysis
3. Missing value and duplicate checks
4. Correlation analysis
5. Feature selection and engineering
6. Group-based train-test splitting using `profile_id`
7. Feature scaling
8. Model training
9. Model evaluation and comparison
10. Feature importance analysis

## Machine Learning Models

Three regression algorithms were evaluated:

1. Linear Regression
2. Random Forest Regressor
3. XGBoost Regressor

### Model Performance

| Model | MAE (°C) | RMSE (°C) | R² Score |
|---|---:|---:|---:|
| Linear Regression | **10.25** | **14.17** | **0.7819** |
| Random Forest | 12.23 | 17.10 | 0.6823 |
| XGBoost | 11.00 | 15.65 | 0.7340 |

**Best performing model:** Linear Regression

Linear Regression achieved the highest R² score and lowest MAE and RMSE among the three evaluated models.

## Feature Engineering

Additional features were created to represent motor operating conditions:

- Current Magnitude
- Voltage Magnitude
- Mechanical Power
- Electrical Power Proxy

## Model Evaluation

Models were evaluated using:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Coefficient of Determination

The dataset was split by motor profile rather than randomly splitting individual rows, allowing evaluation on previously unseen profiles.

## Repository Structure

```text
Electric-Motor-Thermal-Monitoring/
│
├── src/
│   └── electric_motor_thermal_monitoring.ipynb
│
├── models/
│   ├── linear_regression.pkl
│   └── scaler.pkl
│
├── outputs/
│   └── plots/
│
├── app/
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Future Improvements

- Develop an interactive Streamlit dashboard.
- Implement temperature-based warning systems.
- Perform hyperparameter optimization.
- Investigate prediction errors across motor profiles.
- Improve generalization to unseen operating conditions.
- Extend the project towards predictive maintenance.

## Limitations

The current model predicts stator winding temperature; it does not directly predict motor failure.

The Linear Regression model achieved an MAE of approximately 10.25°C on unseen motor profiles. Further validation and improvement are required before considering industrial deployment.

## Author

**Mirza Alkash Baig**

Electrical & Computer Engineering Student

[GitHub](https://github.com/alkashbaig)

---

If you find this project interesting, feel free to explore the repository!