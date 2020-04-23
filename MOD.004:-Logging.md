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
**AML**		Automation Markup Language

**AML DD**	AML Device Description

**AMLX**	AML Package

**CSP+**	Control and Communication System Profile

**IODD**	Input/Output Device Description

**PN**		Profinet

**SAS**		System Architecture Specification

**SRS**		System Requirements Specification

# 3. Module Requirements
## 3.1. User View
From the users point of the Logging module should implement the following aspects:
1. Log information, warnings and error messages regarding the GUI tool in a log file.
2. Log information, warnings and error messages regarding the CLI tool in a log file and as a console output.
3. Providing a logging interface so using the library in other applications can be easily accom-plished.

## 3.2. Requirements
The Logging module is linked with the requirements described in LF80.
It requires the module to set up a possibility to provide the user with error information to han-dle problems. So this module needs to give access to the warnings and error information to the user. Therefore the GUI and the CLI need to be able to display this information. 
The information regarding the library shall be accessed by other developers too.

## 3.3. Module Context
The Logging module interacts with all other modules. It is called every time an error occurs, a waring must be displayed or information about the program sequence should be logged.
There is difference between the logging mechanism regarding the library, the GUI tool and the CLI.

![Komponentendiagramm_Converter_Logging](https://user-images.githubusercontent.com/50714940/79441183-3a3d1800-7fd7-11ea-96b5-9fcc3b5490df.png)

# 4. Analysis
This module deals with warnings, error messages and logging information about the program. This information shall be understandable to users and developers and should be sorted in one log file per execution.

# 5. Design
## 5.1. Risks
The Loging module uses the platform “NLog” as an external reference. The main func-tion of “NLog” is used so the risk of bugs or other changes in this interface is not very high.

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