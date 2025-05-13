**Test Plan, Test Design Specifications, Test Cases and Test Results**

**Version 1**


**CENG 408**

Innovative System Design and Development II


Table of Contents

[1.	INTRODUCTION	1](#_toc194085182)

   [1.1	Version Control	1](#_toc194085183)

   [1.2	Overview	1](#_toc194085184)

[ 1.3	Scope	1](#_toc194085185)

[1.4	Terminology	1](#_toc194085186)

[2.	FEATURES TO BE TESTED	2](#_toc194085187)

[2.1	User Authentication and Access Control	2](#_toc194085188)

[2.2	Requirements Creation and Management	2](#_toc194085189)

[2.3	Requirements Traceability	3](#_toc194085190)

[2.4	Change Management	3](#_toc194085191)

[2.5	Reporting and Exporting	3](#_toc194085192)

[2.6	Release Management	3](#_toc194085193)

[2.7	Performance Tests	3](#_toc194085194)

[2.8	Security Tests	3](#_toc194085195)

[2.9	Usability Tests	3](#_toc194085196)

[2.10	Integration Tests	3](#_toc194085197)

[2.11	Database Tests	3](#_toc194085198)

[3.	FEATURES NOT TO BE TESTED	3](#_toc194085199)

[3.1	Adaption to Future Technologies	3](#_toc194085200)

[3.2	Impact of UI/UX Design	4](#_toc194085201)

[3.3	Security	4](#_toc194085202)

[4.	ITEM PASS/FAIL CRITERIA	4](#_toc194085203)

[4.1	Exit Criteria	4](#_toc194085204)

[5.	REFERENCES	4](#_toc194085205)

[6.	TEST DESIGN SPECIFICATIONS	5](#_toc194085206)

[6.1	Login (LG)	5](#_toc194085207)

[6.1.1 Subfeatures to be tested	5](#_toc194085208)

[6.1.2 Test Cases	5](#_toc194085209)

[6.2	Add User (AU)	6](#_toc194085210)

[6.2.1 Subfeatures to be tested	6](#_toc194085211)

[6.2.2 Test Cases	6](#_toc194085212)

[6.3	Requirement Management (RM)	7](#_toc194085213)

[6.3.1 Subfeatures to be tested	7](#_toc194085214)

[6.3.2 Test Cases	7](#_toc194085215)

[6.4	Traceability (TR)	8](#_toc194085216)

[6.4.1 Subfeatures to be tested	8](#_toc194085217)

[6.4.2 Test Cases	8](#_toc194085218)

[6.5	Change Management (CM)	9](#_toc194085219)

[6.5.1 Subfeatures to be tested	9](#_toc194085220)

[6.5.2 Test Cases	9](#_toc194085221)

[6.6	Reporting and Exporting (RE)	10](#_toc194085222)

[6.6.1 Subfeatures to be tested	10](#_toc194085223)

[6.6.2 Test Cases	10](#_toc194085224)

[6.7	Release Management (RL)	11](#_toc194085225)

[6.7.1 Subfeatures to be tested	11](#_toc194085226)

[6.7.2 Test Cases	11](#_toc194085227)

[6.8	Performance (PF)	11](#_toc194085228)

[6.8.1 Subfeatures to be tested	11](#_toc194085229)

[6.8.2 Test Cases	12](#_toc194085230)

[6.9	Security (SC)	12](#_toc194085231)

[6.9.1 Subfeatures to be tested	12](#_toc194085232)

[6.9.2 Test Cases	12](#_toc194085233)

[6.10	Usability (US)	13](#_toc194085234)

[6.10.1 Subfeatures to be tested	13](#_toc194085235)

[6.10.2 Test Cases	13](#_toc194085236)

[6.11	Integration (IN)	13](#_toc194085237)

[6.11.1 Subfeatures to be tested	13](#_toc194085238)

[6.11.2 Test Cases	14](#_toc194085239)

[6.12	Database (DB)	14](#_toc194085240)

[6.12.1 Subfeatures to be tested	14](#_toc194085241)

[6.12.2 Test Cases	14](#_toc194085242)

[7.	Detailed Test Cases	15](#_toc194085243)

[7.1	LG.AD.01	15](#_toc194085244)

[7.2	LG.AD.02	15](#_toc194085245)

[7.3	LG.RV.01	16](#_toc194085246)

[7.4	LG.RV.02	16](#_toc194085247)

[7.5	LG.SE.01	17](#_toc194085248)

[7.6	LG.SE.02	17](#_toc194085249)

[7.7	AU.AD.01	18](#_toc194085250)

[7.8	AU.AD.02	18](#_toc194085251)

[7.9	AU.AD.03	19](#_toc194085252)

[7.10	AU.RV.01	19](#_toc194085253)

[7.11	AU.SE.01	20](#_toc194085254)

[7.12	RM.CR.01	20](#_toc194085255)

[7.13	RM.CR.02	21](#_toc194085256)

[7.14	RM.CR.03	21](#_toc194085257)

[7.15	RM.CR.04	22](#_toc194085258)

[7.16	RM.RV.01	22](#_toc194085259)

[7.17	RM.RV.02	23](#_toc194085260)

[7.18	TR.BI.01	23](#_toc194085261)

[7.19	TR.BI.02	24](#_toc194085262)

[7.20	TR.IM.01	24](#_toc194085263)

[7.21	TR.IM.02	25](#_toc194085264)

[7.22	CM.HL.01	25](#_toc194085265)

[7.23	CM.HL.02	26](#_toc194085266)

[7.24	CM.VI.01	26](#_toc194085267)

[7.25	CM.VI.02	27](#_toc194085268)

[7.26	RE.FM.01	27](#_toc194085269)

[7.27	RE.FM.02	28](#_toc194085270)

[7.28	RE.SP.01	28](#_toc194085271)

[7.29	RE.SP.02	29](#_toc194085272)

[7.30	RL.BS.01	29](#_toc194085273)

[7.31	RL.CM.01	30](#_toc194085274)

[7.32	PF.RT.01	30](#_toc194085275)

[7.33	PF.RT.02	31](#_toc194085276)

[7.34	PF.LT.01	31](#_toc194085277)

[7.35	SC.ENC.01	32](#_toc194085278)

[7.36	SC.AC.01	32](#_toc194085279)

[7.37	US.NV.01	33](#_toc194085280)

[7.38	US.ER.01	33](#_toc194085281)

[7.39	IN.API.01	34](#_toc194085282)

[7.40	IN.API.02	34](#_toc194085283)

[7.41	DB.ST.01	35](#_toc194085284)

[7.42	DB.ST.02	35](#_toc194085285)

[8. Test Results        36](#_toc194085286)




# <a name="_toc194085182"></a>**INTRODUCTION**
  ## <a name="_toc194085183"></a>**Version Control**

|**Version No**|**Description of Changes**|**Time**|
| :- | :- | :- |
|1\.0|First Version|March 18, 2025|

## <a name="_toc194085184"></a>**Overview**
This test plan is intended to provide a comprehensive evaluation of the CSEK Requirement Management System. The system will be tested in the areas of functionality, security, performance and usability. The test plan will consist of a series of scenarios, and test phases to determine whether the system satisfies the user requirements.
 ## <a name="_toc194085185"></a>**Scope**
This test plan aims to ensure that critical components are tested by defining the test scope of the

CSEK Requirement Management System. The testing process aims to verify that the system satisfies the specified requirements in terms of functionality, safety, performance, and security. 

The testing process will test the core functions of the system such as requirements generation, organization, tracking, and categorization. The bidirectional traceability feature, that allows users to establish links between different types of requirements, will be examined to ensure that it is implemented correctly. Also, the usability and efficiency of the feature that allows users to report their requirements in formats such as PDF and MS Word will be tested.

Security tests will analyze the effectiveness of role-based access control, authentication and authorization mechanisms. The feasibility of Keycloak identity management integration as well as data encryption and secure data transmission methods will be tested. In addition, security analysis will verify whether the system can prevent unauthorized access and protect data protection and confidentiality.

 Performance tests will aim to measure the respond time and scalability of the system. As the system is designed to support 500 users at the same time, system efficiency will be evaluated under various loads.

Scalability tests will examine the system's suitability for future extensions. Eureka's dynamic service discovery and Kafka's communication processes will be tested to examine the operation of the system in different conditions. Also, integration tests will be implemented to verify the compatibility between the components of the system. In this context, it will be checked that the system communicates using REST APIs and gPRC without any problems.

However, some system features are very difficult to test because they do not have measurable metrics or it is not possible to determine their long-term impact through immediate testing. For instance, the extent to a system's adaptability to future technologies cannot be tested because future technologies cannot be fully predicted. Additionally, security tests test known vulnerabilities, although it is not possible to predict hazards that have not yet been discovered. The effects of the user interface are also among the features that cannot be tested.

This testing process aims to verify that the CSEK Requirements Management System satisfies all functional, security and performance requirements, to identify features that cannot be tested, and to ensure that the system is compatible with future enhancements.
## <a name="_toc194085186"></a>**Terminology**

|**Acronym**|**Definition**|
| :-: | :-: |
|SRS|System Requirement Specification - A detailed document containing the technical and functional requirements of a system.|
|UI|User Interface - The visual design and components through which users interact with a software or system.|
|<p>RBAC</p><p></p>|Role-Based Access Control - A security model that determines the operations that users can perform on the system in accordance with certain roles.|
|UAC|User Access Control - A mechanism that manages users' access rights according to their roles and authorizations within the system.|
|SDD|Software Design Document - A document in the software development process that contains details about the design of the software. |
|FT|Functional Testing - The testing process that verifies that the functions of a software system perform in accordance with specified requirements.|
|UX|User Experience - The overall experience and satisfaction level of users when using a system or software.|
|PT|Performance Testing - A testing process that evaluates how a system or software performs under a given load.|
#

# <a name="_ref68518464"></a><a name="_toc194085187"></a>**FEATURES TO BE TESTED**
This section describes the key features of the CSEK Requirements Management System to be tested. The individual features will be tested to verify that the system functionality satisfies expectations and provides the security and performance requirement.
## <a name="_toc194085188"></a>**User Authentication and Access Control** 
The login mechanism of the system and role-based access control (RBAC) will be tested. The authentication and session management with Keycloak integration, where unauthorized users are prevented from accessing, will be tested.
## <a name="_toc194085189"></a>**Requirements Creation and Management**
The system engineers and administrators will be tested on their ability to create, edit, and delete requirements. Tests will include features such as requirement formalization options, and requirement attribute assignment.
## <a name="_toc194085190"></a>**Requirements Traceability**
  	The bi-directional traceability feature of the system will analyze user, system, and sub-header requirements to ensure that they are correctly connected. Also, the function that highlights the affected requirements when changes are made will be tested.
## <a name="_toc194085191"></a>**Change Management**
All changes to the requirements will be verified to be logged and monitored. The visual indicators displaying the changed requirements will be tested. The revocability of deleted requirements will also be examined.
## <a name="_toc194085192"></a>**Reporting and Exporting**
  	Reporting functions of the system will be tested. The accuracy of exporting requirements in MS Word, and PDF formats will be examined.  ## <a name="_toc194085193"></a>**Release Management**
The system will be tested for releases creation, storage, and comparison capabilities. It will be verified that requirements can be stored in specific releases, and that comparisons can be made between different releases.
## <a name="_toc194085194"></a>**Performance Tests**
Since the system offers the capability to support 500 concurrent users, it will be tested with different loads. Also, database efficiency, and response times will be analyzed. 
 ## <a name="_toc194085195"></a>**Security Tests**
The system's encryption mechanisms, session management, and prevention of unauthorized access will be tested. Role-based access control will be verified to be functioning.
 ## <a name="_toc194085196"></a>**Usability Tests**
The system will be tested for easy navigation and understandability of error messages. It will be examined how easily the different user roles can complete the specified tasks, and experience routing difficulties within the system.
  ## <a name="_toc194085197"></a>**Integration Tests**
The system must be compatible with external and internal systems. Data exchange using REST APIs, and communication between microservices using gRPC will be tested.
  ## <a name="_toc194085198"></a>**Database Tests**
It will be tested that the system stores the requirements completely and accurately. Tests will be performed to prevent data loss, conflicts, and corruption.

 # <a name="_toc194085199"></a>**FEATURES NOT TO BE TESTED**
This section describes the features that will not be tested in the CSEK Requirement Management System.
 ## <a name="_toc194085200"></a>**Adaption to Future Technologies**
The system is designed to integrate with future technologies, but compatibility tests cannot be performed because these technologies do not yet exist or cannot be predicted.
  ## <a name="_toc194085201"></a>**Impact of UI/UX Design**
The impact of interface design on user satisfaction in the long term cannot be directly tested. This is a quality that can only be measured through long-term user testing and analysis.
  ## <a name="_toc194085202"></a>**Security**
  Even though testing can be done against known vulnerabilities, the resilience of the system cannot be tested against vulnerabilities that have not yet been discovered.

 # <a name="_toc194085203"></a>**ITEM PASS/FAIL CRITERIA**
This section describes the general rules used to pass or fail test cases for the CSEK Requirements Management System.

**Pass Criteria:**

- If the tested feature works in accordance with the specified requirements.
- If the expected output is produced correctly as specified in the test steps.
- In performance tests, if the system response time is below the specified limits.
- Data integrity is maintained and the system does not cause any loss of information.

 	  **Fail Criteria:**

- If the tested feature does not produce the expected result or causes an error.
- If the system does not satisfy the functional requirements.
- If data inconsistencies, data loss or incorrect data retention are observed.
- If the system loses stability under load up to certain limits.   

  ## <a name="_toc262223609"></a><a name="_toc194085204"></a>**Exit Criteria**
The following exit criteria must be satisfied for the test process to be considered complete and the system to be ready.

- All test cases (100%) have been executed.
- At least 95% of the total test cases are successful.
- Passing all high and medium priority test cases.
- Critical errors (errors that affect the essential functions of the system) have been eliminated.
- Functional and safety requirements are fully satisfied.

 # <a name="_toc194085205"></a>**REFERENCES**
  <a name="_ref67983807"></a>- [CSEK Software Requirements Specification](Software-Requirements-Specification)  
  <a name="_ref67983807"></a>- [CSEK Software Design Document](Software-Design-Document)  
  


 # <a name="_toc194085206"></a>**TEST DESIGN SPECIFICATIONS**
   ## <a name="_toc194085207"></a>**Login (LG)**
   ### <a name="_toc194085208"></a>**Subfeatures to be tested**
   #### **Admin (LG.AD)**
Users with admin role can access all system functions.
 #### **System Engineer (LG.SE)**
System Engineer users can log in, but can only access the requirements management sections.
 #### **Reviewer (LG.RV)**
Reviewer users log in with limited access; they only have read permissions.
 ### <a name="_toc194085209"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|LG.AD.01|3\.2.1|H|Enter a valid admin username and password|
|LG.AD.02|3\.2.1|H|<p></p><p>Enter invalid admin credentials</p>|
|  LG.RV.01|3\.2.1|H|Login as reviewer and view requirement list|
|LG.RV.02|3\.2.1|M|Attempt unauthorized access to admin panel as reviewer|
|LG.SE.01|3\.2.1|H|Login with valid system engineer credentials|
|LG.SE.02|3\.2.1|     M|Attempt to access admin-only pages as System Engineer|
  ## <a name="_toc194085210"></a>**Add User (AU)**
   ### <a name="_toc194085211"></a>**Subfeatures to be tested**
   #### **Admin (LG.AD)**
Admin users can add new users to the system and assign roles.
 #### **System Engineer (LG.SE)**
System Engineer users are not authorized to add users. These attempts should be appropriately blocked.
 #### **Reviewer (LG.RV)**
Reviewer users are not authorized to add users. Such an attempt should be blocked and the appropriate error message displayed.

 ### <a name="_toc194085212"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|AU.AD.01|3\.2.1|H|Add unique admin user|
|AU.AD.02|3\.2.1|H|Add an admin user who already exist|
|AU.AD.03|3\.2.1|M|Add user without assigning a role|
|AU.RV.01|3\.2.1|M|Reviewer tries to access Add User page|
|AU.SE.01|3\.2.1|M|System engineer tries to access Add User page|
##



## <a name="_toc194085213"></a>**Requirement Management (RM)**
 ### <a name="_toc194085214"></a>**Subfeatures to be tested**
   #### **Create,Edit,Delete (RM.CR)**
System Engineer, and admin user can create, edit and delete system and subheader requirements.
 #### **Reviewer (RM.RV)**
Reviewer can only view requirements, not edit them.

 ### <a name="_toc194085215"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|RM.CR.01|3\.2.2|H|Create new user requirement with text, date, number|
|RM.CR.02|3\.2.3|H|Create new system requirement linked to user requirement|
|RM.CR.03|3\.2.4|H|Add subheading requirement and assign header|
|RM.CR.04|3\.2.6|H|Delete requirement and verify it's logged|
|RM.RV.01|3\.2.2|H|Reviewer views user/system requirements|
|RM.RV.02|3\.2.2|     M|Reviewer attempts to edit a requirement|



## <a name="_toc194085216"></a>**Traceability (TR)**
   ### <a name="_toc194085217"></a>**Subfeatures to be tested**
   #### **Bi-directional Tracebility (TR.BI)**
Bidirectional links between requirements can be created and traceability ensured.
 #### **Impact Analysis (TR.IM)**
When a requirement is changed, other affected requirements are visually marked.
### <a name="_toc194085218"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|TR.BI.01|3\.2.5|H|Create bi-directional link between user and system requirements|
|TR.BI.02|3\.2.5|H|Trace from subheading to system requirement|
|TR.IM.01|3\.2.5|M|Edit requirement and verify affected requirements flagged|
|TR.IM.02|3\.2.5|M|Filter requirements by linked/unlinked|








## <a name="_toc194085219"></a>**Change Management (CM)**
 ### <a name="_toc194085220"></a>**Subfeatures to be tested**
 #### **History Logging (CM.HL)**
Every change is logged and stored with user and time information.
 #### **Visual Inducators (CM.VI)**
Changed requirements are indicated by icons.
 ### <a name="_toc194085221"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|CM.HL.01|3\.2.6|H|Edit a requirement and check change log|
|CM.HL.02|3\.2.6|H|Delete a requirement and recover it|
|  CM.VI.01|3\.2.6|M|Verify yellow star for edited unreviewed requirement|
|CM.VI.02|3\.2.6|M|Verify red star on linked requirements after change|








 ## <a name="_toc194085222"></a>**Reporting and Exporting (RE)**
   ### <a name="_toc194085223"></a>**Subfeatures to be tested**
 #### **Export Formats (RE.FM)**
 Users can export requirements in MS Word, PDF, formats.
 #### **Structure Preservation (RE.SP)**
Hierarchical structure and visuals are preserved in export files.

 ### <a name="_toc194085224"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|RE.FM.01|3\.2.8|H|Export requirements in PDF format|
|RE.FM.02|3\.2.8|H|Export requirements in MS Word format|
|  RE.SP.01|3\.2.8|M|Ensure images are included in export|
|RE.SP.02|3\.2.8|M|Use export preview before generating file|





  ## <a name="_toc194085225"></a>**Release Management (RL)**
 ### <a name="_toc194085226"></a>**Subfeatures to be tested**
 #### **Baseline Operations (RL.BS)**
 Admin users can create, version, delete baselines.
 #### **Comparison (RL.CM)**
Different versions should be listed in a comparable way.

 ### <a name="_toc194085227"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|RL.BS.01|3\.2.7|H|Create a baseline with current requirements|
|RL.CM.01|3\.2.7|H|Compare two baselines and list requirement changes|

  ## <a name="_toc194085228"></a>**Performance (PF)**
   ### <a name="_toc194085229"></a>**Subfeatures to be tested**
   #### **Response Time (PF.RT)**
 System operations should complete in under 2 seconds.
 #### **Load Testing (PF.LT)**
Tests should be performed under different loads.

 ### <a name="_toc194085230"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|PF.RT.01|3\.3.1|H|Query requirements and check response time < 2 sec|
|PF.RT.02|3\.3.1|M|Save requirements and check time < 5 sec|
|PF.LT.01|3\.3.1|H|Simulate  concurrent users and observe system behavior|

  ## <a name="_toc194085231"></a>**Security (SC)**
   ### <a name="_toc194085232"></a>**Subfeatures to be tested**
   #### **Data Encryption (SC.ENC)**
 Data must be encrypted with AES-256.
#### **Access Control (SC.AC)**
Unauthorized access must be prevented.

### <a name="_toc194085233"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|SC.ENC.01|3\.3.2|H|Check encryption of data|
|SC.AC.01|3\.3.2|H|Try accessing admin page without login|
1  ## <a name="_toc194085234"></a>**Usability (US)**
   ### <a name="_toc194085235"></a>**Subfeatures to be tested**
   #### **Navigation (US.NV)**
 Users should take no more than four clicks.
#### **Error Feedback (US.ER)**
Errors should be pointed out with clear and understandable messages.
### <a name="_toc194085236"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|US.NV.01|3\.3.4|M|Create a requirement in less than four clicks|
|US.ER.01|3\.3.4|M|Trigger validation error and verify message readability|

## <a name="_toc194085237"></a>**Integration (IN)**
 ### <a name="_toc194085238"></a>**Subfeatures to be tested**
 #### **Rest and gRPC (IN.API)**
 The system should support internal/external integrations with REST API and gRPC.
### <a name="_toc194085239"></a>**Test Cases**

|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|IN.API.01|3\.3.2|H|Send GET request to requirements endpoint via REST API|
|IN.API.02|-|H|Test microservice communication with gRPC between modules|
#


## <a name="_toc194085240"></a>**Database (DB)**
 ### <a name="_toc194085241"></a>**Subfeatures to be tested**
 #### **Data Storage (DB.ST)**
 All data must be correctly saved in PostgreSQL.

 ### <a name="_toc194085242"></a>**Test Cases**


|**TC ID**|**Requirements**|**Priority**|**Scenario Description**|
| :-: | :-: | :-: | :-: |
|DB.ST.01|3\.2.9|H|Save and retrieve user/system/subheading requirements|
|DB.ST.02|3\.2.9|H|Save baseline and verify its presence in database|





# <a name="_toc194085243"></a>**Detailed Test Cases**
   ## <a name="_toc194085244"></a>**LG.AD.01**

|TC\_ID|LG.AD.01|
| :- | :- |
|Purpose|Log in with valid admin credentials|
|Requirements|3\.2.1|
|Priority|High|
|Estimated Time Needed|3 Minutes|
|Dependency|Admin user must exist|
|Setup|Access login screen|
|Procedure|[A01] Enter valid admin username and password<br>[A02] Click 'Login'<br>[V01] System redirects to admin dashboard<br>[V02] Admin role privileges are loaded|
|Cleanup|Logout|

## <a name="_toc194085245"></a>**LG.AD.02**

|TC\_ID|LG.AD.02|
| :- | :- |
|Purpose|Enter invalid admin credentials and verify login fails|
|Requirements|3\.2.1|
|Priority|High|
|Estimated Time Needed|3 Minutes|
|Dependency|None|
|Setup|Ensure admin user exists|
|Procedure|[A01] Go to login page<br>[A02] Enter invalid admin username or password<br>[A03] Click 'Login'<br>[V01] System should display an error message indicating invalid credentials|
|Cleanup|None|

## <a name="_toc194085246"></a>**LG.RV.01**

|TC\_ID|LG.RV.01|
| :- | :- |
|Purpose|Log in as reviewer and view requirements|
|Requirements|3\.2.1|
|Priority|High|
|Estimated Time Needed|3 Minutes|
|Dependency|Reviewer user must exist|
|Setup|Create a reviewer account|
|Procedure|<p> [A01] Go to login page<br> [A02] Enter valid reviewer credentials<br> [A03] Click 'Login'<br> [V01] Reviewer is directed to a limited dashboard</p><p> [V03] Verify the requirements are viewable</p>|
|Cleanup|Logout|

## <a name="_toc194085247"></a>**LG.RV.02**

|TC\_ID|LG.RV.02|
| :- | :- |
|Purpose|Reviewer tries to access admin panel|
|Requirements|3\.2.1|
|Priority|Medium|
|Estimated Time Needed|4 Minutes|
|Dependency|LG.RV.01 should pass|
|Setup|Reviewer must be logged in|
|Procedure|[A01] Log in as reviewer<br>[A02] Manually navigate to admin dashboard<br>[V01] System should block access and display authorization error|
|Cleanup|Logout|

## <a name="_toc194085248"></a>**LG.SE.01**

|TC\_ID|LG.SE.01|
| :- | :- |
|Purpose|Log in as system engineer|
|Requirements|3\.2.1|
|Priority|High|
|Estimated Time Needed|4 Minutes|
|Dependency|SE user must be created|
|Setup|Create a system engineer user|
|Procedure|[A01] Go to login page<br>[A02] Enter valid SE credentials<br>[A03] Click login<br>[V02] Access requirements section|
|Cleanup|Logout|

## <a name="_toc194085249"></a>**LG.SE.02**

|TC\_ID|LG.SE.02|
| :- | :- |
|Purpose|System engineer tries to access admin-only page|
|Requirements|3\.2.1|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|LG.SE.01 should pass|
|Setup|Login as system engineer|
|Procedure|[A01] Log in as system engineer<br>[A02] Try to access /admin<br>[V01] System denies access with proper error|
|Cleanup|Logout|



 ## <a name="_toc194085250"></a>**AU.AD.01**

<table><tr><th valign="top"><b>TC_ID</b></th><th valign="top">AU.AD.01</th></tr>
<tr><td valign="top"><b>Purpose</b></td><td>Add a new unique admin user to the system</td></tr>
<tr><td valign="top"><b>Requirements</b></td><td valign="top">3\.2.1</td></tr>
<tr><td valign="top"><b>Priority</b></td><td valign="top">High</td></tr>
<tr><td valign="top"><b>Estimated Time Needed</b></td><td valign="top">3 Minutes</td></tr>
<tr><td valign="top"><b>Dependency</b></td><td valign="top">LG.AD.01 should pass</td></tr>
<tr><td valign="top"><b>Setup</b></td><td valign="top">Admin user must be logged in</td></tr>
<tr><td rowspan="4" valign="top"><b>Procedure</b></td><td valign="top">	[A01] Navigate to “Add User” page.</td></tr>
<tr><td valign="top"></b>	[A02] Enter a unique username and valid password.</td></tr>
<tr><td valign="top">	[A03] Select “Admin” as role.</td></tr>
<tr><td valign="top">	[V01] Verify success message is shown.</td></tr>
<tr><td valign="top"><b>Cleanup</b></td><td valign="top">Optionally delete the created user</td></tr>
</table>



## <a name="_toc194085251"></a>**AU.AD.02**

<table><tr><th valign="top"><b>TC_ID</b></th><th valign="top">AU.AD.02</th></tr>
<tr><td valign="top"><b>Purpose</b></td><td>Try to add an already existing admin user</td></tr>
<tr><td valign="top"><b>Requirements</b></td><td valign="top">3\.2.1</td></tr>
<tr><td valign="top"><b>Priority</b></td><td valign="top">High</td></tr>
<tr><td valign="top"><b>Estimated Time Needed</b></td><td valign="top">3 Minutes</td></tr>
<tr><td valign="top"><b>Dependency</b></td><td valign="top">AU.AD.01 must be completed</td></tr>
<tr><td valign="top"><b>Setup</b></td><td valign="top">Log in as admin; ensure target username already exists</td></tr>
<tr><td rowspan="4" valign="top"><b>Procedure</b></td><td valign="top">	[A01] Go to “Add User”.</td></tr>
<tr><td valign="top"></b>	[A02] Enter existing username.</td></tr>
<tr><td valign="top">	[A03] Choose “Admin” role and submit.</td></tr>
<tr><td valign="top">	[V01] System should show error: "User already exists".</td></tr>
<tr><td valign="top"><b>Cleanup</b></td><td valign="top">None</td></tr>
</table>




## <a name="_toc194085252"></a>**AU.AD.03**

|TC\_ID|AU.AD.03|
| :- | :- |
|Purpose|Add user without assigning a role|
|Requirements|3\.2.1|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|LG.AD.01 must pass|
|Setup|Log in as admin|
|Procedure|[A01] Navigate to 'Add User' page.<br>[A02] Fill in username and password.<br>[A03] Leave role unselected.<br>[A04] Click submit.<br>[V01] System should prevent action and display validation error|
|Cleanup|None|

## <a name="_toc194085253"></a>**AU.RV.01**

|TC\_ID|AU.RV.01|
| :- | :- |
|Purpose|Reviewer tries to access Add User page|
|Requirements|3\.2.1|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|LG.RV.01 must pass|
|Setup|Log in as reviewer|
|Procedure|[A01] Try to access add-user part.<br>[V01] Access should be denied with proper error or redirection.|
|Cleanup|Logout|

## <a name="_toc194085254"></a>**AU.SE.01**

|TC\_ID|AU.SE.01|
| :- | :- |
|Purpose|System engineer tries to access Add User page|
|Requirements|3\.2.1|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|LG.SE.01 must pass|
|Setup|Log in as system engineer|
|Procedure|[A01] Navigate to Add User with menu.<br>[V01] Access should be restricted and error shown.|
|Cleanup|Logout|


## <a name="_toc194085255"></a>**RM.CR.01**

|TC\_ID|RM.CR.01|
| :- | :- |
|Purpose|Create new user requirement with text, date, number|
|Requirements|3\.2.2|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|LG.SE.01 or LG.AD.01 must pass|
|Setup|Log in as system engineer or admin|
|Procedure|[A01] Navigate to 'Requirements' section.<br>[A02] Click on 'Add Requirement'.<br>[A03] Fill in text, date, number fields.<br>[A04] Save the requirement.<br>[V01] Requirement appears correctly in the list.|
|Cleanup|Optionally delete created requirement|

## <a name="_toc194085256"></a>**RM.CR.02**

|TC\_ID|RM.CR.02|
| :- | :- |
|Purpose|Create new system requirement linked to user requirement|
|Requirements|3\.2.3|
|Priority|High|
|Estimated Time Needed|6 Minutes|
|Dependency|RM.CR.01 must be completed|
|Setup|At least one user requirement must exist|
|Procedure|[A01] Go to 'Add Requirement'.<br>[A02] Choose 'System Requirement'.<br>[A03] Link it to a user requirement.<br>[A04] Save the requirement.<br>[V01] Requirement is saved and correctly linked.|
|Cleanup|None|

## <a name="_toc194085257"></a>**RM.CR.03**

|TC\_ID|RM.CR.03|
| :- | :- |
|Purpose|Add subheading requirement and assign header|
|Requirements|3\.2.4|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.02 must be completed|
|Setup|At least one parent requirement must exist|
|Procedure|[A01] Choose 'Add Requirement'.<br>[A02] Select 'Subheading' as type.<br>[A03] Assign it to an existing requirement.<br>[A04] Save it.<br>[V01] Subheading appears under correct header.|
|Cleanup|None|



## <a name="_toc194085258"></a>**RM.CR.04**

|TC\_ID|RM.CR.04|
| :- | :- |
|Purpose|Delete requirement and verify it's logged|
|Requirements|3\.2.6|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.01 must be completed|
|Setup|Log in as admin or SE; requirement must exist|
|Procedure|[A01] Select a requirement.<br>[A02] Click 'Delete'.<br>[A03] Confirm deletion.<br>[V01] Requirement disappears from list.<br>[V02] Change is logged in history.|
|Cleanup|None|

 ## <a name="_toc194085259"></a>**RM.RV.01**

|TC\_ID|RM.RV.01|
| :- | :- |
|Purpose|Reviewer views user or system requirements|
|Requirements|3\.2.2|
|Priority|High|
|Estimated Time Needed|3 Minutes|
|Dependency|LG.RV.01 must pass|
|Setup|Log in as reviewer|
|Procedure|[A01] Navigate to 'Requirements' section.<br>[V01] All requirements are visible.<br>[V02] No edit or delete options are available.|
|Cleanup|Logout|





## <a name="_toc194085260"></a>**RM.RV.02**

|TC\_ID|RM.RV.02|
| :- | :- |
|Purpose|Reviewer attempts to edit a requirement|
|Requirements|3\.2.2|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|RM.RV.01 must pass|
|Setup|Log in as reviewer|
|Procedure|[A01] Try to open a requirement in edit mode.<br>[V01] Fields are read-only or blocked.<br>[V02] Unauthorized action is prevented.|
|Cleanup|Logout|

1  ## <a name="_toc194085261"></a>**TR.BI.01**

|TC\_ID|TR.BI.01|
| :- | :- |
|Purpose|Create bi-directional link between user and system requirements|
|Requirements|3\.2.5|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.01 and RM.CR.02 must be completed|
|Setup|At least one user and one system requirement must exist|
|Procedure|[A01] Navigate to Traceability view<br>[A02] Select a user requirement<br>[A03] Choose 'Link System Requirement'<br>[A04] Select the related system requirement<br>[A05] Save the traceability link<br>[V01] User requirement shows a backward link<br>[V02] System requirement shows a forward link|
|Cleanup|Remove the test link if needed|



## <a name="_toc194085262"></a>**TR.BI.02**

|TC\_ID|TR.BI.02|
| :- | :- |
|Purpose|Trace from subheading to system requirement|
|Requirements|3\.2.5|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.03 must be completed|
|Setup|At least one subheading linked to a system requirement|
|Procedure|[A01] Navigate to Traceability page<br>[A02] Select the subheading requirement<br>[V01] Linked system requirement appears in traceability view<br>[V02] Trace path is visible and correct|
|Cleanup|None|

## <a name="_toc194085263"></a>**TR.IM.01**

|TC\_ID|TR.IM.01|
| :- | :- |
|Purpose|Edit requirement and verify affected requirements flagged|
|Requirements|3\.2.5|
|Priority|Medium|
|Estimated Time Needed|5 Minutes|
|Dependency|TR.BI.01 must pass|
|Setup|Requirements should already be linked|
|Procedure|[A01] Edit one of the linked requirements<br>[A02] Save changes<br>[V01] Linked requirement is visually flagged (e.g., yellow,red star)<br>[V02] Change log shows relation|
|Cleanup|None|





## <a name="_toc194085264"></a>**TR.IM.02**

|TC\_ID|TR.IM.02|
| :- | :- |
|Purpose|Filter requirements by linked/unlinked|
|Requirements|3\.2.5|
|Priority|Medium|
|Estimated Time Needed|4 Minutes|
|Dependency|TR.BI.01 must be completed|
|Setup|Ensure both linked and unlinked requirements exist|
|Procedure|[A01] Navigate to Requirements page<br>[A02] Use filter dropdown to select Linked<br>[V01] Only linked requirements are shown<br>[A03] Switch filter to Unlinked<br>[V02] Only unlinked requirements are displayed|
|Cleanup|None|

 ## <a name="_toc194085265"></a>**CM.HL.01**

|TC\_ID|CM.HL.01|
| :- | :- |
|Purpose|Edit a requirement and check change log|
|Requirements|3\.2.6|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.01 or RM.CR.02 must be completed|
|Setup|Log in as admin or SE; requirement must exist|
|Procedure|[A01] Navigate to the requirement list<br>[A02] Select and edit a requirement’s description<br>[A03] Save the requirement<br>[A04] Open the change log panel<br>[V01] The edit is listed with user, date, and time<br>[V02] Previous version is accessible if versioning is enabled|
|Cleanup|Optionally revert the change|


 ## <a name="_toc194085266"></a>**CM.HL.02**

|TC\_ID|CM.HL.02|
| :- | :- |
|Purpose|Delete a requirement and recover it|
|Requirements|3\.2.6|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|CM.HL.01 must pass|
|Setup|Requirement must exist|
|Procedure|[A01] Select a requirement and click 'Delete'<br>[A02] Confirm deletion<br>[A03] Open change/history log<br>[A04] Click 'Recover'<br>[V01] Requirement is restored<br>[V02] Status is logged as 'Recovered'|
|Cleanup|None|

## <a name="_toc194085267"></a>**CM.VI.01**

|TC\_ID|CM.VI.01|
| :- | :- |
|Purpose|Verify yellow star for edited unreviewed requirement|
|Requirements|3\.2.6|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|CM.HL.01 must be completed|
|Setup|At least one edited, unreviewed requirement must exist|
|Procedure|[A01] Navigate to the requirements list<br>[V01] Yellow star icon is visible on the edited item<br>[V02] Tooltip explains 'Unreviewed Change'|
|Cleanup|None|




 ## <a name="_toc194085268"></a>**CM.VI.02**

|TC\_ID|CM.VI.02|
| :- | :- |
|Purpose|Verify red star on linked requirements after change|
|Requirements|3\.2.6|
|Priority|Medium|
|Estimated Time Needed|4 Minutes|
|Dependency|TR.BI.01 and CM.HL.01 must be completed|
|Setup|At least one linked requirement must be edited|
|Procedure|[A01] Edit one of the linked requirements<br>[A02] Save and return to requirements list or traceability<br>[V01] Red star icon is shown on both edited and linked items<br>[V02] Tooltip explains reason for visual indicator|
|Cleanup|None|


1  ## <a name="_toc194085269"></a>**RE.FM.01**

|TC\_ID|RE.FM.01|
| :- | :- |
|Purpose|Export requirements in PDF format|
|Requirements|3\.2.8|
|Priority|High|
|Estimated Time Needed|4 Minutes|
|Dependency|RM.CR.01 must be completed|
|Setup|At least one requirement must exist|
|Procedure|[A01] Navigate to the 'Requirements' page<br>[A02] Click on 'Export'<br>[A03] Select format as 'PDF'<br>[A04] Click 'Generate'<br>[V01] A downloadable PDF file is created<br>[V02] File contains all visible requirements|
|Cleanup|None|


 ## <a name="_toc194085270"></a>**RE.FM.02**

|TC\_ID|RE.FM.02|
| :- | :- |
|Purpose|Export requirements in MS Word format|
|Requirements|3\.2.8|
|Priority|High|
|Estimated Time Needed|4 Minutes|
|Dependency|RM.CR.01 must be completed|
|Setup|At least one requirement must exist|
|Procedure|[A01] Go to 'Requirements' section<br>[A02] Choose 'Export' > 'MS Word'<br>[A03] Click 'Generate'<br>[V01] A .docx file is downloaded<br>[V02] Content includes requirement fields and formatting|
|Cleanup|None|

 ## <a name="_toc194085271"></a>**RE.SP.01**

|TC\_ID|RE.SP.01|
| :- | :- |
|Purpose|Ensure images are included in export|
|Requirements|3\.2.8|
|Priority|Medium|
|Estimated Time Needed|5 Minutes|
|Dependency|RE.FM.01 or RE.FM.02 must be completed|
|Setup|Add an image to a requirement|
|Procedure|[A01] Create or edit a requirement and attach an image<br>[A02] Export to PDF or Word<br>[V01] Open the file and verify that the image appears<br>[V02] Check formatting and size consistency|
|Cleanup|None|




 ## <a name="_toc194085272"></a>**RE.SP.02**

|TC\_ID|RE.SP.02|
| :- | :- |
|Purpose|Use export preview before generating file|
|Requirements|3\.2.8|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|RE.FM.01 or RE.FM.02 must be completed|
|Setup|Ensure requirements exist for export|
|Procedure|[A01] Click 'Export' and select format<br>[A02] Click 'Preview' instead of 'Download'<br>[V01] A preview window or modal is shown<br>[V02] Content in preview matches actual export output|
|Cleanup|Close the preview window|

## <a name="_toc194085273"></a>**RL.BS.01**

|TC\_ID|RL.BS.01|
| :- | :- |
|Purpose|Create a baseline with current requirements|
|Requirements|3\.2.7|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.01 and LG.AD.01 must pass|
|Setup|Log in as admin; multiple requirements must exist|
|Procedure|[A01] Navigate to 'Releases' or 'Baseline Management'<br>[A02] Click on 'Create New Baseline'<br>[A03] Enter version name and description<br>[A04] Confirm and save<br>[V01] New baseline appears in the baseline list<br>[V02] It includes current requirements|
|Cleanup|Optionally delete the test baseline|




 ## <a name="_toc194085274"></a>**RL.CM.01**

|TC\_ID|RL.CM.01|
| :- | :- |
|Purpose|Compare two baselines and list requirement changes|
|Requirements|3\.2.7|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RL.BS.01 should be executed at least twice|
|Setup|At least two baselines must exist|
|Procedure|[A01] Go to 'Baseline Comparison' page<br>[A02] Select two different baselines<br>[A03] Click 'Compare'<br>[V01] System displays added, modified, and deleted requirements<br>[V02] Each change is listed with detail|
|Cleanup|None|


  ## <a name="_toc194085275"></a>**PF.RT.01**

|TC\_ID|PF.RT.01|
| :- | :- |
|Purpose|Query requirements and check response time < 2 sec|
|Requirements|3\.3.1|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.01 must be completed|
|Setup|System must contain at least 50 requirements|
|Procedure|[A01] Log in as any valid user<br>[A02] Go to 'Requirements' page<br>[A03] Use the search/filter functionality<br>[V01] The result list should appear in less than 2 seconds<br>[V02] Response time is measured using dev tools or logs|
|Cleanup|None|


  ## <a name="_toc194085276"></a>**PF.RT.02**

|TC\_ID|PF.RT.02|
| :- | :- |
|Purpose|Save requirements and check save time < 5 sec|
|Requirements|3\.3.1|
|Priority|Medium|
|Estimated Time Needed|5 Minutes|
|Dependency|RM.CR.01 must pass|
|Setup|A requirement form should be ready for input|
|Procedure|[A01] Fill in a new requirement form<br>[A02] Click 'Save'<br>[V01] Data is saved and confirmation appears in < 5 seconds<br>[V02] Log or stopwatch confirms save duration|
|Cleanup|Delete test data if necessary|

 ## <a name="_toc194085277"></a>**PF.LT.01**

|TC\_ID|PF.LT.01|
| :- | :- |
|Purpose|Simulate concurrent users and observe system behavior|
|Requirements|3\.3.1|
|Priority|High|
|Estimated Time Needed|15–20 Minutes|
|Dependency|PF.RT.01 must be validated|
|Setup|Use a load testing tool |
|Procedure|[A01] Simulate 50-500 concurrent users logging in and accessing requirements<br>[A02] Record server response time <br>[V01] No crashes or major slowdowns occur<br>[V02] 95% requests return within acceptable time limits|
|Cleanup|Reset test environment if needed|





  ## <a name="_toc194085278"></a>**SC.ENC.01**

|TC\_ID|SC.ENC.01|
| :- | :- |
|Purpose|Check encryption of data|
|Requirements|3\.3.2|
|Priority|High|
|Estimated Time Needed|10 Minutes|
|Dependency|User data must be created (e.g., from AU.AD.01)|
|Setup|Access to backend or database (with admin credentials)|
|Procedure|[A01] Create a user or requirement<br>[A02] Access the database directly<br>[A03] Locate the corresponding entry<br>[V01] Verify that sensitive fields are encrypted<br>[V02] Confirm encryption method is AES-256 |
|Cleanup|Remove test data|

  ## <a name="_toc194085279"></a>**SC.AC.01**

|TC\_ID|SC.AC.01|
| :- | :- |
|Purpose|Try accessing admin page without login|
|Requirements|3\.3.2|
|Priority|High|
|Estimated Time Needed|3 Minutes|
|Dependency|None|
|Setup|Use incognito mode or logout|
|Procedure|[A01] Attempt to open /admin or protected page without logging in<br>[V01] System should redirect to login or show 'Access Denied'|
|Cleanup|None|






 ## <a name="_toc194085280"></a>**US.NV.01**

|TC\_ID|US.NV.01|
| :- | :- |
|Purpose|Create a requirement in less than four clicks|
|Requirements|3\.3.4|
|Priority|Medium|
|Estimated Time Needed|4 Minutes|
|Dependency|LG.SE.01 or LG.AD.01 must pass|
|Setup|Log in as system engineer or admin|
|Procedure|[A01] Click on 'Requirements' from main menu<br>[A02] Click 'Add Requirement'<br>[A03] Fill required fields<br>[A04] Click 'Save'<br>[V01] Requirement is successfully created within 4 clicks<br>[V02] Interface must be clear and intuitive|
|Cleanup|Delete test requirement if needed|

  ## <a name="_toc194085281"></a>**US.ER.01**

|TC\_ID|US.ER.01|
| :- | :- |
|Purpose|Trigger validation error and verify message readability|
|Requirements|3\.3.4|
|Priority|Medium|
|Estimated Time Needed|3 Minutes|
|Dependency|None|
|Setup|Go to requirement creation form|
|Procedure|[A01] Leave a required field empty<br>[A02] Attempt to submit the form<br>[V01] Error message is shown near the field<br>[V02] Message is clear |
|Cleanup|None|



  ## <a name="_toc194085282"></a>**IN.API.01**

|TC\_ID|IN.API.01|
| :- | :- |
|Purpose|Send GET request to requirements endpoint via REST API|
|Requirements|3\.3.2|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|At least one requirement must exist|
|Setup|Use a tool like Postman |
|Procedure|[A01] Open Postman or terminal<br>[A02] Send a GET request to /api/requirements endpoint<br>[A03] Include valid authentication token<br>[V01] Response code is 200 OK<br>[V02] Response body contains list of requirements in JSON|
|Cleanup|None|

 ## <a name="_toc194085283"></a>**IN.API.02**

|TC\_ID|IN.API.02|
| :- | :- |
|Purpose|Test microservice communication with gRPC between modules|
|Requirements|-|
|Priority|High|
|Estimated Time Needed|10 Minutes|
|Dependency|System should be deployed in microservice architecture|
|Setup|Ensure gRPC services are running|
|Procedure|[A01] Trigger an action that invokes a gRPC call <br>[A02] Monitor logs or traces<br>[V01] gRPC communication is successfully initiated<br>[V02] Response is handled correctly by the receiving service|
|Cleanup|None|




1  ## <a name="_toc194085284"></a>**DB.ST.01**

|TC\_ID|DB.ST.01|
| :- | :- |
|Purpose|Save and retrieve user/system/subheading requirements|
|Requirements|3\.2.9|
|Priority|High|
|Estimated Time Needed|6 Minutes|
|Dependency|RM.CR.01, RM.CR.02, RM.CR.03 must be completed|
|Setup|PostgreSQL database must be accessible; test user must be logged in|
|Procedure|[A01] Create one user requirement, one system requirement, one subheading<br>[A02] Check frontend for confirmation of saved data<br>[A03] Access database using pgAdmin or psql<br>[A04] Query the requirements table<br>[V01] All three entries exist in the database<br>[V02] Data matches exactly with what was entered via UI|
|Cleanup|Delete test entries if needed|

 ## <a name="_toc194085285"></a>**DB.ST.02**

|TC\_ID|DB.ST.02|
| :- | :- |
|Purpose|Save baseline and verify its presence in database|
|Requirements|3\.2.9|
|Priority|High|
|Estimated Time Needed|5 Minutes|
|Dependency|RL.BS.01 must pass|
|Setup|At least one baseline must be created|
|Procedure|[A01] Create a new baseline from the UI<br>[A02] Open database and navigate to 'baselines' table<br>[A03] Run a SELECT query to list baselines<br>[V01] The newly created baseline appears in the table<br>[V02] Linked requirement IDs are also stored in related tables|
|Cleanup|Delete test baseline from database if needed|  


## <a name="_toc194085286"></a>**8. Test Results**

TC_ID | Priority | Date_Run | Run_By | Result | Definition
-- | -- | -- | -- | -- | --
LG.AD.01 | High | 13.05.2025 | Kıvılcım Işık | PASS | Log in with valid admin credentials.
LG.AD.02 | High | 13.05.2025 | Kıvılcım Işık | PASS | Enter invalid admin credentials and verify login fails.
LG.RV.01 | High | 13.05.2025 | Kıvılcım Işık | PASS | Log in as reviewer and view requirements.
LG.RV.02 | Medium | 13.05.2025 | Kıvılcım Işık | PASS | Reviewer tries to access admin panel.
LG.SE.01 | High | 13.05.2025 | Kıvılcım Işık | PASS | Log in as system engineer.
LG.SE.02 | Medium | 13.05.2025 | Kıvılcım Işık | PASS | System engineer tries to access admin-only page.
AU.AD.01 | High | 13.05.2025 | Sarper Erbar | PASS | Add a new unique admin user to the system.
AU.AD.02 | High | 13.05.2025 | Sarper Erbar | PASS | Try to add an already existing admin user.
AU.AD.03 | Medium | 13.05.2025 | Sarper Erbar | PASS | Add user without assigning a role.
AU.RV.01 | Medium | 13.05.2025 | Sarper Erbar | PASS | Reviewer tries to access Add User page.
AU.SE.01 | Medium | 13.05.2025 | Sarper Erbar | PASS | System engineer tries to access Add User page.
RM.CR.01 | High | 13.05.2025 | Can Mete Bozar | PASS | Create new user requirement with text, date, number.
RM.CR.02 | High | 13.05.2025 | Can Mete Bozar | PASS | Create new system requirement linked to user requirement.
RM.CR.03 | High | 13.05.2025 | Can Mete Bozar | PASS | Add subheading requirement and assign header.
RM.CR.04 | High | 13.05.2025 | Can Mete Bozar | PASS | Delete requirement and verify it's logged.
RM.RV.01 | High | 13.05.2025 | Can Mete Bozar | PASS | Reviewer views user or system requirements.
RM.RV.02 | Medium | 13.05.2025 | Can Mete Bozar | PASS | Reviewer attempts to edit a requirement.
TR.BI.01 | High | 13.05.2025 | Eray Emir | PASS | Create bi-directional link between user and system requirements.
TR.BI.02 | High | 13.05.2025 | Eray Emir | PASS | Trace from subheading to system requirement.
TR.IM.01 | Medium | 13.05.2025 | Eray Emir | PASS | Edit requirement and verify affected requirements flagged.
TR.IM.02 | Medium | 13.05.2025 | Eray Emir | PASS | Filter requirements by linked/unlinked.
CM.HL.01 | High | 13.05.2025 | Eray Emir | PASS | Edit a requirement and check change log.
CM.HL.02 | High | 13.05.2025 | Eray Emir | FAIL | Delete a requirement and recover it.
CM.VI.01 | Medium | 13.05.2025 | Kıvılcım Işık | PASS | Verify yellow star for edited unreviewed requirement.
CM.VI.02 | Medium | 13.05.2025 | Kıvılcım Işık | PASS | Verify red star on linked requirements after change.
RE.FM.01 | High | 13.05.2025 | Eray Emir | PASS | Export requirements in PDF format.
RE.FM.02 | High | 13.05.2025 | Eray Emir | PASS | Export requirements in MS Word format.
RE.SP.01 | Medium | 13.05.2025 | Sarper Erbar | FAIL | Ensure images are included in export.
RE.SP.02 | Medium | 13.05.2025 | Sarper Erbar | PASS | Use export preview before generating file.
RL.BS.01 | High | 13.05.2025 | Kıvılcım Işık | PASS | Create a baseline with current requirements.
RL.CM.01 | High | 13.05.2025 | Kıvılcım Işık | PASS | Compare two baselines and list requirement changes.
PF.RT.01 | High | 13.05.2025 | Can Mete Bozar | PASS | Query requirements and check response time < 2 sec.
PF.RT.02 | Medium | 13.05.2025 | Can Mete Bozar | PASS | Save requirements and check save time < 5 sec.
PF.LT.01 | High | 13.05.2025 | Can Mete Bozar | PASS | Simulate concurrent users and observe system behavior.
SC.ENC.01 | High | 13.05.2025 | Sarper Erbar | FAIL | Check encryption of data.
SC.AC.01 | High | 13.05.2025 | Sarper Erbar | PASS | Try accessing admin page without login.
US.NV.01 | Medium | 13.05.2025 | Kıvılcım Işık | PASS | Create a requirement in less than four clicks.
US.ER.01 | Medium | 13.05.2025 | Kıvılcım Işık | PASS | Trigger validation error and verify message readability.
IN.API.01 | High | 13.05.2025 | Eray Emir | PASS | Send GET request to requirements endpoint via REST API.
IN.API.02 | High | 13.05.2025 | Eray Emir | FAIL | Test microservice communication with gRPC between modules.
DB.ST.01 | High | 13.05.2025 | Eray Emir | PASS | Save and retrieve user/system/subheading requirements.
DB.ST.02 | High | 13.05.2025 | Eray Emir | PASS | Save baseline and verify its presence in database.

