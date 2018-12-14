# **Software Design Document**

Can Koral ADALI, Bihter ÖZUÇAK, Miray PADIR and Kardelen YILDIRIM

Department of Computer Engineering, Cankaya University

14.12.2018, v0.2

## **Table of Contents**

1.  Introduction
    
	1.1. Purpose

	1.2. Scope of Project

	1.3. Glossary

	1.4. Overview of the Document

	1.5. Motivation

2. ARCHITECTURAL DESIGN
    
	2.1.  Design Approach (Scrum)

	2.1.1. Class Diagram
	
	2.1.2. Database Diagram
		
	2.1.3. Activity Diagram	

	2.2. Architecture Design of The Project

	2.2.1. User Management

	2.2.2. Repo Management

	2.2.3. Model Management

	2.2.4. Classify System

	2.3. Work Load Table

3.  USE CASE REALIZATIONS
    
	3.1. Description of the Figure 5

	3.1.1. GUI Design

	3.1.2. Database Design

4. WEB INTERFACE DESIGN

	4.1. Overview of Web Interface

	4.1.1. Login

	4.1.2. Sign Up Page

	4.1.3.  Manage Profile Page

	4.1.4. Classify Page

	4.1.5. Classify Result Page

	4.1.6. My Document Page

	4.1.7. Edit Member Page

	4.1.8. Repo Management Page

	4.1.9.  Model Management Page

## **List of Figures**

Figure 1: Class Diagram of the Project

Figure 2: Database Diagram of the Project

Figure 3: Activity Diagram of the Project

Figure 4: Gantt Chart of Work Plan

Figure 5: Use Case Relation

Figure 6: Login page of the Website

Figure 7: Sign Up page of the Website

Figure 8: Member Manage Profile page

Figure 9: Admin Manage Profile page

Figure 10: Admin Classify page

Figure 11: Member Classify page

Figure 12: Member Classify Result page

Figure 13: Admin Classify Result Page interface

Figure 14: Member my document page

Figure 15: Admin my document page

Figure 16: Edit Member Page

Figure 17: Repo Management Page

Figure 18: Model Management Page

## **1. INTRODUCTION**

### **1.1. Purpose**

The purpose of this Software Design Document (SDD) is providing the details of the project named as “Multi label Classification of News Text”.

The target audience is the people who are working with news text documents. This web based application will help them with multi labeling the each text document that is given/uploaded to the system. Each label will have a percentage and this will show that how much is the given labels related with the uploaded document.

The purpose of Multi label Classification of News Text project is to design and implement a web interface that can multi label the news text documents with a given model. The project will include two kinds of user type which are member and admin. An admin can upload a repo and create models with methods that can be used for the classification. A member can classify a text document/s with giving a model to multi label the document/s.

For a better explanation of the project, this SDD includes diagrams such as database, activity, class and block diagram.

### **1.2. Scope**

This document includes brief and in-depth description about the design of project which is named as Multi label Classification of News Text using Python.

Python language used for writing a script that runs on a web server when news text document/s classification happens. The website will be implemented for users to use which will be designed with PHP along with HTML and CSS. PHP is a scripting language that can be used for server-side scripting like in this project.

MySQL will be used for managing the connection of database. MySQL is an open source database management system. As the Python script needs a web server, MySQL requires a web server to keep the database. And both accessible from remote control.

### **1.3. Glossary**

|Term| **Definition** |
|--|--|
| **Python** |**Programming Language**  |
| **lda2vec** |**A method tries to combine best parts of word2vec and LDA into a single framework.**  |
| **User** |**All the members and admins**  |
| **Admin**|**People who can manage the system.**  |
| **Member** |**People who can use the system.**  |
| **PHP** |**Scripting Language** |
| **HTML**|**Hypertext Markup Language**  |
| **CSS** |**Cascading Style Sheets** |
| **MySQL** |**Database Management System**  |

### **1.4. Overview of the Document**

The remaining chapters and their contents are listed below.

Section 1 included Describe the Project. Section 2 is the Architectural Design of the project. It contains class diagram, database diagram and activity diagram of the system and describes architectural design of project. Section 3 displays and explains the block diagram of the system,which is designed according to use cases in SRS document. Section 4 included User Interface Design of the project. In this section, we have shown user interfaces of the components of the project.

### **1.5.  Motivation**

We are a group of senior students in computer engineering department who are interested in multi-label classification. In this project we focused on classification of news texts in deep learning. There are many methods and techniques available for labeling a text document but most of the current work usually works on English text. As a group, we aimed to apply deep learning methods for the multi-label classification of news text documents. We will classify Turkish news texts, which is also new with this project. We decided to use Python language because it is useful and suitable for our project.

## **2. ARCHITECTURAL DESIGN**

### **2.1. Design Approach (Scrum)**

