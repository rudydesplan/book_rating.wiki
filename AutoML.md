In order to find the best model, we tried the AutoML feature of Azure Machine Learning tools.

To do so, we first created our workspace and then launched an AutoML task. We fed the task with data coming from the preprocessing steps with outliers kept. Our settings were the following : automatic validation set creation and random split of the set between 70% for the training set and 30% for the test set. The metric proposed by azure that fit the best for our task was : the normalized RMSE

The best results came from two ensemble methods : VotingEnsemble and StackEnsemble. The models used to create the ensemble methods were the five that gave the bests results : 
* Random Forest with a MinMaxScaler preprocessor (NRMSE : 0.06112, MAE : 0.20715, RMSE : 0.30561, R2 : 0.19516) with max_features : 0.7 and n_estimators : 25
* Random Forest with a MinMaxScaler preprocessor (NRMSE : 0.061216, MAE : 0.20780, RMSE : 0.30608, R2 : 0.19277) with bootstrap : true, max_features : "sqrt" and n_estimators : 25
* LightGBM with MaxAbsScaler preprocessor (NRMSE : 0.061575, MAE : 0.20283, RMSE : 0.30787, R2 : 0.18066) with "min_data_in_leaf" : 20
*
*