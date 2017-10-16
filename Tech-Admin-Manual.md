# <a name="UM"> USERS MANUAL

<br><br>
## Table of Contents
- <a href="#DoT"> Definition of Terms </a>
- <a href="#Us"> Users </a>
- <a href="#AddingNU"> Adding A New User </a>
  - <a href="#AAAASU"> Automatic Autonomous User Addition </a>
  - <a href="#AAUMD"> CSV Import </a>
  - <a href="#CSVI"> Individual User Addition In the Group's page </a>
  - <a href="#+A+NB"> Individual User Addition In the Teacher's page </a>
  - <a href="#TeachAddingNU"> Individual User Addition In the Student's page </a>
  - <a href="#ARF"> Access Request Form </a>
- <a href="#MLAA"> ML App Access </a>
  - <a href="#MLAALP"> Login Page </a>
  - <a href="#MLAALPr"> Login Process </a>
- <a href="#GTA"> Tech Admin </a>
  - <a href="#AdminAANU"> Adding A New user </a>
  - <a href="#AdminMUA"> Group Page: Managing Admins </a>
  - <a href="#AdminMUT"> Group Page: Managing Teachers </a>
  - <a href="#AdminMUS"> Group Page: Managing Students </a>
  - <a href="#AdminGM"> Group Page: Sub Group Management </a>
       - <a href="#AdminGMAANSG"> Adding A New Sub-Group </a>
       - <a href="#AdminGMGNAUAE"> Group Name And User Allocations Edit </a>
       - <a href="#AdminGMTST"> The Search Table </a>
  - <a href="#TTPMT"> Teacher's Page: Teachers Management </a>
  - <a href="#TTPMS"> Teacher's Page: Students Management </a>
  - <a href="#TTPMC"> Teacher's Page: Class Management </a>
- <a href="#Ts"> Teachers </a>
  - <a href="#TsMS"> Managing Students </a>
  - <a href="#TsMC"> Managing Classes </a>
- <a href="#LGS"> Students </a>
- <a href="#Special"> Special Functions/Features </a>
  - <a href="#HKey"> Special Access Key to Modify Hints </a>
  - <a href="#SMode"> Steward Mode In Autonomous User's VA Preferences </a>
  - <a href="#MAG"> Masking A Group From The User's Log </a>

<br><br><br><br>
<a href="#UM"> [BACK TO TOP] </a> 
# <a name="DoT"> Definition of Terms

&nbsp;&nbsp;<a name="ASW"> **ASW** &nbsp;- _Assessed Student Words_ <br>
&nbsp;&nbsp;<a name="LS"> **LS** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- _Letter Scope_ <br> 
&nbsp;&nbsp;<a name="ML"> **ML** &nbsp;&nbsp;&nbsp;&nbsp;- _Magic Ladder_ <br> 
&nbsp;&nbsp;<a name="SA"> **SA** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- _Super Admin_ <br> 
&nbsp;&nbsp;<a name="VA"> **VA** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- _Vocabulary Assessment_ <br> 
&nbsp;&nbsp;<a name="WS"> **WS** &nbsp;&nbsp;&nbsp;&nbsp;- _Word Scope_ <br>
<br><br><br><br>

<a href="#UM"> [BACK TO TOP] </a> 
# <a name="Us"> Users

The following users consist a **Lite Group**:
<dl><dd> <a href="#GTA"> Tech Admin </a></dd>
<dd><a href="#Ts"> Teacher </a></dd>
<dd><a href="#LGS"> Students </a></dd>

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 
# <a name="AddingNU"> **Adding A New User**

|<a name="AAAASU"> I. Automatic Autonomous User Addition|
|------------ |
|<br><br> When a prospective user access the **ML** app using an email add that's not yet in the system, the user will be logged still and added automatically as an **Autonomous Student** under the **Autonomous Group** with a default **`Guest User`** name. <br><br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/30207791-46f1177e-94c3-11e7-9f30-1f5ed9a10bbb.png) </dd> <br><br> The new **Autonomous** user may initiate to be transferred to an **Admin** or a **Teacher** user type. The user just need to submit a **Change Status** request which is subject for approval by a **Super Admin**. But **Change Status** option in the menu will be made available only after the user do an **`Edit Profile`**. <br><br> The **`Edit Profile`** and **`Change Status`** options are part of the **Logout** pop up menu which is accessible by a right click on the user's name located at the upper right corner of the **WS** landing page. <br><br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/30164443-2251a85c-940f-11e7-90ea-bfc9fa7b2f72.png) </dd> <br><br> _**Edit Profile Pop Up Window**_ <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31271780-5042f244-aabb-11e7-9359-9ddfdc1d0b58.png) </dd><br><br> _**Change Status Pop Up Window**_ <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31271970-d10a048a-aabb-11e7-9fab-b8fb4f4a6e30.png)</dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="AAUMD"> II. Through A `CSV Import`|
|------------ |
|<br><br>  Each **CSV** file may contain more than one **User** and **User Type**. A separate wiki is made for the detailed instruction: [Group User Configuration Through CSV Import](https://github.com/LearningStewards/ML/wiki/Group-User-Configuration-Through-CSV-Import) <br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="CSVI"> III. Individual User Addition In the Group's page|
|------------ |
|<br><br> This is available for both **SA**'s and **Tech Admins**. <br><br> Here's the step by step procedure: <br><br> <dl><dd> **A.** Open the Group's page. <br><br> Either through the **Admin** menu, or <br><br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31368595-520d9630-adb1-11e7-82a2-1e393d9e4deb.png) </dd><br><br> through the **Group**'s icon in the breadcrumbs. <br><br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31368643-a683ee9e-adb1-11e7-9423-a348b73fadd0.png) </dd><br><br></dd><dd> **B.** Click the ![image](https://user-images.githubusercontent.com/17246900/31272476-aea8f58e-aabd-11e7-9544-abe636ee778c.png) or ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button. <br><br> This buttons are located just across each user type header. <br><br><br> <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31272476-aea8f58e-aabd-11e7-9544-abe636ee778c.png) button for an **Assigned Student** located just above the **Students** table of each list of **Teachers** available. <br><br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/29766168-7341fc82-8c10-11e7-8c6a-02dc3e9f9da9.png) </dd></dd> <br><br> <dd> ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button for **Admin**, **Teacher** and **Autonomous Student** located in the opposite side of each mentioned user type headers. <br><br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/29766382-280e6632-8c11-11e7-93f4-f873a3710557.png) </dd></dd> <br><br> </dd><dd> **C.** Provide the required information. <br><br><dl><dd> _For a new **Admin** user_: <br> ![image](https://user-images.githubusercontent.com/17246900/29766786-8ff7e3c6-8c12-11e7-8b67-6718c2762810.png) </dd> <br> <dd> _For a new **Teacher** user_: <br> ![image](https://user-images.githubusercontent.com/17246900/29766954-2e4afaea-8c13-11e7-8eeb-8cbded10ff7f.png) </dd> <br> <dd> _For a new **Autonomous Student** user_: <br> ![image](https://user-images.githubusercontent.com/17246900/29767039-7b812a50-8c13-11e7-8289-1ec59d9b6478.png) </dd> <br> <dd> _For a new **Assigned Student** user_: <br> ![image](https://user-images.githubusercontent.com/17246900/29767089-af55d128-8c13-11e7-989b-839e946c8bc6.png) </dd> <br><br> </dd><dd> **D.** Once all the required information are provided, just click the ![image](https://user-images.githubusercontent.com/17246900/31600741-2047d556-b28a-11e7-8e03-d2beeed9ecc5.png) button to finally add the user. </dd></dd> <br><br><dd> <a name="ItT"> <br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="+A+NB"> IV. Individual User Addition In the Teacher's page|
|------------ |
|<br><br> This is also available for both **SA**'s and **Tech Admins**. Only **Assigned Student Users** can be added here. The new **Student** will be under the same **Group** of the **Teacher** the **New User** was added to. <br><br> Here's the step by step procedure: <br><br> <dl><dd> **A.** Open the **Teacher**'s page. <br><br> This page is accessible either through the **Admin** menu or the **Teachers** icon in the breadcrumbs line of the apps pages. **Teachers** icon is available to **Tech Admins** only. <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31005306-b24aeafa-a52a-11e7-8d8c-21a9df370a28.png) </dd></dd><dd> **B**. Now click the ![image](https://user-images.githubusercontent.com/17246900/31264850-2f60f84a-aa9e-11e7-86fd-8afcdf7dd460.png) button located under the **Actions** column.  <br><br> There are set of buttons in the **Actions** column available for each **Teacher**. Select the button of the **Teacher** where the **Student**/s should be added. This will load the **Student**'s page. <dl><dd> <br>![image](https://user-images.githubusercontent.com/17246900/31075069-53f390c8-a7a6-11e7-9f51-1be4036cf0fb.png)<br></dd></dd><dd> **C**. In the **Student**'s page, click the ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button located above the **Student**'s table at the upper left hand side. <br><br> </dd><dd> **D**. When the **Add Student** page is loaded, fill up the required information and press the ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) button to finish the transaction. <br><dl><dd>![image](https://user-images.githubusercontent.com/17246900/31075198-f448225a-a7a6-11e7-94f9-e3d01a29cab2.png)</dd></dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="TeachAddingNU"> V. Individual User Addition In the Student's page|
|------------ |
|<br><br> This is only available for **Teacher** users. Only **Assigned Student Users** can be added here. The new **Student** will be under the same **Group** of the **Teacher** who initiated the addition. <br><br> Here's the step by step procedure: <br><br> <dl><dd> **A.** First, in the **Student**'s page, click the ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button located at the top left of the **Student** table. The **Student**'s page is accessible either through the **Admin** menu or the **Student**'s icon in the **Breadcrumbs**. <dl><dd>![image](https://user-images.githubusercontent.com/17246900/30105453-35891822-932b-11e7-8772-04985dfee550.png) </dd><br><br> </dd><dd>**B.** Then in the **`Add Student`** page, provide all the required information and press the ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) button. <dl><dd>![image](https://user-images.githubusercontent.com/17246900/30107344-075328f2-9331-11e7-9c63-1bdc404e4c5a.png) </dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="ARF"> VI. Tech Admin Access Request Form|
|------------ |
|<br><br> This is also available for both **SA**'s and **Tech Admins**. The new user will be automatically added under the **Group** where the **Access Request Form URL** is taken. <br><br> Here's the step by step procedure:<br><br> <dl><dd> **A.** First, an **Admin** must generate an **Access Request Form URL** if there is none yet. This **URL** will be shared or sent to the prospective new user to access the said form.<br><br> Here's how to generate one: <dl><dd> **1.** In the **Group**'s page where the new user will be added, select the user type to generate from the **`Select User Level`** dropdown list in the **Access Request Forms** table then click the ![image](https://user-images.githubusercontent.com/17246900/31275948-00cd89de-aacc-11e7-83ba-388b31eb90d9.png) button just next to the dropdown list field. <br> ![image](https://user-images.githubusercontent.com/17246900/29769915-ffaa56ca-8c1e-11e7-8c3e-25038b6a88fa.png)  </dd> <br> <dd> **2.** After this, the **Access Request Group Form** page will be loaded. <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/29771067-95f08bb8-8c24-11e7-9e8a-40b13a722553.png) </dd><br><br> Here, aside from the provision of the **Admin Access Request Form URL** link, the following can also be done from this page: <br><br><dl><dd> _**Edit Email Confirmation Template**_ <br> <dl><dd> The **Admin** may edit here the **Confirmation Email** being sent to the prospective user right after submitting an **Access Request Form**. </dd></dd><dd> _**Edit Email Approval Template**_ <br><dl><dd> The email the prospective user receives when the forwarded request is already approved. </dd></dd><dd> _**Edit Email Rejection Template**_ <br><dl><dd> Email sent when the request is declined. </dd></dd></dd></dd> <br><br> <dd> **B.** The generated link can now be shared to prospective new user/s: ![image](https://user-images.githubusercontent.com/17246900/30100106-4051470e-931a-11e7-9ba8-dee92865e4ff.png) </dd> <br><br> <dd> **C.** This link, when used by the prospective new user, will load the **Access Request Form** which need to be filled up and submitted. Upon access, the prospective user will be required to login to **Google** first. The **Access Request Form** will be loaded right after. Data or information needed will vary per user type. Here's a sample for a **Student Access Request Form**: ![image](https://user-images.githubusercontent.com/17246900/30101604-8c555a1e-931f-11e7-99c2-e44a12338d90.png) ![image](https://user-images.githubusercontent.com/17246900/30101687-d57f1806-931f-11e7-9f40-af729f25d05a.png) </dd> <br><br> <dd> **D.** Lastly, once the form is submitted, an **Admin** may now login to **ML** and approve or decline the request. A **Confirmation** email will be sent to the prospective user right after the submission of the **Access Request**. <br> ![image](https://user-images.githubusercontent.com/17246900/30107740-35c626ac-9332-11e7-8a49-f37913ad55d1.png) <br><br> To approve, simply select the ![image](https://user-images.githubusercontent.com/17246900/31329219-9e2e1e14-ad0b-11e7-83f2-c6b0a09f4ac8.png) button then press the ![image](https://user-images.githubusercontent.com/17246900/31329424-a493a642-ad0c-11e7-86ae-4dad22cae8fe.png) button in the pop up confirmation notice. <br>![image](https://user-images.githubusercontent.com/17246900/31329375-64afa4b8-ad0c-11e7-91bc-957925fd0e9f.png) <br><br> ![image](https://user-images.githubusercontent.com/17246900/31599924-06710362-b287-11e7-88d4-c55b72be088f.png) <br><br> In the **Approval** page, press the ![image](https://user-images.githubusercontent.com/17246900/31329219-9e2e1e14-ad0b-11e7-83f2-c6b0a09f4ac8.png) button to finally end the process and add the new user. This notification will show up if the process was successful: _**`New request has been approved`**_. An **Approval** email will be sent to the new user right after the process. <br><br> ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) button is also provided to stop the process. <br><br> The following buttons are also available in the **Actions** column of the **Access Request** table: <br><br> <dl><dd>![image](https://user-images.githubusercontent.com/17246900/31265007-20747680-aa9f-11e7-9b48-b24c86bfcab4.png)<br> This will show the available info provided by the prospective user in the  **Access Request Form**. </dd><br><br> <dd> ![image](https://user-images.githubusercontent.com/17246900/31330826-88666c88-ad12-11e7-9547-ab4cf48514b4.png)<br> This will transfer the request to the **Declined Requests** table just below the **Access Requests** Table. Prospective users with declined request can still do another **Access Request**. A **Rejection** email will be sent to the prospective user once the request was declined. </dd><br><br> <dd> ![image](https://user-images.githubusercontent.com/17246900/31331079-a10b09d2-ad13-11e7-9b05-ac83981e2c8c.png)<br> This will remove the request, whether approved or not, in the list. </dd></dd>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

# <a name="MLAA"> ML App Access

|<a name="MLAALP">Login Page|
|------------ |
|<br><br> Currently, this is the **ML** app login page. <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/30211469-c10180f2-94d3-11e7-82bf-af333283520b.png) </dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="MLAALPr">Login Process|
|------------ |
|<br><br>  To login, **first**, input this **URL**: https://mymagicladder.org/ml/login in the browsers web address bar. The following **URL** shortcuts will also lead to the opening of the login page if the user is not yet logged to his/her **Google** account: <br><br><dl><dd>_https://mymagicladder.org/ml/user (will open the **Homepage** after logging in)_ </dd><dd>_https://mymagicladder.org/ml/pws (will open the **WS** landing page after logging in)_</dd><dd>_https://mymagicladder.org/ml/pls (will open the **LS** page after logging in)_</dd><dd>_https://mymagicladder.org/ml/pva (will open the **VA** page after logging in)_</dd>  <br><br> **Next**, click the ![image](https://user-images.githubusercontent.com/17246900/31336107-fdea4f64-ad27-11e7-93e6-1350b306df12.png) button. <br><br> If the user have logged in to **Google** prior to accessing the **ML** app, the **Homepage** will be loaded directly. Otherwise, the user will then be redirected to the **Google** login page. Just provide the **Google** email add and password and the **Homepage** will be loaded afterwards. <br><br> |

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

# <a name="GTA"> Tech Admin
All of **Tech Admin**'s functions/responsibilities are also available to **SA**'s as well. <br>
Aside from the regular apps features (**_WS_**, _**LS**_, _**VA**_ and _**List Generator**_), the following are also available for a **Tech Admin**:
<br><br>

|<a name="AdminAANU"> I. Adding A New Lite Group User|
|------------ |
| <br><br> A **Tech Admin** can add these user types to his current **Group** and **Sub Group**:  **_Tech Admins_**, _**Teachers**_, _**Assigned Students**_ and _**Autonomous Students**_. <br><br> Please refer <a href="#AddingNU">here</a> for the details. <br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="AdminMUA"> II. Group Page: Managing An Admin|
|------------ |
|<br><br> Here's what a **Tech Admin** can do in the **Group**'s page **Admin** table: <br><br><dl><dd> **A. Editing Admin's Info** <br><dl><dd> Click the ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) button under the **`Actions`** column of the **Admin's** table. <br><br> This will load the **Edit Admin** page with the exact same fields that you will see in the **New Admin** page except that the existing information are already provided in its related field boxes. <br><br>![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) & ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) buttons are also provided. <br> ![image](https://user-images.githubusercontent.com/17246900/30897373-7c63c59a-a388-11e7-9e70-6b6e2f05da3f.png) <br><br> </dd></dd><dd> **B. Deleting an Admin** <br> <dl><dd> When deleting an **Admin** account, once the ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png) button is pressed, a warning notice will pop up . Confirming the deletion, by selecting the ![image](https://user-images.githubusercontent.com/17246900/31329424-a493a642-ad0c-11e7-86ae-4dad22cae8fe.png) button in the pop up box, will remove the said user from the **Group**'s list. ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png) button is located under the **Action**'s column. <br>![image](https://user-images.githubusercontent.com/17246900/30897508-328be514-a389-11e7-8b35-c5da53413080.png) </dd></dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="AdminMUT"> III. Group Page: Managing a Teacher|
|------------ |
|<br><br>  Here's what a **Tech Admin** can do in the **Group**'s page **Teacher**'s table: <br><br><dl><dd>  **A. Editing Teachers Info** <br><dl><dd> Just click the provided ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) button under the **`Actions`** column of the **Teacher's List** table. <br> ![image](https://user-images.githubusercontent.com/17246900/30277556-bf2ff9fc-973a-11e7-943e-f37e02705014.png) <br><br> When the ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) button is selected, the **Modify Teacher** page will be loaded with the exact same fields that you will see in the **New Teachers** page except that the existing **Teachers** information are already provided in its related field boxes. <br>![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) & ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) buttons are also provided in the **Modify Teacher** page. <br> ![image](https://user-images.githubusercontent.com/17246900/30278154-4c400eda-973c-11e7-9773-e619ad40b925.png) <br><br> </dd></dd><dd> **B. Deleting a user** <br> <dl><dd> When deleting a **Lite Group Teacher** account, a warning notice pop up once the ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png) button is pressed. Confirming the deletion will remove the selected **Teacher** from the **Group**'s list. The said button is located under the **`Actions`** column as well together with the ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) button. <br>![image](https://cloud.githubusercontent.com/assets/17246900/24041288/a1966efa-0b47-11e7-9f96-d6c51dc39489.png) </dd></dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="AdminMUS"> IV. Group Page: Managing a Student|
|------------ |
|<br><br>  Here are the buttons in the **`Actions`** column of the **Assigned ** & **Autonomous Student**'s **Table**: <br><br><dl><dd> **A. ![image](https://user-images.githubusercontent.com/17246900/31274222-a0487120-aac4-11e7-872d-27ba7c61e7c0.png)** <dl><dd> Once clicked, a confirmation notice will pop up. The selected student will then be added in the list of **Teachers** in that **Lite Group** and will be removed from the **Students** list after confirming the transfer. <br>![image](https://cloud.githubusercontent.com/assets/17246900/24042745/4b26dc6a-0b4e-11e7-8756-e3d4ec0bd8a1.png)</dd></dd><br><br><dd> **B. ![image](https://user-images.githubusercontent.com/17246900/31274350-239e0756-aac5-11e7-9927-aa4d5c147af4.png)** (_for **Assigned Students**_) <dl><dd> When this button is clicked, a confirmation notice will pop up. The selected student will then be added in the list of **Autonomous Student** in that **Lite Group** and will be removed from the **Students** list after confirming the transfer. <br>![image](https://user-images.githubusercontent.com/17246900/30483754-9e50f6e6-9a5a-11e7-90ce-591c86d9158e.png)</dd></dd><br><br><dd> **C. ![image](https://user-images.githubusercontent.com/17246900/31274313-f991b4a8-aac4-11e7-9312-02b9b7a509d5.png)** (_for **Autonomous Students**_) <dl><dd> When this button is clicked, the **`Convert Autonomous to Student`** page will be loaded. Click the **`Select Teacher`** dropdown box to search to whose **Teacher** the **Student** will be placed under. Selecting either the ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) or ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) button will finalize the process and the previous **Group**'s page will be loaded. <br>![image](https://user-images.githubusercontent.com/17246900/30897100-fd058d0c-a386-11e7-9d67-d9dff143c13c.png)</dd></dd><br><br><dd> **D. ![image](https://user-images.githubusercontent.com/17246900/31274518-d75005f6-aac5-11e7-98f1-6cc41fa0eff6.png) A User Button** <dl><dd> This is for **Assigned Students** only. A **Reassign Teacher** box will pop up once this button is clicked. Just press the **`Select Teacher`** dropdown box to choose whose **Teacher** the student will be transferred to. Clicking the ![image](https://user-images.githubusercontent.com/17246900/31274518-d75005f6-aac5-11e7-98f1-6cc41fa0eff6.png) button at the bottom right of the pop up box will finalize the **Student** transfer. The process may be stopped anytime by clicking the ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) button located just beside the ![image](https://user-images.githubusercontent.com/17246900/31274518-d75005f6-aac5-11e7-98f1-6cc41fa0eff6.png) button. <br>![image](https://cloud.githubusercontent.com/assets/17246900/24042769/6d47077a-0b4e-11e7-8ad9-017a4e2fe032.png)</dd></dd><br><br><dd> **E. ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png)** <dl><dd> When the ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) button is selected, the **New Student** page will be loaded but this time, the existing **Students** information that needs editing are already provided in its related field boxes. <br>![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) & ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) buttons are also provided. ![image](https://user-images.githubusercontent.com/17246900/30484468-0179c0e8-9a5d-11e7-824c-9469755515ec.png) </dd></dd><br><br><dd> **F. ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png)** <dl><dd> Once clicked, a notice will pop up to confirm the deletion. <br> ![image](https://user-images.githubusercontent.com/17246900/30736358-03d59a26-9fb5-11e7-8a76-f54f1a7e6325.png) </dd></dd></dd><dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="AdminGM"> V. Group Page: Sub Group Management|
|------------ |
|<br><br> Here's what an **Admin** can do in the **Sub Groups** table in the **Groups** page: <br><br><dl><dd> <a name="AdminGMAANSG"> **A. Adding A New Sub-Group** <dl><dd> Inside the **`Sub Groups`** table, a ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button is provided. <br> ![image](https://user-images.githubusercontent.com/17246900/30898402-cc2e91d6-a38d-11e7-858f-409a2ae570e4.png) If clicked, the **Add Group** page will be loaded. <br>![image](https://user-images.githubusercontent.com/17246900/30898288-2fa02f78-a38d-11e7-82df-834ebbb41f2e.png) Just fill in the required fields and press the ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) button to add the new **Sub Group**. Fields related to the **Sub Groups Admin** (_in red box in the pic above_) are optional fields. </dd></dd><dd> <a name="AdminGMGNAUAE"> **B. Group Name And User Allocations Edit** <dl><dd> In the **`Group Actions`** table, which is located at the top most part of each **Groups** page just below the breadcrumbs, pressing the ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) button will load the **Edit Group** page. <br> ![image](https://user-images.githubusercontent.com/17246900/30744645-9bbf7724-9fd5-11e7-9256-13818cc6a5c6.png) <br> ![image](https://user-images.githubusercontent.com/17246900/30744721-ffaebd94-9fd5-11e7-9723-ef384d929274.png) Here, an **Admin** can either edit the **Group**'s page and the user allocation (_maximum number of users allowed to the **Group**_) for **Teachers** and **Students**. To do so, simply change/edit the appropriate field that needs updating then click the ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) or ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) button whichever is necessary. </dd></dd><br><br><dd> <a name="AdminGMTST"> **C. The Search Table** <dl><dd> Inside the **Search** table is the **`Search Email`** box. A user may use this to find the **Group** a certain user belongs to. Just input the full email add on the **`Search Email`** box then press the search icon next to it. <br> ![image](https://user-images.githubusercontent.com/17246900/30745582-61cd03fc-9fd9-11e7-83c6-3e2773c230e9.png)  </dd></dd></dd></dd></dd> <br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="TTPMT"> VI. Teacher's Page: Teachers Management|
|------------ |
|<br><br> **Teacher**'s page is accessible either through the **Admin** menu or the **Breadcrumbs** icon. Please see pic below. <br><br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31264604-e88ea44a-aa9c-11e7-845a-5a122555ce1c.png) </dd><br><br> Here are what an **Admin** can do in this page: <br><br><dl><dd> **Teacher**'s info can be edited here. Just click the edit icon ![image](https://user-images.githubusercontent.com/17246900/31264706-6acaa256-aa9d-11e7-9f72-9ea0cefbd920.png) of the **Teacher** under the **Action**'s column. <br> ![image](https://user-images.githubusercontent.com/17246900/31075758-ad9fc0d0-a7a9-11e7-9fd5-c1a7b5069bbb.png)<br><br> <br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="TTPMS"> VII. Teacher's Page: Students Management|
|------------ |
|<br><br>  Click the selected **Teacher**'s ![image](https://user-images.githubusercontent.com/17246900/31264850-2f60f84a-aa9e-11e7-86fd-8afcdf7dd460.png) button under the **Actions** column to load the **Students** page.  <br><br> <dl><dd> **A. Add Student/s** <dl><dd> Refer <a href="#ItT">here</a> for the procedure. </dd></dd><br><br> <dd> **B. Actions column buttons** <br><br><dl><dd> **1.** ![image](https://user-images.githubusercontent.com/17246900/31265007-20747680-aa9f-11e7-9b48-b24c86bfcab4.png) <br><br> This will load the **Student Details** page. <br> ![image](https://user-images.githubusercontent.com/17246900/31076522-1aad9794-a7ad-11e7-8ddb-6fdaccfae7d2.png)<br><br> </dd><dd> **2.** ![image](https://user-images.githubusercontent.com/17246900/31265031-417bc50e-aa9f-11e7-8bf8-d8a8f044df8b.png) <br><br> The following **Student**'s info may be edited (_please see pic below_). <br> ![image](https://user-images.githubusercontent.com/17246900/31076607-9a2735a2-a7ad-11e7-9938-80ee3c1f84f5.png)<br><br> </dd><dd> **3.** ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png) <br><br> To remove a **Student** from the list.  </dd></dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="TTPMC"> VIII. Teacher's Page: Class Management|
|------------ |
|<br><br> Click the selected **Teacher**'s ![image](https://user-images.githubusercontent.com/17246900/31265097-ae969772-aa9f-11e7-933d-5f8fceb48b71.png) button under the **Actions** column to load the selected **Teacher**'s **Classes & Groups** page.  <br><br> <dl><dd>**A. Add A Class** <dl><dd> This can be initiated through the ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button located at the top of the **Class** table in the left hand side. This will load the **`New School Class`** page. Simply input the required info and press the ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) button to add the new **Class**. <br> ![image](https://user-images.githubusercontent.com/17246900/31123829-43729004-a874-11e7-8b34-0e8e8ad2ca70.png) </dd></dd><br><br> <dd> **B. Actions column buttons** <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31372917-8e97983a-adca-11e7-8277-98bf27fe8513.png) <br> This will load the **List of Students** page. <br>      <br><br> </dd><dd> ![image](https://user-images.githubusercontent.com/17246900/31373327-30223b8c-adcc-11e7-9daa-21a4f4e71102.png) <br>    . <br><br><br> </dd><dd> ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) <br> .  </dd></dd></dd></dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

# <a name="Ts"> Teachers
All of **Teacher**'s functions/responsibilities are also available to **Tech Admin**'s as well. 
Aside from the regular apps features (**_WS_**, _**LS**_, _**VA**_ and _**List Generator**_), the following are also available for a **Teacher**:
<br><br>

|<a name="TsMS"> I. Students Management|
|------------ |
| <br><br> Student's page is accessible either from the Admin options or through the Students icon ![image](https://user-images.githubusercontent.com/17246900/31374173-75d700b0-adcf-11e7-95cb-1389fcb88c8d.png) in the Breadcrumbs. <br> ![image](https://user-images.githubusercontent.com/17246900/31374224-ac54fcb4-adcf-11e7-8eee-5780a58eb60e.png) <br><br> Here's what a **Teacher** can do in the **Student**'s page: <br><br><dl><dd> **A. _Adding A Student_** <dl><dd> Please refer <a href="#TeachAddingNU">here</a> for the detailed instruction. </dd></dd> <br><br> <dd> **B. _Actions column buttons_**  <dl><dd> ![image](https://cloud.githubusercontent.com/assets/17246900/24043942/0160669a-0b54-11e7-9979-7cd7feb49751.png) <br><br> **1.** ![image](https://user-images.githubusercontent.com/17246900/31265007-20747680-aa9f-11e7-9b48-b24c86bfcab4.png) <br> This button will open the **View Student Details** page showing the current information of the student (_**First Name**, **Last Name**, **Date of Birth**, **Gender**, **Grade**, **School** & **Teacher**_). </dd><br><br><dd> **2.** ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) <br> This will open the **Edit Student** page where all the existing information of the student can be updated or change. </dd><br><br><dd> **3.** ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png) <br> This will remove the **Student** from the **Students** list. </dd></dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="TsMC"> II. Class Management|
|------------ |
|<br><br> Here's what a **Teacher** can do in the **Class** page: <br><br><dl><dd> **A. Adding a new Class** <dl><dd> First, open the **Classes** page. <br> It can be accessed from the **Breadcrumbs** by clicking this icon ![image](https://user-images.githubusercontent.com/17246900/31374083-1e4b1084-adcf-11e7-9b85-b42aa3f3465f.png) or through the options inside the **Admin** menu. <br> ![image](https://user-images.githubusercontent.com/17246900/31373725-bd4946a8-adcd-11e7-9de5-2f58af9c59bb.png) <br><br> When in the **Classes** page, click the ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button and the **New School Class** page will be loaded. Provide the **Name** and **Grade** of the new class then hit ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) to add the new class. ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) button is also provided to stop the process. <br> ![image](https://cloud.githubusercontent.com/assets/17246900/24043909/dc028626-0b53-11e7-90f1-d212ce94f704.png)</dd></dd> <br><br><dl><dd> **B. Actions column buttons**  <dl><dd> ![image](https://cloud.githubusercontent.com/assets/17246900/24044081/95a551b2-0b54-11e7-9700-1a53741ec9b2.png)<br><br><br><br> **1.** ![image](https://user-images.githubusercontent.com/17246900/31372917-8e97983a-adca-11e7-8277-98bf27fe8513.png) <br> This button will open the **Class Students** page showing the current list of students in the class if there's any. ![image](https://cloud.githubusercontent.com/assets/17246900/24044280/9e8ac248-0b55-11e7-9f6c-ef8933410af3.png)<br><br>The following can be done when in the **Class Students** page: <br><br><dl><dd> _**a. Adding a new Student to a class.**_ <dl><dd> ![image](https://cloud.githubusercontent.com/assets/17246900/24044346/ddf2b0ee-0b55-11e7-9539-191930da12f2.png)<br>Click the ![image](https://user-images.githubusercontent.com/17246900/31272550-ef2de86c-aabd-11e7-878f-e5f9c9bf634c.png) button at the upper left side of the page. Then select one from the dropdown list of students provided in the **`Add Student`** page that will be loaded. ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) and ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) buttons are provided just below the students dropdown list field to complete the addition of a student or to cancel the process. </dd></dd><br><br><dd> _**b. Removing a student from the class**_ <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png) button is provided under the **Actions** column of the **List of Students** table. Once clicked, a pop up box notice for the user to confirm the deletion will show up.  ![image](https://user-images.githubusercontent.com/17246900/31373221-cef7144a-adcb-11e7-9e15-c7354dcdfc4b.png) and ![image](https://user-images.githubusercontent.com/17246900/31373262-f467c26a-adcb-11e7-9f0d-f4b3c01e2b39.png) buttons are provided to confirm or stop the process. <br> ![image](https://cloud.githubusercontent.com/assets/17246900/24044412/2522fabe-0b56-11e7-9e4d-79c1e4e2ddfc.png)</dd></dd></dd><dd><br><br> **2.** ![image](https://user-images.githubusercontent.com/17246900/31373327-30223b8c-adcc-11e7-9daa-21a4f4e71102.png) <br> This will load the list of the class' **ASW** in table form with the following columns: ![image](https://cloud.githubusercontent.com/assets/17246900/24044488/6f74d72c-0b56-11e7-9c60-af751b0ca86a.png)</dd><dd><br><br> **3.** ![image](https://user-images.githubusercontent.com/17246900/31274414-5fd6dbee-aac5-11e7-894a-b4ee3f2a6b88.png) <br> This will load the **Edit School Class:{_Name of the class_}** page where the user can edit the class information: <br> ![image](https://user-images.githubusercontent.com/17246900/31272729-8d18ac56-aabe-11e7-90a3-9da35a9e8934.png) and ![image](https://user-images.githubusercontent.com/17246900/31600814-612a8136-b28a-11e7-9c57-77aada00369d.png) buttons are provided.</dd><dd><br><br> **4.** ![image](https://user-images.githubusercontent.com/17246900/31265064-6f378e38-aa9f-11e7-9a3e-9d7df06172e3.png) <br> This will delete the related class. Once clicked, a notice will pop up for the user to confirm the deletion. Just select the ![image](https://user-images.githubusercontent.com/17246900/31373262-f467c26a-adcb-11e7-9f0d-f4b3c01e2b39.png) button to finalize the process or select ![image](https://user-images.githubusercontent.com/17246900/31373221-cef7144a-adcb-11e7-9e15-c7354dcdfc4b.png) to stop it.![image](https://cloud.githubusercontent.com/assets/17246900/24044621/fde7f12e-0b56-11e7-9a92-58cc28854376.png)</dd></dd><br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

# <a name="LGS"> Students

<br><br>

| ML App Features For Students|
|------------ |
|<br><br> Both **Assigned** & **Autonomous Students**, when logged to the **ML** app, can run <a href="#VA">**VA**</a> and use <a href="#WS">**WS**</a> & <a href="#LS">**LS**</a> but with limited functionality.<br><br><dl><dd> <a href="#VA">**VA**</a><dl><dd> the **Student** do not have the option of choosing which **Word List** to run. Words will be loaded per **Word List** still and in the same order based on the existing **Word List** arrangement in the **ML Lite Teachers VA** table. Once the **`Start Assessments`** button is clicked, it will automatically load **K-Lists** words. Currently it starts at **K-Arts & Entertainment** the first **Word List** in the **VA** table. Succeeding run of **VA** will simply continue from where it was last ended. </dd></dd><dd><a href="#WS">**WS**</a><dl><dd> **Words Scope** runs normally but with some limitations like the exclusion of the following features: **`Start Pcued`**, **`Instructor Mode`**, **`Word Scope Source`** & **`Show Only Last Changed Pcue`**  </dd></dd><dd><a href="#LS">LS</a><dl><dd> Same as **Words Scope**, **Letter Scope** runs normally but with some limitations like the exclusion of the following features: **`Instructor Mode`**, **`Vocabulary Sources`**, & **`Show Only Last Changed Pcue`**  </dd></dd> |

<br><br>
<a href="#UM"> [BACK TO TOP] </a>

## <a name="Special"> Special Functions/Features

|<a name="HKey"> Special Access Key to Modify Hints When Logged in as Student|
|------------ |
|<br><br> Right now, a **Super Admin** does not have access to modify some hints available to **Student** users only. Therefore, as a workaround, when a **Student** (**_Assigned_** or **_Autonomous_**) is logged in, there's a special keyboard key that triggers **Super Admin** access to hints. <dl><dd> Hot Key: **`H` + `T`**</dd><dd> Password: **53142**</dd>
This will enable the user to edit hints just like a **Super Admin**. When done editing a hint, either by saving or closing, the special power is immediately removed. Pressing the Hot Keys again within a session, will automatically enable hint editing again without requiring a password anymore.<br><br>|

<br><br>

|<a name="SMode"> Steward Mode In Autonomous User's VA Preferences|
|------------ |
|<br><br> <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31597343-779813d0-b27a-11e7-93ef-ed23bdcecfd9.png) </dd> <br><br> Items in the **VA Preferences** can be hidden by selecting the `Steward Mode` check box. This will take effect on the succeeding **VA** access. To view the **Preferences** items again simply input the password: **`steward`** in the box provided then pressed the `Unlock` button next to it. <br><br> <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/31597622-f902a3a8-b27b-11e7-86d8-b721879e52ca.png)</dd> <br><br> |

<br><br>

|<a name="MAG"> Masking A Group From The User's Log|
|------------ |
|<br><br> Users in a **Group** or **Sub-Group** may be removed from **Users Log** list. Currently, this can be done by a **Super Admin** only. To do so, please see the following instruction: <br><br> <dl><dd> **1. First**, get the **Groups ID** of the **Group** to be excluded from the log. If you don't have it yet, it can be found in the **URL** of the said **Group**. <br> ![image](https://user-images.githubusercontent.com/17246900/30542655-cd1143d2-9cb2-11e7-9452-f56adf8e6eac.png) </dd><br><br><dd> **2. Next**, open the **Configuration** page and click the **`Edit`** button of `user_logs_masked_groups`. <br> ![image](https://user-images.githubusercontent.com/17246900/30542860-7e9e2bba-9cb3-11e7-8350-a829837e6106.png)  </dd><br><br><dd> **3. Then**, in the **Edit Configuration Details** page, input the **Group ID**/s in the **Value** field. Should there be more than one (1) Group IDs, separate each by a comma. <br> ![image](https://user-images.githubusercontent.com/17246900/30543082-59a9022a-9cb4-11e7-8c8e-f276ceb1a801.png) </dd><br><br><dd> **4. Lastly**, hit the `Submit` button to save the changes.</dd> <br><br>|