**Table of Contents**
- [1. Scope](#1-scope)
- [2. Definitions](#2-definitions)
- [3. Author of this document] (#3-author-of-this-document)
- [4. Module Requirements](#4-module-requirements)
  * [4.1. User View](#41-user-view)
  * [4.2. Requirements](#42-requirements)
  * [4.3. Module Context](#43-module-context)
- [5. Analysis](#5-analysis)
- [6. Design](#6-design)
  * [6.1. Risks](#61-risks)
- [7. Implementation](#7-implementation)
- [8. Module Test](#8-module-test)
  * [8.1. Component Testplan](#81-component-testplan)
  * [8.2. Component Testreport](#82-component-testreport)
- [9. Summary](#9-summary)
- [10. Appendix](#10-appendix)
  * [10.1. References](#101-references)
  * [10.2. Code](#102-code)
  * [10.3. Module Test Cases](#103-module-test-cases)

# 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.

# 2. Author of this document
This document is based on the tool GSD2AML-Converter developed by the TINF17C course. Some of the sections in this document are identical to their module documentation. These sections will be tagged with *[TINF17C/GSD2AML-Converter Team](https://github.com/TINF17C/GSD2AML-Converter). All other sections are written and developed by Nora Baitinger, Antonia Wermerskirch, Lara Mack, Bastiane Storz.

# 3. Definitions
**AML**		Automation Markup Language

**AML DD**	AML Device Description

**AMLX**	AML Package

**CSP+**	Control and Communication System Profile

**IODD**	Input/Output Device Description

**PN**		Profinet

**SAS**		System Architecture Specification

**SRS**		System Requirements Specification

# 4. Module Requirements
## 4.1. User View
From the users point of view the Logging module should implement the following aspects:
1. Log information, warnings and error messages regarding the GUI tool in a log file.
2. Log information, warnings and error messages regarding the CLI tool in a log file and as a console output.
3. Providing a logging interface for the library.

## 4.2. Requirements
The Logging module is linked with the requirements described in LF80.
It states that the module requires to set up a possibility to provide the user with error information to handle problems. Therefore the GUI and the CLI need to be able to display this information. 
The information regarding the library shall be accessed by other developers too.

## 4.3. Module Context
The Logging module interacts with most of the other modules. It is called every time an error occurs, a warning must be displayed or information about the program sequence should be logged.
There is a difference between the logging mechanism regarding the library, the GUI tool and the CLI.

![Komponentendiagramm_Logging](https://user-images.githubusercontent.com/50714940/80134150-9c30eb00-859e-11ea-826e-d42e01ebcb5f.jpg)

# 5. Analysis
This module deals with warnings, error messages and logging information about the program. This information shall be understandable to users and developers and should be sorted in one log file per execution.

# 6. Design
## 6.1. Risks
The Logging module uses the platform “NLog” as an external reference. Only the main function of “NLog” is used so the risk of bugs or other changes in this interface is not very high.

# 7. Implementation

# 8. Module Test
## 8.1. Component Testplan
## 8.2. Component Testreport

# 9. Summary

# 10. Appendix
## 10.1. References
## 10.2. Code
## 10.3. Module Test Cases