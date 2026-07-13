# PART 1: Data Cleaning and Analysis Report

## Task 2: Null Value Analysis
- No column had more than 20% missing values.
- Numeric columns with missing values were imputed using the median because it is less affected by outliers.

## Task 5: Descriptive statistics and skewness
-If the skewness value is positive:
-The column <column_name> has the highest absolute skewness with a value of <value>. A positive skew means the distribution has a long right tail caused by a few large values. Since the mean is affected by these extreme values, the median is a better choice for imputing missing values.
-If the skewness value is negative:
-The column <column_name> has the highest absolute skewness with a value of <value>. A negative skew means the distribution has a long left tail caused by a few very small values. The mean is pulled downward by these extreme values, so the median is a better choice for imputing missing values.

## Task 6: Outlier Detection
- Outliers were detected using the IQR method.
- They were not removed in Part 1 and will be evaluated in Part 2.

## Task 7: Visualizations
- Line Plot: Shows the trend of Exam_Score.
- Histogram: The distribution is (right-skewed/left-skewed/approximately normal).
- Scatter Plot: Shows a positive relationship between Hours_Studied and Exam_Score.
- Box Plot: Compares Exam_Score across Gender groups.

## Task 8: Correlation
- The highest correlated pair was __________.
- Correlation does not imply causation; another variable such as Attendance or Previous_Scores may influence both.

## Task 9(a): Imputation Strategy
- Median was chosen because the selected columns were skewed.

## Task 9(b): Spearman Correlation
- Spearman was used to identify monotonic relationships.
- Pearson was used for linear relationships.

## Task 9(c): Grouped Aggregation
- Group with highest mean: __________.
- Group with highest standard deviation: __________.
- High within-group variance suggests the categorical feature alone may not predict the target accurately.
  
## Part 2 – Machine Learning Analysis

## Task 1 – Load the Cleaned Dataset

The cleaned dataset (cleaned_data.csv) generated in Part 1 was loaded using Pandas. The target variable for regression was selected as Exam_Score, while a binary classification label (y_clf) was created by assigning students with exam scores above the median value as 1 and the remaining students as 0. The feature matrix (X) was created by removing the target column from the dataset.


## Task 2 – Feature Preparation

All categorical features were converted into numerical values using Label Encoding so that machine learning algorithms could process them. The dataset was then separated into the feature matrix (X), regression target (y_reg), and classification target (y_clf).
Task 3 – Leak-Free Train-Test Split and Feature Scaling

The dataset was divided into 80% training data and 20% testing data using train_test_split(random_state=42). A StandardScaler was fitted only on the training features to avoid data leakage. The fitted scaler was then used to transform both the training and testing datasets. Fitting the scaler on the entire dataset would leak information from the test set into the training process, resulting in overly optimistic model performance.

## Task 4 – Regression Model (Linear Regression and Ridge Regression)

A Linear Regression model was trained using the scaled training data to predict students' exam scores. Model performance was evaluated using Mean Squared Error (MSE) and the R² Score. The regression coefficients were examined to identify the three features with the largest absolute impact on exam score prediction. A Ridge Regression model (alpha=1.0) was also trained using the same training and testing data. The performance of Ridge Regression was compared with Linear Regression to observe the effect of L2 regularization on prediction accuracy and coefficient shrinkage.

## Task 5 – Classification Model (Logistic Regression)

A Logistic Regression classifier was trained using the scaled training data to predict whether a student's exam score was above the median. The class distribution of the training data was checked to determine whether imbalance handling was required. Since the class distribution was sufficiently balanced, the standard Logistic Regression model was used. Model performance was evaluated using a Confusion Matrix, Accuracy, Precision, Recall, F1-Score, ROC Curve, and AUC Score. These metrics were used to assess the classifier's ability to distinguish between the two student performance categories.

Decision Threshold Sensitivity

The predicted probabilities from the Logistic Regression model were evaluated at decision thresholds ranging from 0.30 to 0.70. For each threshold, Precision, Recall, and F1-Score were calculated and compared. This analysis demonstrated how changing the classification threshold affects the balance between false positives and false negatives, helping identify the threshold that provides the best F1-score.

## Task 6 – Regularization Experiment

A second Logistic Regression model with C = 0.01 was trained to apply stronger L2 regularization. Its Precision, Recall, and AUC were compared with the baseline model (C = 1.0). The experiment demonstrated how decreasing the value of C increases regularization strength, reduces model complexity, and may either improve or reduce predictive performance depending on the characteristics of the dataset.


## Task 7 – Bootstrap Confidence Interval for AUC Difference

A bootstrap experiment with 500 resampled test sets was performed to estimate the reliability of the difference in AUC between the baseline Logistic Regression model (C = 1.0) and the strongly regularized model (C = 0.01). For each bootstrap sample, the AUC difference was calculated, and the mean difference together with the 95% confidence interval (2.5th and 97.5th percentiles) was reported. If the confidence interval excludes zero, the baseline model consistently outperforms the regularized model; otherwise, the observed difference may not be statistically significant.

## Conclusion

This project applied both regression and classification techniques to analyze student performance. Linear and Ridge Regression were used to predict continuous exam scores, while Logistic Regression classified students into above-median and below-median performance groups. Proper preprocessing, train-test splitting, feature scaling, threshold analysis, regularization, and bootstrap evaluation ensured that the models were trained and evaluated using sound machine learning practices while minimizing data leakage and overfitting.

## part-3 Advanced Modeling

## Task 1 – Default Decision Tree
Description

A Decision Tree classifier was trained using the default parameters provided by scikit-learn. The model was evaluated on both the training and testing datasets using accuracy. Comparing the training and testing accuracy helps identify whether the model is overfitting or generalizing well to unseen data.

## Task 2 – Controlled Decision Tree
Description

A Decision Tree classifier was trained with controlled complexity by setting max_depth=5 and min_samples_split=20. These constraints reduce overfitting by limiting the size of the tree. The training and testing accuracies were compared with the default Decision Tree to observe the effect of regularization.

## Task 3 – Gini vs Entropy
Description

Two Decision Tree classifiers were trained using different splitting criteria: Gini Impurity and Entropy. Their test accuracies were compared to determine whether the choice of criterion significantly affects model performance.

Gini Impurity Formula

Gini=1−∑p
i
2
	​


where p
i
	​

 is the probability of class i.

Entropy Formula

Entropy=−∑p
i
	​

log
2
	​

(p
i
	​

)

where p
i
	​

 is the probability of class i.

A Gini impurity of 0 indicates that all samples in a node belong to a single class, meaning the node is perfectly pure.

## Task 4 – Random Forest
Description

A Random Forest classifier consisting of multiple decision trees was trained to improve predictive performance and reduce overfitting. Model performance was evaluated using training accuracy, testing accuracy, and ROC-AUC. Feature importance scores were extracted to identify which variables contributed most to the prediction.

Feature Importance

Random Forest calculates feature importance by measuring the average reduction in Gini impurity contributed by each feature across all trees in the forest. Features with higher importance have a greater influence on the model's predictions.

Bagging

Random Forest uses bootstrap aggregation (bagging), where each tree is trained on a different random sample of the training data. The predictions from all trees are combined through majority voting, resulting in a more stable and accurate classifier.

## Task 4a – Gradient Boosting
Description

A Gradient Boosting classifier was trained using sequential decision trees. Each new tree attempts to correct the errors made by the previous trees, gradually improving prediction performance. The model was evaluated using training accuracy, testing accuracy, and ROC-AUC.

## Task 4b – Feature Ablation Study
Description

The five least important features identified by the Random Forest model were removed from the dataset. A new Random Forest classifier was trained using the reduced feature set, and its ROC-AUC was compared with the original model. This experiment evaluates whether the removed features contribute meaningful predictive information.

## Task 5 – Cross-Validation
Description

Five-fold stratified cross-validation was performed to compare the performance of Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting using ROC-AUC as the evaluation metric. Cross-validation provides a more reliable estimate of model performance by evaluating each model across multiple training and validation splits.

## Task 6 – Pipeline and GridSearchCV
Description

A machine learning pipeline was constructed using a median imputer, feature scaler, and Random Forest classifier. GridSearchCV was used to evaluate multiple combinations of hyperparameters using five-fold cross-validation. The model with the highest cross-validation ROC-AUC was selected as the final optimized model.

## Task 7 – Learning Curve
Description

The optimized model from Task 6 was trained using increasing portions of the training dataset (20%, 40%, 60%, 80%, and 100%). Training and testing ROC-AUC values were recorded to analyze the model's learning behavior. As the amount of training data increases, the model is expected to generalize better and reduce the gap between training and testing performance.

## Task 8 – Model Serialization
Description

The optimized model was saved using the joblib library and then reloaded from disk. Predictions were made on two sample instances to verify that the saved model can be reused without retraining. Model serialization is an essential step for deploying machine learning models in real-world applications.

## Task 9 – Final Model Comparison
Description

The performance of all classification models developed in this project was summarized and compared using testing accuracy and ROC-AUC. The optimized GridSearchCV model achieved the best overall performance and was selected as the final model because it demonstrated the strongest predictive ability while maintaining good generalization on unseen data.

These descriptions are concise, professional, and suitable for submission as markdown cells in your Jupyter notebook.

## Part 4 – LLM-Powered Feature: Model Prediction Explanation Pipeline
Overview

For Part 4, Track C – Model Prediction Explanation Pipeline was implemented. This feature combines the best-performing machine learning model developed in Part 3 with a Large Language Model (LLM) to generate structured, human-readable explanations for predictions. The pipeline first predicts the student's performance using the trained Random Forest model and then sends the prediction results, probabilities, and feature values to an LLM API to produce a JSON-formatted explanation. JSON schema validation and PII guardrails were implemented to ensure reliable, secure, and structured outputs.

## Task 1 – LLM API Connection

A reusable call_llm() function was implemented using the Python requests library and the OpenRouter Chat Completions API. The API key was securely stored as an environment variable instead of being hardcoded into the notebook. The function constructs the required JSON payload containing the selected model, system prompt, user prompt, temperature, and maximum token limit before sending an HTTP POST request. Error handling was included to detect unsuccessful API responses. The API connection was verified using a simple prompt that returned the word "hello", confirming successful communication with the language model.

## Task 2 – Prompt Design

A zero-shot system prompt was designed to instruct the language model to generate structured JSON explanations based on the student's feature values, predicted class, and prediction probability. The prompt clearly specifies that only valid JSON should be returned and defines the required explanation fields. The temperature parameter was set to 0 to ensure deterministic and reproducible responses. A second experiment using temperature = 0.7 was conducted to compare deterministic outputs with more creative and variable responses.

## Task 3 – Structured Output Handling

A JSON schema was defined to validate every explanation generated by the LLM. After each API call, the returned text was parsed using json.loads() and validated using the jsonschema library. Exception handling was implemented to capture invalid JSON responses or schema validation failures. When validation failed, a fallback JSON object containing null values was returned to maintain a consistent output format.

## Task 4 – Guardrails

A simple privacy guardrail was implemented before every API call using regular expressions. The guardrail checks user inputs for personally identifiable information (PII), including email addresses and phone numbers. If sensitive information is detected, the request is blocked and is not sent to the language model. This prevents accidental disclosure of personal information and demonstrates responsible AI usage.

## Task 5 – End-to-End Demonstration

The complete prediction explanation pipeline was tested using three different student records. For each record, the trained machine learning model predicted the student's class and probability score. These results were then provided to the LLM, which generated structured JSON explanations. Each response was validated against the predefined schema, and the validation results were reported. The complete pipeline successfully demonstrated the integration of machine learning predictions with LLM-generated explanations while maintaining structured outputs and safety guardrails.

## Temperature Comparison

Each of the three sample inputs was evaluated twice using two different temperature settings (0.0 and 0.7). With temperature = 0.0, the LLM consistently produced deterministic and repeatable JSON responses that strictly followed the requested structure. With temperature = 0.7, the responses became more varied in wording and explanation style while still conveying the same prediction. For structured machine learning applications, temperature = 0.0 was selected because it provides greater consistency, reproducibility, and reliable JSON formatting.

## Conclusion

This project successfully integrated a machine learning classifier with a Large Language Model to generate structured explanations for prediction results. The implementation demonstrated secure API usage, prompt engineering, structured JSON validation, privacy guardrails, and reproducible LLM responses. By combining predictive analytics with explainable AI techniques, the final system provides more transparent and user-friendly decision support while ensuring reliability and data privacy.

This README is tailored to Track C and aligns with the assignment requirements shown in your screenshots.