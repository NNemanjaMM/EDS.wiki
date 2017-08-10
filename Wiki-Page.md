<h1 align="center"><b>Exploits Detection System (EDS)</b></h1>

<p align="center"><img src="https://github.com/NNemanjaMM/EDS/blob/master/Wiki-Resources/icon.png"/></p>

## Idea
This project's idea is to create flexible apllication for finding potential exploits on given diagram.

User can load any sistem's diagram into application, but diagram has to be saved in XML document that is in accordance with defined XML Schema. If XML Schema doesn't suit you, for example you dont have enough element types or they don't have attributes you are looking for, then you can simply modify XML Schema. 

The same goes for exploits and assets. If you don't like given definitions, or you want to add more exploits and assets, you can simply modify their XML files. When doing this keep in mind that you'll need to update the rule-engine rule files, so that your changes can be included in analyzing process.

## Input and output

## How does it work?
When the analyzing process is started system checks if the required XML documents are valid, and loads them afterwards. These documents are: asset definitions document, exploits definition document and system diagram (which will be analyzed).

Because elements on system diagram contains only id's of the assets they hold, system has to merge assets to diagram elements using these id's. After merging, application can easily access properties of each element assets.

Next step is decomposing diagram into patterns that will be analyzed. Algorithm goes trough every diagram's node and finds all the other nodes that are directly or indirectly leading to this one. Patterns are made out of these links. Also, every node has a pattern representing itself (this pattern has no links, just node).

For example, diagram like this:
`a <-----> b <-----> c`
Would give us these patterns:
`a`, `a <----- b`, `a <----- b <----- c`, `b`, `b <----- a`, `b <----- c`, `c`, `c <----- b`, `c <----- b <----- a`

## What it is made of?
EDS is implemented using Java technology version 8. Besides java, project holds two more libraries: drools-compiler and kie-api. First one contains the compiler/builder components to take rule source, and build executable rule bases. Second library provides a knowledge-centric API, whish is used to create service and session that will execute rules.

One more tool is used in this project and it is Maven. It helps you to easily download required libraries, compile and build this project.

## Take a look

Application has modest user interface and it is easy to use. 

User has to choose location of diagram that is going to be analyzed, and location where the report will be saved. Also, he has to locate resource XML files where exploits and assets are defined. Picture below shows application's main window. After the user clicks "Analyze diagram and Create report" button, the process is started and status window pops out.

<p align="center"><img src="https://github.com/NNemanjaMM/EDS/blob/master/Wiki-Resources/app.jpg"/></p>

Status window shows current state of process and a "Cancel" button. This button can be used at any time to stop the process. You can see the status window at the picture below.

<p align="center"><img src="https://github.com/NNemanjaMM/EDS/blob/master/Wiki-Resources/load.jpg"/></p>

When the process is finished successfuly user is prompted to close dialog or to locate the report. In the other hand, if the process had an error and did not finished, there is an error message displayed.