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

|Acronym|Definition|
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
