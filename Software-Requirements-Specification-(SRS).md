# Software Requirements Specification

## Multi-label Classification of News Text

```
Can Koral ADALI, Bihter ÖZUÇAK, Miray PADIR and Kardelen YILDIRIM

Department of Computer Engineering, Cankaya University

05.01.2019, v0.2
```

# Table of Contents

[1. Introduction](#1-introduction)
    
[1.1. Purpose](#11-purpose)

[1.2. Scope of Project](#12-scope-of-project)

[1.3. Glossary](#13-glossary)

[1.4. Overview of the Document](#14-overview-of-the-document)

[2. Overall Description](#2-overall-description)
    
[2.1. Product Perspective](#21-product-perspective)

[2.2. Development Methodology](#22-development-methodology)

[2.3. User Characteristics](#23-user-characteristics)

[2.3.1. Admin](#231-admin)

[2.3.2. User](#232-user)

[3. Requirements Specification](#3-requirements-specification)
    
[3.1. External Interface Requirements](#31-external-interface-requirements)

[3.1.1. User Interfaces](#311-user-interface)

[3.1.2. Hardware Interfaces](#312-hardware-interfaces)

[3.1.3. Software Interfaces](#313-software-interfaces)

[3.1.4. Communications Interfaces](#314-communications-interfaces)

[3.2. Functional Requirements](#32-functional-requirements)

[3.2.1. Login System Use Case](#321-login-system-use-case) 

[3.2.2. Manage Repo Use Case](#322-manage-repository-use-case) 

[3.2.3. Manage Model Use Case](#323-manage-model-use-case) 

[3.2.4. Classify a Document Use Case](#324-classify-a-document-use-case)

[3.3. Performance Requirement](#33-performance-requirement) 

[3.4. Software System Attributes](#34-software-system-attributes)

[3.4.1. Portability](#341-portability)

[3.4.2. Performance](#342-performance)

[3.4.3. Usability](#343-usability)

[3.4.4. Adaptability](#344-adaptability)

[3.4.5. Scalability](#345-scalability)

[3.5. Safety Requirement](#35-safety-requirement)

# List of Figures

**Figure 1** News Classification Use Case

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

Software presented in this SRS does not need any other software interface than the operating system itself.

### 3.1.4. Communications Interfaces

There is no external communication interface requirement.

## 3.2. Functional Requirements

[[https://github.com/cka-14/Tables-Figures/blob/master/generalusecase.png|alt=News classification use case]]

**Figure 1:** News classification use case

### 3.2.1. Login System Use Case

**Use Case:**

-   Admin can login to the system with correct username and password.
    
-   If username or password is incorrect, admin can try to re-login to system.
    
-   If admin selects change password button, the system asks his/her email that is already attached to that admin account.
    
-   System should send an email to that mail address for reset/changing the password.
    
-   Admin can press logout button and logout from the system.

**Diagram:**

[[https://github.com/cka-14/Tables-Figures/blob/master/Loginsystem.png|alt=Login System Use Case]]

**Figure 2:** Login System Use Case

**Brief Description:**

As shown in Figure 2, there are 3 functions that can be usable only by admin. Admin can login to the system, change his/her password and logout from the system.

### 3.2.2. Manage Repository Use Case

### Use Case:

-   Admin click the add repo button to he/she can upload new repository.
    
-   Admin click the delete repo button to he/she can remove old repository.
    
-   Admin click the browse repo button to system admin can see all repository in the system.
    
-   If adding repository enrolled before system does not add new repo.
    
-   If new repository doesn't exist in the system, the system will add the repository.

**Diagram:**

[[https://github.com/cka-14/Tables-Figures/blob/master/manage2.png|alt=Manage Repository Use Case]]

**Figure 3:** Manage Repository Use Case

**Brief Description:**

In Manage Repository Use Case diagram(Figure 3) shows the functions which can be used by admin. Admin can be add document repository, delete repository and browse repository.

### 3.2.3. Manage Model Use Case

### Use Cases:

-   Admin clicks on the train model button, he/she can choose method for create model for classifying text.
    
-   In train model admin can also set parameters for model.
    
-   Admin click the browse model button to system, he/she can see compare old document. If the document is existing then give the result of label.
    
-   Admin click on the delete model button to he/she can delete model.

**Diagram:**

[[https://github.com/cka-14/Tables-Figures/blob/master/managemodel.png|alt=Manage Model Use Case]]

**Figure 4:** Manage Model Use Case

**Brief Description:** In Manage Model Use Case diagram(Figure 4) shows the functions which can be used by admin. Admin can train new documents, compare old documents or delete models.

### 3.2.4. Classify a Document Use Case

**Use Cases:**
-   User/Admin click the Upload Text button and upload a document (.txt) from their computer.
    
-   User/Admin see the two options and select a model.
    
-   If the user/admin select work2vec model, texts group together using work2vec.
    
-   If the user/admin select lda2vec model, texts group together using lda2vec.
    
-   The system group together the added document.

**Diagram:** 

[[https://github.com/cka-14/Tables-Figures/blob/master/Classify.png|alt=Classify A Document Use Case]]

**Figure 5:** Classify A Document Use Case

**Brief Description:** In Classify a Document Use Case diagram (Figure 5.) shows that the function can upload and choose a model. With this method, they will be able to upload documents and classify the texts they upload.  When the user clicks on this button, two option can be chosen.

## 3.3. Performance Requirement

Application must run without any latency more than progress for reading the document and classify it with different labels.

## 3.4. Software System Attributes

### 3.4.1. Portability

-   Multilabel classification should work on every browser that can run Javascript and PHP.
    

  

### 3.4.2. Performance

-   This will be changed due to process time of labeling the news text document.
    

  

### 3.4.3. Usability

-   Multilabel classification accept document formats of .txt and .json .
    

  

### 3.4.4. Adaptability

-   Every news text should be labeled by the respective labels that is already trained.
    

  

### 3.4.5. Scalability

-   User get information when results are came out.
    

## 3.5. Safety Requirement

Multilabel classification does not have any interaction with any body movement or action. So, it does not require any safety requirement.

