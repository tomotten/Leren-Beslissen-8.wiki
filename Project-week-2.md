## Main activities

### Tweaking the data, engineering features
* Separate columns for each embarked location ensures there is no interference
* Remove feature is_alone since it had no significant impact on the result


### Trying different algorithms to compare to xgboost
* Support vector classifier
* Logistic regression
* K-nearest neighbors
* Random Forest
All other algorithms except for Random Forest performed significantly worse than Xgboost, without tuning any parameters. The Random Forest sometimes showed better results than xgboost but was more inconsistent, we decided to keep using xgboost to see how much we can improve the performance.

### Tuning the xgboost classifier
* Finding the best value for cross validation, f1-score and test accuracy.
* Tuning parameters for the model: 

### Create and tune more features from the data
* Create separate columns for each embarkation location
* 

### Get started on the final report