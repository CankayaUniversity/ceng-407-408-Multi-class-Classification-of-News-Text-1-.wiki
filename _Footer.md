#### **2.1.1. Class Diagram**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/class_diagram.png|alt=Class Diagram]]

**Figure 1: Class Diagram of the Project**

#### **2.1.2. Database Diagram**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/database.png|alt=Database Diagram]]

**Figure 2: Database Diagram of the Project**

#### **2.1.3. Activity Diagram**

[[https://github.com/cka-14/Tables-Figures/blob/master/sdd/Activity_Diagram.png|alt=Activity Diagram]]

**Figure 3: Activity Diagram of the Project**

### **2.2.  Architecture Design of The Project**

#### **2.2.1. User Management**

**Summary:** This system can be used by admin or member. Admin or member can login to the system, register, update their password and username and logout from the system.

**Actor:** Admin, Member

** Precondition:** User must enter the website.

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
