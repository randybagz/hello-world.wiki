[Home](Home)

## Table of Contents:

<a href="#Scope">**Scope**</a> <br>
<a href="#Definition">**Definition of Terms**</a> <br>
<a href="#Purpose">**Purpose**</a> <br>
<a href="#Users">**Users**</a> <br> <br>

<a href="#A">**General Functions**</a> <br>
&nbsp;&nbsp; <a href="#Load"> **Loading a Word**</a> <br>
&nbsp;&nbsp; <a href="#Segment"> **Word Segmentation**</a> <br>
&nbsp;&nbsp; <a href="#Main"> **Main Word Scope**</a> <br>
&nbsp;&nbsp; <a href="#cycle"> **Focus and Pcue Cycle**</a> <br>
&nbsp;&nbsp; <a href="#Sample"> **Sample Words and Pictures**</a> <br>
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
&nbsp;&nbsp; <a href="#Letter"> **Letter Mode**</a> <br>
&nbsp;&nbsp; <a href="#SWC"> **Sample Words Sources**</a> <br> <br>

<a href="#C">**WS Assignments in Student/Classroom App**</a> <br> 
&nbsp;&nbsp; <a href="#SCAP"> **Student/Class App Page**</a> <br> 
&nbsp;&nbsp; <a href="#TWSA"> **Types of WS Assignment**</a> <br> 
&nbsp;&nbsp; <a href="#SamWS"> **Sample Word Source**</a> <br> 
&nbsp;&nbsp; <a href="#WSAC"> **WS Assignment Creator**</a> <br> 
&nbsp;&nbsp; <a href="#Conven"> **WS Assignment Naming Convention**</a> <br> <br>

<a href="#D">**Public-Facing Mini App**</a> <br> 


<a href="#E">**Outstanding Updates/Issues/bugs**</a> <br> 
&nbsp;&nbsp; <a href="#Feature"> **Outstanding Feature Updates**</a> <br> 
&nbsp;&nbsp; <a href="#Bugs">**Outstanding Issues/Bugs**</a> <br> <br>

<a href="#F">**Applied Features and Resolved Issues/Bugs**</a> <br> 
<a href="#G">**Screenshots**</a> <br> 
<br><br>

## <a name="Scope"></a> Scope
<dl> <dd> Covers all functions, feature updates and development issues related to Word Scope.</dd>

<br> <br> 
## <a name="Definition"></a> Definition of Terms
<dl> <dd> <a name="PCUE"> **Pcue** - . </dd>
<dl> <dd> **Word Scope (WS)** - a component of the **"My Magic Ladder"** app which serves as a tool to learn about unfamiliar, non-sight words. </dd>
<dl> <dd> **Classroom Mode** - the apps mode that sets information and functions per class. </dd>
<dl> <dd> **Steward Word Scope** - a Word Scope feature for Steward use. </dd>
<dl> <dd> **Manual Mode** - a WS exercise in Steward WS designed to manually check a word's proper PCUE. </dd>
<dl> <dd> **Letter Mode** - a WS feature in Stewards WS. Here, instead of a word, all pcue styles of each letter of the alphabet with sample words and pictures is shown. </dd>
<dl> <dd> **Student Word Scope** - a Word Scope feature for students. </dd>
<dl> <dd> **Tailored App WS Assignment** - a WS exercise for a specific student. </dd>
<dl> <dd> **Generic App WS Assignment** -  a WS exercise that can be used for any students. </dd>
<dl> <dd> <a name="Syllable"> **Segment** - syllable. </dd>
<dl> <dd> **Assessed Student Words (ASW)** - all assessed words: Core Sight, Sight, Core Oral, Oral, and Unrecognized words. </dd>

<br> <br> 
## <a name="Purpose"></a> Purpose
<dl> <dd> This app component is designed to provide an exercise environment to learn about unfamiliar, non-sight words. </dd>

<br> <br> 
## <a name="Users"> Users
<dl> <dd> **Admin** can create **WS** assignment for students but only for those that are under the logged in organization. </dd>
<dl> <dd> **Steward** can create **WS** assignment for students but only for those that are assigned to him/her and are under the logged in organization. </dd>
<dl> <dd> **Student** the examinee or the intended recipient of the generated **WS** assignment. </dd>

<br> <br>
## Functions and Features
- [x] **Implemented Feature** (_**IF**_) - check designates rule is confirmed or implemented. <br>
- [ ] **Future Feature** (_**FF**_) - designates rule is part of a non-implemented possible future feature. <br>


IF/FF | <a name="A">  A. WS General Functions | Picture Ref. | Related Issue #
------------ | ------------- | ----- |  -------------
| |
| | These are the common functions applicable for all **WS** pages. Features & functions specific for **WS** in <a href="#B">**Stewards**</a>, <a href="#C">**Student Assignments**</a> and <a href="#D">**ML Lite**</a> will be addressed in details separately.| | [#164](https://github.com/LearningStewards/ML/issues/164#issue-87022766), [#638](https://github.com/LearningStewards/ML/issues/638), [#385](https://github.com/LearningStewards/ML/issues/385)
| |
| | <a name="Load"></a> **Loading a Word** |
<ul><li>[x] </li> |**A-1**)<br> In the text box provided in the **WS** landing page, just key in a word, the target word, then click the `Run` button or press the keyboards `Enter` key to start a **Regular WS**. Accessing the **WS** landing page will be discussed separately on each available **WS** exercise.
| |
| | <a name="Segment"></a> **Word Segmentation** | <a href="#F.1">**F.1**</a> |[#439](https://github.com/LearningStewards/ML/issues/439)
<ul><li>[x] </li> |**A-2**)<br> If the target word has more than one (**1**) <a href="#Syllable">**syllable**</a>, the **Word Segmentation** view will be loaded first. <br><br> To indicate the proper placement of each segment break, just choose and click one of the small triangle **`▲`** buttons which is separating each letter of the target word. You can also use the left or right arrow (**`←` `→`**) key in the keyboard to move through the triangle **`▲`** buttons and, once the choice is made and selected, just press the **`Enter`** key. If a segment is erroneously pinpointed, the selected triangle **`▲`** button will turn orange and a **`Try Again`** notification will pop up. For every segment break properly identified, a check **`√`** symbol will be displayed.||[#551](https://github.com/LearningStewards/ML/issues/551) [#1116](https://github.com/LearningStewards/ML/issues/1116)
<ul><li>[x] </li> |**A-3**)<br> Segmentation may also be skipped intentionally. <br><br>In **Stewards** and **ML Lite** **Regular WS** pages, simply select **SEG** in the **Exclude Pcue** filters located at the bottom of the page before running a word. This filter will only be visible if the cursor is already placed in the text box. Refer here for other info on <a href="#EPF">**Exclude Pcue filter**</a>.<br><br> For **Student Assignments**, it can be specified by deselecting **SEG** in the **Manual Override** >> **Filter by Pcue:Include** when creating the assignment from _**WS Assignment Creator**_ or **WSAC** in **Content Menu**. More on <a href="#WSAC">**WSAC**</a> here.
| |
| | <a name="Main"></a> **Main Word Scope page**
<ul><li>[x] </li> | **A-4**)<br> Once all segments are properly identified, or, if segmentation is not required, **Word Scope (WS)** will be automatically loaded.| <a href="#F.2">**F.2**</a> 
| | **4**) The target word will then be displayed in two (**2**):
<ul><li>[x] </li> | The **upper display** - shows the word as a whole, separated by a dot **"•"** in-between segments, as necessary. Changes made on each letter in the lower display will also be reflected here;| <a href="#F.2">**F.2**</a>
<ul><li>[x] </li> | The **lower display** - is where the user can cycle through and select a <a href="#PCUE">**pcue**</a> per letter. Here the target word can only be viewed per segment and each letter is placed in boxes.
| |
| | <a name="cycle"></a> **Focus and Pcue Cycle**
<ul><li>[x] </li> | **A-5**)<br> To cycle through available pcues, focus must be transferred first to the desired letter box. Initial left click of the mouse or tap on a letter box (for touchscreen devices) will trigger it to blink including its related letter/pcue in the upper display and sample words. Blinking rate and duration can be adjusted, please see **WS Settings**, applicable only for **Students** & **Stewards WS**, and the `Preferences` menu in **ML Lite**. <br><br> Succeeding click/tap on a letter box will load the next pcue available. Pressing the navigation arrows **`‹›`** provided per box or the keyboard's letter **`P`** (_only when a letter box is already on focus_) can also be used to cycle through letter's pcue. Pressing the left or right arrow (**`←` `→`**) key in the keyboard will move the focus from each boxes to the right or left as well. <br><br> To view/load the segment desired in the lower display, the user can either just click or tap on its related segment in the upper display, or, use the keyboard: <br> <br> <dl> <dd> **(a)** Press the **up** arrow key **`↑`** - to move the selection from the lower display boxes to the upper display </dd> <dd> **(b)** Then press the left or right arrow (**`←` `→`**) key - to move within the upper display segments </dd> <dd> **(c)** Lastly, press the down arrow **`↓`** key once the desired segment is selected - to load the said segment and transfer the focus back to the lower display. </dd>| <a href="#F.2">**F.2**</a> | [#1116](https://github.com/LearningStewards/ML/issues/1116)
<ul><li>[x] </li>|Letter boxes will be automatically resized to fit long monosyllabic words or syllables.||[#486](https://github.com/LearningStewards/ML/issues/486) [#1121](https://github.com/LearningStewards/ML/issues/1121) [#1157](https://github.com/LearningStewards/ML/issues/1157)
| |
| |<a name="Sample"></a>  **Sample Words and Pictures** | | [#730](https://github.com/LearningStewards/ML/issues/730) [#864](https://github.com/LearningStewards/ML/issues/864)
<ul><li>[x] </li> | **A-6**)<br> For each pcue of a letter, when selected, a maximum of four (**4**) sample words, with pictures if there's any, will be displayed in a row at the upper part of the **WS** window. <br> The sample words will be filtered differently based on the set up on each **WS** exercise. The same letter on the sample words related to the focused box in the lower display will blink as well. Please refer to <a href="#B">**Stewards**</a>, <a href="#C">**Students**</a> and <a href="#D">**ML Lite**</a> **WS** specific features and functions.| <a href="#F.2">**F.2**</a>
| |
<ul><li>[ ] </li> | **A-7**)<br> When using a **Class ASW** as sample words source it should provide the highest student coverage. To achieve this requirement, the following rules are applied in picking the sample words to use: <br> <br>**1st sample**_ will be selected from the most common words in the **ASW**s among all the students in the class.<br> _**2nd sample**_ will be taken using the same process in the **1**st sample, but this time, only from **ASW**s of students that were not covered in the **1**st sample. <br> **3rd** and **4th sample** will repeat the **2**nd sample process. Should there be no other available students to source out the sample, the **1**st sample rule will apply. | | [#1250](https://github.com/LearningStewards/ML/issues/1250) [#1296](https://github.com/LearningStewards/ML/issues/1296)
<ul><li>[ ] </li> | **A-8**)<br> If there are no other conditions in place that sets the order of the samples, like in the use of ASW, sample words order should be presented from left to right by their complexity as determined by the number of letters. <br> <br> For words with multiple entry in the **Word Manager** and has the same pronunciation, these rules should be the order of priority when picking the word to use as a sample: <br> <br> <dl> <dd> **(a)** words with picture and audio </dd> <dd> **(b)** words with picture </dd> <dd> **(c)** words with audio </dd> <dd> **(d)** words that have a valid PoS (non-zero/non-N/A) </dd> | | [#1682](https://github.com/LearningStewards/ML/issues/1682) [#1884](https://github.com/LearningStewards/ML/issues/1884)
| |
| | <a name="cache"></a>  **Letter Scope Sample Words Cache**
<ul><li>[ ] </li> | **A-9**) <br> In order to speed up the loading of the sample words for Letter Scope, it will cache the results. Temporarily, to refresh/update the cache, these URI must be added at the end of the app web address: <br> <br> In ML app <dl> <dd> **(a)** Regular Mode (non-Classroom)<br> `/word_scope/update_letter_mode_org_cache` </dd> <dd> **(b)** Classroom Mode <br> `/word_scope/update_letter_mode_class_cache` </dd> <br> <br> In ML Lite app <dl> <dd> **(a)** Word Scope Source: Generic <br> `/word_scope_app/update_letter_mode_generic_cache` </dd> <dd> **(b)** Word Scope Source: Student <br> `/word_scope_app/update_letter_mode_student_cache` </dd> <dd> **(c)** Word Scope Source: Class <br> `/word_scope_app/update_letter_mode_class_cache` </dd>|
| |
| | <a name="Blend"></a> **Legal Blend/Combine/Specially Grouped**
<ul><li>[x] </li> | **A-10**)<br> The lower display boxes can be dragged to adjacent letters to form a legal **Blend**/**Combined**/**Specially Grouped** letters. <br> <br> The box boundary lines as well as the letter inside it will turn red when dragged to a wrong letter or if it's not at all part of a grouped letters. But if it's part of, it will now form a single box. An **`X`** button will replace the navigation arrows **`< >`** below the box. The combined letters will be separated back to individual boxes if the **`X`** button is clicked.| <a href="#F.2">**F.2**</a>
| |
| | <a name="H"></a> **Keyboard `H` Key as a Hint**  ||[#523](https://github.com/LearningStewards/ML/issues/523)
<ul><li>[x] </li> | **A-11**)<br> Holding down letter **`H`** in the keyboard will activate **'Hint'** and will show the correctly segmented word in **Segmentation** view or the correctly pcued word in **WS**, for as long as the said key is pressed.
| |
| | <a name="stat"></a> **Statistics**  ||[#523](https://github.com/LearningStewards/ML/issues/523)
<ul><li>[x] </li> | **A-12**)<br> Pressing the keyboards `O` key in **Stewards WS** and **Student Assignments** will show the number of available variant of pcue for each letter of the target word and its total as a word. In **Letter Scope**, the number of individual pcue over the number of combined letters for the currently displayed pcue string will show as long as the said keyboard key is pressed. This feature can be turned on/off in the **ML Lite** by selecting/deselecting `Instructor Mode` in the **Preferences**.
| |
| | <a name="Test"></a>  **The Test Button**
<ul><li>[x] </li> | **A-13**)<br> The **`Test`** button in the lower right corner of the window, if clicked, will check if the current pcue state of each letter of the target word in **WS** is correct. A **`Try Again`** notification will pop up when there is/are erroneously pcued letter/s. The said letter/s, in the upper display, will then turn to orange. If all are correctly pcued, a check **`√`** symbol will be displayed. This button can be clicked using the mouse or by simply pressing the **`Enter`** key in the keyboard. <br> <br> In **WS Assignment**, after checking a properly pcued word, it will now automatically move to the next word or to the _“Completed Assessment”_ window if done. <br> <br> But in **Stewards WS** using a **Word List**, it will also move to the next word or, if done, will remain with the last word assessed.| <a href="#F.2">**F.2**</a> |[#551](https://github.com/LearningStewards/ML/issues/551), [#426](https://github.com/LearningStewards/ML/issues/426) [#1116](https://github.com/LearningStewards/ML/issues/1116)
| |
| | <a name="X"></a>  **The `X` Button**
<ul><li>[x] </li> | **A-14**)<br> For **WS** in **Stewards** and **Student Assignments**, the **`X`** button on the lower left corner, when clicked, will close the **WS** page. Pressing **`CTRL`** + **`X`** keys in the keyboard will also close the **WS** page in **Stewards** & **Students Assignments** or served as shortcut keys for the `Reset` button in **ML Lite**.| <a href="#F.2">**F.2**</a> | [#1116](https://github.com/LearningStewards/ML/issues/1116)
| |
| | <a name="Skip"></a>  **The `Skip`/`Previous` Buttons**
<ul><li>[x] </li> | **A-15**) <br> Also for **WS** in **Stewards** and **Student Assignments**, these buttons are used to navigate through the list of words for assessment. Pressing **`CTRL`** + left or right arrow (**`←` `→`**) key in the keyboard can also be used to skip or return to previous words.| <a href="#F.2">**F.2**</a>|[#470](https://github.com/LearningStewards/ML/issues/470)|[#1116](https://github.com/LearningStewards/ML/issues/1116)
| |
| | <a name="EPF"></a>  **Exclude Pcue Filters**
<ul><li>[x] </li> | **A-16**)<br> This is applicable only on **Regular WS** in **Stewards** & **ML Lite**. When the cursor is placed on the text box, pcue options will appear at the mid-bottom of the page, with the `None` option selected by default. Selected pcue option/s will be excluded from the pcue strings to choose from when you cycle through each letter boxes. When `SEG` is selected, identifying the segment break/s for multi-syllable words wont be required anymore.
| |
| | <a name="TCA"></a>  **The Chevron Arrows**
<ul><li>[x] </li> | **A-17**)<br> There are two (**2**) **Chevron Arrows** used in the app that is currently available only in **Stewards** and **ML Lite** pages. These are switched off by default.<br><br> The one located at the upper right side of the **Regular WS** and **Letter Scope** pages, if switched on, sample words loading will be done one at a time from left to right. <br><br> The sample words audio will be played also, if there's any, simultaneously with its corresponding picture and word. <br><br> In ML Lite, this feature can be turned on/off, just select (On) or deselect (Off) the **`Instructor Mode`** radio button in the **`Preferences`** page. This page is currently accessible only by Teacher users of ML Lite. <br><br> The other one, the **Chevron Arrow** at the lower right side of the **Letter Scope** page, if turned on, will play the selected letter's pcue strings audio, one at a time, from left to right.
| |
| | <a name="TAB"></a>  **The Audio Buttons**
<ul><li>[x] </li> | **A-18**)<br> Currently, there are three (**3**) audio play buttons used in **Word Scope** and one (**1**) in **Letter Scope**. <br><br> In **WS**, one is placed in line with the target words upper display. When this button is clicked, the target word upper display will disappear and then letter by letter reappear in sync with that letter's pcue sound being played. <br><br> Another one is placed on the right side of the lower target word display letter boxes. This will also play each letters pcue sound from letter to right but limited to the currently segment loaded in the lower display. <br><br> The last one is on the left side of the lower display letter boxes. If this is activated or switched on, each click on a letter box will play the current pcue state of its related letter. <br><br> The one placed on the lower right corner of **Letter Scope** just above a **Chevron** arrow, if activated or switched on, will play the pcue sound of a selected/clicked letter's pcue on the pcue strings display.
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
<ul><li>[x] </li> | **B-3**)<br> In the WS landing page, at the right side of the text box, a drop down list of all **Word Lists** available is provided. Each word in the selected **Word List** will be loaded in **Word Scope** one at a time after clicking **`Run`**. Other than that, all features and functions available for **Regular WS** is also applicable here.|<a href="#F.4">**F.4**</a>
| |
| | <a name="AM"></a> **Assignment Mode**
<ul><li>[x] </li> | **B-4**)<br> This is available only when the apps is in **Classroom** mode. A link on all available **WS** assignments in the **Class Apps** menu for both **Tailored** & **Generic Assignments** are provided through a dropdown list field located at the right side of the text box. Another dropdown list field is also provided to further filter the **Class Assignments** to choose from:  **Tailored**, **Generic** or **Both**. All other features and functions available to **Regular WS** is also available here.  
| |
| | <a name="Letter"></a> **Letter Scope**  ||[#957](https://github.com/LearningStewards/ML/issues/957) [#1032](https://github.com/LearningStewards/ML/issues/1032) [#1142](https://github.com/LearningStewards/ML/issues/1142)
<ul><li>[x] </li> | **B-5**)<br> To access, click the **`A`** Letter Scope button located at the upper left corner of the **Stewards WS** landing page.| <a href="#F.5">**F.5**</a>
<ul><li>[x] </li> | **B-6**)<br> In the **Letter Scope** page, the alphabet placed at the bottom, is clickable per letter. Once a letter is selected, all available pcue strings for that letter existing in the word source will be loaded. This will be grouped in three at the most depending on the available pcue of the selected letter. <br> <br> _The first group from left are composed of individual pcue:<br>_(1) Bold/Alpha (**LN**), <br>(2) Black/Common <br>(3) Gray/Silent (**SL**) and <br>(4)SCHWA/Smaller. <br> <br> _At the middle are also individual pcues:<br>_ (1) Similar/Stretched-Scrunched-Rotated (**ALT-SIMILAR**) and <br>(2) Dissimilar/Elevated-Lowered (**ALT-DISCRETE**). <br> <br> _At the right side are grouped letters:<br>_ (1) Combinations, <br>(2) Blends and <br>(3) Specially Grouped Letters <br> <br> Selecting one of these pcue strings will load a maximum  of four (**4**) sample words and pictures for that pcue depending on the availability in its word source.| <a href="#F.5">**F.5**</a>
| |
| | <a name="SWC"></a> **Sample Words Sources**
<ul><li>[x] </li> | **B-7**)<br> These are the **Sample Word Sources** when the entire app is in **Regular Mode** (non-Classroom): <br> <br> **a.)** _words with picture and assigned to a **Word List**_ for **Regular WS**, **Word List mode** and **Assignment mode** where **Vocabulary Source** (_located in `Settings` >> `Classroom Setup`_) is set to Word List  <br><br> b.) _K Word Lists_ for **Letter Scope**  ||**WS Assignments** <br> [#730](https://github.com/LearningStewards/ML/issues/730) [#864](https://github.com/LearningStewards/ML/issues/864) [#981](https://github.com/LearningStewards/ML/issues/981) <br> **Manual Mode** <br> [#931](https://github.com/LearningStewards/ML/issues/931) <br> **Letter Mode** <br> [#957](https://github.com/LearningStewards/ML/issues/957) [#1032](https://github.com/LearningStewards/ML/issues/1032) [#1035](https://github.com/LearningStewards/ML/issues/1035)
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
|<ul><li>[X] </li> | **C-2**)<br> There are two (**2**) types of **WS Assignments**: <br> <br> A **Tailored WS Assignment** - is intended only for a specific student or class. On going assessment can be interrupted and relaunched. Only the remaining unassessed and skipped words will be loaded on the succeeding access to the interrupted assignment. Once all words in the assignment were answered properly, it will be locked and can't be run again in WS. <br> <br> A **Generic WS Assignment** on the other hand can be retaken irregardless of the number of instances it is used and its student/class. Right after clicking the `Start` button in the **Actions** column, a dropdown list of students/classes will be provided.| <a href="#F.11">**F.11**</a> | [#981](https://github.com/LearningStewards/ML/issues/981), [#934](https://github.com/LearningStewards/ML/issues/934)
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
<ul><li>[X] </li>| In the **Students Dashboard** (**`Students` >> `Dashboard` >> within the following column: `SWS` - `SWME` - `Reading` - `Generic` -&- `Snaps-Density`**). <br><br> All misread words of a selected entry, if there's any, will form a WS assignment after clicking the `Create WS Assignment` button. Assignments generated from here is for the individual student only. | <a href="#F.9">**F.9**</a>, <a href="#F.10">**F.10**</a>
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
<ul><li>[X] </li>| **D-3**)<br> **Lite Users** page in the **ML Settings** menu (_available for **Super Admin** (_**SA**_) only_) holds the list of guest users of **ML Lite** and their data. The following are the current types of users in the mini apps: <br><br> <dl> <dd> **Teacher** <br> The following buttons are available under **Actions** column for this type of users: `Make Autonomous`, `Edit` and `Delete` <br> Unique functions available for this type of users are: <br> &nbsp;&nbsp; - adding students through the Students menu <br> &nbsp;&nbsp; - adding class and enlisting student/s to it <br> &nbsp;&nbsp; - availability of the **VA Index** page <br> &nbsp;&nbsp; - these **WS** and **LS** settings in `Preferences` are available for this user type <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Letter Sound Button <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Start Pcued <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Instructor Mode <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Blink Duration <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ESL Mode & <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primary Language <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Word Scope Source (Generic, Student or Class) <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Show Only Last Changed Pcue <br> &nbsp;&nbsp; - the following WS & LS features are available only for Teachers: <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; availability of Chevron Arrows <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; pressing of keyboards letter **`O`** key for pcue statistics </dd> <br><br> <dd> **Students** <br> This type of users is assigned to a specific **Teacher** and can be added to a class <br> **Students** can be added in two ways, through the **Lite Users** page in the SA Settings menu or the **`Students`** menu of a guest **Teacher** <br> The following info are needed to add a guest Student <br> &nbsp;&nbsp; - It has only these very limited options available in the `Preferences` page: <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Start Pcued <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ESL Mode & <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primary Language </dd> <br><br> <dd> **Autonomous** <br> This type of user is not assigned to any **Teacher**
| | 
| | <a name="pref"></a>  **Preferences** 
<ul><li>[X] </li>| **D-3**)<br> 


Clicking the **`Preferences`** button located at the upper left corner of the **Mini App** main page, will load the **Preferences** page. The following can be set in this page: <br> <br> <dl> <dd> **`Letter Sound Button`** <br>selecting this will set the Audio button in line with the lower display Letter boxes to be turned on by default. The said button can still be turned off if wanted. </dd> <br> <dl> <dd> **`Start Pcued`** <br> when selected, words for assessment will be automatically pcued upon loading. </dd> <br> <dl> <dd> **`Instructor Mode`** <br> this will enable (if selected) or disable (deselected) the upper **Chevron Arrow**. </dd> <br> <dl> <dd> **`ESL Mode`** <br> this will enable (if selected) or disable (deselected) the **`Translate`** button and **`Primary Language`** dropdown list. The latter is located also in the **Mini App Preferences** page. **`Translate`** button caption is dependent on the language selected from the dropdown list. </dd> <br>
| |**D-5**)<br> Due to the additional buttons (**`Preferences`** and **`Translate`**) in the **Mini Apps**, **`X`** button is removed and **`A` Letter Mode** is transferred to its place in the lower left corner of the page. **`Translate`** button is placed in the middle-left side of the main **Mini App** page.
| |**D-6**)<br> Pcue filter options are available only in the **Mini App _/word_scope_app_** page.
| |**D-7**)<br> Please refer to <a href="#A"> **General Functions** </a> and <a href="#B"> **WS Exercises in Stewards Menu** </a> for other features or uses available.<br>

<br> <br>
<br> <br>

<a name="E"></a>  E. Outstanding Updates/Issues/bugs | Issue #
----- |  -------------
| 
|<a name="Feature"></a> **Feature Updates**
| Implement Inter-Operations Between LS and WS|[#2266](https://github.com/LearningStewards/ML/issues/2266)
| Display Current User And Allow Logout|[#2265](https://github.com/LearningStewards/ML/issues/2265)
| Remove Preferences from PWS Landing Page|[#2259](https://github.com/LearningStewards/ML/issues/2259)
| Optimize WS By Saving Translate Word Translation Saved Statically|[#2160](https://github.com/LearningStewards/ML/issues/2160)
| Manage Menu Item to Display As An Overlay of Links|[#2156](https://github.com/LearningStewards/ML/issues/2156)
| Support Hyphen And Space|[#2153](https://github.com/LearningStewards/ML/issues/2153)
| Add Reset Defaults Button|[#2151](https://github.com/LearningStewards/ML/issues/2151)
| Indicate Incorrect Patterns in Letter Box|[#1895](https://github.com/LearningStewards/ML/issues/1895)(backlog)
| Show Hover Hints on All Items Under Preferences|[#1815](https://github.com/LearningStewards/ML/issues/1815)
| Create UI Buttons for Refreshing the Various Cache for Word Scope |[#1383](https://github.com/LearningStewards/ML/issues/1383)
| Restructure WS Assignments to Separate The Assignment From Results |[#1361](https://github.com/LearningStewards/ML/issues/1361)
| Create a Setting to Configure Pcue Pattern Order of Letters in Steward Word Scope |[#1021](https://github.com/LearningStewards/ML/issues/1021)
| 
| <a name="Bugs"></a>  **Issues/Bugs**
| Fix Console Error When Running WS|[#2262](https://github.com/LearningStewards/ML/issues/2262)
| Investigate/Fix Incorrect Pcue Display of Sample Words|[#2249](https://github.com/LearningStewards/ML/issues/2249)
| Fix/Investigate WS Bugs in TRA Org|[#2240](https://github.com/LearningStewards/ML/issues/2240)
| Show Class Option In The Preferences Word Scope Source Options|[#2205](https://github.com/LearningStewards/ML/issues/2205)
| Fix/Investigate Test Button Being Replaced By An Unlock Button In Regular ML App|[#2179](https://github.com/LearningStewards/ML/issues/2179)
| Fix WS Missing Sample Words Audio in RCA Tablet|[#2137](https://github.com/LearningStewards/ML/issues/2137)
| Pinpoint Bottlenecks in PWS|[#2092](https://github.com/LearningStewards/ML/issues/2092)
| Investigate Broken Sound in iOS|[#1974](https://github.com/LearningStewards/ML/issues/1974)
| Audio Doesn't Play On The First Few Clicks In WS When Using IOS Devices And RCA Tablet |[#1798](https://github.com/LearningStewards/ML/issues/1798)
| Fix Pcue Issues in Word Scope |[#1792](https://github.com/LearningStewards/ML/issues/1792)
| Investigate/Fix Primary Language Setting Does Not Save in iOS Devices |[#1762](https://github.com/LearningStewards/ML/issues/1762)
| Investigate Why PWS Full Screen is Not Working in Iphone 6+ |[#1752](https://github.com/LearningStewards/ML/issues/1752)
| Fix Bug on Loading of Words in Student WS |[#1066](https://github.com/LearningStewards/ML/issues/1066)
| Disable Right Click From Student Word Scope Segmentation View |[#1047](https://github.com/LearningStewards/ML/issues/1047)
| Allow Support for Hyphens in Word Scope |[#920](https://github.com/LearningStewards/ML/issues/920) (backlog)
| Fix Bug on Word Scope Display with Multi Word Sample |[#919](https://github.com/LearningStewards/ML/issues/919) (backlog)


<br> <br>
<br> <br>

<a name="F"></a>  F. Applied Features and Resolved Issues/Bugs | Issue #
 ----- |  -------------
| 
|<a name="Feature"></a> **Feature Updates**
| Remove Auto-Trigger Full Screen On Pressing Run Button |[#2152](https://github.com/LearningStewards/ML/issues/2152)
| Set Letter Mode Sound Button to On by Default in PWS |[#1936](https://github.com/LearningStewards/ML/issues/1936)
| Indicate Incorrect Patterns in Letter Box |[#1895](https://github.com/LearningStewards/ML/issues/1895)
| Preload WS Data in Background Processes |[#1892](https://github.com/LearningStewards/ML/issues/1892)
| Optmize Speed Of Loading /pws Page After Hitting The VA Page `X` Button |[#1876](https://github.com/LearningStewards/ML/issues/1876)
| Add Button From WS Screen to Immediately Start VA When Logged as Student |[#1874](https://github.com/LearningStewards/ML/issues/1874)
| Allow Teachers to Save VA Settings for a Student |[#1843](https://github.com/LearningStewards/ML/issues/1843)
| Show Hover Hints on All Items Under Preferences |[#1815](https://github.com/LearningStewards/ML/issues/1815)
| Auto-Condition WS to Student ASW When User is a Lite Student |[#1799](https://github.com/LearningStewards/ML/issues/1799)
| Implement Additional Logic With Lite WS Samples |[#1795](https://github.com/LearningStewards/ML/issues/1795)
| Add WS Source Preference |[#1789](https://github.com/LearningStewards/ML/issues/1789)
| Auto-Detect Device and Full Screen in PWS |[#1764](https://github.com/LearningStewards/ML/issues/1764)
| Cache Loaded WS Word |[#1761](https://github.com/LearningStewards/ML/issues/1761)
| Apply Changes to Timer Settings in Stewardless Sight Vocabulary Assessor |[#1760](https://github.com/LearningStewards/ML/issues/1760)
| Add Cosmetic Changes to PWS |[#1753](https://github.com/LearningStewards/ML/issues/1753)
| Remove Exclude Filters When Not in Instructor Mode in PWS |[#1742](https://github.com/LearningStewards/ML/issues/1742)
| Open /pws as Public and Ready to Accept Target Word From Text Box |[#1740](https://github.com/LearningStewards/ML/issues/1740)
| Alternate Run and Reset Buttons in PWS |[#1738](https://github.com/LearningStewards/ML/issues/1738)
| Activate Statistics in Instructor Mode |[#1698](https://github.com/LearningStewards/ML/issues/1698)
| Create PWS Preference to Focus Single Pcue Pattern on Samples |[#1697](https://github.com/LearningStewards/ML/issues/1697)
| Stop Auto-Activation of First Letter Box When Switching Segments |[#1696](https://github.com/LearningStewards/ML/issues/1696)
| Get PWS Word List Source Directly From Master Lists |[#1685](https://github.com/LearningStewards/ML/issues/1685)
| Add WS Samples Order Logic |[#1682](https://github.com/LearningStewards/ML/issues/1682)
| Create Setting to Adjust Word Scope Blink Rate |[#1679](https://github.com/LearningStewards/ML/issues/1679)
| Stop All Audio When the Skip/Previous Button is Pressed |[#1645](https://github.com/LearningStewards/ML/issues/1645)
| Make All Pcue Pattern Movement Controls Respect Letter-Audio Button |[#1644](https://github.com/LearningStewards/ML/issues/1644)
| Change Highlighting Style of Word Segment |[#1643](https://github.com/LearningStewards/ML/issues/1643)
| Add Segment Sound Out Audio Button |[#1642](https://github.com/LearningStewards/ML/issues/1642)
| Create a New WS Setting to Set the Time Delay Between Playing Stitched Sound And Word Audio Recording |[#1641](https://github.com/LearningStewards/ML/issues/1641)
| Implement Locking/Unlocking When Start Pcued Preference is On |[#1635](https://github.com/LearningStewards/ML/issues/1635)
| Add Instructor Mode Blink Duration Setting |[#1626](https://github.com/LearningStewards/ML/issues/1626)
| Center-align Audio Buttons Relative to the Test Button |[#1604](https://github.com/LearningStewards/ML/issues/1604)
| Implement Instructor Mode in Letter Mode |[#1603](https://github.com/LearningStewards/ML/issues/1603)
| Remove Public Audio Switch in WS Settings |[#1602](https://github.com/LearningStewards/ML/issues/1602)
| Play Word Sound After Pcue-stitched Audio Sound Play |[#1601](https://github.com/LearningStewards/ML/issues/1601)
| Experiment Blinking Selected Letter in WS |[#1600](https://github.com/LearningStewards/ML/issues/1600)
| Remove Redundant Word Scope Setting Names |[#1599](https://github.com/LearningStewards/ML/issues/1599)
| Add ESL Switch in WS User Preferences |[#1571](https://github.com/LearningStewards/ML/issues/1571)
| Pre-load Translation Value to Avoid Delay |[#1570](https://github.com/LearningStewards/ML/issues/1570)
| Create a New Preference to Control The Initial Setting of Pcue Letter Sound Button |[#1569](https://github.com/LearningStewards/ML/issues/1569)
| Restore assets/js/angular/services/word-scope-app.js in dev |[#1563](https://github.com/LearningStewards/ML/issues/1563)
| Create Word Translation Overlay in Public Word Scope |[#1555](https://github.com/LearningStewards/ML/issues/1555)
| Create Guest User Preferences Page |[#1554](https://github.com/LearningStewards/ML/issues/1554)
| Change Public Word Scope's HTML Page Title |[#1552](https://github.com/LearningStewards/ML/issues/1552)
| Add New WS Setting for Silent Pcue Pattern |[#1546](https://github.com/LearningStewards/ML/issues/1546)
| Add ESL Mode to Public Word Scope |[#1545](https://github.com/LearningStewards/ML/issues/1545)
| Add Play Sound Button For WS Letter Boxes |[#1544](https://github.com/LearningStewards/ML/issues/1544)
| Add Visual Appearance Sequencing to 'Play Word Sound' in Regular WS |[#1543](https://github.com/LearningStewards/ML/issues/1543)
|Make Word Scope Settings a Super Admin Only Feature |[#1511](https://github.com/LearningStewards/ML/issues/1511)
| Create Interface for Configuring Word Scope Settings |[#1482](https://github.com/LearningStewards/ML/issues/1482)
|Allow Regular WS Target Word Pattern State Audio To Be Played |[#1477](https://github.com/LearningStewards/ML/issues/1477)
|Add Another Button to Letter Mode That Displays and Says Each Sample Sequentially. |[#1468](https://github.com/LearningStewards/ML/issues/1468)
| Add Pcue Sound Switch to WS Letter Mode |[#1467](https://github.com/LearningStewards/ML/issues/1467)
| Make Word Scope Sample Picture Play the Sound When Clicked |[#1454](https://github.com/LearningStewards/ML/issues/1454)
| Exempt Public-facing Pages From Organization Selection |[#1450](https://github.com/LearningStewards/ML/issues/1450)
| Make sure to exclude pcue options that don't have picture samples in Public Facing WS App|[#1431](https://github.com/LearningStewards/ML/issues/1431)
| Add Letter Mode and Manual Mode to Public-Facing WS Target in URL |[#1427](https://github.com/LearningStewards/ML/issues/1427)
| Support Apostrophes in WS|[#1411](https://github.com/LearningStewards/ML/issues/1411)
|Add Link to WS From Word Pop-up in Reading App |[#1409](https://github.com/LearningStewards/ML/issues/1409)
| Modify WS Runner to Accept a Word From the URL |[#1408](https://github.com/LearningStewards/ML/issues/1408)
| Overlay Word Scope With Statistics When a Designated Key is Pressed |[#1396](https://github.com/LearningStewards/ML/issues/1396)
| Auto-rebuild WS-affected Cache When a Word is Modified |[#1387](https://github.com/LearningStewards/ML/issues/1387)
| Adjust WS to use data from user student/class ASWS |[#1381](https://github.com/LearningStewards/ML/issues/1381)
| Create Public-facing Word Scope Manual and Letter Modes |[#1375](https://github.com/LearningStewards/ML/issues/1375)
| Apply Steward Word Scope UI Changes |[#1327](https://github.com/LearningStewards/ML/issues/1327)
| Cache WS Letter Mode in Regular Mode |[#1322](https://github.com/LearningStewards/ML/issues/1322)
| Remove View Button When Running Steward WS Classroom Assignment Mode |[#1321](https://github.com/LearningStewards/ML/issues/1321)
| Exclude Words From Being WS Sample |[#1298](https://github.com/LearningStewards/ML/issues/1298)
| Distribute Samples to Get the Highest Coverage in Classroom Word Scope |[#1296](https://github.com/LearningStewards/ML/issues/1296)
| Apply WSAC Pcue Options Changes |[#1278](https://github.com/LearningStewards/ML/issues/1278)
| Apply UI Changes to WS Assignment Creator |[#1268](https://github.com/LearningStewards/ML/issues/1268)
| Cache Letter Mode Pcue String in Classroom Mode From Source ASWs |[#1267](https://github.com/LearningStewards/ML/issues/1267)
| Change Logic To Use All Words From All Students in The Class to Generate Letter String for Letter Mode |[#1259](https://github.com/LearningStewards/ML/issues/1259)
| Change Logic For Using Class ASWs as Sample Words in Word Scope |[#1254](https://github.com/LearningStewards/ML/issues/1254)
| Contain.Launching of WS Classroom Assignment Inside Word Scope |[#1232](https://github.com/LearningStewards/ML/issues/1232)
| Create Links to Different WS Features When in Classroom Mode |[#1202](https://github.com/LearningStewards/ML/issues/1202)
| Add Generate PDF Check Box and Change Some Text in Word Scope Assignment Creator|[#1161](https://github.com/LearningStewards/ML/issues/1161)
| Implement Classroom Mode in Steward Word Scope Letter Mode|[#1142](https://github.com/LearningStewards/ML/issues/1142)
| Implement Classroom WS Assignments|[#1141](https://github.com/LearningStewards/ML/issues/1141)
| Implement Classroom Mode|[#1140](https://github.com/LearningStewards/ML/issues/1140)
| Create Classroom Word Scope|[#1139](https://github.com/LearningStewards/ML/issues/1139)
| Auto-size Letter Boxes in WS To Not Overlap With 'Test' or 'X' Buttons |[#1121](https://github.com/LearningStewards/ML/issues/1121)
| Apply Word Scope Changes |[#1116](https://github.com/LearningStewards/ML/issues/1116)
| Cache Letter Mode Results |[#1075](https://github.com/LearningStewards/ML/issues/1075)
| Make Sure Only Group Patterns With The Same Spelling Are Red Underlined |[#1074](https://github.com/LearningStewards/ML/issues/1074)
| Adjust Letter Mode Layout in 1024x768 Resolution|[#1073](https://github.com/LearningStewards/ML/issues/1073)
| Background next word in Steward WS|[#1067](https://github.com/LearningStewards/ML/issues/1067)
| Add Letter Mode to Student Word Scope |[#1051](https://github.com/LearningStewards/ML/issues/1051)
| Compress Word Images Upon Upload |[#1040](https://github.com/LearningStewards/ML/issues/1040)
| Request From Background Next Word Data in Word Scope |[#1039](https://github.com/LearningStewards/ML/issues/1039)
| Allow The Tab Keyboard Key to Change Letter Focus And Cycle Through All Letter Boxes in Word Scope |[#1038](https://github.com/LearningStewards/ML/issues/1038)
| Allow Left And Right Keyboard Arrows to Cycle Through a Focused Letter in Word Scope |[#1037](https://github.com/LearningStewards/ML/issues/1037)
| Allow Letter Boxes to be Clickable in Word Scope to Cycle Through Pcue Patterns |[#1036](https://github.com/LearningStewards/ML/issues/1036)
| Restrict Word Samples to K Lists in Steward Word Scope Letter Mode |[#1035](https://github.com/LearningStewards/ML/issues/1035)
| Disable Right Click From Student Word Scope |[#1034](https://github.com/LearningStewards/ML/issues/1034)
| Change Letter Mode in Steward Word Scope |[#1032](https://github.com/LearningStewards/ML/issues/1032)
| Create a Red Underline For Groups That Are Neither Blends or Combines |[#1030](https://github.com/LearningStewards/ML/issues/1030)
| Allow Pcue styling inside BL/CL grouping regardless of individual Pcue filters |[#1027](https://github.com/LearningStewards/ML/issues/1027)
| Change Rules for Naming Word Scope Assignments |[#997](https://github.com/LearningStewards/ML/issues/997)
| Exclude Survey Answers With an Invalid POS and Have No Picture as Word Scope Sample |[#992](https://github.com/LearningStewards/ML/issues/992)
| Enable Delete Button for Generic Word Scope Assignments |[#988](https://github.com/LearningStewards/ML/issues/988)
| Apply Layout Changes to Steward Word Scope |[#982](https://github.com/LearningStewards/ML/issues/982)
| Associate Student When Running a Generic Word Scope Assignment |[#981](https://github.com/LearningStewards/ML/issues/981)
| Create Temp WS Assignment Creator From Generic List _(Update: Abandoned in favor of #929 and #934)_ |[#974](https://github.com/LearningStewards/ML/issues/974)
| Create an Alphabet for Word Scope _(Closing this one in favor of #957)_ |[#958](https://github.com/LearningStewards/ML/issues/981)
| Add Letter Mode to Steward Word Scope |[#957](https://github.com/LearningStewards/ML/issues/957)
| Create Generic Word Scope Assignment Creator |[#934](https://github.com/LearningStewards/ML/issues/934)
| Allow Manual Word Scope to Display Sample Words |[#931](https://github.com/LearningStewards/ML/issues/931)
| Allow Word Scope Assignment Creator to Accept a Word List |[#929](https://github.com/LearningStewards/ML/issues/929)
| Create Word Scope for Classroom |[#916](https://github.com/LearningStewards/ML/issues/916)
| Implement Batch Loading of Results Words in Word Scope Using Batch API |[#864](https://github.com/LearningStewards/ML/issues/864)
| Change Error Messages in Word Scope |[#744](https://github.com/LearningStewards/ML/issues/744)
| Modify Word Scope to Display Sample Picture Known Words |[#730](https://github.com/LearningStewards/ML/issues/730)
| Rules for Word Scope |[#638](https://github.com/LearningStewards/ML/issues/638)
| Add student error feedback to WS Test mode |[#551](https://github.com/LearningStewards/ML/issues/551)
| Add HINT mode to Word Scope (manual and full) |[#523](https://github.com/LearningStewards/ML/issues/523)
| Add Steward Manual Mode to Seg-WS |[#503](https://github.com/LearningStewards/ML/issues/503)
| Detect existing assignments in creating WS assignments |[#498](https://github.com/LearningStewards/ML/issues/498)
| Add option to remove SIWs in WSAC |[#497](https://github.com/LearningStewards/ML/issues/497)
| Filter long words in WS if not segmented |[#486](https://github.com/LearningStewards/ML/issues/486)
| Change red "X" to "Try Again" on Seg/WS |[#476](https://github.com/LearningStewards/ML/issues/476)
| Increase the size of buttons on letter blocks |[#471](https://github.com/LearningStewards/ML/issues/471)
| Add Close, Previous and Skip buttons to WS |[#470](https://github.com/LearningStewards/ML/issues/470)
| ARemember skipped words in WS _(refer to #439)_ |[#469](https://github.com/LearningStewards/ML/issues/469)
| Update Layout of WS |[#442](https://github.com/LearningStewards/ML/issues/442)
| Add segmentation front end process to WS |[#439](https://github.com/LearningStewards/ML/issues/439)
| Build Word Scope Assignment Creator (WSAC) |[#430](https://github.com/LearningStewards/ML/issues/430)
| Implement Word Scope Quiz |[#426](https://github.com/LearningStewards/ML/issues/426)
| Complete Word Scope (WS) Next Phase |[#385](https://github.com/LearningStewards/ML/issues/385)
| Transfer back-end of SB & WS to their own files |[#363](https://github.com/LearningStewards/ML/issues/363)
| Ask ZenHub team if their GitHub issue "sortable / drag & drag" code is open sourced |[#192](https://github.com/LearningStewards/ML/issues/192)
| Add loading gif when accessing Pcue API with Word Scope |[#189](https://github.com/LearningStewards/ML/issues/189)
| Some Pcue variations not displaying correctly in lower word box |[#185](https://github.com/LearningStewards/ML/issues/185)
| Add Core Oral to Word Scope |[#182](https://github.com/LearningStewards/ML/issues/182)
| Create new Core Oral core word classification and make available to modules |[#179](https://github.com/LearningStewards/ML/issues/179)
| Create use case for Word Scope |[#165](https://github.com/LearningStewards/ML/issues/165)
| Define rules for Word Scope |[#164](https://github.com/LearningStewards/ML/issues/164) _In Blocker_
| Create spec for Word Scope |[#139](https://github.com/LearningStewards/ML/issues/139)
| 
| <a name="Bugs"></a>  **Issues/Bugs** 
| Fix Newly Combined Letters Don't Blink |[#1926](https://github.com/LearningStewards/ML/issues/1926)
| Refactor Word Scope |[#1925](https://github.com/LearningStewards/ML/issues/1925)
| Investigate Transition From Regular WS to Letter Mode |[#1917](https://github.com/LearningStewards/ML/issues/1917)
| Fix/Investigate Words Loaded In WS Through The URL Will Initially Open The Text Input Page |[#1908](https://github.com/LearningStewards/ML/issues/1908)
| Fix Missing Combined ENG Audio |[#1894](https://github.com/LearningStewards/ML/issues/1894)
| Fix Persistent Playing Of Sample Words Audio |[#1893](https://github.com/LearningStewards/ML/issues/1893)
| Fix/Investigate The Use Of Homograph Words As Sample Word |[#1884](https://github.com/LearningStewards/ML/issues/1884)
| Fix Bug on Loading PWS |[#1863](https://github.com/LearningStewards/ML/issues/1863)
| Fix Inconsistency Of WS Sample Words Color When Logged As A Steward |[#1873](https://github.com/LearningStewards/ML/issues/1873)
| Fix Missing Word Scope Sample On Combined Letters |[#1848](https://github.com/LearningStewards/ML/issues/1848)
| Fix Persistent Loading Icon When Accessing /pws/ URL |[#1814](https://github.com/LearningStewards/ML/issues/1814)
| Fix Displaced Red Line of Grouped Letters In IOS Devices |[#1797](https://github.com/LearningStewards/ML/issues/1797)
| Fix Letter Box Vertical Jump |[#1775](https://github.com/LearningStewards/ML/issues/1775)
| Investigate Audio Playback Delay in WS |[#1754](https://github.com/LearningStewards/ML/issues/1754)
| Investigate if Getting WS to Full Screen Can Occupy the Entire Device's Screen Real Estate |[#1741](https://github.com/LearningStewards/ML/issues/1741)
| Fix Bug On PWS Regular WS Where Switching On/Off the Chevron Arrow Also Affects The Locked Button |[#1737](https://github.com/LearningStewards/ML/issues/1737)
| Fix Wrong Sound of Grouped Silent O And Rotated R In Letter Mode When Played Individually |[#1736](https://github.com/LearningStewards/ML/issues/1736)
| Fix Removal of Word In The Word List Using The Remove Button Has No Effect In Letter Mode |[#1730](https://github.com/LearningStewards/ML/issues/1730)
| Fix overlapping of sample's audio on Letter Mode |[#1724](https://github.com/LearningStewards/ML/issues/1724)
| Fix Bug When Chevron Arrow And Audio Button For Letter Pcue Sound Are Both Switched On At The Same Time |[#1714](https://github.com/LearningStewards/ML/issues/1714)
| Disable Blinking of Partially Merged Letters |[#1713](https://github.com/LearningStewards/ML/issues/1713)
| Horizontally Align Word Scope Samples |[#1699](https://github.com/LearningStewards/ML/issues/1699)
| Fix Bug Where Target Word Jumps Vertically |[#1695](https://github.com/LearningStewards/ML/issues/1695)
| Fix Word Scope Bugs Relating to Buttons and Tangled Sounds |[#1683](https://github.com/LearningStewards/ML/issues/1683)
| Fix Bug Where Segmented Words Auto-Play Letter Sound |[#1681](https://github.com/LearningStewards/ML/issues/1681)
| Disable Letter Box Controls When It is Being Prepared for Grouping |[#1680](https://github.com/LearningStewards/ML/issues/1680)
| Fix/Investigate Issue on Audio of Some K-List Words With Duplicate Entry in Word Manager Not Playing When Audio Button is Clicked |[#1637](https://github.com/LearningStewards/ML/issues/1637)
| Fix Bug Where Incorrect Letter Patterns Are Not Coloring Orange |[#1629](https://github.com/LearningStewards/ML/issues/1629)
| Fix Letters Improperly Set to SL Pcue is not Turning Orange When Test Button is Clicked |[#1625](https://github.com/LearningStewards/ML/issues/1625)
| Fix/Investigate the Problem Encountered When Running Long Words in the Mini App WS |[#1622](https://github.com/LearningStewards/ML/issues/1622)
| Fix Bug Where Letter Does Not Disappear on Sequential Playing of Letter Patterns |[#1621](https://github.com/LearningStewards/ML/issues/1621)
| Fix Missing Stats Values When Pressing Letter O in the Keyboard While Running Regular WS |[#1618](https://github.com/LearningStewards/ML/issues/1618)
| Fix Bug in Ungrouping Letters in WS |[#1610](https://github.com/LearningStewards/ML/issues/1610)
| Fix Persistent Playing of Audio in the Background After Pressing the Exit Button |[#1609](https://github.com/LearningStewards/ML/issues/1609)
| Fix Bug in WS Where Decoupled Letters No Longer Turns Orange When Test is Pressed |[#1605](https://github.com/LearningStewards/ML/issues/1605)
| Fix Persistent Red Line of Grouped Letters When Audio Button is Played |[#1598](https://github.com/LearningStewards/ML/issues/1598)
| Investigate Trailing # Injected Into the URL After Chrome Extension Auth |[#1590](https://github.com/LearningStewards/ML/issues/1590)
| Make Sure Red Lines Cover Only The Included Letters in Special Grouping |[#1568](https://github.com/LearningStewards/ML/issues/1568)
| Make WS Layout More Responsive |[#1549](https://github.com/LearningStewards/ML/issues/1549)
| Fix Missing Number of Sound Value in Stewards WS |[#1539](https://github.com/LearningStewards/ML/issues/1539)
| Code Clean-up |[#1532](https://github.com/LearningStewards/ML/issues/1532)
| Fix Missing Red Arrow Focus in WS When Grouping Letters |[#1531](https://github.com/LearningStewards/ML/issues/1531)
| Fix PHP Error When Generating WS Assignment for Language Class |[#1530](https://github.com/LearningStewards/ML/issues/1530)
| Fix/Investigate Php Error on WS Assignment Generation (for a Certain Student Only) |[#1523](https://github.com/LearningStewards/ML/issues/1523)
| Test All Pcue Options in Content -> WS |[#1510](https://github.com/LearningStewards/ML/issues/1510)
|Re-position Chevron Arrows in WS |[#1509](https://github.com/LearningStewards/ML/issues/1509)
| Fix Word Scope Settings Bugs |[#1502](https://github.com/LearningStewards/ML/issues/1502)
|Add Friendly Name Field to Word Scope Settings |[#1500](https://github.com/LearningStewards/ML/issues/1500)
| Remove Black Dot At the Left Side of the Letter Mode pages |[#1499](https://github.com/LearningStewards/ML/issues/1499)
|Upgrade WS Audio to New Version of the Library API |[#1498](https://github.com/LearningStewards/ML/issues/1498)
|Run Wordscope on Enter Press |[#1497](https://github.com/LearningStewards/ML/issues/1497)
|Create Switch To Enable/Disable Audio Mode in Public Word Scope |[#1496](https://github.com/LearningStewards/ML/issues/1496)
| Investigate/Fix WS Manual Pcue Filters Problem |[#1490](https://github.com/LearningStewards/ML/issues/1490)
| Fix/Investigate Bug on Running The Word "Heavier" in All Word Scope Exercises|[#1443](https://github.com/LearningStewards/ML/issues/1443)
| Fix Bug on WS Segmentation Always Getting The Right Answer By Hitting Enter|[#1437](https://github.com/LearningStewards/ML/issues/1437)
| Investigate Single Rotated R In Letter Mode |[#1433](https://github.com/LearningStewards/ML/issues/1433)
| Investigate/Fix Unnecessarily Small Pcue Strings of Letter O and R in Stewards WS Letter Mode |[#1432](https://github.com/LearningStewards/ML/issues/1432)
| Fix bug on saving WS assignments from Student's Dashboard |[#1391](https://github.com/LearningStewards/ML/issues/1391)
| Fix Misaligned Arrows in Word Scope |[#1372](https://github.com/LearningStewards/ML/issues/1372)
| Fix Bug on Missing Skip and Previous Buttons in Students/Classroom Apps |[#1357](https://github.com/LearningStewards/ML/issues/1357)
| Fix Bug on Classroom Generic WS Assignment |[#1337](https://github.com/LearningStewards/ML/issues/1337)
| Missing Letter B common PCUE in the Letter Mode PCUE String |[#1328](https://github.com/LearningStewards/ML/issues/1328)
| Fix Bug Related to The Use of `CTRL` + `X` While in Steward WS |[#1324](https://github.com/LearningStewards/ML/issues/1324)
| Fix Problem with WS Sample Not Displaying Image|[#1312](https://github.com/LearningStewards/ML/issues/1312)
| Fix Letter Mode Not Loading in Non-classroom Mode |[#1311](https://github.com/LearningStewards/ML/issues/1311)
| Fix Letter Mode Error |[#1258](https://github.com/LearningStewards/ML/issues/1258)
| Fix Loading Error of All WS in the Classroom Mode (in Live only |[#1195](https://github.com/LearningStewards/ML/issues/1195)
| Remove "Enable Classroom Mode" Switch When Starting a Generic WS Assignment (in Live only) |[#1191](https://github.com/LearningStewards/ML/issues/1191)
| Fix Bug Where Selecting a Classroom Results in an Error |[#1190](https://github.com/LearningStewards/ML/issues/1190)
| Fix Bug on Combined Letters Missing Sample Words in WS When the First Letter is Capitalized|[#1167](https://github.com/LearningStewards/ML/issues/1167)
| Fix Loading Issues in WS When Using a Long Monosyllabic Word |[#1157](https://github.com/LearningStewards/ML/issues/1157)
| Fix bug on Word Scope arrow focus|[#1136](https://github.com/LearningStewards/ML/issues/1136)
| Restore X (Close) Button in Steward Word Scope Setup Page|[#1134](https://github.com/LearningStewards/ML/issues/1134)
| Bug in letter group logic in WS|[#1133](https://github.com/LearningStewards/ML/issues/1133)
| Fix Blank Page Output When Running WS In Both Students & Stewards Menu |[#1125](https://github.com/LearningStewards/ML/issues/1125)
| Fix Bug on Transferring Letter Box Focus Even If a Drag Operation is Not Completed |[#1115](https://github.com/LearningStewards/ML/issues/1115)
| Fix Bug on Missing Focused Letter Red Arrow on WS Sample Words (Staging Only) |[#1113](https://github.com/LearningStewards/ML/issues/1113)
| Fix bug with previous word's letter boxes showing up in previous/next clicks |[#1111](https://github.com/LearningStewards/ML/issues/1111)
| Fix Clear Screen Error When Loading Multi-Syllable Words In Generic WS |[#1106](https://github.com/LearningStewards/ML/issues/1106)
| Missing Picture Samples For Combine/Blend/Specially Grouped Letters in WS |[#1105](https://github.com/LearningStewards/ML/issues/1105)
| Fix WS Error That Appears After A Quick Multiple Click On Skip And Previous Buttons |[#1104](https://github.com/LearningStewards/ML/issues/1104)
| Fix Bug on WS Segmentation View Where Done Words are Repeated Again |[#1082](https://github.com/LearningStewards/ML/issues/1082)
| Repoint WS Sample Word Images to the Smaller Version |[#1081](https://github.com/LearningStewards/ML/issues/1081)
| Investigate Omitted Words From Generic Lists in Word Scope |[#1033](https://github.com/LearningStewards/ML/issues/1033)
| Fix Bug on WS Lower Display - Not Turning Red When Dragged to a Properly Combined Letters |[#1025](https://github.com/LearningStewards/ML/issues/1025)
| Fix Disabled Grade Field in Word Scope Assignment |[#1000](https://github.com/LearningStewards/ML/issues/1000)
| Investigate/Fix a Letter Being Part of More Than One Pcue Pattern |[#996](https://github.com/LearningStewards/ML/issues/996)
| Fix Bug With Generic Word Scope Assignments |[#993](https://github.com/LearningStewards/ML/issues/993)
| Fix WS Bug on Sample Picture Not Loading |[#939](https://github.com/LearningStewards/ML/issues/939)
| Fix Word Scope Assignment Bug on Combining Letters |[#892](https://github.com/LearningStewards/ML/issues/892)
| Test New API for Word Scope that Supports Pcue Subtypes |[#886](https://github.com/LearningStewards/ML/issues/886)
| Fix Issues on Word Scope Upgrade |[#884](https://github.com/LearningStewards/ML/issues/884)
| Fix Word Scope Bug Where Letters are Cut Off |[#822](https://github.com/LearningStewards/ML/issues/822)
| Fix code conflict on Student Exercises |[#314](https://github.com/LearningStewards/ML/issues/314)
<br><br>
<br><br>

<a name="G"></a> G. Screenshots |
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
| <a name="F.6"></a>  **F.6**
| 
| <a name="F.7"></a>  **F.7**
| 
| <a name="F.8"></a>  **F.8**
| 
| <a name="F.9"></a>  **F.9**
| 
| <a name="F.10"></a>  **F.10**
| 
| <a name="F.11"></a>  **F.11**
| 
| <a name="F.12"></a>  **F.12**
| 
| <a name="F.13"></a>  **F.13**
| 
| <a name="F.14"></a>  **F.14**
| 