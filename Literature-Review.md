# A Review of The Multilabel Classification and Its Algorithms

```
Can Koral ADALI, Bihter ÖZUÇAK, Miray PADIR, Kardelen YILDIRIM

Department of Computer Engineering, Cankaya University

```
# Abstract

By the development of technology, there are a lot of information on the internet and day-by-day there is huge amount of increase in number. Every information/data needs to be classified by the subject of them. Our research covers what are the types of classification, how to classify them using the multi-label classification algorithms and usage cases of classification. In this paper, we study and mention that we’re going to use word embedding with lda2vec as an algorithm for classifying news text as multi-labels. Moreover, we are going to build a web-interface with PHP so that, user can upload a news text and get the result of it as categories. We identify and state that there are many algorithms and methods can be used for classification.

**Keywords:** Multi-label classification, Multi-class classification classification, word embedding, lda2vec, python

# 1.Introduction

Nowadays, there are a lot of informations on Internet and every information has their own classification which can be related with medical, marketing, news and many more. Every information has and needs some kind of classification and it needs to be classified for quick access and preventing the data loss. The classification has been widely studied and it has more than one way to classify an information with computer which can be generalizable by one main topic which is Machine-learning. 

Based on literature, “Machine-learning systems are used to identify objects in images, transcribe speech into text, match news items, posts or products with users’ interests, and select relevant results of search. Increasingly, these applications make use of a class of techniques called deep learning.” [1] 

This study focuses on news text multilabel classification. News have different subjects and some news can have more than one subject that needs to be classified. So that every news text needs multilabel classification. For our study, we choose using Python language which is mainly used for deep learning. We decided to use Word Embedding with lda2vec which can be done with Python and build a web-interface with PHP which helps user to upload a news text and gets the results.

# 2.What Is Classification, Multiclass And Multilabel Classification?


The classification is a very important topic in data analysis. Every record in a dataset has group of attributes and one of them is class. Classification can be done by creating a model from objects that has been classified. The reason behind this is classifying the unknown objects as right as possible. “There are many classification approaches for extracting knowledge from data such as divide-and conquer [2] and separate-and-conquer [3].” [4]

In machine learning, the multiclass classification is the main problem because application of classification requires a difference between classes and many classes are similar. As an example to this situation can be given as handwritten “character recognition” [5][6], “part-of-speech tagging” [7][8], “speech recognition” [9] and “text categorization” [10][11].

There are three common approaches for multiclass classification. Those are: OvA (One versus all), AvA (All versus all) and WTA (Winner take all). OvA, directly uses binary classifiers to encode and assumes that there is a separator between found class and another classes. AvA, assumes there is a separator between every two classes. “WTA is an expressive classifier [12], it has limited expressivity when trained using the OvA assumption since OvA assumes that each class can be easily separated from the rest.” [13]

Multilabel classification is another very important topic for data analysis which is the main problem under the machine learning branch. “Multi-label classification is nothing but the variants of classification problem in which different target labels should be allocated to every instance. Multi-label classification is different from the multiclass classification. In general, multi-label classification is defined as problem of searching model which maps the input to binary vectors, rather than outputs in scalars.” [14]

There are two methods for solving multilabel classification problem. Those are: problem transformation and algorithm adaptation. “In problem transformation approaches, multi-label classification problem is transformed to binary classification problems set and this can be further processed through single class classifiers. In algorithm adaptation approaches, algorithms are adapted in order to perform the multi-label classification directly.” [14]


# 3.Algorithms of Multi-label Classification 

There are several ways to classify a text with Python language. Those are mainly Word Embedding, Text / NLP, SVM, Deep Neural Networks, BR, CC, CDN and LC. 

1. Word Embedding
   * Count Vectors
   * TF-IDF Vectors
     - Word Level TF-IDF
     - N-gram Level TF-IDF
     - Character Level TF-IDF
   * LDA
   * Word2vec
   * lda2vec
2. Natural Language Processing (NLP)
3. Support Vector Machine (SVM)
4. Deep Neural Networks
   * Convolutional Neural Network (CNN)
   * Recurrent Neural Network (RNN)
   * Long Short Term Model (LSTM)
5. Binary Relevance (BR)
6. Classifier Chains (CC)
7. Conditional Dependency Network (CDN)
8. Label Combination (LC)

These are explained below and have their own code snippet as an example usage of these methods.

## 3.1. Word Embedding

Word embedding most known ways that transform text to numeric symbols. For instance Google, Amazon etc. using word embedding method. According to researches about word embedding :“Word  embeddings  are  global  representations  of word properties learned from the context distribution of words.  Words are usually ambiguous and belong to multiple classes, e.g., multiple part-of-speech tags or multiple meanings.  A good word embedding should represent all information about the word, including its multiple classes. “[15]

### 3.1.1 Count Vectors

Count Vector is a matrix notation of the data set in which each row represents a document from the corpus, where each column represents a term from the corpus and each cell represents the frequency number of a given term in a given document. [17]

### 3.1.2 TF-IDF Vectors

The TF-IDF score represents the importance of the term and the whole corpus. TF-IDF score consists of two periods: the first term the normalized Term Frequency (TF), the second term Inverse Document Frequency (IDF), the logarithm of the number of documents in the corpus is calculated by dividing the number of documents with a specific term. [17]

#### 3.1.2.1 Word Level TF-IDF

Matrix representing tf-idf scores of each term in different documents. [17]

#### 3.1.2.2 N-gram Level TF-IDF

N-grams are the use of N terms. This Matrix represents the tf-idf scores of N-grams. [17]

#### 3.1.2.3 Character Level TF-IDF

The matrix represents the tf-idf points of the character level n-grams in the corpus. [17]

### 3.1.3. LDA

Latent Dirichlet Allocation is the coordinate transformation technique which is the development of principal component analysis.It aims to find a new coordinate system by minimizing the ratio of  (scattering in class)/(scattering between classes). 

### 3.1.4. Word2vec

Word2Vec is an algorithm toolkit that allows you to calculate the distance between words in vector. [18]

### 3.1.5. Lda2vec

Lda2vec designed from word2vec and LDA. The brief explanation about lda2vec from inventor is : “The lda2vec model tries to mix the best parts of word2vec and LDA into a single framework. word2vec captures powerful relationships between words, but the resulting vectors are largely uninterpretable and don't represent documents. LDA on the other hand is quite interpretable by humans, but doesn't model local word relationships like word2vec. We build a model that builds both word and document topics, makes them interpretable, makes topics over clients, times, and documents, and makes them supervised topics.” [17]

Defining the model is simple and quick (code block as showing how it works):

```
model = LDA2Vec(n_words, max_length, n_hidden, counts)
model.add_component(n_docs, n_topics, name='document id')
model.fit(clean, components=[doc_ids])
While visualizing the feature is similarly straightforward:
topics = model.prepare_topics('document_id', vocab)
prepared = pyLDAvis.prepare(topics)
pyLDAvis.display(prepared)
```

### 3.1.6. Binary Relevance 

“Employing independent classifiers in a series of various decisions is the continuation to the single label problem. In the multi-label literature, this approach often called binary relevance for case of binary labels. Binary Relevance (BR) is a well-known and the most popular transformation method that learns q binary classifiers; one for each possible labels in L. As illustrated in Figure 1a, BR converts a multi-label classification problem into several different single-label binary classification problems according to the one vs. all strategy. Each binary classifier is responsible for predicting the association of a single label [18].” [19]

### 3.1.7. Classifier Chains

“J. Read et al. [20] proposed Classifier Chains (CC) that contains q binary classifiers like BR, but includes previous predictions as feature attributes. Classifiers are connected along a chain where each classifier deals with the binary relevance problem associated with label L, see Figure 1 (b). The attribute space of each link in the chain is extended with the 0/1 label relevance of all previous classifiers; therefore building a classifier chain. This method improves prediction performance and can be applied with any type of base classifier.” [19]

### 3.1.8. Conditional Dependency Network

“Conditional Dependency Network (CDN) is a fully connected bidirectional graphical model, which ensures an intuitive representation for the dependencies between multiple label variables, and a well-integrated structure for efficient model training using binary classifiers and label predictions using Gibbs sampling inference [19]. CDN can effectively exploit the label dependency to improve multi-label classification performance. Moreover, it allows a very simple training procedure, while its representation naturally facilitates a simple Gibbs sampling inference on the test instances. It can also incorporate a wide range of simple classification algorithms, including both probabilistic classifiers and non-probabilistic classifiers. The graphical model of CDN was represented on Figure 1 (d).” [19]

### 3.1.9. Label Combination or Label Powerset

“Label Combination (LC) is an alternative paradigm to BR (Binary Relevance) method, is also known as “Label Power set” [20]. LC uses all label sets as single labels, i.e. each label set becomes a single class label within a single label problem. Therefore, the set of single labels represents all different label subsets in the multilabel training data. As a graphical model for this approach was illustrated by Figure 1 (c).” [19]

[[https://github.com/cka-14/Tables-Figures/blob/master/Screenshot_1.png|alt=Several multi-label methods depicted as directed/undirected graphical models]]

**Figure 1:** Several multi-label methods depicted as directed/undirected graphical models [21,22]

[[https://github.com/cka-14/Tables-Figures/blob/master/Screenshot_2.png|alt=Comparison of several multi-label classification methods]]

**Table 1:** Comparison of several multi-label classification methods [19]

[[https://github.com/cka-14/Tables-Figures/blob/master/lda2vec_network_publish_text.gif|alt=Lda2vec Explanation]]

**Figure 2:** Lda2vec Explanation [19]

## 3.2. Natural Language Processing (NLP)

The main idea of this engineering discipline is interested with the design and realization of computer systems, which is to analyze,understand,interpret and produce a natural language.For now this is subcategory of artificial intelligence especially deep learning have affected the machine learning and linguistics.

## 3.3. Support Vector Machine (SVM) 

Support vector machine (SVM), is a very simple and effective methods used in classification. The aim is to obtain the optimal separation hyperplane that will separate the classes from each other. In other words, it is to maximize the distance between support vectors of different classes. Laura A. explained in the article: “SVM is a machine learning method built on strong statistical theories. SVMs are a new technique suitable for binary classification tasks, which is related to and contains elements of non-parametric applied statistics, neural networks and machine learning.” [23] However, this method, which has been used since the 90s is not going to be among the methods we will use because it is old.

## 3.4. Deep Neural Networks

###  3.4.1 Convolutional Neural Network (CNN)

Convolutional neural (CNN) algorithm be inspired from animal eyes. It is type of Multi Layer Perceptron-MLP. CNN algorithms are applied in many different fields such as natural language processing (NLP), biomedical, especially in the field of image and sound processing. 

### 3.4.2 Recurrent Neural Network (RNN)

“The main idea of RNN is use repetitive information.In RNN we think that all inputs or outputs are independent of each other. RNNs are called recurrent because the output depends on previous calculations.And this shows we can think that they have memory.”[24]

### 3.4.3 Long Short Term Model (LSTM)

Long Short Term Memory- LSTM is a new type of RNN that can learn long-term dependencies. And it called LSTM for prevent to long term dependencies problems. LSTM ability to memories what have been learned up to now.

[[https://github.com/cka-14/Tables-Figures/blob/master/Ekran%20Resmi%202018-11-06%2023.10.11.png|alt=Comparison of models]]

**Figure 3:** Comparison of models

# 4. TOOLS

## 4.1. Scikit-Learn

### 4.1.1. Classifiers Training

#### 4.1.1.1. Pipeline

“Scikit-learn provides a pipeline utility to help automate machine learning workflows. Pipelines are very common in Machine Learning systems, since there is a lot of data to manipulate and many data transformations to apply. So user can utilize pipeline to train every classifier.” [25]

#### 4.1.1.2. OneVsRest multi-label strategy

“The Multi-label algorithm accepts a binary mask over multiple labels. The result for each prediction will be an array of 0s and 1s marking which class labels apply to each row input sample.” [25]

#### 4.1.1.3. Naive Bayes

“OneVsRest strategy can be used for multi-label learning, where a classifier is used to predict multiple labels for instance. Naive Bayes supports multi-class, but we are in a multi-label scenario, therefore, we wrap Naive Bayes in the OneVsRestClassifier.” [25]

```
# Define a pipeline combining a text feature extractor with multi lable classifier
NB_pipeline = Pipeline([
               ('tfidf', TfidfVectorizer(stop_words=stop_words)),
               ('clf', OneVsRestClassifier(MultinomialNB(
                   fit_prior=True, class_prior=None))),
           ])
for category in categories:
   print('... Processing {}'.format(category))
   # train the model using X_dtm & y
   NB_pipeline.fit(X_train, train[category])
   # compute the testing accuracy
   prediction = NB_pipeline.predict(X_test)
   print('Test accuracy is {}'.format(accuracy_score(test[category], prediction)))

```
**Results Based on referenced database** [26]: 

```
... Processing toxic
Test accuracy is 0.9191401279933155
... Processing severe_toxic
Test accuracy is 0.9900112041626312
... Processing obscene
Test accuracy is 0.9514802787747584
... Processing threat
Test accuracy is 0.9971135038644866
... Processing insult
Test accuracy is 0.9517271501547694
... Processing identity_hate
Test accuracy is 0.9910556600011394
```

#### 4.1.1.4. LinearSVC

```
SVC_pipeline = Pipeline([
               ('tfidf', TfidfVectorizer(stop_words=stop_words)),
               ('clf', OneVsRestClassifier(LinearSVC(), n_jobs=1)),
           ])
for category in categories:
   print('... Processing {}'.format(category))
   # train the model using X_dtm & y
   SVC_pipeline.fit(X_train, train[category])
   # compute the testing accuracy
   prediction = SVC_pipeline.predict(X_test)
   print('Test accuracy is {}'.format(accuracy_score(test[category], prediction)))
```
**Results Based on referenced database** [26]: 

```
... Processing toxic
Test accuracy is 0.9599498661197516
... Processing severe_toxic
Test accuracy is 0.9906948479842003
... Processing obscene
Test accuracy is 0.9789019920621356
... Processing threat
Test accuracy is 0.9974173455629617
... Processing insult
Test accuracy is 0.9712299891756395
... Processing identity_hate
Test accuracy is 0.9919861752027194
```

#### 4.1.1.5. Logistic Regression

```
LogReg_pipeline = Pipeline([
               ('tfidf', TfidfVectorizer(stop_words=stop_words)),
               ('clf', OneVsRestClassifier(LogisticRegression(solver='sag'), n_jobs=1)),
           ])
for category in categories:
   print('... Processing {}'.format(category))
   # train the model using X_dtm & y
   LogReg_pipeline.fit(X_train, train[category])
   # compute the testing accuracy
   prediction = LogReg_pipeline.predict(X_test)
   print('Test accuracy is {}'.format(accuracy_score(test[category], prediction)))
```
**Results Based on referenced database** [26]: 

```
... Processing toxic
Test accuracy is 0.9548415275641391
... Processing severe_toxic
Test accuracy is 0.9910556600011394
... Processing obscene
Test accuracy is 0.9761104464573956
... Processing threat
Test accuracy is 0.9973793653506523
... Processing insult
Test accuracy is 0.9687612753755294
... Processing identity_hate
Test accuracy is 0.991758293928863
```

## 4.2. StarSpace 

StarSpace is an ambitious model that aims to solve issues related to the extensive asset embedding. Created by Facebook AI Research (FAIR) and open source. it’s expands on FAIR’s previous text embedding library fastText. StarSpace intends to be a straight-forward and efficient strong baseline, that is, the first model you’d train for a new dataset or a new problem.Because FastText does not fully support the multi-tagged classification, StarSpace can be a good alternative. In addition, StarSpace's documentation is not very comprehensive. This is the reason why this article is written first.[27]

# 5. Related Studies/Works About Multi-label Classification

## 5.1. News Text

In this study, they found a solution to the language problem which is one of the problems of text classification. Generally developed solutions have been in English. There are not many studies on Arabic texts. Therefore, they have worked on Arabic text classification. This study talks about three According to Mohammed A., there is three popular techniques deploy to classify data. “These three well-known techniques are applied on Arabic data set. A comparative study is made between these three techniques. Also this study used fixed number of documents for all categories of documents in training and testing phase. The result shows that the Support Vector machine gives the best results.” [28] Thanks to this work, we can see that Support Vector Machine (SVM) is an old but still used method.

In another study about news classification of Van Meeuwen et al ,ASD Media searches for a solution to classify news and articles from two different datasets. They explain their goal as follows: “The goal is to find out if it’s possible to use a machine learning (ML) approach to TC to construct a classification system that can be used in a semi-automatic setting. Two main challenges of the cases are that news articles are potentially labeled with multiple categories (multi-label) and the dataset is very imbalanced.” [29]

According to ASM media, they used two different data sets whose names were 'ASD' and 'GEW'. Also  The ‘ASD’ dataset holds news articles which is more multi- label and also around 4.3 times larger than the ‘GEW’ dataset. “Each news article can be labeled with multiple categories, thereby making it a multi-label text classification (MTC) problem. This makes it a more challenging problem than single-label classification (SC) problems.”[29] The aim of this exploration is to figure out if it’s possible to design a classification system that can classify these news articles with rational performance. “For analytical purposes we restricted ourselves to classifiers which are easy to interpret by humans and therefore decided to use Decision Trees (DTs). We experimented with various settings and techniques to find out which setup for a classification system is the best suited for each dataset.” [29] After the experiments using two sets of data, they selected the best performance. But then they continued to take a look at the two techniques that caused them trouble: the classifier chains (CC) and the hierarchical top-down classification (HTC). “We found out that including the source of a news article as a feature for our DT learning algorithm was not a trivial task. There are many different sources which occur with a very low frequency in the dataset, each source having news articles labeled with different categories. For one dataset, the ‘GEW’ dataset, including the source as a nominal (categorical) feature, improved the performance. However for the other dataset, the ‘ASD’ dataset, the performance decreased. The ‘GEW’ dataset has one single source which covered around 40% of the data.” [29]

In study of Hu et al. ,their aim is :”We propose a hierarchical feature extraction model (HFEM) for multi-label mechanical patent classification, which is able to capture both local features of phrases as well as global and temporal semantics.” [30]

According to this study ,hyper-parameters for baseline methods are listed in Table 4. “For each baseline method, the training epoch was fixed to 40, and the number of input words was set to 150 when only taking one section from the entire patent document. The number was set to 600 when the entire text was used by the model, and finally, a fully-connected layer with sigmoid activation function was connected to 96 categories from the IPC label matrix.”[30]

[[https://github.com/cka-14/Tables-Figures/blob/master/tablesmt.jpg|alt=Hyper-parameters for baseline methods]]

**Table 2:** Hyper-parameters for baseline methods

“In addition, report the performance of these four models for nine evaluation indicators in Table 5. HFEM obtained the best performance in predicting one label for each patent document as well as in predicting ﬁve and ten labels. The experimental results demonstrate and verify the feasibility and effectiveness of our HFEM model for mechanical patent classiﬁcation.”[30]



[[https://github.com/cka-14/Tables-Figures/blob/master/table2.png|alt=Results of various models using the narrative text as input]]

**Table 3:** Results of various models using the narrative text as input

# 6. Conclusion
In this project, we talked about how to classify text documentation. And researches shows that there are several ways to classify text documentation. These methods based on machine learning, semantic processing, word2vec. But recently deep learning methods getting more affected the works. In developing world, methods getting old too fast. All developer’s decreasing problems with a new method. As a result of this researches we will use lda2vec and word embedding algorithms. These are the best algorithms and minimize the risks for multi-label classification.

# 7. References
1. LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. nature, 521(7553), 436.
2. J.R. Quinlan. Generating production rules from decision trees. In Proceedings of the lOth Int. Joint Conferences on Artificial Intelligence, pp. 304-307, Morgan Kaufmann, 1987 
3. J. Furnkranz. Separate-and-conquer rule learning. Technical Report TR-96-25, Austrian Research Institute for Artificial Intelligence, Vienna, 1996. 
4. Thabtah, F., Cowling, P., & Peng, Y. (2005, January). MCAR: multi-class classification based on association rule. In Computer Systems and Applications, 2005. The 3rd ACS/IEEE International Conference on (p. 33). IEEE.
5. D. Lee and H. Seung. Unsupervised learning by convex and conic coding. In Michael C. Mozer, Michael I. Jordan, and Thomas Petsche, editors, Advances in Neural Information Processing Systems, volume 9, page 515. The MIT Press, 1997.
6. Y. Le Cun, B. Boser, J. Denker, D. Hendersen, R. Howard, W. Hubbard, and L. Jackel. Backpropagation applied to handwritten zip code recognition. Neural Computation, 1:pp 541, 1989.
7. E. Brill. Some advances in transformation-based part of speech tagging. In AAAI, Vol. 1, pages 722–727, 1994.
8. Y. Even-Zohar and D. Roth. A sequential model for multi class classification. In EMNLP-2001, the SIGDAT Conference on Empirical Methods in Natural Language Processing, pages 10–19, 2001.
9. F. Jelinek. Statistical Methods for Speech Recognition. The MIT Press, Cambridge, Massachusetts, 1998
10. C. Apte, F. Damerau, and S. M. Weiss. Automated learning of decision rules for text categorization. Information Systems, 12(3):233–251, 1994. 
11. I. Dagan, Y. Karov, and D. Roth. Mistake-driven learning in text categorization. In EMNLP-97, The Second Conference on Empirical Methods in Natural Language Processing, pages 55–63, 1997.
12. W. Maass. On the computational power of winner-take-all. Neural Computation, 12(11):2519–2536, 2000
13. Har-Peled, S., Roth, D., & Zimak, D. (2003). Constraint classification for multiclass classification and ranking. In Advances in neural information processing systems (pp. 809-816).
14. Khade, S. R., & Balwan, S. R. (2017). Study and Analysis of Multi-Label Classification Methods in Data Mining. International Journal of Computer Applications, 159(9)..
15. Yaghoobzadeh, Y., Kann, K., & Schütze, H. (2018). Evaluating Word Embeddings in Multi-label Classification Using Fine-grained Name Typing. arXiv preprint arXiv:1807.07186
16. https://www.analyticsvidhya.com/blog/2018/04/a-comprehensive-guide-to-understand-and-implement-text-classification-in-python/
17. https://github.com/cemoody/lda2vec
18. A. Clare and R. D. King, “Knowledge Discovery in Multi-Label Phenotype Data,” in: Lecture Notes in Computer Science. Springer,2001.
19. Ceylan, Z., & Pekel, E. (2017). Comparison of Multi-Label Classification Methods for Pre Diagnosis of Cervical Cancer. International Journal of Intelligent Systems and Applications in Engineering, 5(4), 232-236.
20. G. Tsoumakas and I. Vlahavas, “Random k-labelsets: an ensemble method for multi-label classification, “ in: Proceedings of the 18th European conference on Machine Learning, 2007, pp. 406–417.
21. J. Read, L. Martino, and J. Hollmén, “Multi-label methods for prediction with sequential data,” Pattern Recognition, vol. 63, pp.45-55, 2017
22. J. Read et al., “Scalable multi-output label prediction: From classifier chains to classifier trellises,” Pattern Recognition, vol. 48,no.6, pp. 2096-2109, 2015.
23. Auria, L., & Moro, R. A. (2008). Support vector machines (SVM) as a technique for solvency analysis.
24. WILDML,”Artificial Intelligence, Deep Learning, and NLP,”[Online]. Available: http://www.wildml.com/2015/09/recurrent-neural-networks-tutorial-part-1-introduction-to-rnns/ [Accessed 06 November 2018]
25. Towards Data Science,2018[Online].Available: https://towardsdatascience.com/multi-label-text-classification-with-scikit-learn-30714b7819c5 [Accessed 06 November 2018]
26. Kaggle,2018,[Online].Available: https://www.kaggle.com/jhoward/nb-svm-strong-linear-baseline/data [Accessed 06 November 2018]
27. Towards Data Science,2018[Online]. Available: https://towardsdatascience.com/learning-note-starspace-for-multi-label-text-classification-81de0e8fca53 [Accessed 06 November 2018].
28. Mohammad, A. H., Alwada’n, T., & Al-Momani, O. (2018). Arabic text categorization using support vector machine, Naïve Bayes and neural network. GSTF Journal on Computing (JoC), 5(1).
29. van Meeuwen, F. W. (2013). Multi-label text classi? cation of news articles for ASDMedia (Master's thesis).
30. Hu, J., Li, S., Hu, J., & Yang, G. (2018). A Hierarchical Feature Extraction Model for Multi-Label Mechanical Patent Classification. Sustainability, 10(1), 219.
