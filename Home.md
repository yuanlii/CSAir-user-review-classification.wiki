Welcome to the CSAir_user_review_classification wiki!

## Methods tried
### supervised method tried
* vectorized method: use sklearn multi-class classifier to directly predict for 10 class labels
* build 10 separate classifiers for each class label, using logistic regression and Multinomial Naive Bayes
  * implement GridSearch CV() for each label class, i.e., for each label class, it shares the same modeling method, such as Logistic Regression(), SVC(), etc., yet have different hyper parameters which would generate the best performance in each label class. So far, the best performance is SVC, with 52% accuracy. _(updated: 05/03/2019)_
     * file: multi_class_CV_svc.ipynb
  * TODO: implement Cross validation on vectorized method
     * file: set_manual_threshold_v5.2.ipynb

* word2vec + Neural Network: used 百度百科 word2vec pre-trained model to build word embedding, and feed into CNN
  * files: word2vec_v2.1.ipynb
* _(TODO)_ : 
  * get the AUC_ROC scores of each method tried
  * use random embedding for word not exists in the pre-trained model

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
* FastText:
  * file: fastText.ipynb
  * pre-trained model path: codes/fasttext_train_data/model.bin => using ~6400 user reviews (labeled + 5000 unlabeled)
  * pre-trained model above has poor performance (✅)
     * try using pre-trained model downloaded from [official page](https://fasttext.cc/docs/en/crawl-vectors.html) 
     * (todo: screenshot)


* try [**Collaborative Filtering**](https://www.analyticsvidhya.com/blog/2016/06/quick-guide-build-recommendation-engine-python/) for semi-supervised learning
* use own data to train **fasttext** or **word2vec** => feed into neural network
* implement **cross validation** => see if performance improve?
* continue work on **semi-supervised** learning for label propagation
* plot **Precision-Recall Curves** for word2vec vectorized method & 10 separate classifiers => [reference](https://towardsdatascience.com/machine-learning-multiclass-classification-with-imbalanced-data-set-29f6a177c1a) 
* add information from **Knowledge graph**

## MISC
* TODO:
  * fix unlabeled data preprocessing => still observe non-Chinese characters

## Resources backup
### 中文语料库
* [(译)吊炸天的中文自然语言处理工具和语料库介绍](https://mlln.cn/2018/06/02/[%E8%BD%AC]%E5%90%8A%E7%82%B8%E5%A4%A9%E7%9A%84%E4%B8%AD%E6%96%87%E8%87%AA%E7%84%B6%E8%AF%AD%E8%A8%80%E5%A4%84%E7%90%86%E5%B7%A5%E5%85%B7%E5%92%8C%E8%AF%AD%E6%96%99%E5%BA%93%E4%BB%8B%E7%BB%8D/)
  * 介绍各种中文语料库
* [SentiBridge](https://github.com/rainarch/SentiBridge)
  * 关于点评资料

