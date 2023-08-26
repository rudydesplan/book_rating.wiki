**Evaluation metrics:**

* Root Mean Square Error RMSE: 
RMSE is the square root of the MSE which is the average of the squared differences between predicted and actual values. It penalizes large errors more heavily, making it sensitive to outliers.

* Mean Absolute Error MAE: MAE is the average of the absolute differences between predicted and target values. It provides a more intuitive sense of the average prediction error but doesn't penalize outliers as heavily as RMSE.

* R-squared (Coefficient of Determination): R2 is a statistical metric used to assess the goodness of fit of a model. The value of R2 lies between 0 to 1, where the value of one means the model perfectly fits the data and there is no difference between the predicted value and actual value. However, the value of zero means the model does not learn any relationship between the target values and the input features.

**Models:**

To solve this regression task, we used the following models: 

* Linear regression: We started first with linear regression because it is a simple and interpretable model. Linear regression helps us to understand the relationship between the input features and the target variable, whether it is linear or non-linear. 
* Then we tried Decision Trees and Random Forest because they are good for capturing non-linear relationships and interactions.
* We also tried Gradient Boosting algorithms (XGBoost, Explainable Boosting EBM, and Adaboost) because they are powerful for improving predictive performance.

**Discussion:**

After implementing the previous models, linear regression gave a very low R2 (around 0.05) which means the model fit the data very poorly. Decision tree and Random forest gave good results on training data but not on testing which means we have an over-fitting. In other words, the models are too complex, they are fitting the training data very well but are not able to generalize to new unseen data. Boosting models were better regarding generalization but nevertheless, we still had a bit of over-fitting. Moreover, to further study the generalization ability of each model on unseen data, we tried k-fold Cross-Validation using cross_validate function from scikit-learn library. Finally, to reduce the gap between the training and the testing, we fine-tuned the hyperparameters using the Grid Search technique. XGBoost was the best model with RMSE = 0.3, MAE = 0.19, and R2 = 0.3. 


