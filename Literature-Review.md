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

