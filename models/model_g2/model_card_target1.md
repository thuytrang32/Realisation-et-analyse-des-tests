# Model Card — Model 1 (G2 Prediction)

## Model overview
- **Objective**: Predict the second period grade 
- **Model type**: Linear Regression
- **Target variable**: G2

## Development context
- Developed as part of an educational project focused on documentation practices
- Priority given to simplicity and reproducibility over performance

## Training data
- Dataset name: Student Performance Data
- Dataset version: student_data_cleaned.csv
- Number of samples: 395
- Number of input features: 40
- Preprocessing:
  - One-hot encoding of categorical variables
  - Min-Max normalization of numerical features

Note: The number of input features increased compared to the raw dataset due to one-hot encoding of categorical variables.

## Model architecture
The model is a standard linear regression model implemented using scikit-learn.

## Hyperparameters
- No hyperparameter tuning was performed
- Default scikit-learn parameters were used

## Evaluation metrics
The model was evaluated on a held-out test set (20% of the data).

- RMSE: 1.75
- R² score: 0.79

The results indicate that the model explains a significant portion of the variance in the second period grade.

## Limitations
- The model relies on strong correlations between academic grades
- Linear relationships may not fully capture complex educational factors
- The model is not intended for real-world deployment

## Robustness analysis

### Anomaly detection

An Isolation Forest model was trained on the normalized training data
to identify abnormal samples.

The model detected 20 anomalies out of 395 samples, corresponding to approximately 5% of the dataset,
which is consistent with the contamination parameter.

Anomaly scores range from approximately -0.06 to 0.15, where lower values indicate more unusual observations.

### Robustness threshold

The anomaly scores were sorted and analyzed using the elbow method.

The curve shows a clear change in slope around a score of approximately 0.02. This value was selected as the robustness threshold.

Samples with a score below this threshold are considered less robust, while samples above the threshold are considered reliable.

### Imputation strategy

The original dataset does not contain missing values.

However, missing values were artificially introduced during robustness analysis to simulate real-world scenarios where data may be incomplete.

Mean imputation was applied to handle missing values across all features.

### Sensitivity to missing values

Missing values were randomly introduced for each feature, with increasing proportions from 0% to 50%.

The model performance was evaluated using RMSE after imputation.

Results show that:

- Most features have a very limited impact on model performance when missing
- The RMSE remains nearly stable for the majority of variables
- Only G1 has a significant impact on performance


### Conclusion on robustness

The model shows partial robustness.

It is robust to missing values in most features, as their absence has minimal impact on prediction performance.

However, the model is highly sensitive to the feature G1. When this variable is missing, the prediction error increases significantly. This behavior is consistent with the strong correlation observed between G1 and G2 during exploratory data analysis.

Overall, the model can be considered robust in general, but fragile with respect to key predictive features.