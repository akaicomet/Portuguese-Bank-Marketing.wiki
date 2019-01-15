# Recursive Feature Elimination and Cross-validated selection (RFEC) with sets of learning classifier and data transformation.

RFEC is a python feature engineering variable selection package where Recursive Feature Elimination (RFE) algorithm is performed with cross validation to justify selection. Starting with full set of variables, eliminate a variable one by one to check accuracy score. feature_importance_RFECV is a wrapper function using Python RFEC to pass predefined learning classifier or your supervised algorithm and set of built-in data transformation scaling or yours and to generate accuracy scoring and support counts of variable selection. The very last chart is grand total of support counts of variable selection.

## Default Classifier Set:
## ML ier Algorithms used for RFECV variable selection:
`feature_importance_models = [`</br>

`['AdaBoost',AdaBoostClassifier(random_state=0)],`</br>

`['ExtraTrees',ExtraTreesClassifier(random_state=0)],`</br>

`['GradientBoosting',GradientBoostingClassifier(random_state=0)],`</br>

`['RandomForest',RandomForestClassifier(random_state=0)],`</br>

`['DecisionTree',DecisionTreeClassifier(random_state=0)],`</br>

`['LogisticRegression',LogisticRegression(random_state=0)]`</br>

`]`</br>

## Default Data Transformation Scaling:
### Scaling Algorithms: 
`scalers = {`</br>

`'KernelCenterer': KernelCenterer(),`</br>

`'MinMaxScaler': MinMaxScaler(),`</br>

`'Normalizer': Normalizer(),`</br>

`'RobustScaler': RobustScaler(),`</br>

`'StandardScaler': StandardScaler(),`</br>

`'PowerTransformer':PowerTransformer(),`</br>

`'QuantileTransformer':QuantileTransformer()`</br>

`}`</br>
  
## Screen Shot:

![](https://github.com/akaicomet/Portuguese-Bank-Marketing/blob/master/img/img1.png)