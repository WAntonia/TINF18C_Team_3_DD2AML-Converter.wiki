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
This Module is the most important module because it contains the logic for converting the input file to an AML file. It also includes the AML Packer that generates an AMLX with the AML file and all its dependencies. This module contains the submodules “Convert-er” and “AML Packager” both described in an additional module documentation.

So from the users perspective, the module is supposed to:
1. Contain the important classes “Converter” and “AMLPackager”
2. Provide the logging interface for the conversion
3. Contain the necessary data about the DD-file formats and the AML format
4. Work for developers as a stand-alone library

## 3.2. Requirements
The Library implements the requirements LF50 and part of LF80.

The LF50 requirement states the Library shall be used as a stand-alone library for developers. So, it needs to start the conversion and return either the generated AML as string or all dependencies within the AMLX package. Therefore the needed components (“Converter” and AML Packager”) must be coordinated and the output files shall be provided to the user.

According to LF80 the system should include error handling. The Library shall give details about problems in form of helpful error messages both to the user and any other developers working with this software.

The LF100 requires the implementation of the conversion into the two AML/CAEX versions 2.15 and 3.0.  The user decides the version, either CAEXV2.15 or CAEXV3.0. So, the library must guarantee the right header for the generated AML file corresponding to the given DD-file.

## 3.3. Module Context
The Library is the main engine of the whole system. So all the other modules work together with the Library module.
External systems can use the APIs provided to access the library directly.
The AML file constructed by the “Converter” and its resources are passed to the module “AML packager” to build the AMLX package. 
The Library also uses the module “Logger” to create and write log files. 
To communicate with the user the information is displayed either in the GUI or the CLI modules.

![Komponentendiagramm_Library](https://user-images.githubusercontent.com/50714940/80136560-2af33700-85a2-11ea-89fa-e5fe65d2c15a.jpg)

# 4. Analysis

# 5. Design
## 5.1. Risks
This module the main part of the entire system, so the risk is the most important to be handled. It contains the Converter that is responsible for the conversion. So, if the conversion fails, the main purpose of the software is in danger.
So when the conversion is not able to complete, the user needs the most accurate message possible to adjust to the problem.
Another risk is the failure of the “AML Packager” module whose result is needed to return to the user. So eventual errors must be handled with accurate messages to the user.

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