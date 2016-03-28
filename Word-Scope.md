**Scope**<br> <br>
Covers all functions, feature updates and development issues related to Word Scope.
<br> <br> 
**Definition of Terms**<br> <br>
**Word Scope (WS)** - a component of the **"My Magic Ladder"** app which tests the students pronunciation skills using pcues. <br>
**Manual WS** - a Word Scope feature for Steward use. <br>
**Student WS Assignment** - a Word Scope feature for students. <br>
**Tailored WS Assignment** - a WS Student Assignment created specifically for a single student. <br>
**Generic WS Assignment** -  a WS Student Assignment that could be used by all students. <br>
**Segment** - syllable. <br>
**Assessed Student Words (ASW)** - ALL assessed words: Core Sight, Sight, Core Oral, Oral, and Unrecognized.
<br> <br> 
**Purpose** <br> <br>
This app component is designed to test students pronunciation skills. The student will be required to provide the correct PCUE of each letter of the word being assessed.
<br> <br> 
**Users**<br> <br>
**Admin** can only create WS assignment for students that are under the logged in organization. <br>
**Steward** can only create WS assignment for students that are assigned to him/her and are under the logged in organization. <br>
**Student** the examinee or the intended recipient of the generated WS assignment.
<br> <br>

** Implemented Feature (IF) - check designates rule is confirmed or implemented.* <br>
** Future Feature (FF) - check designates rule is part of a non-implemented possible future feature.* <br>


IF | FF | Functions/Uses | Picture Ref. | Related Issue #
---- | ------------ | ------------- | ----- |  -------------
| | | **A. General Functions**
| | | These are the common functions applicable to both Manual and Student Assignment Modes, which will be discussed in details separately.
| | | 
| | | **The Word Segmentation View**
<ul><li>[x] </li> | |**1**) If the assessed word has more than one (1) segment, the Word Segmentation View will be loaded first. Here, segments of the word should be properly identified to move on to the main WS view. <br> |E-5, E-2
<ul><li>[x] </li> | |**2**) Indicate the proper placement/grouping of each segment by clicking a small triangle `▲` button which is separating each letter of the assessed word. If a segment is erroneously pinpointed, the clicked triangle `▲` button will turn orange and a `Try Again` notification will pop up. For every segment properly identified, a check `√` symbol will be displayed. |E-5, E-2
| | | 
| | | **The Main Word Scope View**
<ul><li>[x] </li> | | **3**) Once all segments are properly recognized, or, if the word have only one segment, the main WS view will be automatically loaded.<br> |E-3, E-6
| | | **4**) The assessed word will then be displayed in two:
<ul><li>[x] </li> | | the **upper display** - which shows the word as a whole, separated by a dash in-between segments, as necessary. Here the current state of the word in WS is shown, meaning, any changes made on each letter in the lower display will be reflected here; |E-3, E-6
<ul><li>[x] </li> | | and the **lower display** - where each letter is placed in boxes and can only be viewed per segment. Here is where the student can browse and select PCUE styles per letter using the navigation arrow `‹›` provided per box. To view/load the segment desired in the lower display, just click on its related segment in the upper display. |E-3, E-6
| | |
| | <ul><li>[ ] </li> | **Note:** _Currently, the lower display can only accommodate a maximum of six (6) letters to maintain its display integrity. Segments with more than six (6) letters will still be loaded but it will distort the display and may cover the side buttons._
| | | 
| | | **The Sample Words and Pictures**
<ul><li>[x] </li> | | **5**) Each lower part boxes has navigation arrows `‹›` to browse through different PCUE styles of each letter.<br> |E-3, E-6
<ul><li>[x] </li> | |For each PCUE style of a letter, when selected, a maximum of four (4) sample words with pictures, if there's any, will be displayed in a row at the top of the WS window. There will be a red arrow `↑` below each word pointing to the involved letter. This will serve as a guide for the student in producing the correct sound by relating it to the given examples. |E-7
<ul><li>[x] </li> | |The sample words will be filtered from the concerned student's ASW, thus, there maybe none or lesser than four (4) sample words that will be displayed. When there are more than four (4) sample words available, the first four (4) according to their order of appearance in the ASW list will be displayed. |E-7
| | |
| | <ul><li>[x] </li> | **Note:** _“Sample words and pictures” feature is currently in “Student Assignment Mode” only. Future plans of incorporating this to “Manual Mode” is underway._ ||#931
| | |
| | | **Letters that Form a Legal Blend/Combine**
<ul><li>[x] </li> | | **6**) The lower display boxes can be dragged to adjacent letters to form a legal Blend/Combine. |E-7
<ul><li>[x] </li> | | **7**) The box boundary lines will turn red when dragged to a wrong letter or if it's not at all part of a legal blend/combine. If the letters are legal Blend/Combine, it will now form a single box. An `X` button will replace the navigation arrows `‹›` below the box. The combined letters will be separated back to individual boxes if the `X` button is clicked. |E-7
| | | 
| | | **The Test Button**
<ul><li>[x] </li> | | **8**) The `Test` button in the lower right corner of the window, if clicked, will check if the current state of each letter of the assessed word in WS has the correct PCUE style. A `Try Again` notification will pop up when there is/are erroneously PCUED letter/s. The said letter/s, in the upper display, will then turn to orange. If all are correctly PCUED, a `√` symbol will be displayed and it will automatically move to the next word or to the *“Completed Assessment”* window if the WS assessment is done.<br> |E-7
| | | 
| | | **Keyboard `H` Key as a Hint**  
<ul><li>[x] </li> | | **9**) Holding down `H` in the keyboard will activate 'Hint' and will show the correctly segmented word in Segmentation view or the correctly PCUED word in main WS view. <br>
| | | 
| | | **Other General Functions**
<ul><li>[x] </li> | | **10**) WS only allows words with segments lesser than 7 letters.
<ul><li>[x] </li> | | **11**) There are two modes in WS, the Manual mode and the Student Assignment mode. |E-3, E-6
<ul><li>[x] </li> | | **12**) The `X` button on the lower left corner, when clicked, will exits the WS component. |E-3, E-6
| | |
| | | **B. Manual Mode Specific Functions**  
<ul><li>[x] </li> | | **1**) The WS Manual Mode is launched from the Steward's menu. |E-1
<ul><li>[x] </li> | | **2**) The user can enter any word in the text field and run it in the WS component. |E-3
<ul><li>[x] </li> | | **3**) The user can exclude PCUE style from appearing in the WS component using the Exclude filter. |E-3
| | | **4**) Please refer to General Functions for other features or uses available in “Manual Mode”.<br>
| | |
| | | **C. Student Assignment Mode Specific Functions** 
<ul><li>[x] </li> | | **1**) The WS Student Assignment is launched in the Student App. |E-4
<ul><li>[x] </li> | | **2**) The words run in WS are from the student's WS saved assignment in the database. This assignment could be formed or generated in two ways.
| | | **First**, through the Content menu (`Content` → `Exercises` → `Word Scope`), words from the students ASW will be used.|E-8
| | | The following field or options should be filled out to filter the words in the assignment:
| | | **(a) Student** - choose from a drop-down list provided
| | | **(b) Grade** - currently disabled
| | | **(c) Student Words** <br> _(c-1)__1st row options_ <br> you may choose one (1) or all of the following: `Core Sight`  `Sight`  `Core Oral`  `Oral`<br> _(c-2)__2nd row options_ <br> choose only one (1) of the following: `Aggregate` `Grade` `Category` <br> After selecting a button in _(C-2)_, filtered options will be loaded in the `Option` box below _(C-2)_ <br> For `Aggregate` - student's completed Vocabulary Assessments per grade and category <br>  For `Grade` - student's completed Vocabulary Assessments per grade <br> For `Category` - student's completed Vocabulary Assessments per category <br> You may choose one (1), several or all of the loaded options in the box <br> You may also opt to include student's survey words by clicking the provided checkbox.
| | | **(d) Focus** - choose only one (1) among pcue style checkbox to filter WS output by pcue style
| | | **(e) Manual Override** - to filter pcue manually <br> Click appropriate checkbox to customize filtering of pcue styles among the following: <br> _(e-1) Filter by Pcue: Include_ (select all that apply) <br> _(e-2) Print Pcue Examples_ <br> _(e-3) Filter by Pcue: Exclude_ (select all that apply) <br> _(e-3)Output Pcues_ (select all that apply)
| | | **(f) Output Format** choose one (1) of the following: <br> `Student App Assignment` `Text List`
| | | **(g) `Create` Button** - click when done. 
| | | **Second**, through the Students Dashboard (`Students` → `Dashboard` → within the following column: `SWS` `SWME` `Reading` `Generic` & `Snaps-Density`). All misread words under each column, if there's any, will form a WS assignment after clicking the `Create WS Assignment` button. <br> |E-9
<ul><li>[x] </li> | | **3**) The `Skip`/`Previous` buttons are used to navigate through the loaded word list. |E-6
<ul><li>[x] </li> | | **4**) On going WS assignment can be postponed and relaunched. Only remaining unassessed or skipped words will be loaded on the succeeding assessments.
| | |
<ul><li>[ ] </li> | | **Generated Assignment Naming Convention**
| | | **5)** Document name prefix:
| | |**(a)** If there is only one selected list (Category, Grade or Word List for Aggregate), it should be the starting name of the assignment (e.g. K - Basics)
| | |**(b)** If all the lists are selected, it should start with "AGG - ALL"
| | |**(c)** If there is more than one list selected but not all, it should start with "AGG - PART"
| | |**6)** Document name suffix:_
| | |**(a)** If "Include Student Survey Words" is selected, then we add a suffix "SSW"
| | |**(b)** If focus is selected without manual override, add the focus pcue abbreviation (e.g. LN)
| | |**(c)** If manual override is on, add suffixes separated by dash for all options selected under "Filter by PCUE: Include" options (e.g. LN-SL-SEG)
| | |
| | | **7**) Please refer to General Functions for other features or uses available in “Manual Mode”.
| | |
| | |**D. Outstanding Updates/Errors/bugs**
<ul><li>[ ] </li> | |Create Temp WS Assignment Creator From Generic List ||#974
<ul><li>[ ] </li> | |Create an Alphabet for Word Scope ||#958
<ul><li>[ ] </li> | |Add Letter Mode to Steward Word Scope ||#957
<ul><li>[ ] </li> | |Create Generic Word Scope Assignment Creator ||#934
<ul><li>[ ] </li> | |Allow Manual Word Scope to Display Sample Words ||#931
<ul><li>[ ] </li> | |Allow Word Scope Assignment Creator to Accept a Word List ||#929
<ul><li>[ ] </li> | |Allow Support for Hyphens in Word Scope ||#920 (backlog)
<ul><li>[ ] </li> | |Fix Bug on Word Scope Display with Multi Word Sample ||#919 (backlog)
<ul><li>[ ] </li> | |Create Word Scope for Classroom ||#916
<br><br>
<br><br>

E. Picture Diagram |
---- | 
| **E.1**
| ![screenshot 11](https://cloud.githubusercontent.com/assets/5130691/12395902/48b33a3a-be3f-11e5-929e-4117c41a50e3.png)
| 
| **E.2**
| ![screenshot 12](https://cloud.githubusercontent.com/assets/5130691/12395913/54014288-be3f-11e5-9a52-349a6379134f.png)
| 
| **E.3**
| ![screenshot 14](https://cloud.githubusercontent.com/assets/5130691/12395917/5cd7391c-be3f-11e5-9dd7-404a60df1f69.png)
| 
| **E.4**
| ![screenshot 16](https://cloud.githubusercontent.com/assets/5130691/12424717/4f00d0a0-bf0c-11e5-9eb4-b969a35d5998.png)
| 
| **E.5**
| ![screenshot 17](https://cloud.githubusercontent.com/assets/5130691/12424734/6170332a-bf0c-11e5-96df-2287961bc495.png)
| 
| **E.6**
| ![screenshot 19](https://cloud.githubusercontent.com/assets/5130691/12424759/770f5468-bf0c-11e5-824b-bab1675457a5.png)
| 
| **E.7**
| ![image](https://cloud.githubusercontent.com/assets/3500965/13222647/e110249e-d94e-11e5-947b-78583882ceae.png)
| 
| **E.8**
| ![image](https://cloud.githubusercontent.com/assets/17246900/13815403/58eb04e2-ebc5-11e5-9a7a-bcab9662e284.png)
| 
| **E.9**
| ![image](https://cloud.githubusercontent.com/assets/17246900/13815620/44faa888-ebc6-11e5-8662-e87235a9e317.png)