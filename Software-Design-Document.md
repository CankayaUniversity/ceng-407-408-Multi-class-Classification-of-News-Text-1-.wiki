# **Software Design Document**

```
Can Koral ADALI, Bihter ÖZUÇAK, Miray PADIR and Kardelen YILDIRIM

Department of Computer Engineering, Cankaya University

05.01.2019, v0.3
```

## **Table of Contents**


[1.  Introduction](#1-introduction)

[1.1. Purpose](#11-purpose)

[1.2. Scope of Project](#12-scope)

[1.3. Glossary](#13-glossary)

[1.4. Overview of the Document](#14-overview-of-the-document)

[1.5. Motivation](#15--motivation)

[2. ARCHITECTURAL DESIGN](#2-architectural-design)
    
[2.1.  Design Approach (Scrum)](#21-design-approach-scrum)

[2.1.1. Class Diagram](#211-class-diagram)
	
[2.1.2. Database Diagram](#212-database-diagram)
		
[2.1.3. Activity Diagram](#213-activity-diagram)	

[2.2. Architecture Design of The Project](#22--architecture-design-of-the-project)

[2.2.1. User Management](#221-user-management)

[2.2.2. Repo Management](#222-repo-management)

[2.2.3. Model Management](#223-model-management)

[2.2.4. Classify System](#224-classify-system)

[2.3. Work Load Table](#23--work-load-table)

[3.  USE CASE REALIZATIONS](#3-use-case-realizations)
    
[3.1. Description of the Figure 5](#31-description-of-the-figure-5)

[3.1.1. GUI Design](#311-gui-design)

[3.1.2. Database Design](#312-database-design)

[4. WEB INTERFACE DESIGN](#4-web-interface-design)

[4.1. Overview of Web Interface](#41-overview-of-web-interface)

[4.1.1. Login](#411-login)

[4.1.2. Sign Up Page](#412-sign-up-page)

[4.1.3.  Manage Profile Page](#413-manage-profile-page)

[4.1.4. Classify Page](#414-classify-page)

[4.1.5. Classify Result Page](#415-classify-result-page)

[4.1.6. My Document Page](#416-my-document-page)

[4.1.7. Edit Member Page](#417-edit-member-page)

[4.1.8. Repo Management Page](#418-repo-management-page)

[4.1.9.  Model Management Page](#419-model-management-page)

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

#### **2.1.1. Class Diagram**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/class_diagram.png|alt=Class Diagram]]

**Figure 1: Class Diagram of the Project**

Figure 1 displays classes used in this system. The repo class include files. These files can be deleted or added. The method class is for the training a model which can be done by selecting the percentages of the method and the parameters related to the method. Model class includes model deletion, train model, browse model and choose method functions. The document label class contains the result function. It shows the document with which model applied and labels of the document.

#### **2.1.2. Database Diagram**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/database.png|alt=Database Diagram]]

**Figure 2: Database Diagram of the Project**

#### **2.1.3. Activity Diagram**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/Activity_Diagram.png|alt=Activity Diagram]]

**Figure 3: Activity Diagram of the Project**

Figure 3 shows that how the scenario generation works as an activity diagram. When the member or admin login to the system, it controls whether the users is a member of the system or not. If the user is a member or admin, system opens member’s or Admin’s interface with all buttons. Member or admin selects a button which he/she wants and then system generates functions related to these buttons. When he/she finished their request to the system, they can exit from the system.

### **2.2.  Architecture Design of The Project**

#### **2.2.1. User Management**

**Summary:** This system can be used by admin or member. Admin or member can login to the system, register, update their password and username and logout from the system.

**Actor:** Admin, Member

**Precondition:** User must enter the website.

**Basic Sequence:**

1.  User must register if s/he does not have an account.
    
2.  User must login to the system by entering his/her username and password.
    
3.  User can update his/her username or password by clicking the profile button from the menu.
    
4.  Admin can activate or delete an user account by selecting the checkbox of the user’s row and applying the action.
    
5.  Admin can define a new admin or member to the system by selecting add user from administration menu and selecting the user’s role (Admin or Member).
    
6.  Admin can edit user’s detail such as their role (Admin or Member) by selecting the respective user from the row and clicking on role drop down menu.
    
7.  User can logout from the system by selecting logout button from the menu.

**Exception:** Database connection error can be occurred.

**Post Conditions:** None

**Priority:** Low

#### **2.2.2. Repo Management**

**Summary:** This system can be used by admin. Admin can add, delete and browse repos.

**Actor:** Admin

**Precondition:** Admin must be logged into the system.

**Basic Sequence:** 
1.  Admin can add new repo to the system by clicking/selecting add new repo button from the repo page.
    
2.  Admin can delete existing repo from the system by selecting the checkbox of the row and applying the delete repo action from the repo page.
    
3.  Admin can browse existing repo in the system by clicking/selecting repo button the repo page.

**Exception:** Database connection error can be occurred.

**Post Conditions:** None

**Priority:** Medium

#### **2.2.3. Model Management**
**Summary:** This system can be used by admin. Admin can delete, train and choose method , browse model.

**Actor:** Admin

**Precondition:** Admin must be logged into the system. 

**Basic Sequence:**

1. Admin can delete model from the system by selecting the checkbox of the model row and apply the delete action.

2. Admin can train the model by giving the method with parameters by clicking/selecting train model button from the model page. 

3. Admin can browse existing model in the system by clicking/selecting model button from the menu.

**Exception:** Database connection error can be occurred.

**Post Conditions:** None

**Priority:** Medium

#### **2.2.4. Classify System**

**Summary:** This system can be used by admin or member. Admin or member can upload a new text file in the system, choose a model and classify the text. 

**Actor:** Admin, Member

**Precondition:** User must be logged into the system. 

**Basic Sequence:** 

1. Member or Admin can upload a new news text file by dragging/selecting/clicking select file from Classify page.

2. Member or Admin can choose a model by selecting the models from dropdown box.

3. Member or Admin can click/select Classify Document button and see the labels that are related with the document, used model and percentage. 

4. Member or Admin can return the Classify Page by selecting/clicking the classify a new document.


**Exception:** Database connection error can be occurred.

**Post Conditions:** None

**Priority:** High




### **2.3.  Work Load Table**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/workplan.png|alt=Gantt Chart]]

**Figure 4: Gantt Chart of Work Plan**

## **3. USE CASE REALIZATIONS**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/block.png|alt=Use Case Relation]]


**Figure 5: Use Case Relation**

### **3.1. Description of the Figure 5**

In figure 5, all designed system is displayed in block diagram. Diagram includes two main component and their sub-systems.

### **3.1.1. GUI Design**

GUI design is responsible for interaction between the admin and the member. There are two sub-system in this design which is Website GUI. This sub-system are divided into other sub-system. This sub-system consist of Login, Registration, Classify, Repo Management, Model Management. GUI design includes ease of use and simplicity.

### **3.1.2. Database Design**

Database design is responsible for managing data which read and write from the system. There are three type of Database in the system which are Entities, Relations and Tables. In the database, users information, label names, documents, models, methods and repository information will be kept.

## **4. Web Interface Design**

### **4.1. Overview of Web Interface**

#### **4.1.1 Login**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/Login.png|alt=Login Page]]

**Figure 6: Login page of the Website**

In our project, all users have to login to system by entering email and password by clicking login button. There is not specific design for admin to login, all users can login by using same page. If users do not have registration, the system redirect to Sign Up page by clicking ‘Sign Up’ text.

#### **4.1.2 Sign Up Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/Sign%20up.png|alt=Sign Up Page]]

**Figure 7: Sign Up page of the Website**

In our project, all users need to register to log in. Then their memberships are approved by admin and they can ‘Login Page’ log into the system.

#### **4.1.3 Manage Profile Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/membermang.png|alt=Manage  Profile Page]]

**Figure 8: Member Manage Profile page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/adminmang.png|alt=Admin Manage Profile Page]]

**Figure 9: Admin Manage Profile page**

In our project, all users can edit their profile. They can change their passwords.

#### **4.1.4. Classify Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/adminclassify.png|alt=Admin Classify Page]]

**Figure 10: Admin Classify page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/memberclassify.png|alt=Member Classify Page]]

**Figure 11: Member Classify page**

Our project have two type user and interfaces but all type of users (members and admins) can use same classification page as login page.First of all users can click or drag text files to select file area for uploading news texts. After user must select a model from drop down box for to start the classification process. If no model selection is made or no text document is selected and Classify Document button is clicked, a warning message is displayed. If classification process done successfully, the user will be redirected to Result page.

#### **4.1.5. Classify Result Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/memberclassifyresult.png|alt=Member Classify Result Page]]

**Figure 12: Member Classify Result page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/adminclassifyresult.png|alt=Admin Classify Result Page]]

**Figure 13: Admin Classify Result Page interface**

In our project, result page of classification shown with classified text, text’s labels, their percentage and used model. If user want to classify another document, they can click Classify Another Document button.

#### **4.1.6. My Document Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/memberdoc.png|alt=Member Document Page]]

**Figure 14: Member my document page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/admindoc.png|alt=Admin Document Page]]

**Figure 15: Admin my document page**

In our project, all users can access their previous classified documents. This page list that previous text’s names and text’s IDs. This page is not editable.

#### **4.1.7. Edit Member Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/editmember.png|alt=Edit Member Page]]
**Figure 16: Edit Member Page**

In our project, only admin can edit members. In this page, admin accepts request and activated members for login.

#### **4.1.8. Repo Management Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/repoman.png|alt=Repo Management Page]]

**Figure 17: Repo Management Page**

In our project , only admin can access repo management page. This page lists existing repos with repo id, repo name and document count. In this page, admin can add new repo. Also admin can select repos and delete them.

#### **4.1.9 Model Management Page**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/modelman.png|alt=Model Management Page]]

**Figure 18: Model Management Page**

In our project, only admin can access some special pages. One of those is Model Management page. In this page, Admin can train models using methods, can delete existing models and can see all of models list with their parameters and method names.

