# Data Transformation and Feature Extraction 
## Recursively apply data transformation to feature extraction to generate new dimentional projection data .   

Classification attempts to separate group but given data is not always separable. We expect binary classification "responded" or "not responded" output separable by given input data. In many case, however, many "responded" or "not responded" data are overlapped, not easily segregated nor intuitively grouping into two segmentations. After all, unprepared data and running model on that result in extremely slow processing or even worse never ending computation, or not very accurate or unreliable model outcome. Preprocessing data is one of most important step in data cleansing stage. Preprocessing data in discussion here is to do data transformation, coordinator projection, distance based grouping and so on and combination of all those combinations to perform brute-force trial to generate many 2 dimensional plots. PCA is mostly used to rotate data coordination to generate new data as components. Clearly 2 dimensions may have risk to lose information. This is true for other algorithms but most important top 2 components will give some big picture to select correct methodology on my ambitious assumption. I also expect clearly formed segmentation improves ML model accuracy.   

Here is some discussion and experiment based paper of impact of PCA as preprocessing data for ML.

**[EngrStudent et, 2013]**
“..but in practice it improves rate of training, simplifies the required neural structure to represent the data, and results in systems that better characterize the "intermediate structure" of the data instead of having to account for multiple scales - it is more accurate.”
“Removing directions with non-representative corresponding correlation is like removing noise. You will only keep significant datas.”

**[Howley, 2006]**
“PCA method improves the performance of machine learning when dealing with high dimensional data. Furthermore, through the use of PCA, these low errors were achieved despite a major reduction of the data;”

**[Novakovic, 2011]**
“The results demonstrated that the elimination of correlated information in the sample data by way of the PCA method improved Naive Bayes and RBF network classification performance…. classifiers significantly improved the classification accuracy”

**[Popelínský, 2000]**
“Adding principal components to the original dataset results in a significant decrease in error rate without significantly increasing the required time;
Complexity of hypothesis does not increase.”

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

  

## Reference:
EngrStudent et, 2013, April 13. “How does PCA improve the accuracy of a predictive model?”. Retrieved from https://stats.stackexchange.com/questions/55034/how-does-pca-improve-the-accuracy-of-a-predictive-model

Howley, Tom. et. 2006, September. “The Effect of Principal Component Analysis on Machine Learning Accuracy with High Dimensional Spectral Data”. Retrieved from http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.74.8032&rep=rep1&type=pdf

Novakovic, Jasmina. et. 2011 “Classification Performance Using Principal Component Analysis and Different Value of the Ratio R”. Retrieved from http://www.univagora.ro/jour/index.php/ijccc/article/viewFile/2180/678
 
Popelínský, Lubos. et. 2000 “The Principal Components Method as a Pre-processing Stage for Decision Tree Learning”. Retrieved from 
http://eric.univ-lyon2.fr/~pkdd2000/Download/WS1_10.pdf

## Screen Shot:

![](https://github.com/akaicomet/Portuguese-Bank-Marketing/blob/master/img/img2.png)

