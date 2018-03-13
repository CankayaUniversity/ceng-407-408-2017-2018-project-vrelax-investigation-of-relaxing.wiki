                    VRelax: Investigation of Relaxing Test Plan Document
                                 Görkem Narinoğlu & Umut Efiloğlu
                    c1411041@student.cankaya.edu.tr, c1311016@student.cankaya.edu.tr

Table of Contents
=================

1. [INTRODUCTION](#1-introduction)    

   1.1. [Version Control](#11-version-control)    
   
   1.2. [Overview](#12-overview)  
 
   1.3. [Scope](#13-scope)  
 
   1.4. [Terminology](#14-terminology)  

2. [FEATURES TO BE TESTED](#2-features-to-be-tested)
  
   2.1. [Graphical User Interface (GUI)](#21-class-diagram)  
 
   2.2. [Voice Stress Analysis Structure (VSAS)](#22-architecture-design-of-vrelax)  
      
   2.3. [Seaside Scenario (SS)](#23-activity-diagram)  

   2.4. [Creek in a Forest Scenario (CFS)](#24-work-load-table)   

3. [FEATURES NOT TO BE TESTED](#3-features-not-to-be-realizations)    

4. [ITEM PASS/FAIL CRITERIA](#4-human-interface-design)

   4.1. [Exit Criteria](#41-exit-criteria)  

5. [REFERENCES](#5-references)   

6. [TEST DESIGN SPECIFICATIONS](#6-test-design-specifications)   

   6.1. [Graphical User Interface (GUI)](#21-class-diagram)  

   1. [Sub features to be tested](#)

   1. [Test Cases](#)
 
   6.2. [Voice Stress Analysis Structure (VSAS)](#22-architecture-design-of-vrelax)  

   1. [Sub features to be tested](#)

   1. [Test Cases](#)
      
   6.3. [Seaside Scenario (SS)](#23-activity-diagram)  

   1. [Sub features to be tested](#)

   1. [Test Cases](#)

   6.4. [Creek in a Forest Scenario (CFS)](#24-work-load-table)   

   1. [Sub features to be tested](#)

   1. [Test Cases](#)

7. [DETAILED TEST CASES](#6-test-design-specifications)   

   7.1. [GUI.STRTVT_BTN](#21-class-diagram)  

   7.2. [GUI.SUSAS_PNL](#21-class-diagram)  

   7.3. [GUI.APLSCEN_BTN.01](#21-class-diagram)  

   7.4. [GUI.APLSCEN_BTN.02](#21-class-diagram)  

   7.5. [GUI.STRS_BAR](#21-class-diagram)  

   7.6. [GUI.CHOSCEN_BTN](#21-class-diagram)  

   7.7. [GUI.STRTSCEN_BTN.01](#21-class-diagram)  

   7.8. [GUI.STRTSCEN_BTN.02](#21-class-diagram)  

   7.9. [GUI.CHNVOL_BTN.01](#21-class-diagram)  

   7.10. [GUI.CHNVOL_BTN.02](#21-class-diagram)  

   7.11. [GUI.EX_BTN](#21-class-diagram)  

   7.12. [GUI.SHWHDE_BTN.01](#21-class-diagram)  

   7.13. [GUI.SHWHDE_BTN.02](#21-class-diagram)  

   7.14. [GUI.EXSCEN_BTN](#21-class-diagram)  

   7.15. [VSAS.V_INPT](#21-class-diagram)  

   7.16. [VSAS.V_ANLYS](#21-class-diagram)  

   7.17. [VSAS.AUTO](#21-class-diagram)  

   7.18. [VSAS.INFO.01](#21-class-diagram)  

   7.19. [VSAS.INFO.02](#21-class-diagram)  

   7.20. [SS.TP_SYS.01](#21-class-diagram)  

   7.21. [SS.TP_SYS.02](#21-class-diagram)  

   7.22. [SS.SFX](#21-class-diagram)  

   7.23. [SS.INTWE.01](#21-class-diagram)  

   7.24. [SS.INTWE.02](#21-class-diagram)  

   7.25. [CFS.TP_SYS.01](#21-class-diagram)  

   7.26. [CFS.TP_SYS.02](#21-class-diagram)  

   7.27. [CFS.SFX](#21-class-diagram)  

   7.28. [CFS.INTWE.01](#21-class-diagram)  

   7.29. [CFS.INTWE.02](#21-class-diagram)  

# 1. INTRODUCTION

## 1.1.  Version Control

|Version No|Description of Changes|Date|
|:-------|:-------|:-------|
|1.0|	First Version	|Mar 13, 2018|

## 1.2. Overview
The usage of VRelax: Investigation of Relaxing under different circumstances and use cases of users called participants that determined in SRS document will be tested. 

## 1.3. Scope
This documents purpose is to ensure use cases with different circumstances work without any error. This document also covers test design specifications and the test cases of test plan.

## 1.4 Terminology

|**Acronym**|**Definition**|
|:-------|:-------|
|GUI|Graphical User Interface|
|VSAS|Voice Stress Analysis Structure|
|SS|Seaside Scenario|
|CFS|Creek in a Forest Scenario|

# 2. FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.

## 2.1. Graphical User Interface (GUI)
To make transitions between menus and different functionalities, graphical user interface components are used. There are four sub-system for GUI to test out which the GUI components reside in Main Menu, Seaside Scenario, Creek in a Forest Scenario and Voice Stress Analysis Tool. Every sub-system also includes smaller parts. Testing GUI parts will include interface functions, panels, texts and bars, buttons, etc.
## 2.2. Voice Stress Analysis Structure (VSAS)
This part includes test plan and test cases of Voice Stress Analysis Structure. This structure is one of the most important parts of the project because it is based on this structure. Testing of this structure includes reading voice input, analyzing voice and prompts.
## 2.3. Seaside Scenario (SS)
This part includes test plan and test cases of first scenario which is Seaside Scenario. In this scenario, participant shall explore the beach and interact with the created environment. Testing of this feature includes interaction functions, ambiance and sound effects and movement mechanics.
## 2.4. Creek in a Forest Scenario (CFS)
This part includes test plan and test cases of second scenario which is Creek in a Forest Scenario. In this scenario, participant shall explore the forest and interact with the created environment. Testing of this feature includes interaction functions, ambiance and sound effects and movement mechanics.
# 3. FEATURES NOT TO BE TESTED
We won’t be including testing of graphics and platform related cases like integrity of graphics and unity of textures, correct lightning, shadowing and optimization.
# 4. ITEM PASS/FAIL CRITERIA
## 4.1. Exit Criteria  
* 100% of the test cases are executed   
* 95% of the test cases passed   
* All High and Medium Priority test cases passed   
# 5. REFERENCES
<sup>[1]</sup> "SRS Document", GitHub, 2017. [Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-project-vrelax-investigation-of-relaxing/wiki/Software-Requirements-Specification. [Accessed: 02- Mar- 2018].   
<sup>[2]</sup> "SDD Document", GitHub, 2017. [Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-project-vrelax-investigation-of-relaxing/wiki/Software-Design-Document. [Accessed: 02- Mar- 2018].
# 6. TEST DESIGN SPECIFICATIONS
## 6.1. Graphical User Interface (GUI)
### 6.1.1. Sub features to be tested   
**6.1.1.1. Start Voice Test Button (GUI.STRTVT_BTN)**   
Participant shall start voice test with this button. After this button pressed, a panel will be displayed with Database Panel.   

**6.1.1.2. SUSAS Database Words Panel (GUI.SUSAS_PNL)**   
Participant shall read words from the SUSAS Database to analyze voice.
   
**6.1.1.3. Apply Scenario Button (GUI.APLSCEN_BTN)**   
Participant shall apply scenario to start automatically if stress level exceeds the critical interval. 
  
**6.1.1.4. Stress Level Bar (GUI.STRS_BAR)**   
Participant can see stress level with this bar. Bar color turns red or green according to stress level.   

**6.1.1.5. Choose a Scenario Button (GUI.CHOSCEN_BTN)**   
Participant shall choose a scenario with this button. After this button pressed, scenario thumbnails will show up.   

**6.1.1.6. Start Selected Scenario Button (GUI.STRTSCEN_BTN)**   
Participant shall start the selected scenario with this button.   

**6.1.1.7. Change Volume Button (GUI.CHNVOL_BTN)**   
Participant can change the volume level. After pressing the button, volume bar and “+” and “-” buttons will appear to turn up or turn down the volume.   

**6.1.1.8. Exit Button (GUI.EX_BTN)**   
Participant shall exit from the application with this button.   

**6.1.1.9. Show Words / Hide Words Button (GUI.SHWHDE_BTN)**   
Participant shall start voice analysis in the scenarios with showing the words or continue to scenario with hiding words.  
 
**6.1.1.10. Exit from Scenario Button (GUI.EXSCEN_BTN)**   
Participant shall exit from the scenario with this button. Participant will be redirected to main menu.   

### 6.1.2. Test Cases
![](https://image.ibb.co/kMaxNx/GUI_test_case_table.jpg)
## 6.2. Voice Stress Analysis Structure (VSAS)
### 6.2.1. Sub features to be tested
**6.2.1.1. Voice Input (VSAS.V_INPT)**   
Participant will read database words to a microphone and his/her voice will load as an input. Participant shall start speaking as soon as prompts / words show up.   

**6.2.1.2. Voice Analysis (VSAS.V_ANLYS)**   
Voice captured in “Voice Input” sub-feature will be used here to analyze stress amount.  
   
**6.2.1.3. Scenario Start Automation (VSAS.AUTO)**   
After analyzing stress with voice, if stress level exceeds critical interval, applied scenario will start automatically. The participant can change the default scenario to start.      

**6.2.1.4. Inform Participant (VSAS.INFO)**   
After analyzing voice, participant will be informed about his/her stress level both in VSA tool and in scenarios.   
### 6.2.2. Test Cases
![](https://image.ibb.co/ebLLaH/VSAS_test_case_table.jpg)

## 6.3. Seaside Scenario (SS)
### 6.3.1. Sub features to be tested
**6.3.1.1. Teleport-Movement System (SS.TP_SYS)**   
Participant shall teleport to any allowed place to explore environment. Participant can determine where to teleport with indicators.   

**6.3.1.2. Ambient Sound & Effects (SS.SFX)**   
Scenario specific ambient sounds and sound effects will play until the participant exits the scenario or starts VSA tool.   

**6.3.1.3. Interact With the Environment (SS.INTWE)**   
Participant interact with the scenario specific objects and scripted events.
### 6.3.2. Test Cases
![](https://image.ibb.co/jOnNpc/SS_test_case_table.jpg)

## 6.4. Creek in a Forest Scenario (CFS)
## 6.4.1. Sub features to be tested   
**6.4.1.1. Teleport-Movement System (CFS.TP_SYS)**   
Participant shall teleport to any allowed place to explore environment. Participant can determine where to teleport with indicators.   

**6.4.1.2. Ambient Sound & Effects (CFS.SFX)**   
Scenario specific ambient sounds and sound effects will play until the participant exits the scenario or starts VSA tool.   

**6.4.1.3. Interact With the Environment (CFS.INTWE)**   
Participant interact with the scenario specific objects and scripted events.
### 6.4.2. Test Cases
![](https://image.ibb.co/iP4DvH/CFS_test_case_table.jpg)
# 7. DETAILED TEST CASES
## 7.1. GUI.STRTVT_BTN
|||
:-----|:-----
**TC_ID** | GUI.STRTVT_BTN
**Purpose** |Starts Voice Stress Analysis tool with voice test screen correctly.
**Requirements** | 3.2.1
**Priority** | High
**Estimated Time Needed** |	1 Minute
**Dependency** | Application is executed, and main menu is displayed.
**Setup** | Application must be installed.
**Procedure** | [A01] Press “Start Voice Test” button from main menu. 
||[V01] Voice test screen will be displayed on the screen.|
**Cleanup** | Go back to previous page.
## 7.2. GUI.SUSAS_PNL
|||
:--|:---
**TC_ID** | GUI.SUSAS_PNL
**Purpose** | Displays the SUSAS Database words and initatiates voice analysis.
**Requirements** | 3.2.1
**Priority** | High
**Estimated Time Needed** | 2 Minutes
**Dependency** | Selecting “Start Voice Test” button from the main menu.
**Setup** | SUSAS Database wav files scripted and reference words come up.
**Procedure** | [A01] Press “Start Voice Test” button from main menu.
||[V01] Observe that panel comes up with pre-defined SUSAS words.|
**Cleanup** | Go back to previous page.

## 7.3. GUI.APLSCEN_BTN.01
|||
:---|:---
**TC_ID** |	GUI.APLSCEN_BTN.01
**Purpose** | Applies a scenario to automatically start when triggered.
**Requirements** | 3.2.1
**Priority** | Medium
**Estimated Time Needed** | 1 Minute
**Dependency** | Selecting “Start Voice Test” button from the main menu.
**Setup** | Selected scenario prepared.
**Procedure** | [A01] Go to Voice Test Screen.
||[A02] Select a scenario from drop-down list.|
||[A03] Click apply button.|
||[V01] Observe that the selected scenario starts when triggered.|
**Cleanup** | Go back to previous page.

## 7.4. GUI.APLSCEN_BTN.02
|||
:---|:---
**TC_ID** |	GUI.APLSCEN_BTN.02
**Purpose** | Displays available scenarios in a drop-down list to select.
**Requirements** | 3.2.1
**Priority** | Medium
**Estimated Time Needed** | 2 Minutes
**Dependency** | Selecting “Start Voice Test” button from the main menu.
**Setup** | List of scenarios scripted.
**Procedure** | [A01] Go to Voice Test Screen.
|| [A02] Press drop-down list. |
|| [V01] Observe that the available scenarios are listed. |
**Cleanup**	| Go back to previous page.

## 7.5. GUI.STRS_BAR
|||
:---|:---
**TC_ID** | GUI.STRS_BAR
**Purpose** | Shows stress amount of the participant.
**Requirements** | 3.2.1
**Priority** | Medium
**Estimated Time Needed** | 5 Minutes
**Dependency** | Stress is analyzed with the participants voice via reference SUSAS words.
**Setup** | Probability of stress is calculated.
**Procedure** | [A01] Go to Voice Test Screen.
|| [A02] Read database words with a clear voice. |
|| [V01] Observe that stress level in the stress bar. |
**Cleanup**	| Go back to previous page.

## 7.6. GUI.CHOSCEN_BTN
|||
:---|:---
**TC_ID** | GUI.CHOSCEN_BTN
**Purpose** | Starts scenario selection menu.
**Requirements** | 3.2.1
**Priority** | High
**Estimated Time Needed** | 1 Minute
**Dependency** | Application is executed, and main menu is displayed.
**Setup** | Scenario thumbnails and start button loaded.
**Procedure** | [A01] Press “Choose a Scenario” button
|| [V01] Observe that scenario thumbnails for selecting displayed correctly. |
**Cleanup**	| Exit from the application.

## 7.7. GUI.STRTSCEN_BTN.01
|||
:---|:---
**TC_ID** | GUI.STRTSCEN_BTN.01
**Purpose** | Starts selected scenario.
**Requirements** | 3.2.1
**Priority** | Medium
**Estimated Time Needed** | 5 Minutes
**Dependency** | Selecting “Choose a Scenario” button from the main menu.
**Setup** | Selected scenario is scripted.
**Procedure** | [A01] Go to Choose a Scenario menu.
|| [A02] Select a scenario. |
|| [A03] Click Start Selected Scenario button. |
|| [V01] Observe that selected scenario launches correctly. |
**Cleanup**	| Go back to previous page.

## 7.8. GUI.STRTSCEN_BTN.02
|||
:---|:---
**TC_ID** | GUI.STRTSCEN_BTN.02
**Purpose** | Indicator for which scenario is selected.
**Requirements** | 3.2.1
**Priority** | Medium
**Estimated Time Needed** | 1 Minute
**Dependency** | Selecting “Choose a Scenario” button from the main menu.
**Setup** | Thumbnail of selected scenario is updated.
**Procedure** | [A01] Go to Choose a Scenario menu.
|| [A02] Select a scenario. |
|| [V01] Observe that the scenario is selected, and thumbnails border is red. |
**Cleanup**	| Go back to previous page.

## 7.9. GUI.CHNVOL_BTN.01
|||
:---|:---
**TC_ID** | GUI.CHNVOL_BTN.01
**Purpose** | Displays the volume bar.
**Requirements** | 3.2.1
**Priority** | Low
**Estimated Time Needed** | 1 Minute
**Dependency** | Application is executed, and main menu is displayed.
**Setup** | Default volume scripted.
**Procedure** | [A01] Press “Change Volume” button from main menu.
|| [V01] Observe that volume bar appears at the left side of the menu. |
**Cleanup**	| Exit from the application.

## 7.10. GUI.CHNVOL_BTN.02
|||
:---|:---
**TC_ID** | GUI.CHNVOL_BTN.02
**Purpose** | Changes the volume of the application.
**Requirements** | 3.2.1
**Priority** | Low
**Estimated Time Needed** | 1 Minute
**Dependency** | Selecting “Change Volume” button from the scenario.
**Setup** | Application volume changes are updated.
**Procedure** | [A01] Press “+” button to turn up the volume.
|| [V01] Observe that volume is increased, and change is displayed. |
|| [A02] Press “-” button to turn up the volume. |
|| [V02] Observe that volume is decreased, and change is displayed. |
**Cleanup** | Exit from the application.

## 7.11. GUI.EX_BTN
|||
:---|:---
**TC_ID** | GUI.EX_BTN
**Purpose** | Closes the VR application.
**Requirements** | 3.2.1
**Priority** | Low
**Estimated Time Needed** | 1 Minute
**Dependency** | Application is executed, and main menu is displayed.
**Setup** | Exit button is scripted, application closure prepared.
**Procedure** | [A01] Press “Exit” button.
|| [V01] Observe that application closes correctly. |
**Cleanup**	| -

## 7.12. GUI.SHWHDE_BTN.01
|||
:---|:---
**TC_ID** | GUI.SHWHDE_BTN.01
**Purpose** | Show SUSAS words in a scenario and start voice stress analysis.
**Requirements** | 3.2.2 – 3.2.3
**Priority** | High
**Estimated Time Needed** | 5 Minutes
**Dependency** | A scenario is started.
**Setup** | SUSAS Database wav files scripted and reference words come up, VSA tool started.
**Procedure** | [A01] Press “Show Words / Hide Words” while in a scenario.
|| [V01] Observe that VSA starts successfully. |
**Cleanup** | Exit from the scenario or go back to scenario.

## 7.13. GUI.SHWHDE_BTN.02
|||
:---|:---
**TC_ID** | GUI.SHWHDE_BTN.02
**Purpose** | Ends VSA and returns to the opened scenario.
**Requirements** | 3.2.2 – 3.2.3
**Priority** | High
**Estimated Time Needed** | 2 Minutes
**Dependency** | VSA tool is started within a scenario.
**Setup** | Close operations are scripted and opened scenario resumed.
**Procedure** | [A01] Press “Show Words / Hide Words” while VSA runs in a scenario.
|| [A02] Observe that VSA closes correctly and scenario resumes. |
**Cleanup**	| Exit from the scenario.

## 7.14. GUI.EXSCEN_BTN
|||
:---|:---
**TC_ID** | GUI.EXSCEN_BTN
**Purpose** | Exits from the scenario and returns main menu.
**Requirements** | 3.2.2 – 3.2.3
**Priority** | Low
**Estimated Time Needed** | 1 Minute
**Dependency** | A scenario is started.
**Setup** | Exit button is scripted and close operations processed.
**Procedure** | [A01] Press “Exit” button.
|| [V01] Observe that application closes correctly. |
**Cleanup** | -

## 7.15. VSAS.V_INPT
|||
:---|:---
**TC_ID** | VSAS.V_INPT
**Purpose** | Voice input with microphone.
**Requirements** | 3.2.1 - 3.2.2 - 3.2.3
**Priority** | High
**Estimated Time Needed** | 1 – 5 Minutes (According to words and speech speed)
**Dependency** | Voice Stress Analysis is started from the main menu or within a scenario.
**Setup** | Voice input is loaded into VSA.
**Procedure** | [A01] Go to VSA screen.
|| [A02] Read database words with a clear voice. |
|| [V01] Observe that microphone and voice input work as intended. |
**Cleanup** | Go back to previous screen.

## 7.16. VSAS.V_ANLYS
|||
:---|:---
**TC_ID** | VSAS.V_ANLYS
**Purpose** | Analyze stress with voice signals.
**Requirements** | 3.2.1 - 3.2.2 - 3.2.3
**Priority** | High
**Estimated Time Needed** | 5 Minutes
**Dependency** | Starting VSA from the main menu or within a scenario.
**Setup** | VSA algorithms loaded and informations scripted.
**Procedure** | [A01] Go to VSA screen.
|| [A02] Complete stress analysis. |
|| [V01] Observe that voice analysis works and shows the stress amount. |
**Cleanup** | Go back to previous screen.

## 7.17. VSAS.AUTO
|||
:---|:---
**TC_ID** | VSAS.AUTO
**Purpose** | Starts selected scenario automatically by checking stress amount.
**Requirements** | 3.2.1 - 3.2.2 - 3.2.3
**Priority** | Medium
**Estimated Time Needed** | 1 Minute
**Dependency** | Applying a scenario.
**Setup** | Applied scenario is scripted and loaded.
**Procedure** | [A01] Go to VSA screen.
|| [A02] Complete stress analysis. |
|| [V01] Observe that scenario is automatically starts if stress amount exceeds critical level. |
|| [V02] Observe that scenario doesn’t start automatically if participant is not stressed. |
**Cleanup**	| Go to previous screen.

## 7.18. VSAS.INFO.01
|||
:---|:---
**TC_ID** | VSAS.INFO.01
**Purpose** | Informs participant about stress level and initiation of auto start.
**Requirements** | 3.2.1 - 3.2.2 - 3.2.3
**Priority** | Low
**Estimated Time Needed** | 1 Minute
**Dependency** | Completing stress analysis.
**Setup** | Info prompt scripted.
**Procedure** | [A01] Complete stress analysis in VSA tool at main menu.
|| [V01] Observe that participant is informed about stress level. |
|| [V02] Observe that participant is informed about initiation of auto scenario  |
**Cleanup** | Exit from the VSA tool.

## 7.19. VSAS.INFO.02
|||
:---|:---
**TC_ID** | VSAS.INFO.02
**Purpose** | Informs participant in the scenario about stress level and contuniation of scenario.
**Requirements** | 3.2.1 - 3.2.2 - 3.2.3
**Priority** | Low
**Estimated Time Needed** | 1 Minute
**Dependency** | Completing stress analysis in a scenario.
**Setup** | Info prompt scripted.
**Procedure** | [A01] Complete stress analysis in VSA tool at a scenario.
|| [V01] Observe that participant is informed about stress level. |
|| [V02] Observe that participant is informed about continuation of a scenario. |
**Cleanup**	| Go back to previous menu.

## 7.20. SS.TP_SYS.01
|||
:---|:---
**TC_ID** | SS.TP_SYS.01
**Purpose** | Indicates the desired teleport location.
**Requirements** | 3.2.2
**Priority** | High
**Estimated Time Needed** | 1 Minutes
**Dependency** | Starting the Seaside Scenario.
**Setup** | Movement system is scripted and launched.
**Procedure** | [A01] Initiate the scenario.
|| [A02] Hold down the trigger button. |
|| [V01] Observe that the teleport area is indicated. |
**Cleanup** | Releasing the trigger button.

## 7.21. SS.TP_SYS.02
|||
:---|:---
**TC_ID** | SS.TP_SYS.02
**Purpose** | Teleports the participant to a desired location.
**Requirements** | 3.2.2
**Priority** | High
**Estimated Time Needed** | 1 Minutes
**Dependency** | Indicating the teleport location by holding down the trigger button.
**Setup** | Movement system and desired location is scripted.
**Procedure** | [A01] Release the trigger button.
|| [V01] Observe that the participant is teleported as intended. |
**Cleanup** | -

## 7.22. SS.SFX
|||
:---|:---
**TC_ID** | SS.SFX
**Purpose** | Plays the ambient sounds and sound effects.
**Requirements** | 3.2.2
**Priority** | Medium
**Estimated Time Needed** | 2 Minutes
**Dependency** | Starting the Seaside Scenario.
**Setup** | Sound structure is launched.
**Procedure** | [A01] Move around the environment.
|| [V01] Observe that sound effects of sea and wind works correctly. |
**Cleanup** | Exit from the Seaside Scenario.

## 7.23. SS.INTWE.01
|||
:---|:---
**TC_ID** | SS.INTWE.01
**Purpose** | Gets a rock to interact.
**Requirements** | 3.2.2
**Priority** | High
**Estimated Time Needed** | 1 Minute
**Dependency** | Starting the Seaside Scenario.
**Setup** | A rock is scripted.
**Procedure** | [A01] Initiate the scenario.
|| [A02] Press the trackpad button. |
|| [V01] Observe that a rock is obtained. |
**Cleanup**	| Pressing trackpad button again.

## 7.24. SS.INTWE.02
|||
:---|:---
**TC_ID** | SS.INTWE.02
**Purpose** | Throws the rock.
**Requirements** | 3.2.2
**Priority** | High
**Estimated Time Needed** | 1 Minute
**Dependency** | Getting a rock by pressing trackpad button.
**Setup** | Physics of rock are scripted.
**Procedure** | [A01] Aim with your sight.
|| [A02] Press the trackpad button. |
|| [V01] Observe that the rock is thrown. |
**Cleanup**	| -

## 7.25. CFS.TP_SYS.01
|||
:---|:---
**TC_ID** | CFS.TP_SYS.01
**Purpose** | Indicates the desired teleport location.
**Requirements** | 3.2.3
**Priority** | High
**Estimated Time Needed** | 1 Minutes
**Dependency** | Starting the Creek in a Forest Scenario.
**Setup** | Movement system is scripted and launched.
**Procedure** | [A01] Initiate the scenario.
|| [A02] Hold down the trigger button. |
|| [A03] Observe that the teleport area is indicated. |
**Cleanup**	| Releasing the trigger button.

## 7.26. CFS.TP_SYS.02
|||
:---|:---
**TC_ID** | CFS.TP_SYS.02
**Purpose** | Teleports the participant to a desired location.
**Requirements** | 3.2.3
**Priority** | High
**Estimated Time Needed** | 1 Minute
**Dependency** | Indicating the teleport location by holding down the trigger button.
**Setup** | Movement system and desired location is scripted.
**Procedure** | [A01] Release the trigger button.
|| [V01] Observe that the participant is teleported as intended. |
**Cleanup**	| -

## 7.27. CFS.SFX
|||
:---|:---
**TC_ID** | CFS.SFX
**Purpose** | Plays the ambient sounds and sound effects.
**Requirements** | 3.2.3
**Priority** | Medium
**Estimated Time Needed** | 2 Minutes
**Dependency** | Starting the Creek in a Forest Scenario.
**Setup** | Sound structure is launched.
**Procedure** | [A01] Move around the environment.
|| [V01] Observe that sound effects of creek, leaves and eating fruit works correctly. |
**Cleanup**	| Exit from the Creek in a Forest Scenario. 
	
## 7.28. CFS.INTWE.01
|||
:---|:---
**TC_ID** | CFS.INTWE.01
**Purpose** | Collects a fruit to interact.
**Requirements** | 3.2.3
**Priority** | High
**Estimated Time Needed** | 1 Minute
**Dependency** | Starting the Creek in a Forest Scenario.
**Setup** | A fruit is scripted.
**Procedure** | [A01] Initiate the scenario.
|| [A02] Press the trackpad button. |
|| [V01] Observe that a fruit is obtained and removed from tree. |
**Cleanup**	| Pressing trackpad button again.

## 7.29. CFS.INTWE.02
|||
:---|:---
**TC_ID** | CFS.INTWE.02
**Purpose** | Eats the fruit.
**Requirements** | 3.2.3
**Priority** | High
**Estimated Time Needed** | 1 Minute
**Dependency** | Collecting a fruit by pressing trackpad button.
**Setup** | Animations are scripted.
**Procedure** | [A01] Press the trackpad button
|| [A02] Observe that the sound effect is played, and fruit is removed from hand. |
**Cleanup**	| -

