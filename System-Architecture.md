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



