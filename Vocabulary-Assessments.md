[Home](Home)

## Table of Contents:

<a href="#Scope">**Scope**</a> <br>
<a href="#Definition">**Definition of Terms**</a> <br>
<a href="#Purpose">**Purpose**</a> <br>
<a href="#Users">**Users**</a> <br>
<a href="#A">**General Functions**</a> <br>
&nbsp;&nbsp; **Prior to Running a VA** <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#Access"> **VA Access**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#SAS"> **Selecting A Student**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#WDO"> **Word Display Order**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#SAWL"> **Selecting A Word List**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#VG"> **VA Grid Oral Mode switch**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#SVA"> **VA Grid Stewardless switch**</a> <br>
&nbsp;&nbsp; **While Running a Regular VA** <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#SW"> **Assessed Student Words**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#SM"> **The Sight Mode**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#A9"> **The Oral Mode**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#SV"> **Students View**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#StV"> **Stewards View**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#VIn"> **VA Information in Stewards View**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#A13"> **Stewards View Oral Mode Switch**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#RP"> **The `Redo Previous` Button**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#B+"> **Blinking `+` and `Stop` Buttons**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#PAss"> **Partial Assessment**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#Stewardless"> **Stewardless VA**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#MR"> **Miscellaneous Rules**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#SK"> **Shortcut Keys**</a> <br>
&nbsp;&nbsp;&nbsp;&nbsp; <a href="#VAR"> **VA Report**</a> <br>
<a href="#list"> **Word Lists**</a> <br>
<a href="#D">**Outstanding Updates/Issues/bugs**</a> <br> 
<a href="#E">**Applied Features and Resolved Issues/Bugs**</a> <br>
<a href="#F">**Screenshots**</a> <br> 
<br><br>

## <a name="Scope"></a> Scope
<dl> <dd>Covers all functions, feature updates and development issues related to **Vocabulary Assessments**.</dd> 

<br> <br>
## <a name="Definition"></a> Definition of Terms
<dl> <dd>**Vocabulary Assessments (VA)** - a component of the **"My Magic Ladder"** app which serves as a tool to test students vocabulary.</dd>
<dl> <dd><a name="SteVA"></a>**Stewardless VA** - when switched on, it will display a picture of a word for assessment and below it are **4** options corresponding to **4** words. These options are arranged in random order. One of which is the correct word for the displayed picture. Each option has an audio button to play the recording and a check button for the user to select the answer.</dd>
<dl> <dd><a name="WL"></a> **Word Lists** - a list of words under a specific grade and category. </dd> 
<dl> <dd>**Interest Assessments or Surveys (IA)** - a component of the **"My Magic Ladder"** app which serves as a tool to test students comprehension and known words by answering topical questions. </dd>
<dl> <dd><a name="SIW"></a> **Student Interest Words (SIW)** - a special class of **Word List** from completed **"Surveys"** or **Interest Assessments**. </dd>
<dl> <dd><a name="OM"></a> **Oral Mode** - a **VA** feature that automatically provide a picture and/or word hint, depending on availability, on each assessed word. When turned on, assessed words can only be tagged as Oral or Unrecognized words. </dd>
<dl> <dd><a name="ASW"></a> **Assessed Student Words (ASW)** - all assessed words: **Core Sight**, **Sight**, **Core Oral**, **Oral**, and **Unrecognized** words. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="Sight"></a> **Sight Words (S)** - words that a student can read on sight.  </dd>
<dl> <dd>&nbsp;&nbsp;<a name="CS"></a> **Core Sight Words (CS)** - **SIW** that a student can read on sight. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="Oral"></a> **Oral Words (O)** - words that a student use and understand but can't read it on sight.  </dd>
<dl> <dd>&nbsp;&nbsp;<a name="CO"></a> **Core Oral Words (CO) SIW** that a student can use and understand but can't read it on sight. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="U"></a> **Unrecognized Words (U)** - words that a student can't read with or without hint. </dd>
<br>
<dl> <dd>**VA Status:**  </dd>
<dl> <dd>&nbsp;&nbsp; **Completed** - finished or closed assessment. </dd>
<dl> <dd>&nbsp;&nbsp; <a name="Queue"></a>**Queued** - currently on queue **Word Lists** for assessment. </dd>
<dl> <dd>&nbsp;&nbsp; **Incomplete** - partially done **VA** taken out of the queue. </dd>
<dl> <dd>&nbsp;&nbsp; **Stopped** - purposely stopped **VA** using the **`Stop`** button. </dd>

<br> <br> 
## <a name="Purpose"></a> Purpose
<dl> <dd> This app component is designed to provide an exercise environment to test students vocabulary.</dd>

<br> <br> 
## <a name="Users"></a> Users (_their functions in relation to VA_)
<dl> <dd> <a name="SA"></a> **Super Admin** manages **"Grades"** in the apps. </dd>
<dl> <dd> <a name="Admin"></a> **Admin** can create **Vocabulary Assessments** for students but only for those that are under the logged in organization. They also managed **"Categories"** in **Word Lists**. </dd>
<dl> <dd>**Steward** can create **Vocabulary Assessments** for students but only for those that are assigned to him/her and are under the logged in organization. </dd>
<dl> <dd>**Student** the examinee or the intended recipient of the **Vocabulary Assessments**.</dd>

<br> <br>

## Features and Functions
- [x] **Implemented Feature** (_**IF**_) - check designates rule is confirmed or implemented. <br>
- [ ] **Future Feature** (_**FF**_) - (uncheck) rule is part of a non-implemented possible future feature. <br>

**IF/FF** | <a name="A"></a>  **A. General Functions** | **Picture Ref.** | **Related Issue #**
------------ | ------------- | ----- |  -------------
| |||[#153](https://github.com/LearningStewards/ML/issues/153)
| | **Prior to Running a VA** <br>
|<ul><li>[X] </li> | **A-1.)** <br> <a name="Access"></a> **VA Access** <br> The **VA** is launched from the **Assessments**' menu (**`Assessments` >> `Vocabulary` >> `Start`**). Once accessed, the **VA** page will be loaded partially.| <a href="#F.1">**F.1**</a>
|<ul><li>[X] </li> | **A-2.)** <br> <a name="SAS"></a> **Selecting A Student** <br> Click the **Student's** field and select the student from the dropdown list. After this, the rest of the page - the **VA** grid and the **`Start Assessment`** button - will be loaded. **VA** grid is the list of **Categories** and **Available Grades** with existing **Word List** for each **Category**. |<a href="#F.2">**F.2**</a>|[#128](https://github.com/LearningStewards/ML/issues/128)
|<ul><li>[X] </li> | **A-3.)** <br> <a name="WDO"></a> **Word Display Order** <br> This may be specified according to the complexity of the words by simply ticking one of the following options under the **Student** field: **`Easy to hard`**, **`Hard to easy`**  and  **`Random`**. Complexity of the words is determined by the number of letters a word has. **`Easy to hard`** is ticked by default.|<a href="#F.2">**F.2**</a>
| <ul><li>[X] </li>| **A-4.)** <br> <a name="SAWL"></a> **Selecting A Word List** <br> Put a tick against one of the available grades of the chosen category. Click the **'cue'** button that pops up right after. This will add the **Word List** in the queue located right next to the **`Start Assessment`** button. The assessments chosen, if it's more than one, will be applied in the same order in the queue. <a href="#Queue">**Queued**</a> **Word Lists** are colored green in the **Available Grades** column in the **VA** grid. **SIW** is included in the list of options in the **VA** grid. Please see ________ for details on **SIW**.|<a href="#F.2">**F.2**</a> 
|<ul><li>[X] </li> | **A-5.)** <br> <a name="VG"></a> **VA Grid <a href="#OM">Oral Mode</a>  Switch** <br> This may be turned on before running the assessment, just click the **`Yes`** button of the **Oral Mode** switch. It's turned off by default for non grade **K Word Lists**. For further explanation of this feature, please see also <a href="#A13">**A-13**</a>.|<a href="#F.2">**F.2**</a>
|<ul><li>[X] </li> | **A-6.)** <br> <a name="SVA"></a> **VA Grid <a href="#OM">Stewardless</a>  Switch** <br> To run <a href="#SteVA">**Stewardless VA**</a>, this switch must be turned on before running an assessment, just click the **`Yes`** button of the **Stewardless** switch. It will run only words with preset **VA** options in the **Word Manager**.
|<ul><li>[X] </li> | **A-7.)** <br> Click the **`Start Assessment`** button to start the assessment.
| | 
| | **While Running a Regular VA**
|<ul><li>[X] </li> | **A-8.)** <br> <a name="SW"></a> <a href="#ASW"> **Assessed Student Words**</a> <br> In the **VA** process, all assessed words will be stored and marked according to the student's response.
|<ul><li>[X] </li> | **A-9.)** <br> ** <a name="SM"></a> The Sight Mode** <br> The **VA** has two levels for each word being assessed. The first level of the assessment, the **Sight Mode**, will test if the student can read the word on sight. Once the **`Yes`** button is clicked, it will tag the word as a <a href="#Sight">**Sight Word**</a> and will load the next word to be assessed or, if the assessment is completed, a completion notification will show. If the student is unable to recognize the word, select the **`No`** button.
|<ul><li>[X] </li> | **A-10.)** <br> <a name="A9"></a> **The Oral Mode** <br> This level will be required only if the student was unable to read the word on the first level. Here, it will test if the word is known by the student. A word and/or picture hint will be shown, if there's any. If the student can demonstrate that they understand and know the word through the hints provided, even though they cannot read it on sight, the displayed word will be marked as an <a href="#Oral">**Oral Word**</a> by clicking the **`Yes`** button. <br> <br> Selecting the **`No`** button at this level will tag the word as an <a href="#U">**Unrecognized Word**</a>.
|<ul><li>[X] </li> | **A-11.)** <br> <a name="SV"></a> **Students View** <br> By default, a full screen version of the **VA** will be loaded right after clicking the **`Start Assessment`** button.|<a href="#F.3">**F.3**</a>
|<ul><li>[X] </li> | **A-12.)** <br> <a name="StV"></a>  **Stewards View** <br> By clicking the **`+`** button, located at the bottom of the screen in the middle of the **`Yes`** and **`No`** buttons, will change the page to **Stewards** view. The **`+`** button symbol will change to **`-`** which when clicked will bring the **VA** back to full screen again and its symbol back to **`+`**.|<a href="#F.4">**F.4**</a>
|<ul><li>[X] </li> | **A-13.)** <br> <a name="VIn"></a> **VA Information in Stewards View** <br> The following information, related to the current running **VA**, are available when in **Stewards** view: <br> <br> **Student:** _student's name taking the **VA**_ <br> **Grade-Cat:**  _the **Word List** currently being assessed_ <br> **Date started:** _the date **VA** is started including the time_ <br> **Total words:** _number of words in the current **Word List**_ <br> **Assessed words:** _number of already assessed words of the current **Word List**_ <br> **Remaining words:** _remaining words for assessment of the current **Word List**_ <br> **Sight words:** _number of **Sight** words out of the total assessed words of the current **Word List**_ <br> **Oral words:** _number of **Oral** words out of the total assessed words of the current **Word List**_ <br> **Unrecognized words:** _number of **Unrecognized** words out of the total assessed words of the current Word List_ |<a href="#F.4">**F.4**</a>
|<ul><li>[X] </li> | <a name="A13"></a> **A-14.)** <br> **Stewards View Oral Mode Switch** <br> **Oral** mode **`Yes`** and **`No`** buttons will be visible as well when the **VA** is in **Stewards** view. Turning it on by clicking the **`Yes`** button will automatically change the window to **Students** view and, from then on, will load only the <a href="#A9">**Oral Mode level**</a> of the assessment. |<a href="#F.4">**F.4**</a>
|<ul><li>[X] </li> | **A-15.)** <br> <a name="RP"></a> **The `Redo Previous` Button** <br> Redoing assessed words is allowed one at a time from the latest assessed word going backwards.This button is visible and functioning only when the **VA** is in **Stewards** view and will appear only after assessing the first word. |<a href="#F.4">**F.4**</a>
|<ul><li>[X] </li> | **A-16.)** <br> <a name="B+"></a> **Blinking `+` and `Stop` Buttons** <br> Getting five **(5)** **Unrecognized** words within ten **(10)** or less assessed words will trigger the **`+`** button to flash every second in alternating red and gray color. Simultaneously, **`Stop`** button will also appear. This will serve as an alert message to the one conducting the **VA** that the assessment may be stopped. <br> <br> If the **VA** is continued, gaining five **(5)** **Sight** words for the last ten **(10)** assessed words will trigger the blinking **`+`** to turn off and, consequently, the removal of the **`Stop`** button. <br> <br> This feature is disabled on those words with hints and/or when the **Oral** mode is turned on. ||[#11](https://github.com/LearningStewards/ML/issues/11) |<a href="#F.4">**F.4**</a>
|<ul><li>[X] </li> | **A-17.)** <br> <a name="PAss"></a> **Partial Assessment** <br> If a **VA** is interrupted (e.g. assessment page is closed while the **VA** is still actively running), the **VA** can be continued from where it was stopped.
|<ul><li>[X] </li> | **A-18.)** <br> <a name="Stewardless"></a> **Stewardless VA** <br> The objective here is to select the correct word, among the provided options, that directly relates to the given picture. A picture of the word for assessment will be loaded together with four (**4**) **VA** options below it. The four (**4**) word options, where one of which is the correct word, are arranged randomly and placed in boxes, with an audio and **`√`** buttons each box. Once the picture is loaded, an audio recording for each word option will be played from left to right, highlighting each box which corresponds to the audio being played. The audio of the available options can be played anytime by simply clicking the audio button provided. Clicking any of the **`√`** button inside each box, signifying the student's answer, will trigger the loading of the next word for assessment, if there's still any, or the "Completed Assessment" page if the **VA** is done. If the correct word is selected, this will be tagged as an **Oral** word, if not, the word will be tagged as an **Unrecognized** word. For as long as the **VA** is not yet finished, words can be re-assessed or skipped by simply clicking the **"`→` skip"** or **"`←` redo"** button. The assessment can be stopped anytime by clicking the **`X`** button.
|| 
|| <a name="MR"></a> **Miscellaneous Rules**
|<ul><li>[X] </li> | **A-19.)** <br> A Word List can be used only once per student.
|<ul><li>[X] </li> | **A-20.)** <br> When running a VA on a Word List which contains words that were already tagged as either Core Sight or Sight word, those words will not be assessed again.
|<ul><li>[X] </li> | **A-21.)** <br> Any assessed words of a student will be marked as Core word only if it matches any of that student's Interest Assessments responses.
|<ul><li>[X] </li> | **A-22.)** <br> <a name="SK"></a> **Shortcut Keys:** <br> 'YES' =  `Y` or `←` _(Left arrow)_ key <br> 'NO' = `N` or `→` _(Right arrow)_ key <br> '-' = `-`  or `↓` _(Down arrow)_ key <br> '+' = `+` or `↑` _(Up arrow)_ key <br> 'Redo Previous' = `R` key <br> 'STOP' = `S` key
|<ul><li>[X] </li> | **A-23.)** <br>  ** <a name="VAR"></a> VA Report.** <br> This is located also in Assessments' menu (**`Assessments` >> `Vocabulary` >> `Index`**). Here, a list of all taken VA will be shown with the following columns: <br><br> **`Stewards`** <br> **`Student`**<br> **`Grade-Cat`** <br> **`Status`** - `Open`, `Open-Q`- _for open and currently on queue_, `Closed` and `Stopped` <br> **`Date Started`** <br> **`Last Run`** and <br> <dl> **`Actions`** - the following are accessible in this column: <br> <dd> **(1)** `Select Report Type` dropdown list with the following filter options - Sight Words, Sight Words-Aggregated, Oral Words, Oral Words-Aggregated, Unrecognized Words, Unrecognized Words-Aggregated. <br> **(2)** `Stopped` button for VA with stopped status <br> `Continue` button for VA with Open-Q status <br> `Start` button for VA with Open status <br> clicking either of this buttons will load its related VA. <br> **(3)** clicking `View` button will load the tabular form of the result of the related VA; the list of words already assessed and its ASW tag whether its a Sight, Oral, Unrecognized or Core. <br> **(4)** `Delete` button </dd> <br> <br> For Admin, the list here can be filtered as to `Stewards`, `Student`, `Word List Category` and `Status`. For Stewards, there are only `Word List Category` and `Status` filters available. ||[#9](https://github.com/LearningStewards/ML/issues/9) [#16](https://github.com/LearningStewards/ML/issues/16) [#124](https://github.com/LearningStewards/ML/issues/124) 
| 
|<ul><li>[ ] </li> | _**Note:**_ _If an assessed word list is replaced with new words, the student should be able to take again that word list. Ideally the status of the VA would switch from closed to open (continue). HOWEVER running it would only display the words that were new and not previously ran._ | |[#1228](https://github.com/LearningStewards/ML/issues/1228)


<br> <br>
<br> <br>

IF/FF | <a name="list"></a> B. Word Lists | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
|<ul><li>[X] </li> | A <a href="#WL">**Word List**</a> is used to start a VA, except when <a href="#SIW">**SIW**</a> is used. So to start, here are the things to know about Word Lists.
|<ul><li>[X] </li> | **B-1.)** <br> It's located in Settings menu (**`Settings` >> `Word Lists`**).
|<ul><li>[X] </li> | **B-2.)** <br> In the Word Lists page, you will find rows of paired grade and category. Each pair contain a relevant list of words which can be viewed by clicking the `List Words` button under Actions column.
|<ul><li>[X] </li> | **B-3.)** <br> The list of "Grades" is maintained only by a <a href="#SA">**Super Admin**</a> while the list of "Categories" is maintained by <a href="#Admin">**Admins**</a>.
|<ul><li>[X] </li> | <a name="B-4"></a> **B-4.)** <br> A word list is created when an admin adds words for a particular grade and category. The file should be a CSV file that does not exceeds 1MB and it's content should have four (**4**) columns for the following: <br> &nbsp; (**_1st column_**) the word; <br> &nbsp; (**_2nd column_**) number of syllables; <br> &nbsp; (**_3rd column_**) Parts of a Sentence (**POS**); <br> &nbsp; the accepted POS are: <br> &nbsp;&nbsp;&nbsp;&nbsp; **N** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for Noun <br> &nbsp;&nbsp;&nbsp;&nbsp; **PN** &nbsp;&nbsp;&nbsp; -for Proper Noun <br> &nbsp;&nbsp;&nbsp;&nbsp; **PRN** &nbsp; -for Pronoun <br> &nbsp;&nbsp;&nbsp;&nbsp; **V** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for Verb <br> &nbsp;&nbsp;&nbsp;&nbsp; **AJ** &nbsp;&nbsp;&nbsp;&nbsp; -for Adjectives <br> &nbsp;&nbsp;&nbsp;&nbsp; **PREP** -for Preposition <br> &nbsp;&nbsp;&nbsp;&nbsp; **INT** &nbsp;&nbsp;&nbsp; -for Interjection <br> &nbsp;&nbsp;&nbsp;&nbsp; **CONJ** -for Conjunction <br> &nbsp;&nbsp;&nbsp;&nbsp; **N/A** &nbsp;&nbsp;&nbsp; -if POS is Not Applicable <br> &nbsp; and (**_4th column_**) word hint. <br> <br> It is assumed that the first row is the header and is not read.
|<ul><li>[X] </li> | **B-5.)** <br> To add a new Grade and Category combination, just simply click the `+ New` button then select Grade and Category combination. A dropdown list is provided in each field to choose from. A _"Please correct the following errors: There is already a list for that Grade and Category"_ notification will pop up if an existing combination is added. 
|<ul><li>[X] </li> | **B-6.)** <br> Existing words on a Word List can also be updated in the "Upload Words" page. This page will be loaded right after successfully adding a new Grade and Category combination, and, can also be accessed through the `Upload` button in Actions column. Here, instructions are provided as to how to upload words for the chosen Grade and Category combination. Please refer to <a href="#B-4">**B-4**</a> for the upload file requirements.
|<ul><li>[X] </li> | **B-7.)** <br> Only Admin can archive/delete a word list and replace/update words in a word list. <br> <br> If a word list is archived, all its associated words should also be archived. <br> <br> If a word list category is archived, all its associated word lists should also be archived. <br> <br> If either the grade or the word list category is archived, the grade or the word list category and its words should not be available for future transactions, but should remain in the background for VA transaction history. <br> <br> A word list cannot be archived or replaced with new words if it has incomplete assessments. <br> <br> When a word list is replaced with new words, old words should not be available for future VAs, but should be retained as VA transaction history student data.
|<ul><li>[ ] </li> | **B-8.)** <br> 
 
<br> <br>
<br> <br>

IF/FF | <a name="SIW"></a> C. Student Interest Words | Picture Ref. | Related Issue #
------------ | ------------- | ----- |  -------------
|<ul><li>[ ] </li> | Still thinking......||[#13](https://github.com/LearningStewards/ML/issues/13) [#23](https://github.com/LearningStewards/ML/issues/23) [#61](https://github.com/LearningStewards/ML/issues/61) [#65](https://github.com/LearningStewards/ML/issues/65) [#66](https://github.com/LearningStewards/ML/issues/66) [#111](https://github.com/LearningStewards/ML/issues/111) [#154](https://github.com/LearningStewards/ML/issues/154)

<br> <br>
<br> <br>

<a name="D"></a>  D. Outstanding Updates/Issues/bugs | Issue #
------------- | ----- |
|
|<a name="Feature"></a> **Feature Updates**
|Add Full Screen Button in VA|[#1986](https://github.com/LearningStewards/ML/issues/1986)
|Separate Table Used By VA From Survey|[#1951](https://github.com/LearningStewards/ML/issues/1951)
|Change Autonomous Users VA Setup|[#1922](https://github.com/LearningStewards/ML/issues/1922)
|Double the Size of the Check and Audio Buttons Inside the Option Box in Stewardless VA|[#1918](https://github.com/LearningStewards/ML/issues/1918)
|Reopen VAs If Any of The Word Lists In It Has Its Contents Modified |[#1228](https://github.com/LearningStewards/ML/issues/1228)
|Create Switch to Toggle Pcue Display of Words in VA |[#857](https://github.com/LearningStewards/ML/issues/857)
|Discuss feasibility of editing completed VAs and changing word status -OR- rerunning words |[#413](https://github.com/LearningStewards/ML/issues/413)
|VA Grid - Allow super admin to be able to set universal all org VA category order |[#308](https://github.com/LearningStewards/ML/issues/308)
|Document rules changes made during launch of second trial round |[#259](https://github.com/LearningStewards/ML/issues/259)
|Create step-by-step manual testing procedure for IA > SIA > VA |[#243](https://github.com/LearningStewards/ML/issues/243)
|IA - Implement #111 Rule B-7 (Syllable Count of SIA words |[#221](https://github.com/LearningStewards/ML/issues/221)
|IA - Export reports in csv |[#127](https://github.com/LearningStewards/ML/issues/127)
|Define rules for IA > SIA > VA |[#111](https://github.com/LearningStewards/ML/issues/111)
|
| <a name="Bugs"></a>  **Issues/Bugs**
|Fix Stewardless VA audio issue on iOS |[#2025](https://github.com/LearningStewards/ML/issues/2025)
|Remove Steward Mode in VA for Lite Students Including Autonomous User |[#1991](https://github.com/LearningStewards/ML/issues/1991)
|Fix/Investigate Console Error When VA Transition Between Word Lists|[#1948](https://github.com/LearningStewards/ML/issues/1948)
|Fix Bug On Stewardless VA's Options Audio Persistent Playing|[#1946](https://github.com/LearningStewards/ML/issues/1946)
|Fix/Investigate Discrepancies in the VA-Index Values |[#1647](https://github.com/LearningStewards/ML/issues/1647)
|Disallow Reopening Recently Completed VA When the Browser's Back Arrow Button Is Clicked |[#1470](https://github.com/LearningStewards/ML/issues/1470)
|Fix Database Concurrency Issues on Locking in VA |[#1457](https://github.com/LearningStewards/ML/issues/1457)
|Fix Incorrect Count of Complete and Incomplete Assessments in Home Page |[#1017](https://github.com/LearningStewards/ML/issues/1017)


<br> <br>
<br> <br>

<a name="E"></a>  E. Applied Features and Resolved Issues/Bugs | Issue #
------------- | ----- |
|
|Disallow Steward Mode VA Access From ML Lite|[#2023](https://github.com/LearningStewards/ML/issues/2023)
|Fix Error When Starting VA|[#1938](https://github.com/LearningStewards/ML/issues/1938)
|Fix Unresponsive VA When Run In IOS|[#1915](https://github.com/LearningStewards/ML/issues/1915)
|Remove Vocabulary Assessor from Autonomous User menu|[#1909](https://github.com/LearningStewards/ML/issues/1909)
|Change The Message/Notice When Transitioning From Oral To Sight List When Running VA |[#1881](https://github.com/LearningStewards/ML/issues/1881)
|Add Button From WS Screen to Immediately Start VA When Logged as Student |[#1874](https://github.com/LearningStewards/ML/issues/1874)
|Fix Error Notice In VA Grid When Logged As A Steward |[#1872](https://github.com/LearningStewards/ML/issues/1872)
|Fix Bug in VA Index |[#1857](https://github.com/LearningStewards/ML/issues/1857)
|Fix Persistent Loading Icon When Running VA Using A Student Account In ML Lite |[#1853](https://github.com/LearningStewards/ML/issues/1853)
|Temporarily Allow Super Admin to Set Lite VA Word List Types |[#1842](https://github.com/LearningStewards/ML/issues/1842)
|Fix Bug On Persistent Deleted VA From The Queue |[#1835](https://github.com/LearningStewards/ML/issues/1835)
|Allow Lite Students to Run Pre-set VA Queue And/Or Continue Existing VAs |[#1833](https://github.com/LearningStewards/ML/issues/1833)
|Clean-up VA Tables and Models |[#1767](https://github.com/LearningStewards/ML/issues/1767)
|Add Check to Only Show Words Whose VA Options All Have an Audio |[#1763](https://github.com/LearningStewards/ML/issues/1763)
|Constrain Filter Results in VA Options Dialog to GCWL |[#1715](https://github.com/LearningStewards/ML/issues/1715)
|Create VA Settings Page |[#1678](https://github.com/LearningStewards/ML/issues/1678)
|Put Time Limit for User Response in Stewardless VA |[#1677](https://github.com/LearningStewards/ML/issues/1677)
|Make Manual Input Field Add Words To The Filters in VA Options Dialog |[#1676](https://github.com/LearningStewards/ML/issues/1676)
|Fix Bug Where Apostrophes are Not Supported in VA Options Dialog |[#1675](https://github.com/LearningStewards/ML/issues/1675)
|Choose Source Word in Multi-Word Targets for VA Options Dialog |[#1674](https://github.com/LearningStewards/ML/issues/1674)
|Fix Bug in VA Where Picture Hint is Absent in Steward-Oral Mode |[#1662](https://github.com/LearningStewards/ML/issues/1662)
|Implement New VA Options Dialog |[#1636](https://github.com/LearningStewards/ML/issues/1636)
|Fix Issue on Pressing the Previous Button in Sight Word Assessor |[#1634](https://github.com/LearningStewards/ML/issues/1634)
|Make Stewardless Sight VA |[#1606](https://github.com/LearningStewards/ML/issues/1606)
|Allow Assessed Sight Word To Be Repeated For Higher Grade Assessment |[#1476](https://github.com/LearningStewards/ML/issues/1476)
|Investigate Sluggishness of The Stewardless VA in Tablets |[#1459](https://github.com/LearningStewards/ML/issues/1459)
|Disable Play Button For The New Word Until Picture Is Fully Loaded/Visible |[#1458](https://github.com/LearningStewards/ML/issues/1458)
|Fix Distorted Pics in Stewardless VA |[#1455](https://github.com/LearningStewards/ML/issues/1455)
|Move VA Options to Become Properties of a Word |[#1448](https://github.com/LearningStewards/ML/issues/1448)
|Make Add VA Option Dialog Draggable |[#1421](https://github.com/LearningStewards/ML/issues/1421)
|Fix Bugs on VA |[#1401](https://github.com/LearningStewards/ML/issues/1401)
|Configure Options For Stewardless VA |[#1399](https://github.com/LearningStewards/ML/issues/1399)
|Stewardless Vocabulary Assessment |[#1397](https://github.com/LearningStewards/ML/issues/1397)
|Create Student Vocabulary Assessment |[#1380](https://github.com/LearningStewards/ML/issues/1380)
|Fix Bug on Vocabulary Assessment Page Goes Blank When A Menu is Clicked |[#1347](https://github.com/LearningStewards/ML/issues/1347)
|Fix Problems on Starting VA When in Steward Classroom Mode |[#1214](https://github.com/LearningStewards/ML/issues/1214)
|Fix Number of Words Variance between Word Lists and VA |[#1172](https://github.com/LearningStewards/ML/issues/1172)
|Fix bug on VA status |[#1026](https://github.com/LearningStewards/ML/issues/1026)
|Investigate/Fix Missing PoS Data From VA Reports |[#1008](https://github.com/LearningStewards/ML/issues/1008)
|Allow VA to repeat Oral and Unrecognized Words From Different Lists |[#1005](https://github.com/LearningStewards/ML/issues/1005)
|Fix Bug on Re-starting Stopped VA |[#962](https://github.com/LearningStewards/ML/issues/962)
|Fix Error When Selecting a Report Type |[#949](https://github.com/LearningStewards/ML/issues/949)
|Fix Bug in Vocabulary Assessment Report |[#943](https://github.com/LearningStewards/ML/issues/943)
|Create Word List Category Exempted From VA _(Discontinued)_ |[#928](https://github.com/LearningStewards/ML/issues/928)
|Change Logic for Easy to Hard in VA Words Order |[#923](https://github.com/LearningStewards/ML/issues/923)
|Fix bugs on VA _(Stop button)_ |[#915](https://github.com/LearningStewards/ML/issues/915)
|Fix bug on VA Where Word is Empty |[#909](https://github.com/LearningStewards/ML/issues/909)
|Fix Bug with VocabularyAssessmentAnalyzer service |[#902](https://github.com/LearningStewards/ML/issues/902)
|Fix Bug Where VA Incorrectly Completes the Assessment |[#899](https://github.com/LearningStewards/ML/issues/899)
|BASEURL in angular not working |[#897](https://github.com/LearningStewards/ML/issues/897)
|Default Oral Mode to On With K Lists |[#895](https://github.com/LearningStewards/ML/issues/895)
|Error viewing sight words |[#888](https://github.com/LearningStewards/ML/issues/888)
|Fix Bug on Viewing VA results |[#887](https://github.com/LearningStewards/ML/issues/887)
|Change VA Easy to Hard Ordering By Following Sort Order Field |[#877](https://github.com/LearningStewards/ML/issues/877)
|Fix Bug Where Global Category Order in VA is Not Working |[#863](https://github.com/LearningStewards/ML/issues/863)
|Add Oral-only Switch to Grid |[#847](https://github.com/LearningStewards/ML/issues/847)
|Change Logic for Blinking "+" Button in VA |[#839](https://github.com/LearningStewards/ML/issues/839)
|Swap the Location of the Word and Hint |[#838](https://github.com/LearningStewards/ML/issues/838)
|Fix Bug Where a List Does Not Get Deleted From the Queue |[#837](https://github.com/LearningStewards/ML/issues/837)
|Fix Bug to Make VA Show All Relevant Pictures |[#834](https://github.com/LearningStewards/ML/issues/834)
|Optimize Vocabulary Assessor |[#790](https://github.com/LearningStewards/ML/issues/790)
|Dynamically Adjust Tables When Starting a Vocabulary Assessment |[#764](https://github.com/LearningStewards/ML/issues/764)
|Restructure modules that will be affected by the addition of the word_info table _(Duplicate of #326)_ |[#733](https://github.com/LearningStewards/ML/issues/733)
|Combine Vocabulary Assessment With Picture Vocabulary Assessment |[#728](https://github.com/LearningStewards/ML/issues/728)
|Investigate inexplicable behavior of the word "tank" in 2-Transportation |[#512](https://github.com/LearningStewards/ML/issues/512)
|VA Queue: Change button legend |[#421](https://github.com/LearningStewards/ML/issues/421)
|Fix bug in VA Queue stop circuit |[#417](https://github.com/LearningStewards/ML/issues/417)
|Fix 404 (Not Found) error reported on the console at assessment/add_grid |[#393](https://github.com/LearningStewards/ML/issues/393)
|Transfer back-end of SB & WS to their own files |[#363](https://github.com/LearningStewards/ML/issues/363)
|Manually edit database to correct errors |[#361](https://github.com/LearningStewards/ML/issues/361)
|Provide input batch update referenced in this issue should be generalized site-wide |[#340](https://github.com/LearningStewards/ML/issues/340)
|In VA of SIWs, present individual words before phrases |[#321](https://github.com/LearningStewards/ML/issues/321)
|SIW row in the VA Grid is not showing |[#315](https://github.com/LearningStewards/ML/issues/315)
|Other students' SIA appear in grid view |[#293](https://github.com/LearningStewards/ML/issues/293)
|Implement #111 Rule C-10, #153 Rule 32 and #155 Rule D-2 |[#291](https://github.com/LearningStewards/ML/issues/291)
|Fix bug on #153 Rule no. 21a and Implement #153 Rule no. 21b |[#289](https://github.com/LearningStewards/ML/issues/289)
|VA shows a different word list |[#281](https://github.com/LearningStewards/ML/issues/281)
|User can access ongoing VA from another organization |[#276](https://github.com/LearningStewards/ML/issues/276)
|Fix bug on archiving word list |[#268](https://github.com/LearningStewards/ML/issues/268)
|Fix bug on VA word display (use the "assessment_font_family" config value) |[#266](https://github.com/LearningStewards/ML/issues/266)
|Add hot keys for VA buttons |[#254](https://github.com/LearningStewards/ML/issues/254)
|Bug with display of students on steward mode |[#253](https://github.com/LearningStewards/ML/issues/253)
|IA - Upgrade "Redo Previous" feature in VA |[#247](https://github.com/LearningStewards/ML/issues/247)
|Add continuous monitoring logic to VA STOP system logic |[#246](https://github.com/LearningStewards/ML/issues/246)
|Strange multi-component bug |[#240](https://github.com/LearningStewards/ML/issues/240)
|Confirm bug in SIW's not being correctly generated in IA > SIA > VA process |[#232](https://github.com/LearningStewards/ML/issues/232)
|Test #111 Rule C-8 (SIA exists as ASW) |[#231](https://github.com/LearningStewards/ML/issues/231)
|Implement #111 SIA Rules A-13, B-8, C-9, C-10 (Handling SIA associated with deleted/archived resources) |[#222](https://github.com/LearningStewards/ML/issues/222)
|Implement #111 Rule C-7 (Editing SIW words) |[#220](https://github.com/LearningStewards/ML/issues/220)
|Implement #111 Rules C-5 and C-6 (Marking O and U words as C words in VA process) |[#219](https://github.com/LearningStewards/ML/issues/219)
|Fix Bug: Assessed SIA words still appearing in a new VA |[#218](https://github.com/LearningStewards/ML/issues/218)
|Implement #153 VA Rules 8-12, 27 (Archiving/Deleting VA Resources) |[#217](https://github.com/LearningStewards/ML/issues/217)
|Fix VA Yes & No Button Android Tablet Display Bug |[#212](https://github.com/LearningStewards/ML/issues/212)
|Estimate time required to rewrite the VA module in AngularJS |[#194](https://github.com/LearningStewards/ML/issues/194)
|Fix Typo in Word List |[#188](https://github.com/LearningStewards/ML/issues/188)
|Audit VA front-end code display methodology and recommend improvements |[#187](https://github.com/LearningStewards/ML/issues/187)
|Fix - Automatic letter count for words uploaded in word lists |[#176](https://github.com/LearningStewards/ML/issues/176)
|Fix - Word List Category Filter Menu on VA index |[#175](https://github.com/LearningStewards/ML/issues/175)
|Fix bug with SIA PoS |[#172](https://github.com/LearningStewards/ML/issues/172)
|Define rules for VA |[#153](https://github.com/LearningStewards/ML/issues/153)
|Horizontal scroll bars on student view of VA |[#151](https://github.com/LearningStewards/ML/issues/151)
|VA: Fix "stopped" indicator on stopped index entries |[#148](https://github.com/LearningStewards/ML/issues/148)
|VA: Fix broken Animated gif button (warning indicator view mode switch) on live |[#147](https://github.com/LearningStewards/ML/issues/147)
|Target word is lost when switching from student to steward view |[#143](https://github.com/LearningStewards/ML/issues/143)
|Create spec for Word List Category based new VAs & Exercises feature (aka "The Grid") |[#128](https://github.com/LearningStewards/ML/issues/128)
|Ability to filter VAs by status |[#124](https://github.com/LearningStewards/ML/issues/124)
|VA "Last Ran" feature |[#123](https://github.com/LearningStewards/ML/issues/123)
|Add intelligent font auto-sizing to the Vocabulary Assessment (VA) module |[#116](https://github.com/LearningStewards/ML/issues/116)
|Make CORE word list editable |[#112](https://github.com/LearningStewards/ML/issues/112)
|Dealing with empty words |[#106](https://github.com/LearningStewards/ML/issues/106)
|Bug with core word lists |[#95](https://github.com/LearningStewards/ML/issues/95)
|Make show_in_va work for multiple choice options |[#89](https://github.com/LearningStewards/ML/issues/89)
|Bug moving IA answers to SIA |[#77](https://github.com/LearningStewards/ML/issues/77)
|Bug showing VA reports |[#75](https://github.com/LearningStewards/ML/issues/75)
|Handling longs words in VA |[#74](https://github.com/LearningStewards/ML/issues/74)
|Bug marking words as core list |[#73](https://github.com/LearningStewards/ML/issues/73)
|Move SIA excluded words to Configuration |[#72](https://github.com/LearningStewards/ML/issues/72)
|Clearing SIA when a IA is deleted/archived |[#70](https://github.com/LearningStewards/ML/issues/70)
|Hide SIA category from category dropdown |[#67](https://github.com/LearningStewards/ML/issues/67)
|Grade-cat display for SIA |[#66](https://github.com/LearningStewards/ML/issues/66)
|Business rules governing how SIA are pushed to VAs |[#65](https://github.com/LearningStewards/ML/issues/65)
|Ability to filter VAs by word list category |[#64](https://github.com/LearningStewards/ML/issues/64)
|Removing VA'd words from SIA |[#61](https://github.com/LearningStewards/ML/issues/61)
|How SIA words are pushed to VA |[#23](https://github.com/LearningStewards/ML/issues/23)
|VA word reappearing even after grayed out button and spinner reset! |[#17](https://github.com/LearningStewards/ML/issues/17)
|Fix time stamp on VA date started fields |[#16](https://github.com/LearningStewards/ML/issues/16)
|Student Interest Answers |[#13](https://github.com/LearningStewards/ML/issues/13)
|Create "failure warning" on VA Student and Steward Diplays |[#11](https://github.com/LearningStewards/ML/issues/11)
|Add "Stopped" to VA attributes (Start, Continue, View) and "Stop" to Stewards View of VA Display |[#9](https://github.com/LearningStewards/ML/issues/9)
<br><br>
<br><br>

<a name="F"></a> F. Screenshots |
---- | 
| <a name="F.1"></a> **F.1** 
| ![image](https://cloud.githubusercontent.com/assets/17246900/15847109/f2cdc398-2cb5-11e6-907d-e70f770c879b.png)
| <a name="F.2"></a>  **F.2**
| ![image](https://cloud.githubusercontent.com/assets/17246900/15847272/2adeb962-2cb7-11e6-8085-ce9f109a6012.png)
| <a name="F.3"></a>  **F.3**
| ![image](https://cloud.githubusercontent.com/assets/17246900/15847366/e3f25d32-2cb7-11e6-908e-695984d76c40.png)
| <a name="F.4"></a>  **F.4**
| ![image](https://cloud.githubusercontent.com/assets/17246900/15847482/da63a252-2cb8-11e6-8967-d8b18bd4fec9.png)
| <a name="F.5"></a>  **F.5**
| 