Task 1 – Default Decision Tree
Description

A Decision Tree classifier was trained using the default parameters provided by scikit-learn. The model was evaluated on both the training and testing datasets using accuracy. Comparing the training and testing accuracy helps identify whether the model is overfitting or generalizing well to unseen data.

Task 2 – Controlled Decision Tree
Description

A Decision Tree classifier was trained with controlled complexity by setting max_depth=5 and min_samples_split=20. These constraints reduce overfitting by limiting the size of the tree. The training and testing accuracies were compared with the default Decision Tree to observe the effect of regularization.

Task 3 – Gini vs Entropy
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

Task 4 – Random Forest
Description

A Random Forest classifier consisting of multiple decision trees was trained to improve predictive performance and reduce overfitting. Model performance was evaluated using training accuracy, testing accuracy, and ROC-AUC. Feature importance scores were extracted to identify which variables contributed most to the prediction.

Feature Importance

Random Forest calculates feature importance by measuring the average reduction in Gini impurity contributed by each feature across all trees in the forest. Features with higher importance have a greater influence on the model's predictions.

Bagging

Random Forest uses bootstrap aggregation (bagging), where each tree is trained on a different random sample of the training data. The predictions from all trees are combined through majority voting, resulting in a more stable and accurate classifier.

Task 4a – Gradient Boosting
Description

A Gradient Boosting classifier was trained using sequential decision trees. Each new tree attempts to correct the errors made by the previous trees, gradually improving prediction performance. The model was evaluated using training accuracy, testing accuracy, and ROC-AUC.

Task 4b – Feature Ablation Study
Description

The five least important features identified by the Random Forest model were removed from the dataset. A new Random Forest classifier was trained using the reduced feature set, and its ROC-AUC was compared with the original model. This experiment evaluates whether the removed features contribute meaningful predictive information.

Task 5 – Cross-Validation
Description

Five-fold stratified cross-validation was performed to compare the performance of Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting using ROC-AUC as the evaluation metric. Cross-validation provides a more reliable estimate of model performance by evaluating each model across multiple training and validation splits.

Task 6 – Pipeline and GridSearchCV
Description

A machine learning pipeline was constructed using a median imputer, feature scaler, and Random Forest classifier. GridSearchCV was used to evaluate multiple combinations of hyperparameters using five-fold cross-validation. The model with the highest cross-validation ROC-AUC was selected as the final optimized model.

Task 7 – Learning Curve
Description

The optimized model from Task 6 was trained using increasing portions of the training dataset (20%, 40%, 60%, 80%, and 100%). Training and testing ROC-AUC values were recorded to analyze the model's learning behavior. As the amount of training data increases, the model is expected to generalize better and reduce the gap between training and testing performance.

Task 8 – Model Serialization
Description

The optimized model was saved using the joblib library and then reloaded from disk. Predictions were made on two sample instances to verify that the saved model can be reused without retraining. Model serialization is an essential step for deploying machine learning models in real-world applications.

Task 9 – Final Model Comparison
Description

The performance of all classification models developed in this project was summarized and compared using testing accuracy and ROC-AUC. The optimized GridSearchCV model achieved the best overall performance and was selected as the final model because it demonstrated the strongest predictive ability while maintaining good generalization on unseen data.

These descriptions are concise, professional, and suitable for submission as markdown cells in your Jupyter notebook.