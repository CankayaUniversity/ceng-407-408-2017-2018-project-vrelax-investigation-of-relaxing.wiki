              VRelax: Investigation of Relaxing Software Design Document
                              Görkem Narinoğlu & Umut Efiloğlu
                 c1411041@student.cankaya.edu.tr, c1311016@student.cankaya.edu.tr

Table of Contents
=================

1. [INTRODUCTION](#1-introduction)    

   1.1. [Purpose](#11-purpose)    
   
   1.2. [Scope](#12-scope)  
 
   1.3. [Glossary](#13-glossary)  
 
   1.4. [Overview of the Document](#14-overview-of-the-document)  
 
   1.5. [Motivation](#15-motivation)
  
   1.6. [References](#15-references)

2. [ARCHITECTURE DESIGN](#2-overall-description)
  
   2.1. [todo](#21-product-perspective)  
 
   2.2. [Architecture Design of VRelax](#22-user-characteristic)  
  
      1. [Main Menu](#221-main-menu)

      1. [Seaside Scenario](#221-seaside-scenario)

      1. [Creek in a Forest Scenario](#221-creek-in-a-forest-scenario)      
 
   2.3. [Activity Diagram](#23-activity-diagram)  

3. [USE CASE REALIZATIONS](#3-use-case-realizations)

   3.1. [Brief Description of Block Diagram](#31-brief-description-of-block-diagram)  

      1. [GUI (Graphical User Interface)](#311-user-interfaces)  
      
      1. [Environment](#312-environment)

      1. [Sound](#313-sound)  

      1. [Stress Analysis Structure](#314-stress-analysis-structure)  

      1. [Mechanics](#315-mechanics)  

4. [HUMAN INTERFACE DESIGN](#4-human-interface-design)

   4.1. [Scenario Environment](#41-scenario-environment)  

   4.2. [Overview of Other User Interfaces](#42-overview-of-other-user-interfaces)  

5. [REFERENCES](#5-references)   

6. [APPENDICES](#6-appendices)

## **List of Figures** 
Figure 1: Activity Diagram of VRelax  
Figure 2: Project Components of VRelax  
Figure 3: User Interface of Seaside Scenario*  
Figure 4: User Interface of Creek in a Forest Scenario*  
Figure 5: User Interface of Start Voice Test*  
Figure 6: User Interface of Change Volume*  
Figure 7: User Interface of Start Voice Test*  
Figure 8: User Interface of Choose a Scenario*  

# 1. INTRODUCTION
## 1.1. Purpose  
The purpose of this Software Design Document is providing the details of project titled as “VRelax: Investigation of Relaxing”. This application aims to reduce stress with relaxation scenarios to help consultants comfort themselves easily with experiencing their favorite sights and by recognizing their voice.  

The target audience is people who suffer intense anxiety problem. This issue makes almost impossible to do psychological treatment under stressful conditions, at the same time, it makes so difficult for patient to maintain these intense stressful situations on his own. This project allows psychologists to understand their stressful moments, and patients to relax themselves on their own.  

The purpose of VRelax project is to detect participant’s stress level, and automatically start relaxing scenario. Because of the advanced sense of reality that VR headsets can provide, VRelax can comfort participants more effectively than trying to comfort the participant via talking with him/her. VRelax has two main functions which are “Start Voice Test” and “Start Selected Scenario”. When “Start Voice Test” function is selected, participant shall be redirected to voce test screen to analyze his/her voice via making him/her read the specific words. If participant’s voice is considered as in the critical anxiety level, then -selected or default- relaxing scenario shall start. This auto-transition feature supplies participant/doctor freedom that s/he does not have to manually start relaxing scenario. Moreover; this feature of determining participant’s stress helps doctors to understand patient’s reactions to multiple stimuli. When “Start Selected Scenario” function is selected, participant shall be redirected to selected -or default- scenario. According to selected scenario, participant will be able to interact with the environment with different functional capabilities. In the Seaside Scenario; participant can throw a rock to the sea, show or hide words, teleport to the desired location, and exit from the scenario. In the Creek in a Forest Scenario; participant can collect fruit, show or hide words, teleport to the desired location, and exit from the scenario. These interactions of participant and scenarios make the created world is more real to the participant which makes participant easy to forget the stimulant(stimuli). With this sense of reality, relaxing participant becomes much easier.  

This application will operate on Microsoft Windows and will be exported to HTC Vive as VR application. HTC Vive fully supports Unreal Engine. Moreover; its wide angle and technical specifications give advantage to HTC Vive according to other VR brands.  

For better understanding of this application, this SDD paper include activity diagram, UML diagram, and block diagram.  

## 1.2. Scope
This document is a written description of the design of VRelax: Investigation of Relaxing. It contains all relevant information about designing this application.  

Creating an entire software platform from scratch is a hard work to do. Especially if it is a system that is a 3D environment including different functions. To create a such thing, developers must create models, animations, physics of objects, AI of characters and also, they have to manage memory and threading processes manually. Game engines satisfies these needs to save the developers a huge workload, and project management becomes easier with fewer code writings. It facilitates the production of the game with the easy user interfaces. In our project we chose Unreal Engine<sup>[1]</sup> because it’s an open source program and it can create immersivity beautiful environments with its built-in shadow rendering. It supports C++ programming language, so we will be using those two to create functions, environmental elements and interfaces.  

For 3D models, we will use Blender 3D because it is an open source modeling tool and it has an easy to use interface, it supports rigging, simulation and animation creation<sup>[2]</sup>. We will also use free assets and models from internet as long as models harmonize with the intended environment.  

For creating materials and painting objects to create realistic look we may use substance painter. It is not essential to the project because of a limited time but with substance painter objects could look gorgeous to eyes.   
Coding is a part of our project which we will use C/C++ languages to implement voice stress analysis tool into our scenarios and to do that we will use MATLAB and Visual Studio development tools. We will follow algorithms and techniques and use SUSAS database both mentioned on literature review. Participant will read the shown words in the app (can both be in scenario or voice test sections) to determine stress level. 

Lastly, the VR system which we will be using is HTC Vive. Participants will use dedicated buttons in HTC Vive controller to do some actions. Before implementing the project to VR, we will create a Windows application then export and test it on VR to adjust scale of objects and optimize it to avoid unintended actions.  

## 1.3. Glossary  
|Term |Definition |
| :------- | :------- |
|BLOCK DIAGRAM| Schema that components of the system categorized and shown in blocks|
|HTC VIVE|Head-mounted virtual reality glasses with motion sensors|  
|PARTICIPANT|The user who interacts with the simulation environment. Mostly students in this case|
|SDD|Software Design Document|
|MATLAB|Program to calculate mathematical operations and functions| 
|VIRTUAL ENVIRONMENT (VR)|A realistic and immersive simulation of a three-dimensional environment which the user interacts|  
|GUI|Graphical User Interface | 
|AI|Artificial Intelligence|
## 1.4. Overview of the Document 
The remainder of this document includes five parts. Section 2 is the Architectural Design which describes use cases in terms of conditions and basic sequences and priorities. Also, it contains class diagram of the system to understand variables reside in the system. Additionally, this section includes activity diagram of the entire VRelax application.  

In the Section 3, a block diagram of the system displayed and explained briefly according to systems and sub-systems.  

Section 4 is related to human interface design. In this section, we have shown user interfaces of menus and scenarios. Also, we briefly explained which functions can be accessed in these user interfaces.  

Section 5 is references, and Section 6 is appendices to provide supporting details.

## 1.5. Motivation 
We are two senior students in computer engineering who are interested in serious games. Our aim is to create combination of VR environment and voice analysis process. We both worked on a project called KAYYEN <sup>[3]</sup> which is like a preliminary project to our project and we both have taken the innovative game design course to understand gaming field better. In our internship we have worked on Unity Engine which is another game engine, used Blender and Substance Painter which we will make good use of them. Due to our ability to work on these texturing and modeling tools, we aware of the virtual environment objects which gives us to prepare our work more realistic. From time to time, we will also get support and consultancy from Mebitech which is the proposer company.
## 1.6. References
<sup>[1]</sup> "Game Engine Technology by Unreal", Unrealengine.com, 2017. [Online]. Available: https://www.unrealengine.com/en-US/what-is-unreal-engine-4. [Accessed: 16- Dec- 2017].  
 
<sup>[2]</sup> B.Foundation, “About – blender.org”, blender.org, 2016. [Online]. Available: https://www.blender.org/about/. [Accessed: 16-Dec-2017].  

<sup>[3]</sup> "Ar-Ge | Mebitech Bilişim A.Ş.", KAYYEN, 2017. [Online]. Available: http://www.mebitech.com/arge?arge=17. [Accessed: 16- Dec- 2017].  
