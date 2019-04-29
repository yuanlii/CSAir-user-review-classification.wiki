Welcome to the CSAir_user_review_classification wiki!

## Methods tried
### supervised method tried
* vectorized method: use sklearn multi-class classifier to directly predict for 10 class labels
* build 10 separate classifiers for each class label, using logistic regression and Multinomial Naive Bayes
* word2vec + Neural Network: used 百度百科 word2vec pre-trained model to build word embedding, and feed into CNN
  * files: word2vec_v2.1.ipynb
* _(TODO)_ : get the AUC_ROC scores of each method tried

### semi-supervised method tried
* using sklearn label propagation, based on all labeled data and 5000 unlabeled data
  * applied kernel = knn and kernel = rbf (with prediction result output as csv file in res folder)
* files: 
  * semi_supervised.ipynb => kernel = 'knn'
  * semi_supervised.ipynb => kernel = 'rbf'

### unsupervised method tried
Plot the kmeans clustering results(by initializing 10 groups), after applied PCA and get two principal components. The diagram shows that kmeans clustering cannot very well capture the boundary of data.
![kmeans clustering result](https://github.com/yuanlii/CSAir_user_review_classification/blob/master/images/clustering_kmeans.png)
* files:
    * semi_supervised_v3.ipynb => plot clustering into 2-d 

* _(TODO)_: 
  * applied other clustering methods, one assumption is that k-means is most suitable for linear clustering, and hard for it to handle non-linear separation; so far trying Spectral Clustering, yet it takes too long to run
  * plot T-SNE: yet it takes too long to run

## Methods to try
* Doc2Vec
* try [**Collaborative Filtering**](https://www.analyticsvidhya.com/blog/2016/06/quick-guide-build-recommendation-engine-python/) for semi-supervised learning
* use own data to train **fasttext** or **word2vec** => feed into neural network
* implement **cross validation** => see if performance improve?
* continue work on **semi-supervised** learning for label propagation
* plot **Precision-Recall Curves** for word2vec vectorized method & 10 separate classifiers => [reference](https://towardsdatascience.com/machine-learning-multiclass-classification-with-imbalanced-data-set-29f6a177c1a) 