**Scope**<br> <br>
Covers all functions, feature updates and development issues related to Word Scope.
<br> <br> 
**Definition of Terms**<br> <br>
**Word Scope (WS)** - a component of the **"My Magic Ladder"** app which serves as a tool in understanding and testing PCUEs. <br>
**Steward Mode** - a Word Scope feature for Steward use. <br>
**Manual Mode** - a Steward Mode feature designed to manually check proper PCUE style for each letter of a word. <br>
**Letter Mode** - a Steward Mode feature. An alphabetical view of all pcue style with sample words and pictures. <br>
**Student WS Assignment** - a Word Scope feature for students. <br>
**Student App Assignment** - a Student WS Assignment for a specific student. <br>
**Generic App Assignment** -  a Student WS Assignment for all students. <br>
**Segment** - syllable. <br>
**Assessed Student Words (ASW)** - aLL assessed words: Core Sight, Sight, Core Oral, Oral, and Unrecognized.
<br> <br> 
**Purpose** <br> <br>
This app component is designed to test students pronunciation skills using PCUEs. Its also a Stewards tool for PCUE review.
<br> <br> 
**Users**<br> <br>
**Admin** can create WS assignment for students but only for those that are under the logged in organization. <br>
**Steward** can create WS assignment for students but only for those that are assigned to him/her and are under the logged in organization. <br>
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
<ul><li>[x] </li> | |**1**) The Word Segmentation View will be loaded first if the assessed word has more than one (1) segment. Here, segments of the word should be properly identified to move on to the main WS view. <br> |E-5, E-2
<ul><li>[x] </li> | |**2**) Click a small triangle `▲` button, which is separating each letter of the assessed word, to indicate the proper placement/grouping of each segment. If a segment is erroneously pinpointed, the clicked triangle `▲` button will turn orange and a `Try Again` notification will pop up. For every segment properly identified, a check `√` symbol will be displayed. |E-5, E-2
| | | 
| | | **The Main Word Scope View**
<ul><li>[x] </li> | | **3**) Once all segments are properly recognized, or, if the word have only one segment, the main WS view will be automatically loaded.<br> |E-3, E-6
| | | **4**) The assessed word will then be displayed in two (2):
<ul><li>[x] </li> | | the **upper display** - shows the word as a whole, separated by a dash in-between segments, as necessary. Here the current state of the word in WS is shown, meaning, any changes made on each letter in the lower display will be reflected here; |E-3, E-6
<ul><li>[x] </li> | | and the **lower display** - where each letter is placed in boxes and can only be viewed per segment. Here is where the student can browse and select PCUE styles per letter using the navigation arrow `‹›` provided per box. To view/load the segment desired in the lower display, just click on its related segment in the upper display. |E-3, E-6
| | |
| | <ul><li>[ ] </li> | **Note:** _Currently, the lower display can only accommodate a maximum of six (6) letters to maintain its display integrity. Segments with more than six (6) letters will still be loaded but it will distort the display and may cover the side buttons._
| | | 
| | | **The Sample Words and Pictures**
<ul><li>[x] </li> | | **5**) For each PCUE style of a letter, when selected, a maximum of four (4) sample words with pictures, if there's any, will be displayed in a row at the top of the WS window. There will be a red arrow `↑` below each word pointing to the involved letter. This will serve as a guide for the student in choosing the correct PCUE style by relating its sound to the given examples. |E-7
<ul><li>[x] </li> | |For **Student Assignments**, the sample words will be filtered from the concerned student's ASW, thus, there maybe none or lesser than four (4) sample words that will be displayed. When there are more than four (4) sample words available, the first four (4) according to their order of appearance in the ASW list will be displayed. <br> For both **Manual** & **Letter Modes**, the sample words will be filtered from the existing words located in `Settings`-> `Words`.<br> Sample words will be sorted using the simplest/shortest words first with pictures.|E-7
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
| | | **The `X` Button**
<ul><li>[x] </li> | | **10**) The `X` button on the lower left corner, when clicked, will exits the WS component. |E-3, E-6
| | |
| | | **B. Steward Mode Specific Functions**  
| | | 
| | | **Manual Mode**  
<ul><li>[x] </li> | | **1**) The Steward Mode is launched from the Steward's menu (`Stewards` -> `Word Scope`). |E-1
<ul><li>[x] </li> | | **2**) Initially, the Manual Mode will be loaded. The user can enter any word in the text field and then click `Run` to load the Segmentation View or the Main WS View whichever is applicable. Or, instead of manually  entering a word in the text field, a dropdown list for all Word List available is also provided at the right side of the text field. This will run all the words of the selected Word List category.|E-3
<ul><li>[x] </li> | | **3**) The user may exclude use of one or more PCUE styles by using the Exclude filter. |E-3
| | | **4**) Please refer to General Functions for other features or uses available in “Manual Mode”.<br>
| | |
| | | **Letter Mode**  
<ul><li>[x] </li> | | **5**) Letter Mode can be accessed by clicking the `A` Letter Mode button located at the upper left corner of the Manual Mode window. |E-1
<ul><li>[x] </li> | | **6**) Selecting a letter, from Alphabet at the bottom of the window, will load the available pcue styles in two (2).
<ul><li>[x] </li> | | the **upper display** - shows all the available pcue styles of the selected letter grouped in three, separated by a dash "-", as applicable. <br> _At the left side are:_ (1) Bold/Alpha, (2) Black/Common (3) Gray/Silent and (4)SCHWA/Smaller. <br> _At the middle are:_ (1) Similar/Stretched-Scrunched-Rotated and (2) Dissimilar/Elevated-Lowered. <br> _At the right side are:_ (1) Combinations and (2) Blends|E-3|E-3, E-6
<ul><li>[x] </li> | | and the **lower display** - displays the PCUE styles of the selected group in the upper display. Each PCUE style is placed in boxes.
| | |
<ul><li>[x] </li> | | **7**) Selecting a PCUE style in the lower display will load a maximum of four (4) sample words and pictures if there's available from the existing words in the `Settings` -> `Words` Menu. |E-3
| | |
| | | **C. Student Assignment Mode Specific Functions** 
<ul><li>[x] </li> | | **1**) The WS Student Assignment is launched in the Students Menu (`Students` -> `Student App`). |E-4
<ul><li>[x] </li> | | **2**) WS assignment could be generated in two ways.
| | | **First**, through the Content menu (`Content` → `Exercises` → `Word Scope`).|E-8
| | | The following field or options should be filled out to filter the words in the assignment:
| | | **(a) Student** - choose from a drop-down list provided
| | | **(b) Grade** - currently disabled
| | | **(c) From Generic Word Lists** - ticking the box will hide all the available options under "Student Words" including the "Include Student's Survey Words" option. Only one Generic Word List category can be chosen from the list loaded in the "Options" box. <br> Proceed to **(e) Focus**.
| | | **(d) Student Words** The students ASW will be used here filtered by the options selected below. <br> _(d-1)__1st row options_ <br> you may choose one (1) or all of the following: `Core Sight`  `Sight`  `Core Oral`  `Oral`<br> _(d-2)__2nd row options_ <br> choose only one (1) of the following: `Aggregate` `Grade` `Category` <br> After selecting a button in _(d-2)_, filtered options will be loaded in the `Option` box below _(d-2)_ <br> For `Aggregate` - student's completed Vocabulary Assessments per grade and category <br>  For `Grade` - student's completed Vocabulary Assessments per grade <br> For `Category` - student's completed Vocabulary Assessments per category <br> You may choose one (1), several or all of the loaded options in the box <br> You may also opt to include student's survey words by clicking the provided checkbox.
| | | **(e) Focus** - choose only one (1) among pcue style checkbox to filter WS output by pcue style
| | | **(f) Manual Override** - to filter pcue manually <br> Click appropriate checkbox to customize filtering of pcue styles among the following: <br> _(f-1) Filter by Pcue: Include_ (select all that apply) <br> _(f-2) Print Pcue Examples_ <br> _(f-3) Filter by Pcue: Exclude_ (select all that apply) <br> _(f-4)Output Pcues_ (select all that apply)
| | | **(g) Output Format** choose one (1) of the following: <br> `Student App Assignment` `Text List`
| | | **(h) Output Format** - select among the following: <br> "Student App Assignment" a Tailored assignment intended for a specific student initially selected in **(a) Student** field; <br> "Generic App Assignment" available only when **(c) From Generic Word Lists** box is selected, this will create an assignment that can be used to any student; <br> "text list" will generate a text file of all word included in the assignment based on the options selected.
| | | **(i) `Create` Button** - click when done. 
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