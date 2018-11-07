# A Review of The Multilabel Classification and Its Algorithms

```
Can Koral ADALI, Bihter Özuçak, Miray Padır, Kardelen Yıldırım

Department of Computer Engineering, Cankaya University

```
# Abstract

By the development of technology, there are a lot of information on the internet and day-by-day there is huge amount of increase in number. Every information/data needs to be classified by the subject of them. Our research covers what are the types of classification, how to classify them using the multi-label classification algorithms and usage cases of classification. In this paper, we study and mention that we’re going to use word embedding with lda2vec as an algorithm for classifying news text as multi-labels. Moreover, we are going to build a web-interface with PHP so that, user can upload a news text and get the result of it as categories. We identify and state that there are many algorithms and methods can be used for classification.

**Keywords:** Multi-label classification, Multi-class classification classification, word embedding, lda2vec, python

# 1.Introduction

Nowadays, there are a lot of informations on Internet and every information has their own classification which can be related with medical, marketing, news and many more. Every information has and needs some kind of classification and it needs to be classified for quick access and preventing the data loss. The classification has been widely studied and it has more than one way to classify an information with computer which can be generalizable by one main topic which is Machine-learning. 

Based on literature, Machine-learning systems are used to identify objects in images, transcribe speech into text, match news items, posts or products with users’ interests, and select relevant results of search. Increasingly, these applications make use of a class of techniques called deep learning. [1] 

This study focuses on news text multilabel classification. News have different subjects and some news can have more than one subject that needs to be classified. So that every news text needs multilabel classification. For our study, we choose using Python language which is mainly used for deep learning. We decided to use Word Embedding with lda2vec which can be done with Python and build a web-interface with PHP which helps user to upload a news text and gets the results.

# 2.What Is Classification, Multi-class And Multi-label Classification?

The classification is one of the most important tasks in data mining. Given a collection of records in a data set, each record consists of a group of attributes and one of the attributes is the class. Classification involves building a model from classified objects, in order to classify previously unseen objects as accurately as possible. There are many classification approaches for extracting knowledge from data such as divide-and conquer [2] and separate-and-conquer [3]. [4] 

 The Multiclass classification is a central problem in machine learning, as applications that require a discrimination among several classes are ubiquitous. In machine learning, these include handwritten character recognition [5][6], part-of-speech tagging [7][8], speech recognition [9] and text categorization [10][11]. [12]

While binary classification is well understood, relatively little is known about multiclass classification. Indeed, the most common approach to multiclass classification, the one-versus-all (OvA) approach, makes direct use of standard binary classifiers to encode and train the output labels. The OvA scheme assumes that for each class there exists a single (simple) separator between that class and all the other classes. Another common approach, all-versus-all (AvA) [13], is a more expressive alternative which assumes the existence of a separator between any two classes. [12] 

OvA classifiers are usually implemented using a winner-take-all (WTA) strategy that associates a real-valued function with each class in order to determine class membership. Specifically, an example belongs to the class which assigns it the highest value (i.e., the “winner”) among all classes. While it is known that WTA is an expressive classifier [14], it has limited expressivity when trained using the OvA assumption since OvA assumes that each class can be easily separated from the rest. [12] 

Multi-label classification is major research problem in machine learning domain. Multi-label classification is nothing but the variants of classification problem in which different target labels should be allocated to every instance. Multi-label classification is different from the multiclass classification. In general, multi-label classification is defined as problem of searching model which maps the input to binary vectors, rather than outputs in scalars. [15]

Basically there are two different techniques for handling the multi-label classification problem such as techniques of problem transformation and techniques of algorithm adaptation. In problem transformation approaches, multi-label classification problem is transformed to binary classification problems set and this can be further processed through single class classifiers. In algorithm adaptation approaches, algorithms are adapted in order to perform the multi-label classification directly. [15]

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
   * Long Short Term Model (LSTM)
   * Recurrent Neural Network (RNN)
5. Binary Relevance (BR)
6. Classifier Chains (CC)
7. Conditional Dependency Network (CDN)
8. Label Combination (LC)

These are explained below and have their own code snippet as an example usage of these methods.

## 3.1. Word Embedding

Word  embeddings  are  global  representations  of word properties learned from the context distribution of words.  Words are usually ambiguous and belong to multiple classes, e.g., multiple part-of-speech tags or multiple meanings.  A good word embedding should represent all information about the word, including its multiple classes. [16]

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

Latent Dirichlet Allocation is the coordinate transformation technique which is the development of principal component analysis.It aims to find a new coordinate system by minimizing the ratio of  (scattering in class)/(scattering between classes). [17] 

### 3.1.4. Word2vec

Word2Vec is an algorithm toolkit that allows you to calculate the distance between words in vector. [18]

### 3.1.5. Lda2vec

The lda2vec model tries to mix the best parts of word2vec and LDA into a single framework. word2vec captures powerful relationships between words, but the resulting vectors are largely uninterpretable and don't represent documents. LDA on the other hand is quite interpretable by humans, but doesn't model local word relationships like word2vec. We build a model that builds both word and document topics, makes them interpretable, makes topics over clients, times, and documents, and makes them supervised topics. [19]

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

Employing independent classifiers in a series of various decisions is the continuation to the single label problem. In the multi-label literature, this approach often called binary relevance for case of binary labels. Binary Relevance (BR) is a well-known and the most popular transformation method that learns q binary classifiers; one for each possible labels in L. As illustrated in Figure 1a, BR converts a multi-label classification problem into several different single-label binary classification problems according to the one vs. all strategy. Each binary classifier is responsible for predicting the association of a single label [20]. [21]

### 3.1.7. Classifier Chains

J. Read et al. [22] proposed Classifier Chains (CC) that contains q binary classifiers like BR, but includes previous predictions as feature attributes. Classifiers are connected along a chain where each classifier deals with the binary relevance problem associated with label L, see Figure 1 (b). The attribute space of each link in the chain is extended with the 0/1 label relevance of all previous classifiers; therefore building a classifier chain. This method improves prediction performance and can be applied with any type of base classifier. [21]

### 3.1.8. Conditional Dependency Network

Conditional Dependency Network (CDN) is a fully connected bidirectional graphical model, which ensures an intuitive representation for the dependencies between multiple label variables, and a well-integrated structure for efficient model training using binary classifiers and label predictions using Gibbs sampling inference [21].  CDN can effectively exploit the label dependency to improve multi-label classification performance. Moreover, it allows a very simple training procedure, while its representation naturally facilitates a simple Gibbs sampling inference on the test instances. It can also incorporate a wide range of simple classification algorithms, including both probabilistic classifiers and non-probabilistic classifiers. The graphical model of CDN was represented on Figure 1 (d). [21]

### 3.1.9. Label Combination or Label Powerset

Label Combination (LC) is an alternative paradigm to BR (Binary Relevance) method, is also known as Label Power set [21]. LC uses all label sets as single labels, i.e. each label set becomes a single class label within a single label problem. Therefore, the set of single labels represents all different label subsets in the multilabel training data. As a graphical model for this approach was illustrated by Figure 1 (c). [21]

[[https://github.com/cka-14/Tables-Figures/blob/master/Screenshot_1.png|alt=Several multi-label methods depicted as directed/undirected graphical models]]

**Figure 1:** Several multi-label methods depicted as directed/undirected graphical models [23,24]

[[https://github.com/cka-14/Tables-Figures/blob/master/Screenshot_2.png|alt=Comparison of several multi-label classification methods]]

**Table 1:** Comparison of several multi-label classification methods [21]

[[https://github.com/cka-14/Tables-Figures/blob/master/lda2vec_network_publish_text.gif|alt=Lda2vec Explanation]]

**Figure 2:** Lda2vec Explanation [19]

## 3.2. Natural Language Processing (NLP)

Recent advances in artificial neural technology, especially increasingly deep learning, have impacted heavily on the field of machine learning, often defining the state of the art in the solutions to a variety of complex problems in numerous disparate domains. Natural language processing is no exception. In many areas of NLP, the use of deep learning has produced results that have easily surpassed those obtained by other machine learning and statistical methods used for many years prior. In this section, introduction is provided to some of the most significant issues in NLP that draw attention of researchers and practitioners, followed by a brisk explanation of the various artificial neural architectures that have been used in NLP. [25]

## 3.3. Support Vector Machine (SVM) 

Support vector machine (SVM), is a very simple and effective methods used in classification. The aim is to obtain the optimal separation hyperplane that will separate the classes from each other. In other words, it is to maximize the distance between support vectors of different classes. SVM is a machine learning method built on strong statistical theories. SVMs are a new technique suitable for binary classification tasks, which is related to and contains elements of non-parametric applied statistics, neural networks and machine learning. Like classical techniques, SVMs also classify a company as solvent or insolvent according to its score value, which is a function of selected financial ratios. But this function is neither linear nor parametric. The formal basics of SVMs will be subsequently briefly explained. The case of a linear SVM, where the score function is still linear and parametric, will first be introduced, in order to clarify the concept of margin maximisation in a simplified context. Afterwards the SVM will be made non-linear and non-parametric by introducing a kernel. As explained further, it is this characteristic that makes SVMs a useful tool for credit scoring, in the case the distribution assumptions about available input data can not be made or their relation to the PD is non-monotone. [26] However, this method, which has been used since the 90s is not going to be among the methods we will use because it is old.

## 3.4. Deep Neural Networks

###  3.4.1 Convolutional Neural Network (CNN)

Convolutional neural (CNN) algorithm be inspired from animal eyes. It is type of Multi Layer Perceptron-MLP. CNN algorithms are applied in many different fields such as natural language processing (NLP), biomedical, especially in the field of image and sound processing. Convolutional neural networks (CNN) utilize layers with convolving filters that are applied to local features (LeCun  et  al.,  1998 [27]).    Originally invented for computer vision, CNN models have subsequently been shown to be effective for NLP and have achieved excellent results in semantic parsing (Yih et al.,  2014 [28]),  search query retrieval (Shen  et  al.,  2014 [29]),  sentence  modeling  (Kalchbrenner  et  al.,  2014 [30]),  and  other traditional  NLP tasks (Collobert et al., 2011 [31]). [32]

### 3.4.2 Long Short Term Model (LSTM)

Long Short Term Memory- LSTM is a specific type of RNN that can learn long-term dependencies. C-LSTM is combined the strengths of CNN and RNN architectures. C-LSTM utilizes CNN to extract a sequence of higher-level phrase representations, and are fed into a long short-term memory recurrent neural network (LSTM) to obtain the sentence representation.  C-LSTM is able to capture both local features of phrases as well as global and temporal sentence semantics. We evaluate the proposed architecture on sentiment classification and question classification tasks. [33]

### 3.4.3 Recurrent Neural Network (RNN)

The recurrent neural network (RNN) is to use sequential information. Image-based data assumes that all inputs (or outputs) are independent of each other. However, this is not possible for areas with time variables such as NLP. As one of the core steps in NLP, sentence modeling aims at representing sentences as meaningful features for tasks such as sentiment classification. Traditional sentence modeling uses the bag-of-words model which often suffers from the curse of dimensionality; others use composition based methods instead, e.g.,  an  algebraic  operation  over semantic  word  vectors  to  produce  the  semantic sentence  vector. [33]

[[https://github.com/cka-14/Tables-Figures/blob/master/Ekran%20Resmi%202018-11-06%2023.10.11.png|alt=Comparison of models]]

**Figure 3:** Comparison of models

# 4. TOOLS

## 4.1. Scikit-Learn

### 4.1.1. Classifiers Training

#### 4.1.1.1. Pipeline

Scikit-learn provides a pipeline utility to help automate machine learning workflows. Pipelines are very common in Machine Learning systems, since there is a lot of data to manipulate and many data transformations to apply. So user can utilize pipeline to train every classifier. [34]

#### 4.1.1.2. OneVsRest multi-label strategy

The Multi-label algorithm accepts a binary mask over multiple labels. The result for each prediction will be an array of 0s and 1s marking which class labels apply to each row input sample. [34]

#### 4.1.1.3. Naive Bayes

OneVsRest strategy can be used for multi-label learning, where a classifier is used to predict multiple labels for instance. Naive Bayes supports multi-class, but we are in a multi-label scenario, therefore, we wrap Naive Bayes in the OneVsRestClassifier. [34]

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
**Results Based on referenced database** [35]: 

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
**Results Based on referenced database** [35]: 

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
**Results Based on referenced database** [35]: 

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

StarSpace is an ambitious model that attempts to solve a wide range of entity-embedding-related problems. It has been created and open-sourced by Facebook AI Research(FAIR). it’s expands on FAIR’s previous text embedding library fastText. StarSpace intends to be a straight-forward and efficient strong baseline, that is, the first model you’d train for a new dataset or a new problem. As fastText does not exactly support multi-label classification, StarSpace might be a good alternative. In addition, the documentation of StarSpace is not very comprehensive. It’s reason why this post was written in the first place.[36]

# 5. Related Studies/Works About Multi-label Classification

## 5.1. Text Classification

In the paper, new effective problem transformation method of multi-label classification for text document datasets is presented. The experiments carried out on datasets of different number of attributes and different sizes showed the good performance of the proposed Labels Chain method, comparing to the problem transformation methods like Binary Relevance and Label Power-set. Especially, the best results were obtained for datasets of big number of attributes and relatively small number of instances.
Future investigations will consist in conducting further experiments taking into account text datasets of different sizes and different number of attributes. It is also worth considering to examine the performance of the method taking into account bigger number of relevant labels, as well as using different evaluation criteria.[37]

## 5.2. News Text

In this study, Text Classification is a very important area in information retrieval. Text classification techniques used to classify documents into a set of predefined categories. There are several techniques and methods used to classify data and in fact there are many researches talks about English text classification. Unfortunately, few researches talks about Arabic text classification. This paper talks about three well-known techniques used to classify data. These three well-known techniques are applied on Arabic data set. A comparative study is made between these three techniques. Also this study used fixed number of documents for all categories of documents in training and testing phase. The result shows that the Support Vector machine gives the best results. [38]

In another study about news classification of Van Meeuwen et al ,This thesis describes a case study on classifying news articles on two different datasets collected by the business-to-business news publisher ASDMedia. The goal is to find out if it’s possible to use a machine learning (ML) approach to TC to construct a classification system that can be used in a semi-automatic setting. Two main challenges of the cases are that news articles are potentially labeled with multiple categories (multi-label) and the dataset is very imbalanced.
 We have performed a case study on classifying news articles, collected by ASDMedia. They publish business-to-business news articles online for different markets. For our series of experiments we use two datasets namely ‘ASD’ and ‘GEW’. The ‘ASD’ dataset contains news articles for the ‘Aerospace and Defence’ market, which is more multi- label and also around 4.3 times bigger than the ‘GEW’ dataset, which contains news articles for the ‘Energy and Resources’ market. Each news article can be labeled with multiple categories, thereby making it a multi-label text classification (MTC) problem. This makes it a more challenging problem than single-label classification (SC) problems.[39]
The goal of this study is to find out if it’s possible to construct a classification system that can classify these news articles with reasonable performance. For analytical purposes we restricted ourselves to classifiers which are easy to interpret by humans and therefore decided to use Decision Trees (DTs). We experimented with various settings and techniques to find out which setup for a classification system is the best suited for each dataset.
After having experimented with the feature representation of the news article, we selected the best representation and continued to look at two techniques that try to exploit the label structure of this classification problem; namely classifier chains(CC) and hierarchical top-down classification (HTC). The first method exploits an internal structure between the labels, namely the correlation between them. It creates a chain of classifiers and passes the result of each classifier earlier in the chain to the classifiers later in the chain. We found out that including the source of a news article as a feature for our DT learning algorithm was not a trivial task. There are many different sources which occur with a very low frequency in the dataset, each source having news articles labeled with different categories. For one dataset, the ‘GEW’ dataset, including the source as a nominal (categorical) feature, improved the performance. However for the other dataset, the ‘ASD’ dataset, the performance decreased. The ‘GEW’ dataset has one single source which covered around 40% of the data.[39]

In study of Hu et al. ,they propose a hierarchical feature extraction model (HFEM)
for multi-label mechanical patent classification, which is able to capture both local features of phrases as well as global and temporal semantics.
The detailed hyper-parameters are listed in Table 2. For each baseline method, the training epoch was fixed to 40, and the number of input words was set to 150 when only taking one section from the entire patent document. The number was set to 600 when the entire text was used by the model, and finally, a fully-connected layer with sigmoid activation function was connected to 96 categories from the IPC label matrix.[40]

[[https://github.com/cka-14/Tables-Figures/blob/master/tablesmt.jpg|alt=Hyper-parameters for baseline methods]]

**Table 2:** Hyper-parameters for baseline methods

In addition, we report the performance of these four models for nine evaluation indicators in Table 3. HFEM obtained the best performance in predicting one label for each patent document as well as in predicting ﬁve and ten labels. The experimental results demonstrate and verify the feasibility and effectiveness of our HFEM model for mechanical patent classiﬁcation.[40]

[[https://github.com/cka-14/Tables-Figures/blob/master/table2.png|alt=Results of various models using the narrative text as input]]

**Table 3:** Results of various models using the narrative text as input

# 6. References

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
11. I. Dagan, Y. Karov, and D. Roth. Mistake-driven learning in text categorization. In EMNLP-97, The Second Conference on Empirical Methods in Natural Language Processing, pages 55–63, 1997
12. Har-Peled, S., Roth, D., & Zimak, D. (2003). Constraint classification for multiclass classification and ranking. In Advances in neural information processing systems (pp. 809-816).
13. T. Hastie and R. Tibshirani. Classification by pairwise coupling. In NIPS-10, The 1997 Conference on Advances in Neural Information Processing Systems, pages 507–513. MIT Press, 1998. 
14. W. Maass. On the computational power of winner-take-all. Neural Computation, 12(11):2519–2536, 2000
15. Khade, S. R., & Balwan, S. R. (2017). Study and Analysis of Multi-Label Classification Methods in Data Mining. International Journal of Computer Applications, 159(9).
16. Yaghoobzadeh, Y., Kann, K., & Schütze, H. (2018). Evaluating Word Embeddings in Multi-label Classification Using Fine-grained Name Typing. arXiv preprint arXiv:1807.07186
17. https://www.analyticsvidhya.com/blog/2018/04/a-comprehensive-guide-to-understand-and-implement-text-classification-in-python/
18. https://radimrehurek.com/gensim/models/word2vec.html
19. https://github.com/cemoody/lda2vec
20. A. Clare and R. D. King, “Knowledge Discovery in Multi-Label Phenotype Data,” in: Lecture Notes in Computer Science. Springer,2001.
21. Ceylan, Z., & Pekel, E. (2017). Comparison of Multi-Label Classification Methods for Pre Diagnosis of Cervical Cancer. International Journal of Intelligent Systems and Applications in Engineering, 5(4), 232-236.
22. G. Tsoumakas and I. Vlahavas, “Random k-labelsets: an ensemble method for multi-label classification, “ in: Proceedings of the 18th European conference on Machine Learning, 2007, pp. 406–417.
23. J. Read, L. Martino, and J. Hollmén, “Multi-label methods for prediction with sequential data,” Pattern Recognition, vol. 63, pp.45-55, 2017
24. J. Read et al., “Scalable multi-output label prediction: From classifier chains to classifier trellises,” Pattern Recognition, vol. 48,no.6, pp. 2096-2109, 2015.
25. Otter, D. W., Medina, J. R., & Kalita, J. K. (2018). A Survey of the Usages of Deep Learning in Natural Language Processing. arXiv preprint arXiv:1807.10854.
26. Auria, L., & Moro, R. A. (2008). Support vector machines (SVM) as a technique for solvency analysis.
27. Y. LeCun, L. Bottou, Y. Bengio, P. Haffner. 1998. Gradient-based learning applied to document recognition. In Proceedings of the IEEE, 86(11):2278– 2324, November.
28. W. Yih, X. He, C. Meek. 2014. Semantic Parsing for Single-Relation Question Answering. In Proceedings of ACL 2014.
29. Y. Shen, X. He, J. Gao, L. Deng, G. Mesnil. 2014. Learning Semantic Representations Using Convolutional Neural Networks for Web Search. In Proceedings of WWW 2014.
30. N. Kalchbrenner, E. Grefenstette, P. Blunsom. 2014. A Convolutional Neural Network for Modelling Sentences. In Proceedings of ACL 2014.
31. R. Collobert, J. Weston, L. Bottou, M. Karlen, K. Kavukcuglu, P. Kuksa. 2011. Natural Language Processing (Almost) from Scratch. Journal of Machine Learning Research 12:2493–2537.
32. Y. Kim, “Convolutional Neural Networks for Sentence Classification,” Aug. 2014
33. Zhou, C., Sun, C., Liu, Z., & Lau, F. (2015). A C-LSTM neural network for text classification. arXiv preprint arXiv:1511.08630.
34. https://towardsdatascience.com/multi-label-text-classification-with-scikit-learn-30714b7819c5
35. https://www.kaggle.com/jhoward/nb-svm-strong-linear-baseline/data
36. https://towardsdatascience.com/learning-note-starspace-for-multi-label-text-classification-81de0e8fca53
37. Glinka, K., & Zakrzewska, D. (2016). Effective multi-label classification method with applications to text document categorization. Information Systems in Management, 5(1), 24-35.
38. Mohammad, A. H., Alwada’n, T., & Al-Momani, O. (2018). Arabic text categorization using support vector machine, Naïve Bayes and neural network. GSTF Journal on Computing (JoC), 5(1).
39. van Meeuwen, F. W. (2013). Multi-label text classi? cation of news articles for ASDMedia (Master's thesis).
40. Hu, J., Li, S., Hu, J., & Yang, G. (2018). A Hierarchical Feature Extraction Model for Multi-Label Mechanical Patent Classification. Sustainability, 10(1), 219.