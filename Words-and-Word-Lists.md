[Home](Home)

## Table of Contents:

<a href="#Scope">**Scope**</a> <br>
<a href="#Definition">**Definition of Terms**</a> <br>
<a href="#Purpose">**Purpose**</a> <br>
<a href="#Users">**Users**</a> <br>
<a href="#WM">**Word Manager**</a> <br>
<a href="#list">**Word Lists**</a> <br>

<a href="#D">**Outstanding Updates/Issues/bugs**</a> <br> 
<a href="#E">**Applied Features and Resolved Issues/Bugs**</a> <br>
<a href="#F">**Screenshots**</a> <br> 
<br><br>

## <a name="Scope"></a> Scope
<dl> <dd>Covers all functions, feature updates and development issues related to Words, Words Categories and Word Lists.</dd> 

<br> <br>
## <a name="Definition"></a> Definition of Terms
<dl> <dd>**Vocabulary Assessments (VA)** - a component of the **"My Magic Ladder"** app which serves as a tool to test students vocabulary.</dd>
<dl> <dd><a name="WL"></a> **Word Lists** - a list of words under a specific grade and category. </dd> 
<dl> <dd>**Interest Assessments or Surveys (IA)** - a component of the **"My Magic Ladder"** app which serves as a tool to test students comprehension and known words by answering topical questions. </dd>
<dl> <dd><a name="SIW"></a> **Student Interest Words (SIW)** - a special class of Word List from completed "Surveys" or Interest Assessments. </dd>
<dl> <dd><a name="OM"></a> **Oral Mode** - a VA feature that automatically provide a picture and/or word hint, depending on availability, on each assessed word. When turned on, assessed words can only be tagged as Oral or Unrecognized words. </dd>
<dl> <dd><a name="ASW"></a> **Assessed Student Words (ASW)** - all assessed words: Core Sight, Sight, Core Oral, Oral, and Unrecognized words. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="Sight"></a> **Sight Words (S)** - words that a student can read on sight.  </dd>
<dl> <dd>&nbsp;&nbsp;<a name="CS"></a> **Core Sight Words (CS)** - SIW that a student can read on sight. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="Oral"></a> **Oral Words (O)** - words that a student use and understand but can't read it on sight.  </dd>
<dl> <dd>&nbsp;&nbsp;<a name="CO"></a> **Core Oral Words (CO)** SIW that a student can use and understand but can't read it on sight. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="U"></a> **Unrecognized Words (U)** - words that a student can't read with or without hint. </dd>
<br>
<dl> <dd>**VA Status:**  </dd>
<dl> <dd>&nbsp;&nbsp; **Completed** - finished or closed assessment. </dd>
<dl> <dd>&nbsp;&nbsp; <a name="Queue"></a>**Queued** - currently on queue Word Lists for assessment. </dd>
<dl> <dd>&nbsp;&nbsp; **Incomplete** - partially done VA taken out of the queue. </dd>
<dl> <dd>&nbsp;&nbsp; **Stopped** - purposely stopped VA using the `Stop` button. </dd>

<br> <br> 
## <a name="Purpose"></a> Purpose
<dl> <dd> This app component is designed to provide an exercise environment to test students vocabulary.</dd>

<br> <br> 
## <a name="Users"></a> Users (_their functions in relation to VA_)
<dl> <dd> <a name="SA"></a> **Super Admin** manages "Grades" in the apps. </dd>
<dl> <dd> <a name="Admin"></a> **Admin** can create Vocabulary Assessments for students but only for those that are under the logged in organization. They also managed "Categories" in Word Lists. </dd>
<dl> <dd>**Steward** can create Vocabulary Assessments for students but only for those that are assigned to him/her and are under the logged in organization. </dd>
<dl> <dd>**Student** the examinee or the intended recipient of the VA Assessments.</dd>

<br> <br>

## Features and Functions
- [x] **Implemented Feature** (_**IF**_) - check designates rule is confirmed or implemented. <br>
- [ ] **Future Feature** (_**FF**_) - designates rule is part of a non-implemented possible future feature. <br>

IF/FF | <a name="WM"></a> Word Manager | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
|| **Word Manager Access**
|<ul><li>[X] </li> | **1.)** It's located in Settings menu (**`Settings` >> `Words`**).
|<ul><li>[X] </li> | **2.)** 
| 

<br> <br>
<br> <br>

IF/FF | <a name="list"></a> Word Lists | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
|| **Word List Access**
|<ul><li>[X] </li> | **1.)** It's located in Settings menu (**`Settings` >> `Word Lists`**).
|<ul><li>[X] </li> | **2.)** In the Word Lists page, you will find rows of paired grade and category. Each pair contain a relevant list of words which can be viewed by clicking the **`List Words`** button under Actions column.
|<ul><li>[X] </li> | **3.)** The list of "Grades" is maintained only by a <a href="#SA">**Super Admin**</a> while the list of "Categories" is maintained by <a href="#Admin">**Admins**</a>.
|| **Adding a New Word List**
|<ul><li>[X] </li> | <a name="B-4"></a> **4.)** To add a new Word List, just simply click the **`+New`** button in the main Word Lists page. After that, **New Word List** page will be loaded. There a new Grade and Category combination will be required. A dropdown list is provided for each field to choose from. A _"Please correct the following errors: There is already a list for that Grade and Category"_ notification will pop up if an existing combination is selected.
|<ul><li>[X] </li> | **5.)** Adding words to a new Word List or updating an existing one would require a CSV file upload. The file should not exceeds 1MB and it's content should have four (**4**) columns for the following: <br> &nbsp; (**_1st column_**) the word; <br> &nbsp; (**_2nd column_**) number of syllables; <br> &nbsp; (**_3rd column_**) Parts of a Sentence (**POS**); <br> &nbsp; the accepted POS are: <br> &nbsp;&nbsp;&nbsp;&nbsp; **N** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for Noun <br> &nbsp;&nbsp;&nbsp;&nbsp; **PN** &nbsp;&nbsp;&nbsp; -for Proper Noun <br> &nbsp;&nbsp;&nbsp;&nbsp; **PRN** &nbsp; -for Pronoun <br> &nbsp;&nbsp;&nbsp;&nbsp; **V** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for Verb <br> &nbsp;&nbsp;&nbsp;&nbsp; **AJ** &nbsp;&nbsp;&nbsp;&nbsp; -for Adjectives <br> &nbsp;&nbsp;&nbsp;&nbsp; **PREP** -for Preposition <br> &nbsp;&nbsp;&nbsp;&nbsp; **INT** &nbsp;&nbsp;&nbsp; -for Interjection <br> &nbsp;&nbsp;&nbsp;&nbsp; **CONJ** -for Conjunction <br> &nbsp;&nbsp;&nbsp;&nbsp; **N/A** &nbsp;&nbsp;&nbsp; -if POS is Not Applicable <br> &nbsp; and (**_4th column_**) word hint. <br> <br> It is assumed that the first row is the header and is not read. 
|<ul><li>[X] </li> | **6.)** Existing words on a Word List can also be updated in the "Upload Words" page. This page will be loaded right after successfully adding a new Grade and Category combination, and, can also be accessed through the `Upload` button in Actions column. Here, instructions are provided as to how to upload words for the chosen Grade and Category combination. Please refer to <a href="#B-4">**B-4**</a> for the upload file requirements.
|<ul><li>[X] </li> | **7.)** Only Admin can archive/delete a word list and replace/update words in a word list. <br> <br> If a word list is archived, all its associated words should also be archived. <br> <br> If a word list category is archived, all its associated word lists should also be archived. <br> <br> If either the grade or the word list category is archived, the grade or the word list category and its words should not be available for future transactions, but should remain in the background for VA transaction history. <br> <br> A word list cannot be archived or replaced with new words if it has incomplete assessments. <br> <br> When a word list is replaced with new words, old words should not be available for future VAs, but should be retained as VA transaction history student data.

<br> <br>
<br> <br>

<a name="D"></a>  D. Outstanding Updates/Issues/bugs | Issue #
------------- | ----- |
|
|<a name="Feature"></a> **Feature Updates**
|Create Universal Word List|[#1400](https://github.com/LearningStewards/ML/issues/1400)
|Add Audio to a Word|[#1398](https://github.com/LearningStewards/ML/issues/1398)
|Auto-rebuild WS-affected Cache When a Word is Modified|[#1387](https://github.com/LearningStewards/ML/issues/1387)
|Refactor Word List/Word List Category Org Association Structure|[#1288](https://github.com/LearningStewards/ML/issues/1288)
|Reopen VAs If Any of The Word Lists In It Has Its Contents Modified (_Blocker_)|[#1228](https://github.com/LearningStewards/ML/issues/1228)
|Create Generic List from Word Search|[#1098](https://github.com/LearningStewards/ML/issues/1098)
|Add Ability to Sort Rows By Clicking the Header in Word Manager|[#1097](https://github.com/LearningStewards/ML/issues/1097)
|Create List View of Pictures (_Backlog_)|[#844](https://github.com/LearningStewards/ML/issues/844)
|Change Picture Upload Word Association (_Backlog_)|[#841](https://github.com/LearningStewards/ML/issues/841)
|Create Word List Builder (_Freezer_)|[#789](https://github.com/LearningStewards/ML/issues/789)
|Allow Admins to Manage Word Lists|[#787](https://github.com/LearningStewards/ML/issues/787)
|Specify method of using pcue codes to search for words in student's ASWs (_Backlog_)|[#718](https://github.com/LearningStewards/ML/issues/718)
|Add to IA Word List Categories & New Sub Categories (_Backlog_)|[#208](https://github.com/LearningStewards/ML/issues/208)
|
| <a name="Bugs"></a>  **Issues/Bugs**
|Fix Bug on Compound Words in Word Manager Being Excluded When Exported to CSV|[#1388](https://github.com/LearningStewards/ML/issues/1388)
|


<br> <br>
<br> <br>

<a name="E"></a>  E. Applied Features and Resolved Issues/Bugs | Issue #
------------- | ----- |
|Ignore Duplicate Values in Word List CSV Import|[#1360](https://github.com/LearningStewards/ML/issues/1360)
|Fix Bug on Missing Newly Added Category and Word List|[#1343](https://github.com/LearningStewards/ML/issues/1343)
|Fix Missing Picture After Editing a Word in Word Manager|[#1329](https://github.com/LearningStewards/ML/issues/1329)
|Add New Advanced Filter To Limit Results By Letter/Letter Group Pcue Pattern|[#1325](https://github.com/LearningStewards/ML/issues/1325)
|Change Modifed and By Columns in Generic lists|[#1304](https://github.com/LearningStewards/ML/issues/1304)
|Add Checkbox Controlling New Generic List Form Path|[#1303](https://github.com/LearningStewards/ML/issues/1303)
|Exclude Words From Being WS Sample|[#1298](https://github.com/LearningStewards/ML/issues/1298)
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

<a name="F"></a> F. Screenshots |
---- | 
| <a name="F.1"></a> **F.1** 