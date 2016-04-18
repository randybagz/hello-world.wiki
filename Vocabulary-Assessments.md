**Table of Contents:**

<a href="#Scope">**Scope**</a> <br>
<a href="#Definition">**Definition of Terms**</a> <br>
<a href="#Purpose">**Purpose**</a> <br>
<a href="#Users">**Users**</a> <br> <br>
<a href="#A">**General Functions**</a> <br>
<a href="#list"> &nbsp;&nbsp;**Word Lists**</a> <br>


<a href="#D">**Outstanding Updates/Issues/bugs**</a> <br> 
<a href="#E">**Applied Features and Resolved Issues/Bugs**</a> <br> 

<a href="#F">**Screenshots**</a> <br> 
<br><br>

<a name="Scope"></a> **Scope**<br>
<dl> <dd>Covers all functions, feature updates and development issues related to Vocabulary Assessments.</dd> 

<br> <br>
<a name="Definition"></a> **Definition of Terms**
<dl> <dd>**Vocabulary Assessments (VA)** - a component of the **"My Magic Ladder"** app which serves as a tool to test students vocabulary.</dd>
<dl> <dd><a name="WL"></a> **Word Lists** - a list of words under a specific grade and category. </dd> 
<dl> <dd>**Interest Assessments or Surveys (IA)** - a component of the **"My Magic Ladder"** app which serves as a tool to test students comprehension and known words by answering topical questions. </dd>
<dl> <dd><a name="SIW"></a> **Student Interest Words (SIW)** - a special class of Word List from completed "Surveys" or Interest Assessments. </dd>
<dl> <dd><a name="OM"></a> **Oral Mode** - a VA feature that, when turned on, automatically provide a picture and/or word hint, depending on availability, on each assessed word and, in turn, these words can only be now tagged as Oral or Unrecognized words depending on the student's response. </dd>
<dl> <dd><a name="ASW"></a> **Assessed Student Words (ASW)** - all assessed words: Core Sight, Sight, Core Oral, Oral, and Unrecognized words. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="Sight"></a> **Sight Words (S)** - words that the student can read on sight.  </dd>
<dl> <dd>&nbsp;&nbsp;<a name="CS"></a> **Core Sight Words (CS)** - SIW that the student can read on sight. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="Oral"></a> **Oral Words (O)** - words that the student use and understand though can't read it on sight.  </dd>
<dl> <dd>&nbsp;&nbsp;<a name="CO"></a> **Core Oral Words (CO)** SIW that the student can use and understand though can't read it on sight. </dd>
<dl> <dd>&nbsp;&nbsp;<a name="U"></a> **Unrecognized Words (U)** - words that the student can't read and don't understand. </dd>
<dl> <dd>**VA Status:**  </dd>
<dl> <dd>&nbsp;&nbsp; **Completed** - finished or closed assessment. </dd>
<dl> <dd>&nbsp;&nbsp; <a name="Queue"></a>**Queued** - currently on queue Word Lists for assessment. </dd>
<dl> <dd>&nbsp;&nbsp; **Incomplete** - partially done VA taken out of the queue. </dd>
<dl> <dd>&nbsp;&nbsp; **Stopped** - purposely stopped VA using the `Stop` button. </dd>

<br> <br> 
<a name="Purpose"></a> **Purpose** <br>
<dl> <dd> This app component is designed to provide an exercise environment to test students vocabulary.</dd>

<br> <br> 
<a name="Users"></a> **Users**
<dl> <dd> <a name="SA"></a> **Super Admin** manages student's "Grades" in the apps. </dd>
<dl> <dd> <a name="Admin"></a> **Admin** can create Vocabulary Assessments for students but only for those that are under the logged in organization. They also managed "Categories" in Word Lists. </dd>
<dl> <dd>**Steward** can create Vocabulary Assessments for students but only for those that are assigned to him/her and are under the logged in organization. </dd>
<dl> <dd>**Student** the examinee or the intended recipient of the VA Assessments.</dd>

<br> <br>
** Implemented Feature (IF) - check designates rule is confirmed or implemented.* <br>
** Future Feature (FF) - check designates rule is part of a non-implemented possible future feature.* <br>


IF | FF | <a name="A"></a>  A. General Functions | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
| | | **Prior to Running a VA** <br> _(A link is provided if there's an available definition)_
| | | **1.)** **VA access.** The VA is launched from the Assessments' menu (`Assessments` -> `Vocabulary` -> `Start`). Once accessed, the VA page will be loaded partially.
| | | **2.)** **Choosing a student.** Click the Student's field and select the student from the dropdown list. After this, the rest of the page, the VA grid and the `Start Assessment` button will be loaded. VA grid is the list of Categories and Available Grades with existing Word List for each Category.
| | | **3.)** **Word Display Order**. This may be specified according to the complexity of the words, just put a tick on one of the following options under the Student field: `Easy to hard`  `Hard to easy`  and  `Random`. Complexity of the words is determined by the number of letters a word has. It's set to `Easy to hard` by default.
| | | **4.)** **Choosing one or several Word Lists**. Put a tick against one of the available grades of the chosen category. Click the 'cue' button that pops up right after. This will add the **Word List** in the queue located right next to the `Start Assessment` button. The assessments chosen, if it's more than one, will be applied in the same order in the queue. <a href="#Queue">**Queued**</a> Word Lists are colored green in the **Available Grades** column in the VA grid.
| | | **5.)** **VA grid <a href="#OM">Oral Mode</a>  switch.** This may be turned on before running the assessment, just click the `Yes` button of the Oral Mode switch. It's turned off by default. For further explanation of this feature, please see also <a href="#A13">**A-13**</a>.
| | | **6.)** Click the `Start Assessment` button to start the assessment.
| | | 
| | | **While Running a VA**
| | | **7.)** <a href="#ASW"> **Assessed Student Words.**</a> On the VA process, all assessed words should be stored and marked according to the student's response.
| | | **8.) The Sight Mode.** The VA has two levels for each word being assessed. The first level of the assessment, the **Sight Mode**, will test if the student can read the word on sight. Once the `Yes` button is clicked, it will tag the word as a <a href="#Sight">**Sight Word**</a> and will load the next word to be assessed or, if the assessment is completed, a completion notification will show. If the student is unable to recognize the word, select the `No` button.
| | | **9.)** <a name="A9"></a> **The Oral Mode.** This level will be required only if the student was unable to read the word on the first level. Here, it will test if the word is known by the student. A word and/or picture hint will be shown, if there's any. If the student can demonstrate that they understand and know the word through the hints provided, even though they cannot read it on sight, the displayed word will be marked as an <a href="#Oral">**Oral Word**</a> by clicking the `Yes` button. <br> <br> Selecting the `No` button at this level will tag the word as an <a href="#U">**Unrecognized Word**</a>.
| | | **10.)** **Students View.** By default, a full screen version of the VA will be loaded right after selecting the `Start Assessment` button.
| | | **11.)** **Stewards View.** By clicking the `+` button, located at the bottom of the screen in the middle of the `Yes` and `No` buttons, will change the page to Stewards view. The `+` button symbol will change to `-` which when clicked will bring the VA to full screen again and its symbol back to `+`.
| | | **12.)** **VA Informations in Stewards View.** The following informations, related to the current running VA, are made available when in Stewards view: <br> <br> **Student:** _student's name taking the VA_ <br> **Grade-Cat:**  _the Word List currently being assessed_ <br> **Date started:** _the date VA is started including the time_ <br> **Total words:** _number of words in the current Word List_ <br> **Assessed words:** _number of already assessed words of the current Word List_ <br> **Remaining words:** _remaining words for assessment of the current Word List_ <br> **Sight words:** _number of Sight words out of the total assessed words of the current Word List_ <br> **Oral words:** _number of Oral words out of the total assessed words of the current Word List_ <br> **Unrecognized words:** _number of Unrecognized words out of the total assessed words of the current Word List_
| | | <a name="A13"></a> **13.)** **Stewards view Oral mode switch.** Oral mode `Yes` and `No` buttons will be visible as well when the VA is in Stewards view. Turning it on by clicking the `Yes` button will automatically change the window to Students view and, from then on, will load only the <a href="#A9">**Oral Mode level**</a> of the assessment.
| | | **14.)** **The `Redo Previous` button.** Redoing assessed words is allowed one at a time from the latest assessed word going backwards.This button is visible and functioning only when the VA is in Stewards view and will appear only after assessing the first word.
| | | **15.)** **Blinking `+` and `Stop` button.** Getting five **(5)** Unrecognized words within ten **(10)** or less assessed words will trigger the `+` button to flash every second in alternating red and gray color. Simultaneously, `Stop` button will also appear. This will serve as an alert message to the one conducting the VA that the VA may be stopped. <br> <br> If the VA is continued, gaining five **(5)** Sight words for the last ten **(10)** assessed words will trigger the blinking `+` to turn off and, consequently, the removal of the `Stop` button. <br> <br> This feature is disabled on those words with hints and/or when the Oral mode is turned on.
| | | **16.)** If a VA is interrupted (e.g. assessment page is closed while the VA is still actively running), the VA can be continued from where it stopped.
| | | **17.)** A Word List can be used only once per student.
| | | **18.)** When running a VA on a Word List which contains words that were already tagged as either Core Sight or Sight word, those words will not be assessed again.
| | | **19.)** Any assessed words of a student will be marked as Core word only if it matches any of that student's Interest Assessments responses.
| | | **20.)** **Shortcut keys in VA:** <br> 'YES' =  `Y` or `←` _(Left arrow)_ key <br> 'NO' = `N` or `→` _(Right arrow)_ key <br> '-' = `-`  or `↓` _(Down arrow)_ key <br> '+' = `+` or `↑` _(Up arrow)_ key <br> 'Redo Previous' = `R` key <br> 'STOP' = `S` key
| | | **21.) VA Report.** This is located also in Assessments' menu (`Assessments` -> `Vocabulary` -> `Index`). Here, a list of all taken VA will be shown with the following columns: <br><br> **`Stewards`** <br> **`Student`**<br> **`Grade-Cat`** <br> **`Status`** - `Open`, `Open-Q`- _for open and currently on queue_, `Closed` and `Stopped` <br> **`Date Started`** <br> **`Last Run`** and <br> <dl> **`Actions`** - the following are accessible in this column: <br> <dd> **(1)** `Select Report Type` dropdown list with the following filter options - Sight Words, Sight Words-Aggregated, Oral Words, Oral Words-Aggregated, Unrecognized Words, Unrecognized Words-Aggregated. <br> **(2)** `Stopped` button for VA with stopped status <br> `Continue` button for VA with Open-Q status <br> `Start` button for VA with Open status <br> clicking either of this buttons will load its related VA. <br> **(3)** clicking `View` button will load the tabular form of the result of the related VA; the list of words already assessed and its ASW tag whether its a Sight, Oral, Unrecognized or Core. <br> **(4)** `Delete` button </dd> <br> <br> When logged in as an Admin, the list can be filtered as to `Stewards`, `Student` `Word List Category` and `Status`. 
| | | 
| | | _**Note:**_ _If an assessed word list is replaced with new words, the student should be able to take again that word list. Ideally the status of the VA would switch from closed to open (continue) HOWEVER running it would only display the words that were new and not previously ran._
| | | 
| | | **Other Procedures**
| | | 

<br> <br>
<br> <br>

IF | FF | <a name="list"></a> B. Word Lists | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
| | | A <a href="#WL">**Word List**</a> is used to start a VA, except when <a href="#SIW">**SIW**</a> is used. So to start, here are the things to know about Word Lists.
| | | **1.)** It's located in Settings menu (`Settings` -> `Word Lists`).
| | | **2.)** In the Word Lists page, you will find rows of paired grade and category. Each pair contain a relevant list of words which can be viewed by clicking the `List Words` button under Actions column.
| | | **3.)** The list of "Grades" is maintained only by a <a href="#SA">**Super Admin**</a> while the list of "Categories" is maintained by <a href="#Admin">**Admins**</a>.
| | | <a name="B-4"></a> **4.)** A word list is created when an admin adds words for a particular grade and category. The file should be a CSV file that does not exceeds 1MB and it's content should have four (4) columns for the following: <br> &nbsp; (**_1st column_**) the word; <br> &nbsp; (**_2nd column_**) number of syllables; <br> &nbsp; (**_3rd column_**) Parts of a Sentence (**POS**); <br> &nbsp; the accepted POS are: <br> &nbsp;&nbsp;&nbsp;&nbsp; **N** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for Noun <br> &nbsp;&nbsp;&nbsp;&nbsp; **PN** &nbsp;&nbsp;&nbsp; -for Proper Noun <br> &nbsp;&nbsp;&nbsp;&nbsp; **PRN** &nbsp; -for Pronoun <br> &nbsp;&nbsp;&nbsp;&nbsp; **V** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -for Verb <br> &nbsp;&nbsp;&nbsp;&nbsp; **AJ** &nbsp;&nbsp;&nbsp;&nbsp; -for Adjectives <br> &nbsp;&nbsp;&nbsp;&nbsp; **PREP** -for Preposition <br> &nbsp;&nbsp;&nbsp;&nbsp; **INT** &nbsp;&nbsp;&nbsp; -for Interjection <br> &nbsp;&nbsp;&nbsp;&nbsp; **CONJ** -for Conjunction <br> &nbsp;&nbsp;&nbsp;&nbsp; **N/A** &nbsp;&nbsp;&nbsp; -if POS is Not Applicable <br> &nbsp; and (**_4th column_**) word hint. <br> <br> It is assumed that the first row is the header and is not read.
| | | **5.)** To add a new Grade and Category combination, just simply click the `+ New List` button then select Grade and Category combination. A dropdown list is provided in each field to choose from. A _"Please correct the following errors: There is already a list for that Grade and Category"_ notification will pop up if an existing combination is added. 
| | | **6.)** Existing words on a Word List can also be updated in the "Upload Words" page. This page will be loaded right after successfully adding a new Grade and Category combination, and, can also be accessed through the `Upload` button in Actions column. Here, instructions are provided as to how to upload words for the chosen Grade and Category combination. Please refer to <a href="#B-4">**B-4**</a> for the upload file requirements.
| | | **7.)** Only Admin can archive/delete a word list and replace/update words in a word list. <br> <br> If a word list is archived, all its associated words should also be archived. <br> <br> If a word list category is archived, all its associated word lists should also be archived. <br> <br> If either the grade or the word list category is archived, the grade or the word list category and its words should not be available for future transactions, but should remain in the background for VA transaction history. <br> <br> A word list cannot be archived or replaced with new words if it has incomplete assessments. <br> <br> When a word list is replaced with new words, old words should not be available for future VAs, but should be retained as VA transaction history student data.
| | | **8.)** 
 

<br> <br>
<br> <br>


IF | FF | <a name="B"></a>  B. Steward Mode Specific Functions | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
| | |

<br> <br>
<br> <br>

IF | FF | <a name="C"></a>  C. Student Assignment Mode Specific Functions | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
| | |

<br> <br>
<br> <br>

IF | FF | <a name="D"></a>  D. Outstanding Updates/Issues/bugs | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
| | |
| | |<a name="Feature"></a> **Feature Updates**
<ul><li>[ ] </li> | |Default Oral Mode to On With K Lists ||[#895](https://github.com/LearningStewards/ML/issues/895#issue-139153963)
<ul><li>[ ] </li> | |Create Switch to Toggle Pcue Display of Words in VA ||[#857](https://github.com/LearningStewards/ML/issues/857#issue-134845665)
<ul><li>[ ] </li> | |Optimize Vocabulary Assessor ||[#790](https://github.com/LearningStewards/ML/issues/790#issue-130854386)
<ul><li>[ ] </li> | |Discuss feasibility of editing completed VAs and changing word status -OR- rerunning words ||[#413](https://github.com/LearningStewards/ML/issues/413#issue-111896145)
<ul><li>[ ] </li> | |VA Grid - Allow super admin to be able to set universal all org VA category order ||[#308](https://github.com/LearningStewards/ML/issues/308#issue-105716102)
<ul><li>[ ] </li> | |Document rules changes made during launch of second trial round ||[#259](https://github.com/LearningStewards/ML/issues/259#issue-100643006)
<ul><li>[ ] </li> | |Create step-by-step manual testing procedure for IA > SIA > VA ||[#243](https://github.com/LearningStewards/ML/issues/243#issue-99671019)
<ul><li>[ ] </li> | |IA - Implement #111 Rule B-7 (Syllable Count of SIA words ||[#221](https://github.com/LearningStewards/ML/issues/221#issue-97417864)
<ul><li>[ ] </li> | |IA - Export reports in csv ||[#127](https://github.com/LearningStewards/ML/issues/127#issue-75570380)
<ul><li>[ ] </li> | |Define rules for IA > SIA > VA ||[#111](https://github.com/LearningStewards/ML/issues/111#issue-69185853)
| | |
| | | <a name="Bugs"></a>  **Issues/Bugs**
<ul><li>[ ] </li> | |Fix bug on VA status ||[#1026](https://github.com/LearningStewards/ML/issues/1026#issue-144792945)
<ul><li>[ ] </li> | |Fix Incorrect Count of Complete and Incomplete Assessments in Home Page ||[#1017](https://github.com/LearningStewards/ML/issues/1017#issue-143914356)
<ul><li>[ ] </li> | |Manually edit database to correct errors ||[#361](https://github.com/LearningStewards/ML/issues/361#issue-109692127)

<br> <br>
<br> <br>

IF | FF | <a name="E"></a>  E. Applied Features and Resolved Issues/Bugs | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
| | |
<ul><li>[x] </li> | |Investigate/Fix Missing PoS Data From VA Reports ||[#1008](https://github.com/LearningStewards/ML/issues/1008#issue-143382346)
<ul><li>[x] </li> | |Allow VA to repeat Oral and Unrecognized Words From Different Lists ||[#1005](https://github.com/LearningStewards/ML/issues/1005#issue-143213793)
<ul><li>[x] </li> | |Fix Bug on Re-starting Stopped VA ||[#962](https://github.com/LearningStewards/ML/issues/962#issue-141848816)
<ul><li>[x] </li> | |Fix Error When Selecting a Report Type ||[#949](https://github.com/LearningStewards/ML/issues/949#issue-141428495)
<ul><li>[x] </li> | |Fix Bug in Vocabulary Assessment Report ||[#943](https://github.com/LearningStewards/ML/issues/943#issue-141250309)
<ul><li>[x] </li> | |Create Word List Category Exempted From VA _(Discontinued)_ ||[#928](https://github.com/LearningStewards/ML/issues/928#issue-140897696)
<ul><li>[x] </li> | |Change Logic for Easy to Hard in VA Words Order ||[#923](https://github.com/LearningStewards/ML/issues/923#issue-140625397)
<ul><li>[x] </li> | |Fix bugs on VA _(Stop button)_ ||[#915](https://github.com/LearningStewards/ML/issues/915#issue-139926222)
<ul><li>[x] </li> | |Fix bug on VA Where Word is Empty ||[#909](https://github.com/LearningStewards/ML/issues/909#issue-139799002)
<ul><li>[x] </li> | |Fix Bug with VocabularyAssessmentAnalyzer service ||[#902](https://github.com/LearningStewards/ML/issues/902#issue-139275267)
<ul><li>[x] </li> | |Fix Bug Where VA Incorrectly Completes the Assessment ||[#899](https://github.com/LearningStewards/ML/issues/899#issue-139235698)
<ul><li>[ ] </li> | |BASEURL in angular not working ||[#897](https://github.com/LearningStewards/ML/issues/897#issue-139194353)
<ul><li>[x] </li> | |Error viewing sight words ||[#888](https://github.com/LearningStewards/ML/issues/888#issue-138557438)
<ul><li>[x] </li> | |Fix Bug on Viewing VA results ||[#887](https://github.com/LearningStewards/ML/issues/887#issue-138520448)
<ul><li>[x] </li> | |Change VA Easy to Hard Ordering By Following Sort Order Field ||[#877](https://github.com/LearningStewards/ML/issues/877#issue-137830961)
<ul><li>[x] </li> | |Fix Bug Where Global Category Order in VA is Not Working ||[#863](https://github.com/LearningStewards/ML/issues/863#issue-135785163)
<ul><li>[x] </li> | |Add Oral-only Switch to Grid ||[#847](https://github.com/LearningStewards/ML/issues/847#issue-134530630)
<ul><li>[x] </li> | |Change Logic for Blinking "+" Button in VA ||[#839](https://github.com/LearningStewards/ML/issues/839#issue-133689134)
<ul><li>[x] </li> | |Swap the Location of the Word and Hint ||[#838](https://github.com/LearningStewards/ML/issues/838#issue-133610572)
<ul><li>[x] </li> | |Fix Bug Where a List Does Not Get Deleted From the Queue ||[#837](https://github.com/LearningStewards/ML/issues/837#issue-133607527)
<ul><li>[x] </li> | |Fix Bug to Make VA Show All Relevant Pictures ||[#834](https://github.com/LearningStewards/ML/issues/834#issue-133204010)
<ul><li>[x] </li> | |Dynamically Adjust Tables When Starting a Vocabulary Assessment ||[#764](https://github.com/LearningStewards/ML/issues/764#issue-129626019)
<ul><li>[x] </li> | |Restructure modules that will be affected by the addition of the word_info table _(Duplicate of #326)_ ||[#733](https://github.com/LearningStewards/ML/issues/733#issue-128561437)
<ul><li>[x] </li> | |Combine Vocabulary Assessment With Picture Vocabulary Assessment ||[#728](https://github.com/LearningStewards/ML/issues/728#issue-128469164)
<ul><li>[x] </li> | |Investigate inexplicable behavior of the word "tank" in 2-Transportation ||[#512](https://github.com/LearningStewards/ML/issues/512#issue-116951907)
<ul><li>[x] </li> | |VA Queue: Change button legend ||[#421](https://github.com/LearningStewards/ML/issues/421#issue-112120414)
<ul><li>[x] </li> | |Fix bug in VA Queue stop circuit ||[#417](https://github.com/LearningStewards/ML/issues/417#issue-112033955)
<ul><li>[x] </li> | |Fix 404 (Not Found) error reported on the console at assessment/add_grid ||[#393](https://github.com/LearningStewards/ML/issues/393#issue-111174849)
<ul><li>[x] </li> | |Transfer back-end of SB & WS to their own files ||[#363](https://github.com/LearningStewards/ML/issues/363#issue-109827312)
<ul><li>[x] </li> | |Provide input batch update referenced in this issue should be generalized site-wide ||[#340](https://github.com/LearningStewards/ML/issues/340#issue-107662953)
<ul><li>[x] </li> | |In VA of SIWs, present individual words before phrases ||[#321](https://github.com/LearningStewards/ML/issues/321#issue-106697794)
<ul><li>[x] </li> | |SIW row in the VA Grid is not showing ||[#315](https://github.com/LearningStewards/ML/issues/315#issue-106541210)
<ul><li>[x] </li> | |Other students' SIA appear in grid view ||[#293](https://github.com/LearningStewards/ML/issues/293#issue-104647404)
<ul><li>[x] </li> | |Implement #111 Rule C-10, #153 Rule 32 and #155 Rule D-2 ||[#291](https://github.com/LearningStewards/ML/issues/291#issue-104511256)
<ul><li>[x] </li> | |Fix bug on #153 Rule no. 21a and Implement #153 Rule no. 21b ||[#289](https://github.com/LearningStewards/ML/issues/289#issue-104088322)
<ul><li>[x] </li> | |VA shows a different word list ||[#281](https://github.com/LearningStewards/ML/issues/281#issue-103533431)
<ul><li>[x] </li> | |User can access ongoing VA from another organization ||[#276](https://github.com/LearningStewards/ML/issues/276#issue-103353774)
<ul><li>[x] </li> | |Fix bug on archiving word list ||[#268](https://github.com/LearningStewards/ML/issues/268#issue-102078083)
<ul><li>[x] </li> | |Fix bug on VA word display (use the "assessment_font_family" config value) ||[#266](https://github.com/LearningStewards/ML/issues/266#issue-102068404)
<ul><li>[x] </li> | |Add hot keys for VA buttons ||[#254](https://github.com/LearningStewards/ML/issues/254#issue-100558338)
<ul><li>[x] </li> | |Bug with display of students on steward mode ||[#253](https://github.com/LearningStewards/ML/issues/253#issue-100525582)
<ul><li>[x] </li> | |IA - Upgrade "Redo Previous" feature in VA ||[#247](https://github.com/LearningStewards/ML/issues/247#issue-100089384)
<ul><li>[x] </li> | |Add continuous monitoring logic to VA STOP system logic ||[#246](https://github.com/LearningStewards/ML/issues/246#issue-99985616)
<ul><li>[x] </li> | |Strange multi-component bug ||[#240](https://github.com/LearningStewards/ML/issues/240#issue-99398491)
<ul><li>[x] </li> | |Confirm bug in SIW's not being correctly generated in IA > SIA > VA process ||[#232](https://github.com/LearningStewards/ML/issues/232#issue-98052665)
<ul><li>[x] </li> | |Test #111 Rule C-8 (SIA exists as ASW) ||[#231](https://github.com/LearningStewards/ML/issues/231#issue-97877567)
<ul><li>[x] </li> | |Implement #111 SIA Rules A-13, B-8, C-9, C-10 (Handling SIA associated with deleted/archived resources) ||[#222](https://github.com/LearningStewards/ML/issues/222#issue-97472416)
<ul><li>[x] </li> | |Implement #111 Rule C-7 (Editing SIW words) ||[#220](https://github.com/LearningStewards/ML/issues/220#issue-97417010)
<ul><li>[x] </li> | |Implement #111 Rules C-5 and C-6 (Marking O and U words as C words in VA process) ||[#219](https://github.com/LearningStewards/ML/issues/219#issue-97416609)
<ul><li>[x] </li> | |Fix Bug: Assessed SIA words still appearing in a new VA ||[#218](https://github.com/LearningStewards/ML/issues/218#issue-97415752)
<ul><li>[x] </li> | |Implement #153 VA Rules 8-12, 27 (Archiving/Deleting VA Resources) ||[#217](https://github.com/LearningStewards/ML/issues/217#issue-97404935)
<ul><li>[x] </li> | |Fix VA Yes & No Button Android Tablet Display Bug ||[#212](https://github.com/LearningStewards/ML/issues/212#issue-96877558)
<ul><li>[x] </li> | |Estimate time required to rewrite the VA module in AngularJS ||[#194](https://github.com/LearningStewards/ML/issues/194#issue-94206878)
<ul><li>[x] </li> | |Fix Typo in Word List ||[#188](https://github.com/LearningStewards/ML/issues/188#issue-92176977)
<ul><li>[x] </li> | |Audit VA front-end code display methodology and recommend improvements ||[#187](https://github.com/LearningStewards/ML/issues/187#issue-91770901)
<ul><li>[x] </li> | |Fix - Automatic letter count for words uploaded in word lists ||[#176](https://github.com/LearningStewards/ML/issues/176#issue-89776451)
<ul><li>[x] </li> | |Fix - Word List Category Filter Menu on VA index ||[#175](https://github.com/LearningStewards/ML/issues/175#issue-89595806)
<ul><li>[x] </li> | |Fix bug with SIA PoS ||[#172](https://github.com/LearningStewards/ML/issues/172#issue-88896397)
<ul><li>[x] </li> | |Define rules for VA ||[#153](https://github.com/LearningStewards/ML/issues/153#issue-77927700)
<ul><li>[x] </li> | |Horizontal scroll bars on student view of VA ||[#151](https://github.com/LearningStewards/ML/issues/151#issue-76929582)
<ul><li>[x] </li> | |VA: Fix "stopped" indicator on stopped index entries ||[#148](https://github.com/LearningStewards/ML/issues/148#issue-76696199)
<ul><li>[x] </li> | |VA: Fix broken Animated gif button (warning indicator view mode switch) on live ||[#147](https://github.com/LearningStewards/ML/issues/147#issue-76694596)
<ul><li>[x] </li> | |Target word is lost when switching from student to steward view ||[#143](https://github.com/LearningStewards/ML/issues/143#issue-76097337)
<ul><li>[x] </li> | |Create spec for Word List Category based new VAs & Exercises feature (aka "The Grid") ||[#128](https://github.com/LearningStewards/ML/issues/128#issue-75571317)
<ul><li>[x] </li> | |Ability to filter VAs by status ||[#124](https://github.com/LearningStewards/ML/issues/124#issue-75170839)
<ul><li>[x] </li> | |VA "Last Ran" feature ||[#123](https://github.com/LearningStewards/ML/issues/123#issue-75163663)
<ul><li>[x] </li> | |Add intelligent font auto-sizing to the Vocabulary Assessment (VA) module ||[#116](https://github.com/LearningStewards/ML/issues/116#issue-70192520)
<ul><li>[x] </li> | |Make CORE word list editable ||[#112](https://github.com/LearningStewards/ML/issues/112#issue-69304365)
<ul><li>[x] </li> | |Dealing with empty words ||[#106](https://github.com/LearningStewards/ML/issues/106#issue-68947773)
<ul><li>[x] </li> | |Bug with core word lists ||[#95](https://github.com/LearningStewards/ML/issues/95#issue-68061991)
<ul><li>[x] </li> | |Make show_in_va work for multiple choice options ||[#89](https://github.com/LearningStewards/ML/issues/89#issue-67285750)
<ul><li>[x] </li> | |Bug moving IA answers to SIA ||[#77](https://github.com/LearningStewards/ML/issues/77#issue-65641380)
<ul><li>[x] </li> | |Bug showing VA reports ||[#75](https://github.com/LearningStewards/ML/issues/75#issue-65460660)
<ul><li>[x] </li> | |Handling longs words in VA ||[#74](https://github.com/LearningStewards/ML/issues/74#issue-65334140)
<ul><li>[x] </li> | |Bug marking words as core list ||[#73](https://github.com/LearningStewards/ML/issues/73#issue-65331702)
<ul><li>[x] </li> | |Move SIA excluded words to Configuration ||[#72](https://github.com/LearningStewards/ML/issues/72#issue-65329011)
<ul><li>[x] </li> | |Clearing SIA when a IA is deleted/archived ||[#70](https://github.com/LearningStewards/ML/issues/70#issue-65224585)
<ul><li>[x] </li> | |Hide SIA category from category dropdown ||[#67](https://github.com/LearningStewards/ML/issues/67#issue-65054776)
<ul><li>[x] </li> | |Grade-cat display for SIA ||[#66](https://github.com/LearningStewards/ML/issues/66#issue-65019584)
<ul><li>[x] </li> | |Business rules governing how SIA are pushed to VAs ||[#65](https://github.com/LearningStewards/ML/issues/65#issue-65019438)
<ul><li>[x] </li> | |Ability to filter VAs by word list category ||[#64](https://github.com/LearningStewards/ML/issues/64#issue-65018883)
<ul><li>[x] </li> | |Removing VA'd words from SIA ||[#61](https://github.com/LearningStewards/ML/issues/61#issue-64530284)
<ul><li>[x] </li> | |How SIA words are pushed to VA ||[#23](https://github.com/LearningStewards/ML/issues/23#issue-62353460)
<ul><li>[x] </li> | |VA word reappearing even after grayed out button and spinner reset! ||[#17](https://github.com/LearningStewards/ML/issues/17#issue-62224007)
<ul><li>[x] </li> | |Fix time stamp on VA date started fields ||[#16](https://github.com/LearningStewards/ML/issues/16#issue-62223824)
<ul><li>[x] </li> | |Student Interest Answers ||[#13](https://github.com/LearningStewards/ML/issues/13#issue-61982821)
<ul><li>[x] </li> | |Create "failure warning" on VA Student and Steward Diplays ||[#11](https://github.com/LearningStewards/ML/issues/11#issue-61569281)
<ul><li>[x] </li> | |Add "Stopped" to VA attributes (Start, Continue, View) and "Stop" to Stewards View of VA Display ||[#9](https://github.com/LearningStewards/ML/issues/9#issue-61562720)
<br><br>
<br><br>

<a name="F"></a> F. Screenshots |
---- | 
| <a name="F.1"></a> **F.1** 
| 
| <a name="F.2"></a>  **F.2**
| 
| <a name="F.3"></a>  **F.3**
| 
| <a name="F.4"></a>  **F.4**
| 
| <a name="F.5"></a>  **F.5**
| 