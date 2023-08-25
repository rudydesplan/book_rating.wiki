In order to find the best model, we tried the AutoML feature of Azure Machine Learning tools.

To do so, we first created our workspace and then launched an AutoML task. We fed the task with data coming from the preprocessing steps with the outliers kept. Our settings were the following : automatic validation set creation and random split of the set in 70% for the training set and 30% for the test set.

We got the following results : 