# Exploits Detection System (EDS)


<p align="center"><img src="https://github.com/NNemanjaMM/EDS/blob/master/TAS-Solution/src/main/java/com/tas/gui/icon.png" /></p>


EDS is a system that analyzes given diagram in order to find potential security exploits. 

## Idea
This project's idea is to create flexible apllication for finding potential exploits on given diagram.

User can load any sistem's diagram into application, but diagram has to be saved in XML document that is in accordance with defined XML Schema. If XML Schema doesn't suit you, for example you dont have enough element types or they don't have attributes you are looking for, then you can simply modify XML Schema. 

The same goes for exploits and assets. If you don't like given definitions, or you want to add more exploits and assets, you can simply modify their XML files. When doing this keep in mind that you'll need to update the rule-engine rule files, so that your changes can be included in analyzing process.


## Implementation
EDS is implemented using Java technology. 