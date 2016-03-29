**Scope**<br> <br>
Covers all functions, feature updates and development issues related to Word Scope.
<br> <br> 
**Definition of Terms**<br> <br>
**Word Scope (WS)** - a component of the **"My Magic Ladder"** app which serves as a tool in understanding and testing PCUEs. <br>
**Steward Mode** - a Word Scope feature for Steward use. <br>
**Manual Mode** - a Steward Mode feature designed to manually check proper PCUE style for each letter of a word. <br>
**Letter Mode** - a Steward Mode feature. An alphabetical view of all pcue styles with sample words and pictures. <br>
**Student WS Assignment** - a Word Scope feature for students. <br>
**Student App Assignment** - a Student WS Assignment for a specific student. <br>
**Generic App Assignment** -  a Student WS Assignment for all students. <br>
**Segment** - syllable. <br>
**Assessed Student Words (ASW)** - all assessed words: Core Sight, Sight, Core Oral, Oral, and Unrecognized words.
<br> <br> 
**Purpose** <br> <br>
This app component is designed to test students pronunciation skills using PCUEs. It also serves as a Stewards tool for PCUE review.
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
| | | These are the common functions applicable for both Manual and Student Assignment Modes, which will be discussed in details separately.
| | | 
| | | **The Word Segmentation View** |**E.1**
<ul><li>[x] </li> | |**1**) The Word Segmentation View will be loaded first if the assessed word has more than one (1) segment. Here, segments of the word should be properly identified to move on to the main WS view.
<ul><li>[x] </li> | |**2**) Click the small triangle `▲` button, which is separating each letter of the assessed word, to indicate the proper placement/grouping of each segment. If a segment is erroneously pinpointed, the clicked triangle `▲` button will turn orange and a `Try Again` notification will pop up. For every segment properly identified, a check `√` symbol will be displayed.
| | | 
| | | **The Main Word Scope View**
<ul><li>[x] </li> | | **3**) Once all segments are properly recognized, or, if the word have only one segment, the main WS view will be automatically loaded.
| | | **4**) The assessed word will then be displayed in two (2):
<ul><li>[x] </li> | | the **upper display** - shows the word as a whole, separated by a dash _"-"_ in-between segments, as necessary. Here the current state of the word in WS is shown, meaning, any changes made on each letter in the lower display will be reflected here;|**E.2**
<ul><li>[x] </li> | | and the **lower display** - where each letter is placed in boxes and can only be viewed per segment. Here is where the student can browse and select PCUE styles per letter using the navigation arrow `‹›` provided per box. To view/load the segment desired in the lower display, just click on its related segment in the upper display.|**E.2**
| | |
| | <ul><li>[ ] </li> | **Note:** _Currently, the lower display can only accommodate a maximum of six (6) letters to maintain its display integrity. Segments with more than six (6) letters will still be loaded but it will distort the display and may cover the side buttons._
| | | 
| | | **The Sample Words and Pictures**
<ul><li>[x] </li> | | **5**) For each PCUE style of a letter, when selected, a maximum of four (4) sample words with pictures, if there's any, will be displayed in a row at the top of the WS window. There will be a red arrow `↑` below each sample word pointing to the involved letter. This will serve as a guide for the student in choosing the correct PCUE style by relating its sound to the given examples.|**E.2**
<ul><li>[x] </li> | |For **Student Assignments**, the sample words will be filtered from the concerned student's ASW, thus, there maybe none or lesser than four (4) sample words that will be displayed. When there are more than four (4) sample words available, the first four (4) according to their order of appearance in the ASW list will be displayed. <br> For both **Manual** & **Letter Modes**, the sample words will be filtered from the existing words located in `Settings`-> `Words`.<br> Sample words will be sorted using the simplest/shortest words first with pictures.
| | |
| | | **Letters that Form a Legal Blend/Combine**
<ul><li>[x] </li> | | **6**) The lower display boxes can be dragged to adjacent letters to form a legal Blend/Combine.|**E.2**
<ul><li>[x] </li> | | **7**) The box boundary lines will turn red when dragged to a wrong letter or if it's not at all part of a legal blend/combine. If the letters are legal Blend/Combine, it will now form a single box. An `X` button will replace the navigation arrows `‹›` below the box. The combined letters will be separated back to individual boxes if the `X` button is clicked.
| | | 
| | | **The Test Button**
<ul><li>[x] </li> | | **8**) The `Test` button in the lower right corner of the window, if clicked, will check if the current state of each letter of the assessed word in WS has the correct PCUE style. A `Try Again` notification will pop up when there is/are erroneously PCUED letter/s. The said letter/s, in the upper display, will then turn to orange. If all are correctly PCUED, a check `√` symbol will be displayed and it will automatically move to the next word or to the *“Completed Assessment”* window if the WS assignment is done.|**E.2**
| | | 
| | | **Keyboard `H` Key as a Hint**  
<ul><li>[x] </li> | | **9**) Holding down letter `H` in the keyboard will activate 'Hint' and will show the correctly segmented word in Segmentation view or the correctly PCUED word in main WS view, for as long as the said key is pressed.
| | | 
| | | **The `X` Button**
<ul><li>[x] </li> | | **10**) The `X` button on the lower left corner, when clicked, will close the WS component.|**E.2**
| | |
| | | **B. Steward Mode Specific Functions**  
| | | 
| | | **Manual Mode**  
<ul><li>[x] </li> | | **1**) The Steward Mode is launched from the Steward's menu (`Stewards` -> `Word Scope`).|**E.3**
<ul><li>[x] </li> | | **2**) Initially, the Manual Mode will be loaded. The user can enter the word to be assessed in the text field and then click `Run` to load the Segmentation View or the Main WS View whichever is applicable. Or, instead of manually  entering a word in the text field, a dropdown list for all Word List available is also provided at the right side of the text field. This will run all the words of the selected Word List category. |**E.4**
<ul><li>[x] </li> | | **3**) The user may exclude one or more PCUE styles by using the Exclude filter. |**E.4**
| | | **4**) Please refer to General Functions for other features or uses available for “Manual Mode”.<br>
| | |
| | | **Letter Mode**  
<ul><li>[x] </li> | | **5**) Letter Mode can be accessed by clicking the `A` Letter Mode button located at the upper left corner of the Manual Mode window.| **E.5**
<ul><li>[x] </li> | | **6**) Selecting a letter, from the Alphabet at the bottom of the window, will load the available pcue styles in two (2).| **E.5**
<ul><li>[x] </li> | | the **upper display** - shows all the available pcue styles of the selected letter grouped in three, separated by a dash "-", as applicable. <br> _At the left side are:_ (1) Bold/Alpha, (2) Black/Common (3) Gray/Silent and (4)SCHWA/Smaller. <br> _At the middle are:_ (1) Similar/Stretched-Scrunched-Rotated and (2) Dissimilar/Elevated-Lowered. <br> _At the right side are:_ (1) Combinations and (2) Blends
<ul><li>[x] </li> | | and the **lower display** - displays the PCUE styles of the selected group in the upper display. Each PCUE style is placed in a box.
| | |
<ul><li>[x] </li> | | **7**) Selecting a PCUE style in the lower display will load a maximum of four (4) sample words and pictures, if there are available, from the existing words in `Settings` -> `Words` Menu. | **E.5**
| | |
| | | **C. Student Assignment Mode Specific Functions** 
<ul><li>[x] </li> | | **1**) The WS Student Assignment is launched in the Students Menu (`Students` -> `Student App`).| **E.6**, | **E.12**
| | | A Generic WS Assignment should be tagged to a student every time it is used. That student's ASW will be used for the WS sample words. A dropdown list of students will be provided right after starting the assignment.| **E.11**
<ul><li>[x] </li> | | **2**) WS assignment could be generated in two ways.
| | | 
| | | **2.1) First**, through the Content menu (`Content` → `Exercises` → `Word Scope`).| **E.7**
| | | The following field or options should be filled out to filter the words in the assignment:
| | | **(a) Student** - choose from a drop-down list provided| **E.8**
| | | **(b) Grade** - currently disabled| **E.8**
| | | **(c) From Generic Word Lists** - ticking the box will hide all the available options under _(d) "Student Words"_ including the _"Include Student's Survey Words"_ option. Only one Generic Word List category can be chosen from the list loaded in the "Options" box. <br> From here, if the "From Generic Word Lists" box is ticked, proceed directly to **(e) Focus**.| **E.8**, **E.13**
| | | **(d) Student Words** - the students ASW will be used here, filtered by the options selected below. <br>  <br> _(d-1)__1st row options_ <br> you may choose one (1) or all of the following: `Core Sight` - `Sight` - `Core Oral` - `Oral`<br>  <br> _(d-2)__2nd row options_ <br> choose only one (1) of the following: `Aggregate` - `Grade` - `Category` <br>  <br> After selecting a button, filtered options will be loaded in the `Options` box located below _(d-2)_ as foloows: <br> For `Aggregate` - student's completed Vocabulary Assessments per grade and category <br>  For `Grade` - student's completed Vocabulary Assessments per grade <br> For `Category` - student's completed Vocabulary Assessments per category <br>  <br> You may choose one (1), several or all of the loaded options in the box <br> You may also opt to include student's survey words by clicking the provided checkbox.| **E.8**
| | | **(e) Focus** - choose only one (1) among provided options. The assignment will only include words that has the chosen pcue style.| **E.8**
| | | **(f) Manual Override** - to filter pcue manually: <br> Click appropriate checkbox to customize filtering of pcue styles among the following: <br> _(f-1) Filter by Pcue: Include_ (select all that apply) <br> _(f-2) Print Pcue Examples_ <br> _(f-3) Filter by Pcue: Exclude_ (select all that apply) <br> _(f-4)Output Pcues_ (select all that apply)| **E.8**, **E.14**
| | | **(g) Output Format** - select among the following: <br> "Student App Assignment" a tailored assignment intended for a specific student initially selected in **(a) Student** field; <br> "Generic App Assignment" available only when **(c) From Generic Word Lists** box is selected, this will create an assignment that can be used for any student; <br> "text list" will generate a text file of all word that will be included in the assignment based on the options selected.| **E.8**
| | | **(h) `Create` Button** - click when done. | **E.8**
| | | 
| | | **2.2) Second**, through the Students Dashboard (`Students` → `Dashboard` → within the following column: `SWS` - `SWME` - `Reading` - `Generic` -&- `Snaps-Density`). All misread words of a selected completed Reading Assessment under each column, if there's any, will form a WS assignment after clicking the `Create WS Assignment` button. <br>| **E.9**, **E.10**
| | | 
<ul><li>[x] </li> | | **3**) The `Skip`/`Previous` buttons are used to navigate through the loaded word list.|**E.2**
<ul><li>[x] </li> | | **4**) On going WS assignment can be postponed and relaunched. Only remaining unassessed or skipped words will be loaded on the succeeding assessments.
| | |
<ul><li>[ ] </li> |<ul><li>[ ] </li>  | **Generated Assignment Naming Convention**
| | | Refer to **"C. Student Assignment Mode Specific Functions #2"**
| | | **5)** Document name prefix:
| | |**(a)** If there is only one selected list - `Category`, `Grade` or Word List for `Aggregate`, it should be the starting name of the assignment (e.g. _K - Basics_)
| | |**(b)** If all the lists are selected, it should start with **"AGG - ALL"**
| | |**(c)** If there is more than one list selected but not all, it should start with **"AGG - PART"**
| | |**6)** Document name suffix:_
| | |**(a)** If _"Include Student Survey Words"_ is selected, then we add a suffix **"SSW"**
| | |**(b)** If focus is selected without manual override, add the focus pcue abbreviation (e.g. _LN_)
| | |**(c)** If manual override is on, add suffixes separated by dash for all options selected under _"Filter by PCUE: Include"_ options (e.g. _LN-SL-SEG_)
| | |
| | | **7**) Please refer to General Functions for other features or uses available for _“Student Assignment Mode”_.
| | |
| | |**D. Outstanding Updates/Errors/bugs**
<ul><li>[ ] </li> | |Fix Disabled Grade Field in Word Scope Assignment ||#1000
<ul><li>[ ] </li> | |Fix Bug With Generic Word Scope Assignments ||#993
<ul><li>[ ] </li> | |Exclude Survey Answers With an Invalid POS and Have No Picture as Word Scope Sample ||#992
<ul><li>[ ] </li> | |Apply Layout Changes to Steward Word Scope ||#982
<ul><li>[ ] </li> | |Add Letter Mode to Steward Word Scope ||#957
<ul><li>[ ] </li> | |Allow Support for Hyphens in Word Scope ||#920 (backlog)
<ul><li>[ ] </li> | |Fix Bug on Word Scope Display with Multi Word Sample ||#919 (backlog)
<ul><li>[ ] </li> | |Create Word Scope for Classroom ||#916
<br><br>
<br><br>

E. Picture Diagram |
---- | 
| **E.1**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14105657/93603600-f5df-11e5-8fa5-350ab532900c.png)
| **E.2**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14106102/c3ceae14-f5e1-11e5-9871-0f11a7e00826.png)
| **E.3**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14106310/de324134-f5e2-11e5-9716-77da1e84d8f2.png)
| **E.4**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14106821/697881ba-f5e6-11e5-85da-2b576b320ece.png)
| **E.5**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14106925/347e9386-f5e7-11e5-867e-5861215d0d7d.png)
| **E.6**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14107096/69f3bf86-f5e8-11e5-8c1b-8aaf5d79eabb.png)
| **E.7**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14107167/0d5e6a86-f5e9-11e5-9760-ab9adfbd1462.png)
| **E.8**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14107595/c4df7ce8-f5eb-11e5-952f-321b30d8c8c6.png)
| **E.9**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14107871/f5b6f656-f5ec-11e5-8cf9-04c3409e5f9c.png)
| **E.10**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14107775/9a8d761a-f5ec-11e5-975d-634534877169.png)
| **E.11**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14108357/a15beeec-f5ef-11e5-844b-04cf2b099f55.png)
| **E.12**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14108438/fcf080e2-f5ef-11e5-86ef-4ff98cdd37a2.png)
| **E.13**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14108524/6ad02950-f5f0-11e5-9098-fc7d407f90e1.png)
| **E.14**
| ![image](https://cloud.githubusercontent.com/assets/17246900/14108636/e3b5082c-f5f0-11e5-9413-4d10d930ef5b.png)