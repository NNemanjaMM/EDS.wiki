<h1 align="center"><b>Exploits Detection System (EDS)</b></h1>

<p align="center"><img src="https://github.com/NNemanjaMM/EDS/blob/master/Wiki-Resources/icon.png"/></p>

## The Idea
The project's idea is to create flexible application for finding potential exploits on selected diagram.

User is able to load any system's diagram into application, but the diagram has to be saved in XML document which is in accordance with defined XML Schema. If XML Schema doesn't fit you, for example you don't have enough element types or they don't have attributes you are looking for, then you can simply modify XML Schema. 

The same goes for exploits and assets. If you don't like existing definitions and you want to add more exploits or assets, you can simply modify their XML files. While doing this keep in your mind that you'll need to update the rule-engine definition files, so that your changes can be included in analyzing process.

## System structure

<p align="center"><img width="350" src="https://github.com/NNemanjaMM/EDS/blob/master/Wiki-Resources/structure.png"/></p>

The system is consisted of five components:
1. Application (written in Java) - Main part of the system that manages resource files, decomposes diagram into patterns, generates reports, etc.
2. Rule files (Drools files) - Files which contain definitions of rules used to find potential exploits
3. Diagram schema (XML Schema file) - XML Schema used to validate input diagram
4. Exploits definition (XML file) - Contain definitions of exploits which can be found and are used in rules
5. Assets definition (XML file) - Contains definitions of assets which are in use 

There are two more components that are not part of the system but are used for properly handling:

6. Diagram file (XML file) - This file represents structure of a system that is to be analyzed. This is the system's main input, and it has to be in accordance with diagram schema (component 3).
7. Report file (XML file) - Result of analyzing process. Contains exploits, with their definitions, that are found for selected diagram.

User chooses all of the above components, except application (component 1) and rules files (component 2), before starting analyzing process. Rule files are defined in specific file named "locations.txt", where user can change rule files that are in use or can add new ones.

## How does it work?

Analyzing process can be divided into six phases:
1. Validating and importing resources
2. Applying assets
3. Decomposing diagram
4. Analyzing diagram patterns
5. Applying exploits
6. Creating report

### 1. Validating and importing resources
When the analyzing process is started, the system checks if the required XML documents are valid, and loads them afterwards. These documents are: assets definition document, exploits definition document and system diagram (which will be analyzed).

### 2. Applying assets
Because elements on system diagram contains only id's of the assets they hold, the system has to merge assets to diagram elements using these id's. After merging, application can easily access properties of each element's assets.

### 3. Decomposing diagram
Next step is decomposing diagram into patterns that will be analyzed. Algorithm goes trough every diagram's node and finds all the other nodes that are directly or indirectly leading to this one. Patterns are made out of these nodes and links. Also, every node has a pattern representing itself (this pattern has no links, just node).

For example, diagram like this:
`a <-----> b <-----> c`,
would give us these patterns:
`a`, `a <----- b`, `a <----- b <----- c`, `b`, `b <----- a`, `b <----- c`, `c`, `c <----- b`, `c <----- b <----- a`

### 4. Analyzing diagram patterns
After diagram is decomposed to patterns, set of rules are applied to these patterns. Every asset has corresponding rules definition file. At the beginning, first rule of every file is activated. This rule checks if pattern contains resource corresponding to this file. If it does - next group of rules in that file is activated. If it does not - rest of rules in that file won't be activated. 

Rest of the rules are checking type of nodes and links in pattern. Depending on the type, different subgroup of rules is activated. The subgroup controls attributes specific for that element type. For some sort of exploits, rules may be more specific and even check all of the elements in pattern and their attributes.

When patterns's potential exploit is discovered, it's id is added to this pattern's list of discovered exploits.

### 5. Applying exploits
When potential exploits are discovered for each pattern and their id's are saved, system loads exploits definitions. Using exploit id's, the system merges exploit definitions to patterns. Now, patterns contain definitions of exploits which are found over it and every definition contains exploit description and recommended countermeasures.

### 6. Creating report
Every diagram pattern which contains at least one exploit is converted to a report pattern. Report pattern contains information that would be useful for the user: pattern starting element, pattern ending element and list of potential exploits. Report patterns are gathered and combined into report XML. Some basic information are added to this report: date and time of creation and name of diagram that was analyzed. This report is saved to file that is chosen by the user.  

## What it is made of?
EDS is implemented using Java technology version 8. Besides java, project holds two more libraries: drools-compiler and kie-api. First one contains the compiler/builder components to take rule source, and build executable rule bases. Second library provides a knowledge-centric API, which is used to create service and session that will execute rules.

One more tool is used in this project and it is Maven. It helps to easily download required libraries, compile and build this project.

## Take a look

Application has modest user interface and it is easy to use. 

User has to choose location of diagram that is going to be analyzed, and location where the report will be saved. As additional settings, user can locate another resource XML files where exploits and assets are defined or another diagram XML schema file. Picture below shows application's main window. After the user clicks "Analyze diagram and Create report" button, the process is started and status window pops out.

<p align="center"><img src="https://github.com/NNemanjaMM/EDS/blob/master/Wiki-Resources/app.jpg"/></p>

Status window shows current state of process and a "Cancel" button. This button can be used at any time to stop the process. You can see the status window at the picture below.

<p align="center"><img src="https://github.com/NNemanjaMM/EDS/blob/master/Wiki-Resources/load.jpg"/></p>

When the process is finished successfully user is prompted to close dialog or to locate the report. Otherwise, if the process had an error and did not finish, there is an error message displayed.