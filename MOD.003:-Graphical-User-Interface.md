**Table of Contents**
- [1. Scope](#1-scope) 
- [2. Definitions](#2-definitions)
- [3. Module Requirements](#3-module-requirements)
  * [3.1. User View](#31-user-view)
  * [3.2. Requirements](#32-requirements)
  * [3.3. Module Context](#33-module-context)
- [4. Analysis](#4-analysis)
- [5. Design](#5-design)
  * [5.1. Risks](#51-risks)
- [6. Implementation](#6-implementation)
- [7. Module Test](#7-module-test)
  * [7.1. Component Testplan](#71-component-testplan)
  * [7.2. Component Testreport](#72-component-testreport)
- [8. Summary](#8-summary)
- [9. Appendix](#9-appendix)
  * [9.1. References](#91-references)
  * [9.2. Interface Definitions](#92-interface-definitions)
  * [9.3. Code](#93-code)
  * [9.4. Module Test Cases](#94-module-test-cases)

# 1. Scope

The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.

# 2. Definitions

GUI		Graphical User Interface
AMLX		AML Package
GSD		General Station Description
CSP+		Control and Communication System Profile
IODD		Input/Output Device Description
CAEX		Computer Aided Engineering Exchange
CLI		Command Line Interface

# 3. Module Requirements
## 3.1. User View

From the user point of view the GUI should complete the following tasks:
1. Offer the possibility to enter a GSD, CSP + or IODD file which the user wants to convert.
2.	Offer the possibility to enter a file path in which the final AMLX package should be stored.
3.	Give the user the chance that he can choose between CAEX Version 2.15 or 3.0.
4.	Give the user the ability to start the conversion.
5.	Informing the user about errors or a successful conversion.

## 3.2. Requirements

The functional requirements mentioned in the SRS LF10, LF70, LF90, LF100 and part of LF80 are implemented by the GUI.

According to LF10 the given file should be checked if it’s one of the allowed file types. The user can only choose .xml or .cspp out of his explorer, because of that the chance that he chooses a wrong file is minimized. If the user wants to drop a file in the GUI he can only drag and drop files of the allowed filetypes into the textbox.

LF70 is fulfilled because the user gets a GUI where he can start the conversation and select things like the output directory, because according to the SRS the GUI shall provide the user with the necessary requests to start the conversion and give error information when needed. 

LF90 is also given because it is possible to install the GUI with a given installation wizard like it said in the SRS, the software shall be installed using an installation wizard.

LF80 is saying, that the software shall be able to provide the user with understandable error 
messages. The user or any other developer working on the project should receive meaningful exception and error messages that help to identify an eventually occurring problem. 

The user shall decide which version of the AutomationML/CAEX he or she wants to have. So, the software needs to give the opportunity to choose between the versions 2.15 and 3.0. This requirement is described in LF100 and will be realized in the GUI, where the user can switch with the help of a radio button between the versions.

## 3.3. Module Context

The module offers an interface to use the DD2AML converter for users, who are not familiar using the CLI.
The GUI needs all parameters, that are required by the converter library to process the conver-sion from the user and validate it. If all inputs are correct, it passes all information to the con-verter and start the conversion process. In this process the GUI gives the information to the converter module and also works with the logging module.


# 4. Analysis

# 5. Design
## 5.1. Risks

# 6. Implementation

# 7. Module Test
## 7.1. Component Testplan
## 7.2. Component Testreport

# 8. Summary

# 9. Appendix
## 9.1. References
## 9.2. Interface Definitions
## 9.3. Code
## 9.4. Module Test Cases