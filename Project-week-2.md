## Main activities

### Tweaking the data, engineering features
* Separate columns for each embarked location ensures there is no interference
* Remove feature is_alone since it had no significant impact on the result
* Create separate columns for each embarkation location to prevent interference from their numeric value, this had a positive effect on both accuracy and f1-score.
* Create new value in 'sex' column for children, since they had a higher survival chance regardless of gender.
* Consider different approaches to filling in missing values in the 'age' and 'embarked'. Adding people with unknown age into the most common age grouping yields the best results. There were only a few missing 'embarked' entries so these were also added to the most common group 'S'.
 
### Trying out different classifiers to compare to xgboost
* Support vector classifier
* Logistic regression
* K-nearest neighbors
* Random Forest
* Extra Trees

All other algorithms except for Random Forest performed significantly worse than Xgboost, without tuning any parameters. The Random Forest sometimes showed better results than xgboost but was more inconsistent, we decided to keep using xgboost to see how much we can improve the performance.

### Tuning the xgboost classifier
* Finding the best value for cross validation, improving f1-score and test accuracy.

### Get started on the final report