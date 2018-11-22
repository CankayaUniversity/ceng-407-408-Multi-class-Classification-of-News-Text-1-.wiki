# Software Requirements Specification

## Multi-label Classification of News Text

Can Koral ADALI, Bihter ÖZUÇAK, Miray PADIR and Kardelen YILDIRIM

Department of Computer Engineering, Cankaya University

23.11.2018, v0.1

# Table of Contents

1.  Introduction
    
	1.1. Purpose

	1.2. Scope of Project

	1.3. Glossary

	1.4. Overview of the Document

2.  Overall Description
    
	2.1. Product Perspective 

	2.2. Development Methodology

	2.3. User Characteristics

	2.3.1. Admin

	2.3.2. User

3.  Requirements Specification
    

	3.1. External Interface Requirements

	3.1.1. User Interfaces

	3.1.2. Hardware Interfaces

	3.1.3. Software Interfaces

	3.1.4. Communications Interfaces

	3.2. Functional Requirements

	3.2.1. Login System Use Case 

	3.2.2. Manage Repo Use Case 

	3.2.3. Manage Model Use Case 

	3.2.4. Classify a Document Use Case

	3.3. Performance Requirement 

	3.4. Software System Attributes

	3.4.1. Portability

	3.4.2. Performance

	3.4.3. Usability

	3.4.4. Adaptability

	3.4.5. Scalability

	3.5. Safety Requirement

# List of Figures

**Figure 1** System Environments

**Figure 2** Login System Use Case

**Figure 3** Manage Repository Use Case

**Figure 4** Manage Model Use Case

**Figure 5** Classify A Document Use Case

# 1.  INTRODUCTION
## 1.1.  Purpose

This study focuses on news text multilabel classification. News have different subjects and some news can have more than one subject that needs to be classified. So that every news text needs multilabel classification. For our study, we choose using Python language which is mainly used for deep learning. We decided to use Word Embedding with lda2vec which can be done with Python and build a web-interface with PHP which helps user to upload a news text and gets the results.

## 1.2.  Scope of Project

Nowadays, there are a lot of informations on Internet and every information has their own classification which can be related with medical, marketing, news and many more. Every information has and needs some kind of classification and it needs to be classified for quick access and preventing the data loss. The classification has been widely studied and it has more than one way to classify an information with computer which can be generalizable by one main topic which is Machine-learning.

## 1.3.  Glossary

|Term|Definition  |
|--|--|
|**Python**  |  **Programming Language**|
|**lda2vec**  |  **A method tries to combine best parts of word2vec and LDA into a single framework.**|
|**Word2vec**  | **Word2Vec is a method that helps you with calculating the distance between words in vector.**|
|**Admin**  |   **Person who can access to system.**|
|**User** |  **Person who can use the system.**|

## 1.4.  Overview of the Document

In this documentation, we mentioned and explained why we need Multilabel Classification for news texts. We pointed out what is the problem and what are the solutions for this problem. The requirement part of this documentation provides what are the functions of our system and shows use cases of each function which will be in web interface.

# 2.  Overall Description

## 2.1. Product Perspective

The purpose of Multilabel Classification for news texts is to help decrease of the human work. The system can help everyone who is trying to label their news texts by doing this progress automatically. The system has two parts: Admin Part and Public Part.

Admin part is for using the repo and create a model by using methods (lda2vec, word2vec, etc.) with their respective parameters. Admin can manage repositories by adding, deleting and browsing them. Admin also can manage models by training new models, deleting models and browsing models. Public Part is for usability for everyone who has news texts and wants to label them. Everyone can upload a news text to the system (temporarily) and get the result of it as labels.

## 2.2. User Characteristics

### 2.2.1. Admin

2.3.1.1. Admin must have a knowledge about how word embedding and lda2vec methods work.

2.3.1.2. Admin must have enough authority to manage user data on the web interface.

2.3.1.3. Admin must have enough authority to manage repo on the web interface.

2.3.1.4. Admin must have enough authority to manage model on the web interface.

### 2.2.2. User

2.3.2.1. User must have a news text that can be used by system.

2.3.2.2. User must have knowledge about how to use the system.

# 3. Requirement Specification

## 3.1. External Interface Requirements

### 3.1.1. User Interfaces

The user interface will be on website. Which can be usable from different platforms by any internet browser.

### 3.1.2. Hardware Interfaces

There is no external hardware interface requirement.

### 3.1.3. Software Interfaces
