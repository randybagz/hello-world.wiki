[Home](Home)

## <a name="TC">Table of Contents:

<a href="#Scope">**Scope**</a> <br>
<a href="#Definition">**Definition of Terms**</a> <br>
<a href="#Purpose">**Purpose**</a> <br>
<a href="#Users">**Users**</a> <br>
<a href="#WM">**Word Manager**</a> <br>
&nbsp;&nbsp; <a href="#WMA">**Word Manager Access**</a> <br>
&nbsp;&nbsp; <a href="#WMP">**Word Search**</a> <br>
&nbsp;&nbsp; <a href="#WMT">**Word Manager Table**</a> <br>
&nbsp;&nbsp; <a href="#ANW">**Adding A New Word**</a> <br>
<a href="#list">**Word Lists**</a> <br>
&nbsp;&nbsp; <a href="#WLA">**Word List Access**</a> <br>
&nbsp;&nbsp; <a href="#AANWL">**Adding A New Word List**</a> <br>
<a href="#GWL">**Generic Word Lists**</a> <br>
<a href="#Pics">**Pictures**</a> <br>
<a href="#mini">**Mini Word Lists**</a> <br>
<a href="#D">**Outstanding Updates/Issues/bugs**</a> <br> 
<a href="#E">**Applied Features and Resolved Issues/Bugs**</a> <br>
<a href="#F">**Screenshots**</a> <br> 
<br><br>

<a href="#TC"> [BACK TO TOP] </a>
## <a name="Scope"></a> Scope
Covers all functions, feature updates and development issues related to the following **Settings** menu in the app: **Words**, **Word Categories**, **Pictures**, **Generic Word Lists** and **Word Lists**.
<br> <br>

<a href="#TC"> [BACK TO TOP] </a>
## <a name="Definition"></a> Definition of Terms
**Vocabulary Assessments (VA)** - a component of the **"My Magic Ladder"** app which serves as a tool to test students vocabulary. <br>
<a name="WL"></a> **Word Lists** - a list of words under a specific grade and category for student exercises use. <br>
<a name="WL"></a> **Generic Word Lists** - . <br>
<a name="SIW"></a> **Student Interest Words (SIW)** - a special class of **Word List** from completed **"Surveys"** or **Interest Assessments**. <br>
<br> <br> 

<a href="#TC"> [BACK TO TOP] </a>
## <a name="Purpose"></a> Purpose
This app component is designed to provide a repository of words as requirements for the apps different exercises.
<br> <br> 

<a href="#TC"> [BACK TO TOP] </a>
## <a name="Users"></a> Users
<a name="SA"></a> **Super Admin** manages **"Grades"** in the apps.
<a name="Admin"></a> **Admin** managed all **Words** related menus in the app.
<br> <br>

<a href="#TC"> [BACK TO TOP] </a>
## Features and Functions
- [x] **Implemented Feature** (_**IF**_) - check designates rule is confirmed or implemented. <br>
- [ ] **Future Feature** (_**FF**_) - designates rule is part of a non-implemented possible future feature. <br>

IF/FF | <a name="WM"></a> Word Manager | GH Ticket #
---- | ------------ | ----- 
|| <a name="WMA"></a>**Word Manager Access**
|<ul><li>[X] </li> | **Word Manager** is located in the **Settings** menu (**`Settings` >> `Words`**).
|| <a name="WMP"></a>**Word Search**
||  <dl> <dd> **A. `Search`** button <dl> <dd> After parameters were supplied in the search filters, click this button to finalize the word search. Latest search filters input used will persist, meaning, the same parameters set will be automatically loaded on the succeeding page access. </dd></dd> <dd> **B. Search Text Field** <dl> <dd> This may be used to further filter the word search or, for a simple word search, leaving all other filters clear of any selection. <br> <br> On a simple word search, simply entering a word or phrase manually, like the word "_**apple**_", will generate all entries from the **Word Manager** with the word "_**apple**_" after hitting the **`Search`** button. </dd></dd>
||  <dl><dd> **C. Search Filters:** <dl><dd> **1.  `With Pictures`** <dl><dd> This will limit the search result to words with attached picture. </dd></dd><dd> **2. `GCWL`** or **Grade-Category Word Lists** <dl><dd> Will limit the result to words that are listed under a **Word List**. If **`GCWL`** & **`Advanced`** filters are selected together, drop down lists for _**`Grade`** & **`Category`**_ will be added to **`Advanced`** sub-filters. </dd></dd><dd> **3. `Exact Match`** <dl><dd> This will limit the search result to a word or phrase that are exactly the same as the **Search Text Field** input.</dd></dd><dd> **4. `Advanced`** <dl><dd> the following sub-filters will be made available upon selection: <dl><dd> **a. `Grade`** <dl><dd> A dropdown list of all **Grades**. This is available only when the **`GCWL`** filter is also selected.</dd></dd><dd> **b. `Category`** <dl><dd> A dropdown list of all word **Categories**. This is available only when the **`GCWL`** filter is also selected.</dd></dd><dd> **c. `POS`** <dl><dd> A dropdown list of the **Part of Speech**.</dd></dd><dd> **d. `Syllable #`** <dl><dd> A text field for number of syllables input. Modifiers are also available: **`=`**, **`>`** & **`<`**.  </dd></dd><dd> **e. `Letter #`** <dl><dd> A text field for number of letters input. Modifiers are also available: **`=`**, **`>`** & **`<`**. </dd></dd><dd> **f. `PCUE`** <dl><dd> A dropdown list of available **Pcue**. A **`Target`** text field is also provided to limit the pcue search on words with the specific letter or group of letters.  </dd></dd></dd></dd></dd><dd> **D. `Reset`** button <dl><dd> Will bring the page to its default state showing all active words that are connected to a **Word List**.</dd></dd>
|| <a name=""></a>**Other Word Manager Buttons**
||  <dl> <dd> **A. `+New`** button - please refer <a href="#ANW">**here**</a> for the details on how to add a new **Word** using this button. </dd><dd> **B. `Export to CSV`** button - for exporting search results. Output will be in CSV format. Refer <a href="#CSV">**here**</a> for the list of data that will be included in the exported file. </dd><dd> **C. `Create into Generic List`** button - all currently listed words in the **Word Manager Table** will be made into a **Generic List** once this button is clicked. **Generic Word List Name** & **Grade** must be filled out first in the dialogue box that pops up. Just press either the **`Save`** or **`Cancel`** button, whichever is necessary, afterwards. Make sure that the **Name-Grade** combination is unique compared to the existing **Generic List** for it to be added. </dd><dd> **D. A Summary Statement**, composed of only one (**1**) sentence, declaring the number of words found on a search is also available. This can be found next to the **`Create into Generic List`** button.</dd>
|| <a name="WMT"></a>**Word Manager Table**
||  **A-3)** **Word Manager Table Columns** <br> By default, words that are shown here are those that are listed under a **Grade-Category Word List**. <br> <br> The table has the following columns:<br> <br><dl><dd> **Word** - available words or those found as a result of a search made arranged alphabetically.</dd><dl><dd> **Part of Speech** - for the list of available **POS** please refer <a href="#POS">**here**</a>.</dd> <dl><dd> **Syllables** - number of syllables of the related word</dd><dl><dd> **Hint** - a clue/hint for the student about the related word.</dd><dl><dd> **Picture** - of the related word</dd><dl><dd> **Picture Hint**</dd><dl><dd> **Audio** - audio file of the related word</dd><dl><dd> **VA Options** - this is for **Stewardless VA** requirement. Upto three (**3**) words must be supplied here to be part of the word choices in the **Stewardless VA**. Only words with picture and audio attached can be added as a **VA** option.</dd><dl><dd> **In List** - showing the **Word List**/**s** the related word is currently listed, if there's any.<dl><dd><ul><li>  **`+Add`** button is also available to add the related word to a **Word List**. If clicked, a dropdown list of all existing **Word Lists** will pop up.<ul><li>  **`Save`** or **`Cancel`** buttons - Just make the required selection and hit one of these buttons to close the pop up window. </li><li>  **`Transfer`** or **`Remove`** buttons - If a word is already listed under a **Word List**, it can be transferred to other **Word List** or be removed. </li></li><li> A word can be added to more than one (**1**) **Word List**. </li></ul></dd></dd><dl><dd> **Excluded From WS Samples** <dl><dd><ul><li> A **`Yes`** tag means the related word is currently excluded to be used as sample word in **Word Scope**.</li><li> A **`No`** tag simply means it can be used as sample word in **Word Scope**.</li></ul></dd></dd><dl><dd> **Modified** - Date and time of the latest modification made on the related word. </dd><dl><dd> **By** - Name of the user who modified the related word. </dd> <dl><dd> **Actions** - with the following action buttons: <dl><dd><ul><li> **`Edit`** - this will open the **Edit Word Page** where current details of the related word is loaded. Editable fields or data is similar to those provided in the <a href="#1st">**New Word Page**</a>.</li> <li> **`Clone`** - this is a handy way to add new words by cloning data of an existing word and providing just minor editing. Once clicked, the **New Word Page** will be loaded with the fields already filled out using the cloned words data. </li> <li>  **`Remove`** - this will remove the related word from the **Word Manager**.</li></ul></dd> </dd><dl><dd> **Page Number** button/s - The list of words is presented in various pages, if necessary, which can be browsed through by clicking the page number buttons at the bottom of the table.</dd>
|| <a name="ANW"></a>**Adding A New Word**
||  **A-4)** A word can be added in the **Word Manager** in four (**4**) ways:<br> <br> <dl><dd> <a name="1st"></a>  _**First**_, is through manual addition using the **`+New`** button in the **Word Manager Main Page**. Once clicked, the **New Word Page** will be loaded. The following data are required for the new word addition unless otherwise stated: <ul><li> Fill in the word to be added in the **Word** text field. </li><li> Select the new word's **Part of Speech** from the **POS** dropdown list. </li><li> Fill in the new word's number of syllables in the **Number of Syllables** text field. </li><li> Provide a hint for the new word in the **Hint** text field. </li><li> **`Exclude from Word Scope as Sample`** - selecting this will provide a `Yes` tag in the **Excluded From WS Samples** column in the Word Manager table. In turn, the related word won't be used as Word Scope sample</li><li> **Upload Picture** section - this is currently optional. A picture can either be uploaded by clicking the **`Choose File`** button or selected from the existing pictures in the **Gallery** by clicking the **`Select from Gallery`** button.</li><li> Picture hint text field may also be filled out if needed.</li><li> Uploading audio file is also allowed. Just click the provided **`Choose File`** button.</li><li> Simply click the **`Save`** button at the bottom of the page to add the new word or select **`Cancel`** button to cancel.</li></ul></dd><dl><dd> _**Second**_, is through **CSV** upload in **Word List** menu. Here, word/s in the **CSV** file to be uploaded, that are not yet existing in the **Word Manager**, will be automatically added.This will be discussed further in the **Word List** section.</dd><dl><dd> _**Third**_, is through adding a new word in a **Generic Word List**. Please refer here.</dd><dl><dd> _**Fourth**_, is from the student's **Survey** answers.</dd>
 

<br> <br>
<br> <br>
<a href="#TC"> [BACK TO TOP] </a>

IF/FF | <a name="list"></a> B. Word Lists | GH Ticket #
---- | ------------ | ----- 
||<a name="WLA"></a> **Word List Access**
|<ul><li>[X] </li> | **B-1)** **Word List** is located in **Settings** menu (**`Settings` >> `Word Lists`**).
|<ul><li>[X] </li> | **B-2)** In the **Word Lists** page, you will find rows of paired **Grade** and **Category**. Each pair contain a relevant list of words which can be viewed by clicking the **`List Words`** button under **Actions** column.
|<ul><li>[X] </li> | **B-3)** A **`Search`** button is also provided. Just simply select a value on one or both **`Grade`** & **`Category`** dropdown list to filter out the search. And to view back the default setting of the main **Word List** page, which shows all of the existing **Word Lists** sorted by **Grade**, a **`Reset`** button can be accessed just next to the **`Search`** button.
|<ul><li>[X] </li> | **B-4)** The list of **"Grades"** is maintained only by a <a href="#SA">**Super Admin**</a> while the list of **"Categories"** is maintained by <a href="#Admin">**Admins**</a>.
||<a name="AANWL"></a> **Adding a New Word List**
|<ul><li>[X] </li> | **5.)** To add a new **Word List**, just simply click the **`+New`** button in the main **Word Lists** page. After that, **New Word List** page will be loaded. There a new **Grade** and **Category** combination will be required. If an existing combination is provided, this notification will show up: **_"Please correct the following errors: There is already a list for that Grade and Category"_**. A dropdown list is provided for each field to choose from. Once filled out, click the **`Save`** button.
|<ul><li>[X] </li> | <a name="B-6"></a> **B-6)** Adding words to a new **Word List** or updating an existing one would require a **CSV** file upload. The file should not exceeds **1MB** and it's content should have four (**4**) columns for the following: <br> &nbsp; <a name="CSV"></a> **_1st column_** - the word; <br> &nbsp; **_2nd column_** - number of syllables; <br> &nbsp; **_3rd column_** - <a name="POS"></a> Parts of Speech (**POS**); <br> <br> &nbsp; _the accepted **POS** are:_ <br> &nbsp;&nbsp;&nbsp;&nbsp; **N** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for **Noun** <br> &nbsp;&nbsp;&nbsp;&nbsp; **PN** &nbsp;&nbsp;&nbsp; -for **Proper Noun** <br> &nbsp;&nbsp;&nbsp;&nbsp; **PRN** &nbsp; -for **Pronoun** <br> &nbsp;&nbsp;&nbsp;&nbsp; **V** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for **Verb** <br> &nbsp;&nbsp;&nbsp;&nbsp; **AJ** &nbsp;&nbsp;&nbsp;&nbsp; -for **Adjectives** <br> &nbsp;&nbsp;&nbsp;&nbsp; **PREP** -for **Preposition** <br> &nbsp;&nbsp;&nbsp;&nbsp; **INT** &nbsp;&nbsp;&nbsp; -for **Interjection** <br> &nbsp;&nbsp;&nbsp;&nbsp; **CONJ** -for **Conjunction** <br> &nbsp;&nbsp;&nbsp;&nbsp; **N/A** &nbsp;&nbsp;&nbsp; -if **POS** is **Not Applicable** <br> <br> &nbsp; and **_4th column_** - word hint. <br> <br> It is assumed that the first row is the header and is not read. 
|<ul><li>[X] </li> | **B-7)** Adding or updating words is done in the **"Upload Words"** page. This page will be loaded right after successfully adding a new **Grade** and **Category** combination, and, can also be accessed through the **`Upload`** button in **Actions** column. Here, instructions are provided as to how to upload words for the chosen **Grade** and **Category** combination. Please refer to <a href="#B-6">**B-6**</a> for the upload file requirements.
|<ul><li>[X] </li> | **B-8)** A **Word List** can also be downloaded just click the **`Export to CSV`** button under the **Actions** column and a **CSV** file of the related list will be saved in the local drive of the machine used.
|<ul><li>[X] </li> | **B-9)** The list of words in each **Grade** and **Category** combination can be viewed by clicking the **`List Words`** button.
|<ul><li>[X] </li> | **B-10)** Only **Admin** can archive/delete a **Word List** and replace/update words in it. <br> <br> If a **Word List** is archived, all its associated words should also be archived. <br> <br> If a word list category is archived, all its associated word lists should also be archived. <br> <br> If either the grade or the word list category is archived, the grade or the word list category and its words should not be available for future transactions, but should remain in the background for **VA** transaction history. <br> <br> A word list cannot be archived or replaced with new words if it has incomplete assessments. <br> <br> When a word list is replaced with new words, old words should not be available for future **VA**s, but should be retained as **VA** transaction history student data.


<br> <br>
<br> <br>
<a href="#TC"> [BACK TO TOP] </a>

IF/FF | <a name="GWL"></a> C. Generic Word Lists | GH Ticket #
---- | ------------ | ----- 
|| **Generic Word List Access**
|<ul><li>[X] </li> | **C-1)** **Generic Word List** is located in the **Settings** menu (**`Settings` >> `Generic Word Lists`**).
|<ul><li>[X] </li> | **C-2)** In the **Generic Word Lists** page, you will find rows of paired **Generic List Name** and **Grade**. Each pair contain a relevant list of words which can be viewed by clicking the **`List Words`** button under **Actions** column.
|<ul><li>[X] </li> | **C-3)** A **`Search`** button is also provided. Just simply select a value on **`Grade`** dropdown list to filter out the search. And to view back the default setting of the main **Word List** page, which shows all of the existing **Generic Word Lists** sorted by **Grade**, a **`Reset`** button can be accessed just next to the **`Search`** button.
|| **Adding a New Generic Word List**
|<ul><li>[X] </li> | **C-4)** To add a new **Generic Word List**, just simply click the **`+New`** button in the main **Generic Word Lists** page. After that, the **New Generic Word List** page will be loaded. There, a new **Grade** and **Generic Word List Name** combination will be required. If an existing combination is provided, this notification will show up: **_"Please correct the following errors: Generic word list already exists"_**. Once filled out, just click the **`Save`** button.
|<ul><li>[X] </li> | **C-5)** Adding words to a new **Generic Word List** or updating an existing one would require a **CSV** file upload. The file requirement is same as in <a href="#B-6">**B-6**</a>. Adding word or words can also be done manually, one word at a time, by hitting the **`+New`** button available in each **Generic Word List** page. The required data are the following: **Word**, **POS** & **Syllable**.
|<ul><li>[X] </li> | **C-6)** Adding or updating words is done in the **"Upload Words"** page. This page will be loaded right after successfully adding a new **Grade** and **Generic Word List Name** combination, if the `Import From CSV` radio button is checked or selected. It can also be accessed through the **`Upload`** button in **Actions** column. Here, instructions are provided as to how to upload words for the new Generic Word List. Please refer to <a href="#B-6">**B-6**</a> for the upload file requirements.
|<ul><li>[X] </li> | **C-7)** A **Generic Word List** can also be downloaded just click the **`Export to CSV`** button under the **Actions** column. A **CSV** file of the related list will be saved in the local drive of the machine used.
|<ul><li>[X] </li> | **C-8)** The list of words in each **Generic Word List** can be viewed by clicking the **`List Words`** button.


<br> <br>
<br> <br>
<a href="#TC"> [BACK TO TOP] </a>

IF/FF | <a name="Pics"></a> D. Pictures | GH Ticket #
---- | ------------ | ----- 
|| **Pictures Access**
|<ul><li>[X] </li> | **D-1)** **Pictures** is located in **Settings** menu (**`Settings` >> `Pictures`**). Currently, the **Pictures** main page will show a scrollable rows of usable pictures in the app.
|| **Adding a New Picture File**
|<ul><li>[X] </li> | **D-2)** Adding a picture file can be done in two (**2**) ways: <br> <br> <dl><dd> _**First**_, by hitting the **`+New`** in the **Pictures** page. Image can be dragged and dropped to the provided box or simply by clicking the **`Choose file`** button and manually selecting the file. Saving or uploading can be done individually or in group. Various buttons are provided to choose from. On each individual picture for upload: **`Upload`**, **`Cancel`** and **`Remove`**. Located at the bottom of the page and applicable for all loaded pictures: **`Upload All`**, **`Cancel All`** and **`Remove All`**. And to go back the the main Pictures page, a **`View Images`** button is provided as well.</dd><dl><dd> _**Second**_, when adding a new word in the **Word Manager**. Please refer <a href="#1st">**here**</a>.</dd>
|<ul><li>[X] </li> | **D-3)** Each picture in the page has an **`Edit`** button to add or update the picture hint. **`Archive`** button is also provided per picture.

<br> <br>
<br> <br>
<a href="#TC"> [BACK TO TOP] </a>

IF/FF | <a name="mini"></a> E. Mini Word List | GH Ticket #
---- | ------------ | ----- 
|| **E-1)** Data in **Mini Word List** page is used for the public facing app pages.
|| **Mini Word List Access**
|<ul><li>[X] </li> | **E-2)**  **Mini Word List** is located in **Settings** menu (**`Settings` >> `Mini Word List`**).
|| **E-3)** For other functions and features please refer to the <a href="#list">**Word List**</a> provisions above.

<br> <br>
<br> <br>
<a href="#TC"> [BACK TO TOP] </a>

<a name="D"></a>  F. Outstanding Updates/Issues/bugs | GH Ticket #
------------- | ----- 
||
|<a name="Feature"></a> **Feature Updates**
|Implement New VA Options Dialog|[#1636](https://github.com/LearningStewards/ML/issues/1636)
|Update Universal List Subscribers On Edit|[#1560](https://github.com/LearningStewards/ML/issues/1560)
|Create Universal Word List|[#1400](https://github.com/LearningStewards/ML/issues/1400)
|Reopen VAs If Any of The Word Lists In It Has Its Contents Modified (_Blocker_)|[#1228](https://github.com/LearningStewards/ML/issues/1228)
|Add Ability to Sort Rows By Clicking the Header in Word Manager|[#1097](https://github.com/LearningStewards/ML/issues/1097)
|Create List View of Pictures (_Backlog_)|[#844](https://github.com/LearningStewards/ML/issues/844)
|Change Picture Upload Word Association (_Backlog_)|[#841](https://github.com/LearningStewards/ML/issues/841)
|Create Word List Builder (_Freezer_)|[#789](https://github.com/LearningStewards/ML/issues/789)
|Allow Admins to Manage Word Lists|[#787](https://github.com/LearningStewards/ML/issues/787)
|Specify method of using pcue codes to search for words in student's ASWs (_Backlog_)|[#718](https://github.com/LearningStewards/ML/issues/718)
|Add to IA Word List Categories & New Sub Categories (_Backlog_)|[#208](https://github.com/LearningStewards/ML/issues/208)
||
| <a name="Bugs"></a>  **Issues/Bugs**
||
|Fix Bug On Adding A New Word With An Audio File|[#1548](https://github.com/LearningStewards/ML/issues/1548)

<br> <br>
<br> <br>
<a href="#TC"> [BACK TO TOP] </a>

<a name="E"></a>  H. Applied Features and Resolved Issues/Bugs | GH Ticket #
------------- | ----- |
|Fix Deleted Word Still Showing in Word Manager Search|[#1529](https://github.com/LearningStewards/ML/issues/1529)
|Fix Bug Where Deleted Words Used as VA Options Are Still Visible|[#1495](https://github.com/LearningStewards/ML/issues/1495)
|Fix Bug When Adding a New Word to Generic Lists|[#1491](https://github.com/LearningStewards/ML/issues/1491)
|Transfer typeahead js to specific template (Words Manager)|[#1479](https://github.com/LearningStewards/ML/issues/1479)
|Move VA Options to Become Properties of a Word|[#1448](https://github.com/LearningStewards/ML/issues/1448)
|Include VA Options When Cloning Word Lists|[#1422](https://github.com/LearningStewards/ML/issues/1422)
|Make Add VA Option Dialog Draggable|[#1421](https://github.com/LearningStewards/ML/issues/1421)
|Add validation to Generic Word Lists|[#1414](https://github.com/LearningStewards/ML/issues/1414)
|Add Audio to a Word|[#1398](https://github.com/LearningStewards/ML/issues/1398)
|Fix Bug on Compound Words in Word Manager Being Excluded When Exported to CSV|[#1388](https://github.com/LearningStewards/ML/issues/1388)
|Auto-rebuild WS-affected Cache When a Word is Modified|[#1387](https://github.com/LearningStewards/ML/issues/1387)
|Ignore Duplicate Values in Word List CSV Import|[#1360](https://github.com/LearningStewards/ML/issues/1360)
|Fix Bug on Missing Newly Added Category and Word List|[#1343](https://github.com/LearningStewards/ML/issues/1343)
|Fix Missing Picture After Editing a Word in Word Manager|[#1329](https://github.com/LearningStewards/ML/issues/1329)
|Add New Advanced Filter To Limit Results By Letter/Letter Group Pcue Pattern|[#1325](https://github.com/LearningStewards/ML/issues/1325)
|Change Modifed and By Columns in Generic lists|[#1304](https://github.com/LearningStewards/ML/issues/1304)
|Add Checkbox Controlling New Generic List Form Path|[#1303](https://github.com/LearningStewards/ML/issues/1303)
|Exclude Words From Being WS Sample|[#1298](https://github.com/LearningStewards/ML/issues/1298)
|Refactor Word List/Word List Category Org Association Structure|[#1288](https://github.com/LearningStewards/ML/issues/1288)
|Fix Discrepancy Between Exported Search Result Against the Actual Result in Word Manager|[#1274](https://github.com/LearningStewards/ML/issues/1274)
|Fix Error Exporting Search Results in Word Manager|[#1272](https://github.com/LearningStewards/ML/issues/1272)
|Allow CSV import to Generic Word Lists|[#1206](https://github.com/LearningStewards/ML/issues/1206)
|Fix Missing Entries in the In List Column of the Word Manager|[#1196](https://github.com/LearningStewards/ML/issues/1196)
|Investigate Where Listing Students of a Class Results in a 404|[#1179](https://github.com/LearningStewards/ML/issues/1179)
|Fix Bug on Generic List Order Not Enforced in Settings -> Generic Word Lists|[#1177](https://github.com/LearningStewards/ML/issues/1177)
|Fix Error Message When Exporting Empty Word List|[#1170](https://github.com/LearningStewards/ML/issues/1170)
|Change POS Value to Abbreviation in Export To Make it Compatible for Import|[#1158](https://github.com/LearningStewards/ML/issues/1158)
|Fix Bug Where the New Button Does Not Appear in Word Lists Categories Page|[#1150](https://github.com/LearningStewards/ML/issues/1150)
|Fix Bug on Exporting a Word List|[#1149](https://github.com/LearningStewards/ML/issues/1149)
|Fix Bug on Generic List Modify and By Columns|[#1100](https://github.com/LearningStewards/ML/issues/1100)
|Create Generic List from Word Search|[#1098](https://github.com/LearningStewards/ML/issues/1098)
|Keep All Selected Options in Advanced Filter to Persist|[#1093](https://github.com/LearningStewards/ML/issues/1093)
|Create Advanced Filters in Word Manager|[#1004](https://github.com/LearningStewards/ML/issues/1004)
|Remove Syllable Field Requirement in Adding Word to a Generic List|[#980](https://github.com/LearningStewards/ML/issues/980)
|Create Generic List Management Page|[#976](https://github.com/LearningStewards/ML/issues/976)
|Add Interface to Allow Organizations to Subscribe to a Word List Category|[#975](https://github.com/LearningStewards/ML/issues/975)
|Fix Bug Where Deleted Words Remain in Word Lists|[#966](https://github.com/LearningStewards/ML/issues/966)
|Fix Incorrect Count of Words and Word Lists in Home Page|[#942](https://github.com/LearningStewards/ML/issues/942)
|Add Ability to Tag a Word List as an Alphabet List|[#932](https://github.com/LearningStewards/ML/issues/932)
|Create Word List Category Exempted From VA|[#928](https://github.com/LearningStewards/ML/issues/928)
|Copy Hints and Pictures When Cloning a Word|[#921](https://github.com/LearningStewards/ML/issues/921)
|Fix Word Lists value discrepancies|[#860](https://github.com/LearningStewards/ML/issues/860)
|Make Word List Upload Follow CSV Word Order|[#856](https://github.com/LearningStewards/ML/issues/856)
|Make Word Detection Logic From Picture Upload Case Insensitive|[#854](https://github.com/LearningStewards/ML/issues/854)
|Change Message Prompt for Syllable Count|[#853](https://github.com/LearningStewards/ML/issues/853)
|Fix Bug to Make VA Show All Relevant Pictures|[#834](https://github.com/LearningStewards/ML/issues/834)
|Create Script to Populate Word Info with Existing Pictures|[#832](https://github.com/LearningStewards/ML/issues/832)
|Rename Picture Lists to Simply Pictures|[#828](https://github.com/LearningStewards/ML/issues/828)
|Fix Bug Where the List of Images Does Not Work|[#827](https://github.com/LearningStewards/ML/issues/827)
|Create Word Management Page|[#788](https://github.com/LearningStewards/ML/issues/788)
|Create Script to Populate Word Info Table From Different Word Sources|[#734](https://github.com/LearningStewards/ML/issues/734)
|Restructure modules that will be affected by the addition of the word_info table|[#733](https://github.com/LearningStewards/ML/issues/733)
|Archive old KS word lists|[#640](https://github.com/LearningStewards/ML/issues/640)
|Question on cloning word lists|[#623](https://github.com/LearningStewards/ML/issues/623)
|Fix bug with GCW: Grade 5 > States|[#422](https://github.com/LearningStewards/ML/issues/422)
|Refactor Words and Phrases to a Global Repository|[#326](https://github.com/LearningStewards/ML/issues/326)
|VA shows a different word list |[#281](https://github.com/LearningStewards/ML/issues/281)
|First row (word) in CSV file is not uploaded to word list |[#280](https://github.com/LearningStewards/ML/issues/280)
|Fix bug on archiving word list |[#268](https://github.com/LearningStewards/ML/issues/268)
|Stricter validation of POS in word list CSV upload |[#235](https://github.com/LearningStewards/ML/issues/235)
|Add Word List Categories New Sub Categories |[#209](https://github.com/LearningStewards/ML/issues/209)
|
<br><br>
<br><br>
<a href="#TC"> [BACK TO TOP] </a>

<a name="F"></a> F. Screenshots |
---- | 
| <a name="F.1"></a> **F.1** 