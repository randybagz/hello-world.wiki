[Home](Home)

## Table of Contents:

<a href="#A">**General Functions**</a> <br>
&nbsp;&nbsp; <a href="#Load"> **Loading a Word**</a> <br>
&nbsp;&nbsp; <a href="#Segment"> **Word Segmentation**</a> <br>
&nbsp;&nbsp; <a href="#Main"> **Main Word Scope**</a> <br>
&nbsp;&nbsp; <a href="#cycle"> **Focus and Pcue Cycle**</a> <br>
&nbsp;&nbsp; <a href="#Sample"> **Sample Words and Pictures**</a> <br>
&nbsp;&nbsp; <a href="#cache"> **Letter Scope Sample Words Cache**</a> <br>
&nbsp;&nbsp; <a href="#Blend"> **Legal Blend/Combine/Specially Grouped**</a> <br>
&nbsp;&nbsp; <a href="#H"> **Keyboard `H` Key as a Hint**</a> <br>
&nbsp;&nbsp; <a href="#stat"> **Statistics**</a> <br>
&nbsp;&nbsp; <a href="#Test"> **The Test Button**</a> <br>
&nbsp;&nbsp; <a href="#X"> **The `X` Button**</a> <br>
&nbsp;&nbsp; <a href="#Skip"> **The `Skip`/`Previous` Buttons**</a> <br>
&nbsp;&nbsp; <a href="#EPF"> **Exclude Pcue Filters**</a> <br>
&nbsp;&nbsp; <a href="#TCA"> **The Chevron Arrows**</a> <br> 
&nbsp;&nbsp; <a href="#TAB"> **The Audio Buttons**</a><br><br>

<a href="#B">**Steward Word Scope Specific Functions**</a> <br> 
&nbsp;&nbsp; <a href="#Manual"> **Regular WS**</a> <br>
&nbsp;&nbsp; <a href="#WL"> **Word List Mode**</a> <br>
&nbsp;&nbsp; <a href="#AM"> **Assignment Mode**</a> <br>
&nbsp;&nbsp; <a href="#Letter"> **Letter Scope**</a> <br>
&nbsp;&nbsp; <a href="#SWC"> **Sample Words Sources**</a> <br> <br>

<a href="#C">**WS Assignments in Student/Classroom App**</a> <br> 
&nbsp;&nbsp; <a href="#SCAP"> **Student/Class App Page**</a> <br> 
&nbsp;&nbsp; <a href="#TWSA"> **Types of WS Assignment**</a> <br> 
&nbsp;&nbsp; <a href="#SamWS"> **Sample Word Source**</a> <br> 
&nbsp;&nbsp; <a href="#WSAC"> **WS Assignment Creator**</a> <br> 
&nbsp;&nbsp; <a href="#Conven"> **WS Assignment Naming Convention**</a> <br> <br>

<a href="#D">**ML Lite**</a> <br>
&nbsp;&nbsp; <a href="#access"> **ML Lite Access**</a> <br>
&nbsp;&nbsp; <a href="#users"> **Lite Users**</a> <br> 
&nbsp;&nbsp; <a href="#pref"> **Preferences**</a> <br> 


<br> <br>
## Functions and Features
- [x] **Implemented Feature** (_**IF**_) - check designates rule is confirmed or implemented. <br>
- [ ] **Future Feature** (_**FF**_) - designates rule is part of a non-implemented possible future feature. <br>


IF/FF | <a name="A">  A. WS General Functions | Picture Ref. | Related Issue #
------------ | ------------- | ----- |  -------------
| |
| | These are the common functions applicable for all **WS** exercises. Features & functions specific for **WS** in <a href="#B">**Stewards**</a>, <a href="#C">**Student Assignments**</a> and <a href="#D">**ML Lite**</a> will be addressed in details separately.| | [#164](https://github.com/LearningStewards/ML/issues/164#issue-87022766), [#638](https://github.com/LearningStewards/ML/issues/638), [#385](https://github.com/LearningStewards/ML/issues/385)
| |
| | <a name="Load"></a> **Loading the Target Word in WS** |
<ul><li>[x] </li> |**A-1**)<br> To start **WS**, key in the target word in the text box provided in the **WS** landing page then click the `Run` button or press the keyboards `Enter` key to start a **Regular WS**. <br><br> In **ML Lite**, the target word can be keyed in directly in the URL: https://mymagicladder.org/ml/pws/{provide_the_target_word_here}. This will be discussed further <a href="#D">**here**</a>. <br><br> Other ways of accessing the **WS** landing page will be discussed also separately on each available **WS** exercise.
| |
| | <a name="Segment"></a> **Word Segmentation** | <a href="#F.1">**F.1**</a> |[#439](https://github.com/LearningStewards/ML/issues/439)
<ul><li>[x] </li> |**A-2**)<br> If the target word has more than one (**1**) syllable, the **Word Segmentation** view will be loaded first. <br><br> To indicate the proper placement of each segment break, just choose and click one of the small triangle **`▲`** buttons which is separating each letter of the target word. You can also use the left or right arrow (**`←` `→`**) key in the keyboard to move through the triangle **`▲`** buttons. Selected triangle **`▲`** button will be highlighted by changing its color from black to orange. Once the choice is made and selected, just press the **`Enter`** key. If a segment is erroneously pinpointed, a **`Try Again`** notification will pop up and the selected triangle **`▲`** button color will stays orange. For every segment break properly identified, a check **`√`** symbol will be displayed.||[#551](https://github.com/LearningStewards/ML/issues/551) [#1116](https://github.com/LearningStewards/ML/issues/1116)
<ul><li>[x] </li> |**A-3**)<br> Segmentation may also be skipped intentionally. <br><br>In **Stewards** and **ML Lite** **WS** landing pages, simply select **SEG** in the **Exclude Pcue** filters located at the bottom of the page before running a word. This filter will only be visible if the cursor is already placed in the text box. Refer here for other info on <a href="#EPF">**Exclude Pcue filter**</a>.<br><br> For **Student Assignments**, it can be specified by deselecting **SEG** in the **Manual Override** >> **Filter by Pcue:Include** when creating the assignment from _**WS Assignment Creator**_ or **WSAC** in **Content Menu**. More on <a href="#WSAC">**WSAC**</a> here.
| |
| | <a name="Main"></a> **Main Word Scope page**
<ul><li>[x] </li> | **A-4**)<br> Once all segments are properly identified, or, if segmentation is not required, **Word Scope (WS)** will be automatically loaded.| <a href="#F.2">**F.2**</a> 
| | **4**) The target word will then be displayed in two (**2**):
<ul><li>[x] </li> | The **upper display** - shows the word as a whole, separated by a dot **"•"** in-between segments, as necessary. Changes made on each letter in the lower display will also be reflected here;| <a href="#F.2">**F.2**</a>
<ul><li>[x] </li> | The **lower display** - is where the user can cycle through and select a <a href="#PCUE">**pcue**</a> per letter. Here the target word can only be viewed per segment and each letter is placed in boxes.
| |
| | <a name="cycle"></a> **Focus and Pcue Cycle**
<ul><li>[x] </li> | **A-5**)<br> To cycle through available pcues, focus must be transferred first to the desired letter box. Initial left click of the mouse or tap on a letter box (_for touchscreen devices_) will trigger it to blink together with its related letter/pcue in the upper display and in the sample words. Blinking rate and duration can be adjusted, please see **WS Settings**, applicable only for **Students** & **Stewards WS**, and the `Preferences` menu for **ML Lite**. <br><br> Succeeding click/tap on a letter box will load the next pcue available. Pressing the navigation arrows **`‹›`** provided per box or the keyboard's letter **`P`** (_only when a letter box is already on focus_) can also be used to cycle through letter's pcue. Pressing the left or right arrow (**`←` `→`**) key in the keyboard will move the focus from each boxes to the right or left as well. <br><br> To view/load the desired segment in the lower display, the user can either just click or tap on its related segment in the upper display, or, you can also use these keyboard shortcuts: <br> <br> <dl> <dd> **(a)** Press the **up** arrow key **`↑`** - to move the selection from the lower display boxes to the upper display </dd> <dd> **(b)** Then press the left or right arrow (**`←` `→`**) key - to move within the upper display segments </dd> <dd> **(c)** Lastly, press the down arrow **`↓`** key once the desired segment is selected - to load the said segment and transfer the focus back to the lower display. </dd>| <a href="#F.2">**F.2**</a> | [#1116](https://github.com/LearningStewards/ML/issues/1116)
<ul><li>[x] </li>|Letter boxes will be automatically resized to fit long monosyllabic words or syllables.||[#486](https://github.com/LearningStewards/ML/issues/486) [#1121](https://github.com/LearningStewards/ML/issues/1121) [#1157](https://github.com/LearningStewards/ML/issues/1157)
| |
| |<a name="Sample"></a>  **Sample Words and Pictures** | | [#730](https://github.com/LearningStewards/ML/issues/730) [#864](https://github.com/LearningStewards/ML/issues/864)
<ul><li>[x] </li> | **A-6**)<br> For each pcue of a letter, when selected, a maximum of four (**4**) sample words, with pictures if there's any, will be displayed in a row at the upper part of the **WS** window. <br> The sample words will be filtered differently based on the set up on each **WS** exercise. The letter on the sample words which is related to the focused box in the lower display will blink as well in sync with the lower & upper display letters. Please refer to <a href="#B">**Stewards**</a>, <a href="#C">**Students**</a> and <a href="#D">**ML Lite**</a> **WS** specific features and functions related to word samples.| <a href="#F.2">**F.2**</a>
| |
<ul><li>[ ] </li> | **A-7**)<br> When using a **Class ASW** as sample words source it should provide the highest student coverage. To achieve this requirement, the following rules are applied in picking the sample words to use: <br> <br>**1st sample**_ will be selected from the most common words in the **ASW**s among all the students in the class.<br> _**2nd sample**_ will be taken using the same process in the **1**st sample, but this time, only from **ASW**s of students that were not covered in the **1**st sample. <br> **3rd** and **4th sample** will repeat the **2**nd sample process. Should there be no other available students to source out the sample, the **1**st sample rule will apply. | | [#1250](https://github.com/LearningStewards/ML/issues/1250) [#1296](https://github.com/LearningStewards/ML/issues/1296)
<ul><li>[ ] </li> | **A-8**)<br> If there are no other conditions in place that sets the order of the samples, like in the use of ASW, sample words order should be presented from left to right by their complexity as determined by the number of letters. <br> <br> For words with multiple entry in the **Word Manager** and has the same pronunciation, these rules should be the order of priority when picking the word to use as a sample: <br> <br> <dl> <dd> **(a)** words with picture and audio </dd> <dd> **(b)** words with picture </dd> <dd> **(c)** words with audio </dd> <dd> **(d)** words that have a valid PoS (non-zero/non-N/A) </dd> | | [#1682](https://github.com/LearningStewards/ML/issues/1682) [#1884](https://github.com/LearningStewards/ML/issues/1884)
| |
| | <a name="cache"></a>  **Letter Scope Sample Words Cache**
<ul><li>[ ] </li> | **A-9**) <br> In order to speed up the loading of the sample words for Letter Scope, it will cache the results. Temporarily, to refresh/update the cache, these URI must be added at the end of the app homepage address right after `ml/`: <br> <br> In ML app <dl> <dd> **(a)** Regular Mode (non-Classroom)<br> `/word_scope/update_letter_mode_org_cache` </dd> <dd> **(b)** Classroom Mode <br> `/word_scope/update_letter_mode_class_cache` </dd> <br> <br> In ML Lite app <dl> <dd> **(a)** Word Scope Source: Generic <br> `/word_scope_app/update_letter_mode_generic_cache` </dd> <dd> **(b)** Word Scope Source: Student <br> `/word_scope_app/update_letter_mode_student_cache` </dd> <dd> **(c)** Word Scope Source: Class <br> `/word_scope_app/update_letter_mode_class_cache` </dd>|
| |
| | <a name="Blend"></a> **Legal Blend/Combine/Specially Grouped**
<ul><li>[x] </li> | **A-10**)<br> The lower display boxes can be dragged to adjacent letters to form a legal **Blend**/**Combined**/**Specially Grouped** letters. <br> <br> The box boundary lines as well as the letter inside it will turn red when dragged to a wrong letter or if it's not at all part of a grouped letters. Otherwise, it will now form a single box. An **`X`** button will replace the navigation arrows **`< >`** below the box. The combined letters will be separated back to individual boxes if the **`X`** button is clicked.| <a href="#F.2">**F.2**</a>
| |
| | <a name="H"></a> **Keyboard `H` Key as a Hint**  ||[#523](https://github.com/LearningStewards/ML/issues/523)
<ul><li>[x] </li> | **A-11**)<br> Holding down letter **`H`** in the keyboard will activate **'Hint'** and will show the correctly segmented word in **Segmentation** view or the correctly pcued word in **WS**, for as long as the said key is pressed.
| |
| | <a name="stat"></a> **Statistics**  ||[#523](https://github.com/LearningStewards/ML/issues/523)
<ul><li>[x] </li> | **A-12**)<br> Pressing the keyboards **`O`** key in **Stewards WS** and **Student Assignments** will load an overlay page showing the number of available variant of pcue for each letter of the target word, including the combined letters, and its total as a word. In **Letter Scope**, the number of individual pcue over the number of combined letters for the currently displayed pcue string will show as long as the said keyboard key is pressed. <br><br> This feature can be turned on/off in the **ML Lite** by selecting/deselecting `Instructor Mode` in the **Preferences**.
| |
| | <a name="Test"></a>  **The Test Button**
<ul><li>[x] </li> | **A-13**)<br> The **`Test`** button in the lower right corner of the window, if clicked, will check if the current pcue state of each letter of the target word in **WS** is correct. A **`Try Again`** notification will pop up when there is/are erroneously pcued letter/s. The said letter/s, in the upper display, will then turn to orange. If all are correctly pcued, a check **`√`** symbol will be displayed. The **`Test`** button may be clicked using the mouse or by simply pressing the **`Enter`** key in the keyboard. <br> <br> In the **WS Assignment** in **Students/Classroom** menu, after checking a properly pcued word, it will now automatically move to the next word or to the _“Completed Assessment”_ window if the exercise is done. <br> <br> But in **Stewards WS** using a **Word List** or **WS Assignments**, it will also move to the next word or, if done, will remain with the last word assessed.| <a href="#F.2">**F.2**</a> |[#551](https://github.com/LearningStewards/ML/issues/551), [#426](https://github.com/LearningStewards/ML/issues/426) [#1116](https://github.com/LearningStewards/ML/issues/1116)
| |
| | <a name="X"></a>  **The `X` Button**
<ul><li>[x] </li> | **A-14**)<br> This is available only in **Stewards** and **Student Assignments** located at the lower left corner of the WS landing and Main page. This button will simply close the current page when clicked. <br><br> You may also use the **`CTRL`** + **`X`** keys in the keyboard to close the **WS** page. This shortcut is also working in **ML Lite** pages.| <a href="#F.2">**F.2**</a> | [#1116](https://github.com/LearningStewards/ML/issues/1116)
| |
| | <a name="Skip"></a>  **The `Skip`/`Previous` Buttons**
<ul><li>[x] </li> | **A-15**) <br> Also applicable only for **WS** in **Stewards** and **Student Assignments**, these buttons are used to navigate through the list of words for assessment. <br><br> Pressing **`CTRL`** + left or right arrow (**`←` `→`**) key in the keyboard may also be used.| <a href="#F.2">**F.2**</a>|[#470](https://github.com/LearningStewards/ML/issues/470)|[#1116](https://github.com/LearningStewards/ML/issues/1116)
| |
| | <a name="EPF"></a>  **Exclude Pcue Filters**
<ul><li>[x] </li> | **A-16**)<br> This is applicable only on **Regular WS** in **Stewards** & **ML Lite**. When the cursor is placed on the text box, pcue options will appear at the mid-bottom of the page, with the `None` option selected by default. Selected pcue option/s will be excluded from the pcue strings to choose from when you cycle through each letter boxes. When `SEG` is selected, identifying the segment break/s for multi-syllable words wont be required anymore. <br><br> This filter includes:<br> &nbsp;&nbsp; None <br> &nbsp;&nbsp; LN (_bold_) <br> &nbsp;&nbsp; SL (_silent_) <br> &nbsp;&nbsp; SCHWA <br> &nbsp;&nbsp; SEG (_segment_) <br> &nbsp;&nbsp; Combines <br> &nbsp;&nbsp; Blends <br> &nbsp;&nbsp; ALT-Discrete <br> &nbsp;&nbsp; ALT-Sim <br> &nbsp;&nbsp; Common 
| |
| | <a name="TCA"></a>  **The Chevron Arrows**
<ul><li>[x] </li> | **A-17**)<br> There are two (**2**) **Chevron Arrows** used in the app that is currently available only in **Stewards** and **ML Lite** pages. These are switched off by default.<br><br> The one located at the upper right side of the **Regular WS** and **Letter Scope** pages, if switched on, will load the sample words one at a time from left to right. <br><br> The sample words audio will be played also, if there's any, simultaneously with its corresponding picture and word. <br><br> In ML Lite, this feature can be turned on/off, just select (_On_) or deselect (_Off_) the **`Instructor Mode`** radio button in the **`Preferences`** page. This page is currently accessible only by **Teacher** users of **ML Lite**. <br><br> The other one, located at the lower right side of the **Letter Scope** page, if turned on, will play the selected letter's pcue strings audio, one at a time, from left to right.
| |
| | <a name="TAB"></a>  **The Audio Buttons**
<ul><li>[x] </li> | **A-18**)<br> Currently, there are three (**3**) audio play buttons used in **Word Scope** and one (**1**) in **Letter Scope**. <br><br> In **WS**, one audio play button is placed at the right side in line with the target words upper display. This will trigger the playing of the pcue stitched audio of the target word. Once clicked, the target word's upper display will disappear and then letter by letter reappear in sync with that letter's pcue sound being played. If the target word has an attached audio file in the Word Manager, this too will be played at the end.<br><br> Another button is placed on the right side of the lower display letter boxes. This will also play each letters pcue sound from left to right but is limited to the currently loaded segment in the lower display only. <br><br> The last one is on the left side of the lower display letter boxes. If this is activated or switched on, selecting or each click on a letter box will play its pcue audio. <br><br> The one placed on the lower right corner of **Letter Scope** just above a **Chevron** arrow, if activated or switched on, will play the pcue sound of a selected/clicked pcue among the pcue strings display.
<br> <br>
<br> <br>

IF/FF | <a name="B"></a>  B. WS in Stewards Menu | Picture Ref. | Related Issue #
------------ | ------------- | ----- |  -------------
| | | |[#503](https://github.com/LearningStewards/ML/issues/503)
| | **Steward WS Page**
<ul><li>[x] </li> | **B-1**)<br> The landing page of **Stewards WS** is launched from the **Steward**'s menu (**`Stewards`** >> **`Word Scope`**). The following **WS** exercises are available here: **Regular WS**, **Word List Mode**, **Assignment Mode** (_only available when in a class_) & **Letter Scope**. |<a href="#F.3">**F.3**</a>
| |
| | <a name="Manual"></a> **Regular WS**
<ul><li>[x] </li> | **B-2**)<br> Here, the user manually key in the target word in the text field and then click **`Run`** or press the keyboard's **`Enter`** key to load **Word Scope**. **Pcue Exclude filter** is also available for this mode but will show up only once cursor is placed in the text field. Filter selection should be done prior to running the **WS**. Refer here for more details on <a href="#EPF">**Exclude Pcue Filter**</a>. |<a href="#F.4">**F.4**</a>
| |
| | <a name="WL"></a> **Word List Mode**
<ul><li>[x] </li> | **B-3**)<br> In the **WS** landing page, at the right side of the text box, a drop down list of all **Word Lists** available is provided. Each word in the selected **Word List** will be used in the **Word Scope** exercise. Just click the **`Run`** button once a **Word List** is selected to start the exercise.|<a href="#F.4">**F.4**</a>
| |
| | <a name="AM"></a> **Assignment Mode**
<ul><li>[x] </li> | **B-4**)<br> This is available only when the apps is in **Classroom** mode. A link on all available **WS** assignments in the **Class Apps** menu for both **Tailored** & **Generic Assignments** are provided through a dropdown list field located at the right side of the text box. Another dropdown list field is also provided to further filter the **Class Assignments** to choose from:  **Tailored**, **Generic** or **Both**. Simply click the **`Run`** button once selections are made to start **WS**.  
| |
| | <a name="Letter"></a> **Letter Scope**  ||[#957](https://github.com/LearningStewards/ML/issues/957) [#1032](https://github.com/LearningStewards/ML/issues/1032) [#1142](https://github.com/LearningStewards/ML/issues/1142)
<ul><li>[x] </li> | **B-5**)<br> To access, click the **`A`** Letter Scope button located at the upper left corner of the **Stewards WS** landing page.| <a href="#F.5">**F.5**</a>
<ul><li>[x] </li> | **B-6**)<br> In the **Letter Scope** page, the alphabet placed at the bottom, is clickable per letter. Once a letter is selected, all available pcue strings for that letter existing in the word source will be loaded. This will be grouped in three at the most depending on the available pcue of the selected letter. <br> <br> _The first group from left are composed of individual pcue:<br>_(1) Bold/Alpha (**LN**), <br>(2) Black/Common <br>(3) Gray/Silent (**SL**) and <br>(4)SCHWA/Smaller. <br> <br> _At the middle are also individual pcues:<br>_ (1) Similar/Stretched-Scrunched-Rotated (**ALT-SIMILAR**) and <br>(2) Dissimilar/Elevated-Lowered (**ALT-DISCRETE**). <br> <br> _At the right side are grouped letters:<br>_ (1) Combinations, <br>(2) Blends and <br>(3) Specially Grouped Letters <br> <br> Selecting one of these pcue strings will load a maximum  of four (**4**) sample words and pictures for that pcue depending on the availability in its word source.| <a href="#F.5">**F.5**</a>
| |
| | <a name="SWC"></a> **Sample Words Sources**
<ul><li>[x] </li> | **B-7**)<br> These are the **Sample Word Sources** when the entire app is in **Regular Mode** (non-Classroom): <br> <br> **a.)** _words with picture and are assigned to a **Word List**_ for **Regular WS**, **Word List mode** and **Assignment mode** where **Vocabulary Source** (_located in `Settings` >> `Classroom Setup`_) is set to Word List  <br><br> b.) _K Word Lists_ for **Letter Scope**  ||**WS Assignments** <br> [#730](https://github.com/LearningStewards/ML/issues/730) [#864](https://github.com/LearningStewards/ML/issues/864) [#981](https://github.com/LearningStewards/ML/issues/981) <br> **Manual Mode** <br> [#931](https://github.com/LearningStewards/ML/issues/931) <br> **Letter Mode** <br> [#957](https://github.com/LearningStewards/ML/issues/957) [#1032](https://github.com/LearningStewards/ML/issues/1032) [#1035](https://github.com/LearningStewards/ML/issues/1035)
<ul><li>[x] </li> | **B-8**)<br> When the entire app is in **Classroom** mode with **Vocabulary Source** set to **Classroom**, all WS exercises will use the **Class ASWs**. ||**Classroom WS** <br> [#1142](https://github.com/LearningStewards/ML/issues/1142) [#1254](https://github.com/LearningStewards/ML/issues/1254) [#1250](https://github.com/LearningStewards/ML/issues/1250)
| | **B-9**)<br> Please refer to **General Functions** for other features or uses available.<br>

<br> <br>
<br> <br>

IF/FF | <a name="C"></a>  C. WS Assignments in Student/Classroom App Page | Picture Ref. | Related Issue #
------------ | ------------- | ----- |  -------------
| |
| |  <a name="SCAP"></a> **Student/Class App Page**
<ul><li>[x] </li> | **C-1**)<br> The **Student WS Assignment** is launched in the **Students Menu** (**`Students`** >> **`Student App`**). This is accessible when the entire app is in **Regular** or **Stewards** mode. <br> <br> The **Class WS Assignment** is launched in the **Classroom Menu** (**`Classroom`** >> **`Class App`**). This is accessible when the entire app is in **Classroom** mode.| <a href="#F.6">**F.6**</a>, <a href="#F.12">**F.12**</a>
| | 
| | <a name="TWSA"></a> **Types of WS Assignment**
|<ul><li>[X] </li> | **C-2**)<br> There are two (**2**) types of **WS Assignments**: <br> <br> A **Tailored WS Assignment** - is intended only for a specific student or class. On going assessment can be interrupted and relaunched. Only the remaining unassessed and skipped words will be loaded on the succeeding access to the said assignment. Once all words in the assignment were answered properly, it will be locked and can't be run again in **WS**. <br> <br> A **Generic WS Assignment** on the other hand can be retaken irregardless of the number of instances it is used and its student/class. Right after clicking the `Start` button in the **Actions** column, a dropdown list of students/classes will be provided.| <a href="#F.11">**F.11**</a> | [#981](https://github.com/LearningStewards/ML/issues/981), [#934](https://github.com/LearningStewards/ML/issues/934)
| | 
| | <a name="SamWS"></a> **Sample Word Source**
|<ul><li>[X] </li> | **C-3**)<br> Sample word source for **Regular** or **Student mode** is _Student's ASW_.  <br> <br> For **Classroom mode**, it depends on the **Vocabulary Source** selection in `Settings` >> `Classroom Setup`: <dl> <dd> **Vocabulary Source:Classroom** - _Class ASW_ <br> **Vocabulary Source:Word List** - _existing words in Word Lists with picture_.  </dd>
| | 
| | <a name="WSAC"></a> **WS Assignment Creator (WSAC)**
|<ul><li>[X] </li> | **C-4**)<br> WS assignment could be generated in two ways.| <a href="#F.7">**F.7**</a>|[#430](https://github.com/LearningStewards/ML/issues/430)
| |
<ul><li>[x] </li> | **WSAC in Content Menu** 
|| First is through the **Content Menu** (**`Content` >> `Exercises` >> `Word Scope`**). <br> The following field or options should be filled out to filter the words in the assignment: <br> <br> <dl> <dd> **(a) Student** - choose from a drop-down list provided </dd> <br> <dl> <dd> **(b) Grade** - Student's grade will be automatically loaded once it's selected. </dd> <br> <dl> <dd> **(c) From Generic Word Lists** - ticking the box will hide all the available options under _(**d**) "**Student Words**"_ including the _"**Include Student's Survey Words**"_ option. <br> Only one Generic Word List category can be chosen from the list loaded in the "Options" box. <br> If selected, proceed directly to _(**e**) **Focus**_. </dd> <br> <dl> <dd> **(d) Student Words** - the students ASW. <br><br> **_(d-1)_ _1st row options_** <br> To filter WS Assignment by ASW type, choose one (**1**) or all of the following: `Core Sight` - `Sight` - `Core Oral` - `Oral` </dd> <dl> <dd> **_(d-2)_ _2nd row options_** <br> Choose only one (**1**) of the following: <br> `Aggregate` <br> will load student's completed VA or, when in a Classroom, completed VA that is common to all Students, presented per grade and category <br> `Grade` <br> will load student's completed VA or, when in a Classroom, completed VA that is common to all Students, presented per grade <br> `Category` <br> will load student's completed VA or, when in a Classroom, completed VA that is common to all Students, presented per category <br> These lists will be loaded in the `Options` box located below _(**d-2**)_ </dd> <dl> <dd> You may also opt to select **_Include Student's Survey Words_** checkbox. </dd> <br> <dl> <dd> **(e) Focus** - you can only choose one (**1**) of the provided PCUE options. This is to limit the word and PCUE styles to include in the assignment. </dd> <br> <dl> <dd> **(f) Manual Override** - selecting this will load additional options to filter pcue manually: <br> _(**f-1**) Filter by Pcue: Include_ (select all that apply) <br> _(**f-2**) Print Pcue Examples_ <br> _(**f-3**) Filter by Pcue: Exclude_ (select all that apply) <br> _(**f-4**)Output Pcues_ (select all that apply) </dd> <br> <dl> <dd> **(g) Output Format** - select among the following: <br> **"Tailored App Assignment"** - intended for a specific student initially selected in **_(a) Student_** field or on a classroom currently logged in; <br> **"Generic App Assignment"** available only when _(**c**) **From Generic Word Lists**_ box is selected, this will create an assignment that can be used for any student or class in an Organization it is created; <br> **"text list"** will generate a text file of all word that will be included in the assignment. <br> **"Generate PDF"** Once Tailored or Generic App Assignment is selected, this additional filter will show up. You can choose from one (**1**) to three (**3**) number of columns of the generated WS Assignment PDF/printable output or, this may be left untouched if not needed. </dd> <br> <dl> <dd> **(h) `Create` Button** - click when done.  </dd>| <a href="#F.8">**F.8**</a>
| | 
| | **WS Assignment from Students Dashboard** 
<ul><li>[X] </li>| In the **Students Dashboard** (**`Students` >> `Dashboard` >> within the following column: `SWS` - `SWME` - `Reading` - `Generic` -&- `Snaps-Density`**). <br><br> All misread words of a selected entry, if there's any, will form a WS assignment after clicking the `Create WS Assignment` button. Assignments generated from here is for the related individual student only. | <a href="#F.9">**F.9**</a>, <a href="#F.10">**F.10**</a>
| |
<ul><li>[X] </li>  | <a name="Conven"></a> **WS Assignment Naming Convention**| | [#997](https://github.com/LearningStewards/ML/issues/997)
| | **C-5)**<br> **Document name prefix**: <dl> <dd> **(a)** If only one list in the `Options` box is selected - either one `Category`, `Grade` or Word List for `Aggregate`, the name of the selected list should be the starting name of the assignment (e.g. _Basics_, _Grade K_ or _K - Basics_) </dd> <dl> <dd> **(b)** If all the lists are selected, it should start with **"AGG - ALL"** </dd> <dl> <dd> **(c)** If there are more than one list selected but not all, it should start with **"AGG - PART"** </dd> <br><br> **Document name suffix**: <dl> <dd> **(a)** If _"Include Student Survey Words"_ is selected, then we add a suffix **"SSW"** </dd> <dl> <dd> **(b)** If focus is selected without manual override, add the focus pcue abbreviation (e.g. _LN_) </dd> <dl> <dd> **(c)** If manual override is on, add suffixes separated by dash for all options selected under _"Filter by PCUE: Include"_ options (e.g. _LN-SL-SEG_) </dd>
| |
| |**C-6**)<br> Please refer to General Functions for other features or uses available.<br>

<br> <br>
<br> <br>

IF/FF | <a name="D"></a>  D. ML Lite | Picture Ref. | Related Issue #
------------ | ------------- | ----- |  -------------
| |
| | <a name="access"></a>  **ML Lite Access** 
<ul><li>[x] </li> | **D-1**)<br> This public-facing mini app can be accessed directly through this link:<br> https://mymagicladder.org/ml/word_scope_app or <br> https://mymagicladder.org/ml/pws/{provide the target word here}. <br><br> Or through the ML Lite guest URL:<br> https://mymagicladder.org/ml/guest
| | **D-2**)<br> **Letter Scope**, **Regular WS** and **Stewardless VA**s are currently the only available exercises in **ML Lite**. 
| | 
| | <a name="users"></a>  **Lite Users** 
<ul><li>[X] </li>| **D-3**)<br> **Lite Users** page in the **ML Settings** menu (_available for **Super Admin** (_**SA**_) only_) holds the list of guest users of **ML Lite** and their data. <br><br>The following are the current types of guest users in the mini apps: <br><br> <dl> <dd> **Teacher** <br> By default, first users of **ML Lite** are assigned as a **Teacher** unless added and assigned to a different user type in the **Lite Users** page or in the **Student**'s menu of a **Teacher** prior to initial access. <br> These are the unique functions available for this type of users: <br> &nbsp;&nbsp; - adding students through the **Students** menu <br> &nbsp;&nbsp; - adding class and enlisting student/s to it <br> &nbsp;&nbsp; - availability of the **VA Index** page <br> The following **WS** & **LS** features are available only for **Teachers**: <br> &nbsp;&nbsp; - availability of Chevron Arrows <br> &nbsp;&nbsp; - pressing of keyboards letter **`O`** key for pcue statistics <br> A Super Admin can also transfer this user as an Autonomous user. </dd> <br><br> <dd> **Students** <br> This type of user is assigned to a specific **Teacher** and can be added to a class <br> **Students** can be added in two ways, through the **Lite Users** page in the **SA Settings** menu or the **`Students`** menu of a guest **Teacher** <br> The following info are needed to add a guest Student: <br> &nbsp;&nbsp; - First Name <br> &nbsp;&nbsp; - Last Name <br> &nbsp;&nbsp; - Email <br> &nbsp;&nbsp; - Date of Birth <br> &nbsp;&nbsp; - Gender <br> &nbsp;&nbsp; - Grade <br> &nbsp;&nbsp; - School <br> &nbsp;&nbsp; - Teacher </dd> <br><br> <dd> **Autonomous** <br> This type of user is not assigned to any **Teacher** and can only be added in the **Lite Users** page.<br> The following info are needed to add this type of user: <br> &nbsp;&nbsp; - First Name <br> &nbsp;&nbsp; - Last Name <br> &nbsp;&nbsp; - Email <br> &nbsp;&nbsp; - Date of Birth <br> &nbsp;&nbsp; - Gender <br> &nbsp;&nbsp; - Grade <br> &nbsp;&nbsp; - School <br> &nbsp;&nbsp; - Teacher </dd>
| | 
| | <a name="pref"></a>  **Preferences** 
<ul><li>[X] </li>| **D-3**)<br> To access the **Preferences**, you may click the **`Preferences`** button located at the upper left corner of the **ML Lite WS** landing page or the **Preferences** menu when in the **Homepage**. <br><br> Set of options available in **Preferences** differs from the type of users. <br> <br> For **Teachers:** <dl> <dd> **`Letter Sound Button`** <br> selecting this will set the pcue sound **Audio** button located at the left side of the lower display Letter boxes to be turned on by default. The said button can still be turned off if wanted. </dd> <br> <dd> **`Start Pcued`** <br> when selected, words for assessment will be automatically pcued upon loading. </dd> <br> <dd> **`Instructor Mode`** <br> this will enable (_if selected_) or disable (_deselected_) the **Chevron Arrow**. </dd> <br> <dd> **`Blink Duration`** <br> this will enable (_if selected_) or disable (_deselected_) the blink duration slides which range from 5 to 20 seconds. This option is also dependent on the **`Instructor Mode`**. </dd> <br> <dd> **`ESL Mode`** <br> this will enable (_if selected_) or disable (_deselected_) the **`Translate`** button and **`Primary Language`** dropdown list. The latter is located also in the **Mini App Preferences** page. **`Translate`** button caption is dependent on the language selected from the dropdown list. </dd> <br> <dd> **`Word Scope Source`** <br> this will set the source of sample words to use. <dl> <dd> **Generic** <br> If selected, word samples will be taken from K Word List.</dd> <dd> **Student** <br> If selected, word samples will be taken from the selected students ASW and will be in black/grey color or shades. Lacking slots in the sample word display will be taken from the **Master Word List** and colored in shades of orange. </dd> <dd> **Class** <br> If selected, word samples will be taken from the selected class **ASW** and will be in black/grey color or shades. Lacking slots in the sample word display will be taken from the **Master Word List** and colored in shades of orange. </dd> </dd> <dd> **Show Only Last Changed Pcue** <br> This controls whether to pcue only the focused letter in the sample words, all other letters will be in common pcue. </dd> <br> <br> For **Students:** <dl> <dd> **`Start Pcued`** <br> (_--Refer above for the description--_). </dd> <br> <dd> **`ESL Mode`** <br> (_--Refer above for the description--_) </dd> <br> <br> For **Autonomous:** <dl> <dd> **`Start Pcued`** <br> (_--Refer above for the description--_). </dd> <br> <dd> **`ESL Mode`** <br> (_--Refer above for the description--_) </dd>
| |**D-5**)<br> Due to the additional buttons (**`Preferences`** and **`Translate`**) in the **WS** landing page, the **`X`** button is removed and the **`A` Letter Mode** is transferred to its place in the lower left corner of the page. The **`Translate`** button in the main **WS** page is placed in the middle-left side of the page.
| |**D-6**)<br> Please refer to <a href="#A"> **General Functions** </a> and <a href="#B"> **WS Exercises in Stewards Menu** </a> for other features or uses available.<br>

<br> <br>
<br> <br>

<a name="E"></a> E. Screenshots |
---- | 
| <a name="E.1"></a> **E.1** 
| 
| <a name="E.2"></a>  **E.2**
| 
| <a name="E.3"></a>  **E.3**
| 
| <a name="E.4"></a>  **E.4**
| 
| <a name="E.5"></a>  **E.5**
| 
| <a name="E.6"></a>  **E.6**
| 
| <a name="E.7"></a>  **E.7**
| 
| <a name="E.8"></a>  **E.8**
| 
| <a name="E.9"></a>  **E.9**
| 
| <a name="E.10"></a>  **E.10**
| 
| <a name="E.11"></a>  **E.11**
| 
| <a name="E.12"></a>  **E.12**
| 
| <a name="E.13"></a>  **E.13**
| 
| <a name="E.14"></a>  **E.14**
| 