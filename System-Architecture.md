**Table of Contents**
- [Introduction](#introduction)
- [Glossar](#glossar)
- [System Overview](#system-overview)
  * [System Environment](#sysytem-environment)
  * [Software Environment](#software-environment)
- [Architectural Concept](#architectural-concept)
  * [Quality Goals](#quality-goals)
  * [Architectural Model](#architectural-model)
- [Systemdesign](#systemdesign)
- [Subsystemspecification](#subsystemspecification)
  * [<MOD.001>: DD2AML.lib](#<mod.001>:-dd2aml.lib)
  * [<MOD.002>: ](#<mod.002>:-)
  * [<MOD.003>: ](#<mod.003>:-)
  * [<MOD.004>: ](#<mod.004>:-)
  * [<MOD.005>: ](#<mod.005>:-)
- [References](#references)


# 1.	Introduction

The goal of this project is to develop a software which supports the conversion from a IODD, ESI or CSP+ file to an AML file or respectively an AMLX package. The main part of this software should be a library that can perform such a conversion. There also should be a command line tool and a tool with a graphical user interface, which use this library to convert GSD files. The whole software is dedicated to the .NET-Platform 4.7 or later.

## 1.1.	Glossar

**AML**	Automation Markup Language is an open standard data format for storing and exchanging plant planning data.

**.NET**	The .NET Framework is a software development and runtime environment developed by Microsoft for Microsoft Windows.

**CLI**	The Command Line Interface from Microsoft Windows.

**GUI**	Graphical User Interface

# 2.	System Overview
The system will work as follows. The user specifies a file, the system checks the format of that file an validates the syntax. If the syntax is valid the system can either save a new AML-X package in the same directory of return the AML file as a string. 

## 2.1.	System Environment
There will be two ways to use the converter. Both require that the supplied file is valid. The first is the library which can be implemented into other projects. This will save a AML-X package to a specified location. The second is the CLI or the GUI. They will give the user the option to either create an AML-X package or just an AML file. 

## 2.2.	Software Environment
The system requires the .NET framework version 4.7 and up in order to run. That frame-work only works on Windows 7 or later. The library can be implemented into any kind of software that utilises the .NET framework 4.7 or later. 

# 3.	Architectural Concept

The system will be based on previous efforts by a team of students who created some-thing very similar, namely a converter for GSDML files. It can be divided into three modules. 

The first part is the library where the conversion will take place. 
It will have a module to validate the input file with a parser. In case the file is corrupted or contains invalid syntax, this module will throw an exception an terminate the process.
The next module is responsible for the actual conversion. There will be specific conver-sion-rules for each of the three initial formats. There will be a function to create an AML-X package and one to create just the AML file. 
Another module will contain the logic to collect all the dependencies of the AML file and save them all to a new directory. This directory will them have compressed into an AML-X package.
There will also be logging with a logger interface that will be implemented in the other modules to log the errors and warnings that may occur.

The second part is the CLI. It will be one way to connect the user to the system.

The third part is the GUI. It will ensure using the converter is accessible to user who are not familiar or comfortable with a CLI.


## 3.1.	Quality Goals
The following quality goals should be achieved by this architecture.

### 3.1.1.	Usability
By offering different tools for different operating scenarios, a high degree of user-friendliness is to be achieved for every type of user.

### 3.1.2.	Maintainability
To divide the software into these smaller modules should help to make the software eas-ier to analyze, maintain and modify.

### 3.1.3.	Portability
The software and the library should be portable. This means that the functionality to convert a DD file to AML/AMLX should be easy integrable by other software products.

## 3.2  Architectural Model

<img width="600" alt="Architecture Model" src="https://user-images.githubusercontent.com/56505951/68291279-cd1d7200-0089-11ea-80cd-3f19f7fb759f.jpg">

The system can be divided into two main parts. The execution layer, where the actual conversion takes place and the presentation layer, which makes the execution layer ac-cessible

# 4.	Systemdesign

<img width="600" alt="System Design" src="https://user-images.githubusercontent.com/56505951/68291311-dc9cbb00-0089-11ea-83cd-cc1cd7ad7747.jpg">

# 5.	Subsystemspecification
## 5.1.	<MOD.001>: DD2AML.lib
This Module contains the logic for converting the input file to a AML file.

|Related Business Process:|<BP.001>: File conversion|
|--------------------------|-|
|**Use Cases Objective:**|User wants to convert his DD file to an AMLX file using the command line.|
|**System Boundary:**|Program itself is the system boundary.|
|**Precondition:**| - The program must be installed on the device. <br> - “dd2aml” needs to be registered as an environment variable <br> - The DD file must be without errors.|
|**Postcondition on success:**|The command line should not be closed before the conversion is finished.|
|**Involved roles:**|User and Converter|
|**Triggering Event:**|Typing dd2aml file with a valid FILEPATH in the com-mand line|
