[Home](Home)

# <a name="UM"> File format for CSV import on various app settings.

## Table of Contents
- <a href="#Definition">Definition of Terms</a> <br>
- <a href="#GUC"> Group User Configuration </a>
- <a href="#WLU"> Word List Upload </a>
- <a href="#PSW"> Pcue Safe Words </a>

<br><br><br><br>

# <a name="DoT"> Definition of Terms

<br><br><br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="GUC"> **Group User Configuration**|
|------------ |
|<br><br> Adding a new user can be done through a **CSV** file upload by an **SA**, **Tech Admin** or **Teacher**. The file should not exceeds **1MB** and it's content should have five (**5**) columns for the following: <br><br> &nbsp; <a name="CSV"></a> **_1st column_** - **Type** (any of the user types: _admin_, _teacher_, _student_ or _autonomous_); <br> &nbsp; **_2nd column_** - **Last Name** (_of the new user/s_); <br> &nbsp; **_3rd column_** - **First Name** (_of the new user/s_); <br> &nbsp; **_4th column_** - **Email** (_of the new user/s_); <br> &nbsp; **_5th column_** - **Birth Date for students (mm/dd/YYYY)**;  <br> <br> It is assumed that the first row is the header and is not read. <br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="WLU"> **Word List Upload**|
|------------ |
|<br><br> Adding words to a new **Word List** or updating an existing one would require a **CSV** file upload. The file should not exceeds **1MB** and it's content should have four (**4**) columns for the following: <br><br> &nbsp; <a name="CSV"></a> **_1st column_** - the word; <br> &nbsp; **_2nd column_** - number of syllables; <br> &nbsp; **_3rd column_** - <a name="POS"></a> Parts of Speech (**POS**); <br> <br> &nbsp; _the accepted **POS** are:_ <br> &nbsp;&nbsp;&nbsp;&nbsp; **N** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for **Noun** <br> &nbsp;&nbsp;&nbsp;&nbsp; **PN** &nbsp;&nbsp;&nbsp; -for **Proper Noun** <br> &nbsp;&nbsp;&nbsp;&nbsp; **PRN** &nbsp; -for **Pronoun** <br> &nbsp;&nbsp;&nbsp;&nbsp; **V** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for **Verb** <br> &nbsp;&nbsp;&nbsp;&nbsp; **AJ** &nbsp;&nbsp;&nbsp;&nbsp; -for **Adjectives** <br> &nbsp;&nbsp;&nbsp;&nbsp; **PREP** -for **Preposition** <br> &nbsp;&nbsp;&nbsp;&nbsp; **INT** &nbsp;&nbsp;&nbsp; -for **Interjection** <br> &nbsp;&nbsp;&nbsp;&nbsp; **CONJ** -for **Conjunction** <br> &nbsp;&nbsp;&nbsp;&nbsp; **N/A** &nbsp;&nbsp;&nbsp; -if **POS** is **Not Applicable** <br> <br> &nbsp; and **_4th column_** - word hint. <br> <br> It is assumed that the first row is the header and is not read. <br><br>|

<br><br>
<a href="#UM"> [BACK TO TOP] </a> 

|<a name="PSW"> **Pcue Safe Words**|
|------------ |
|<br><br> **Instructions**: <br><br> <dl><dd> **1.** Only CSV files are allowed, max size is 1MB </dd><dd> **2.** The CSV file should only have 1 column which contains the word. </dd><dd> **3.** The first row is assumed to have column headers and is not read </dd><br><br>|

<br><br>
