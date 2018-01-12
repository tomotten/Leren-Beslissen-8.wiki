# Main activities

* Analyzing the data

Our dataset consists of a csv file containing information about passengers on board the Titanic when it sank. There are 10 different features for each passenger such as age, ticket fare, sex and if they survived the disaster. 
To get a better idea of the data several visualizations can be made. Comparing each of the different features against the survival of the passengers reveals which features might have had a significant impact, for instance the survival rate of women is much higher than that of men.
Another method is to find relationships between other features, this can be done using a correlation matrix where item (x,y) is the correlation between row x and column y. Using the Pearson method, this number is between 0 and 1 if there is a positive correlation (higher x means higher y) or it is between 0 and -1 if there is a negative correlation (higher x means lower y), if it is 0 there is no correlation.

* Cleaning the data

Before the data can be modeled all contents need to in a usable (numeric) form, to achieve this we have done the following:
1. Change values of 'male' and 'female' in the 'sex' feature to '1' and '0', respectively.
2. Categorize age into groups.
3. Assign people with missing 'age' data to the most common group.
4. Assign people with missing 'embarked' data to the most common group.

* Creating additional features from the data

These are new features we found useful to create:
1. 'familysize': sum of the 'sibspouse' and 'parchild' category
2. 'Deck': the letter showing which deck this passenger was on if he/she had a cabin.

* Compare the performance of different algorithms

1. sklearn svm
2. xgboost is based on decision trees, it optimizes decision trees by 'pruning' at each step of the algorithm - discarding branches where the information gained is lower than a certain threshold.