[Home](Home)

# <a name="UM"> Group User Configuration Through CSV Import

## Table of Contents
- <a href="#CFF"> CSV File Format </a>
- <a href="#CIP"> CSV Import Procedure </a>
- <a href="#AN"> Additional Notes </a>

<br><br><br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="CFF"> **CSV File Format**|
|------------ |
|<br><br> Adding a new user can be done through a **CSV** file upload by an **SA**, **Tech Admin** or **Teacher**. The file should not exceed **1MB** and it's content should have five (**5**) columns for the following: <br><br> &nbsp; <a name="CSV"></a> **_1st column_** - **Type** (any of the user types: **_admin_**, **_teacher_**, **_student_** or **_autonomous_**); <br> &nbsp; **_2nd column_** - **Last Name** (_of the new user/s_); <br> &nbsp; **_3rd column_** - **First Name** (_of the new user/s_); <br> &nbsp; **_4th column_** - **Email** (_of the new user/s_); <br> &nbsp; **_5th column_** - **Birth Date for students (mm/dd/YYYY)**;  <br><br> It is assumed that the first row is the header and is not read. <br><br><br><br> _Sample **CSV** file_:  <br><dl><dd> ![image](https://user-images.githubusercontent.com/17246900/30361582-5eec3708-988a-11e7-9728-49566a6cd5b0.png) </dd><br><br>|

<br><br><br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="CIP"> **CSV Import Procedure**|
|------------ |
|<br><br> **1.** Select the **`CSV Import`** button. <dl><dd> It is located in the **Group Actions** table in the **Groups** page for **SA** & **Admins** and in the **Students** page for **Teachers**. <br><br> _For **SA**'s & **Admins**:_ <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/30360618-24e75b46-9885-11e7-8256-997476da08b1.png) </dd><br><br> _For **Teachers**:_ <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/30360681-7af82d58-9885-11e7-9a0a-5e9312e47b76.png)</dd></dd> <br><br> **2.** Press the **`Choose File`** button in the **CSV Import** pop up box. <dl><dd>![image](https://user-images.githubusercontent.com/17246900/30361089-a419bb00-9887-11e7-915f-09cff05b3c58.png)</dd> <br><br> **3.** Select the CSV file then press the **`Import`** button. <dl><dd>![image](https://user-images.githubusercontent.com/17246900/30361189-2a02239c-9888-11e7-9430-2a58d937cdfb.png)</dd> <br><br> **4.** This notice will then show up for a successful CSV import. <dl><dd> ![image](https://user-images.githubusercontent.com/17246900/30361426-7eccdfe2-9889-11e7-8126-4ebff83d245a.png)</dd> <br><br>|

<br><br><br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="AN"> **Additional Notes**|
|------------ |
|<br><br> _For **SA**'s & **Admins**:_ <dl><dd> **1. SA**'s and **Admin**'s may upload all user types:  **_admin_**, **_teacher_**, **_student_** or **_autonomous_**. </dd><dd> **2.** When uploading a **Student** user, it will be placed under the **Teacher** listed in the file as well, if there's any. The said **Teacher** must be listed above the list of their **Student**/s. </dd><dd> **3.** If no **Teacher** is listed in the **CSV** file or if the **Teacher** is listed after the **Student**/s , the **Student** user/s will be automatically transferred to **Autonomous Student**. </dd> <br><br> _For **Teachers**:_<dl><dd> **1.** A **Teacher** can only import **Student** users. </dd><dd> **2.**  All **Students** imported will be under the **Teacher** who made the upload. </dd><br><br>|