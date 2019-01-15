# Auto Machine Learning Engineering Module

Package includes HyperOpt Hyper-Parameter, sklearn.ensemble algorithm and cross validation accuracy score. This package is also designed to concurrently use parallel processing, data transformation and redimensioning data to test variety of data and algorithm with processing time control. Hyperopt is reported as practically best search comaring to grid search in term of performance.  [Bergstra 2015] "Hyperopt-Sklearn is one of the best-scoring methods...is competitive with similar approaches from the literature.. "

## HyperOPt based parameter setting
Cross Validation Accuracy Score is presented to see gap between training data and test data. 

## Function Interface
MLModelBuilding(_algo, _name, _X, _y, _s, _clfs, _p = None)

## Example:

`clfs = {}` <br/>
`MLModelBuilding('classifier', 'name_of_transformation', X_train, y_train, 0.3, clfs)`

_clfs is dictionary type of data to store calculated sklearn.ensemble object. _X and _y are training data and target data respectively. _s is split percentage of cross validation. _name is data transformation name. _alg is sklearn.ensemble algorithm name. _p defines percentage as list form in [0.9, 0.01]  where training data accuracy is greater than 0.9 and gap between training and test data is less than 0.01. [0.9, 0.01] is default parameter unless otherwise your defined percentage list pass in.

## Parallel Processing and Computation Time Restriction

There is a case that computing time is extremely long especially in large data with thousands of variables. Algorithm computation is slow converged or never stop. However, if data is separable enough to target data, algorithm computation can be completed even with huge amount of data and features. Therefore, set a certain time restriction of processing to run and calculate algorithm in order not to run unpromising algorithm; say 3 minutes time restriction. In other word, for more than 3 minutes computation time we assume algorithm will never be converged and ended. Processing time restriction can be achieved by setting process control in python multiprocessing package.

`from multiprocessing import Manager, Process`<br/>

`manager = Manager()`<br/>
`clfs = manager.dict()`<br/>

`p = Process(target=MLModelBuilding, args=('classifier','name_of_transformation', X_train, y_train, 0.3, clfs)`<br/>
`p.start()     `<br/>
`p.join(180)`<br/>
`p.terminate()`<br/>

p.join(180) defines 180 second. After 180 second, the 'classifier' algorithm is forced to terminate.

## Reference:
Bergstra, James. et. Jul 2015 “Hyperopt: a Python library for model selection and hyperparameter optimization”. Retrieved from http://iopscience.iop.org/article/10.1088/1749-4699/8/1/014008
