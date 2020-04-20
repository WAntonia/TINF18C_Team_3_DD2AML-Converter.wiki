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
The converter is the most important part of the system because in can be used in any case where a conversion from DD-file (GSD, IODD and CSP+) to an AML file is needed.
So, it contains the library which is designed to fulfil the conversion.

The converter must be able to read the DD-file and translate the most important information like the vendor, devices and its ports. Its main functionality is to construct the corresponding AML file.

So from the users perspective the module is supposed to:
1. Take the given DD-file and check the file type
2. Validate the given DD-file
3. Convert the DD-file to AML
4. Return the AML as string or AMLX package

## 3.2. Requirements
The Converter with Library implements the requirements LF10, LF20, LF30, LF50 and part of LF080.

The LF10 requirement describes the necessity to check if the file is one of the listed formats and recognize it as one of them. So before the conversion to AML can start, the imported file format must be verified.

According to the LF020 requirement the module should handle the file validation. The user wants to convert a DD-file, either IODD, CSP+ or GSD file. All the file types shall be vali-dated against their specification to check if a conversion is able to complete.

The LF30 describes the conversion of the specified file. So it must be part of the conversion library. The library is designed to convert the indicated DD-files to AML. This conversion library can return the newly generated content in AML syntax as a string or build an AML file and its matching AMLX package with all its dependencies.
Two public methods provide the external systems with the generated information.

The LF50 requirement states the interface needed to accept the conversion and to return either the generated AML as string or all dependencies within the AMLX package. Therefore all the needed components must be coordinated and the output files shall be provided to the user.

According to LF80 the system should include error handling. The converter library shall give details about problems in  form of helpful errors messages both to the user and any other de-velopers working with this software.

## 3.3. Module Context
The Converter Library is the main engine of the whole system. So all the other modules work together with the Converter module.
External systems can use the PIs provided to access the library directly.
The constructed AML and its resources are passed in the module “Compressor” to build the AMLX package. That uses the module “Logger” to create and write log files. To communicate with the user the results are displayed either in the GUI or the CLI modules.

![Komponentendiagramm_Converter](https://user-images.githubusercontent.com/50714940/79440857-ca2e9200-7fd6-11ea-8af8-5c68ea6e8b3c.png)

# 4. Analysis
The first step is the file validation. This rises a few problems: The file does not only be a valid XML file, but confirm the exact specification (IODD or CSP+).

The main task is the correct translation of the CSP+ and IODD files into corresponding AML elements. Especially when the formats contain different information to translate. So the main issue is to establish fitting rules to accomplish a corresponding AML.
The rule set for the conversion

Some questions remain open:
- How flexible is the rule set?
- Is the ruleset easily extendable?
- Can all of the provided information in the given DD-file converted to AML?

To crate the AMLX package all the dependencies that refer to the given DD-file, for ex-ample images, need to be considered and included in the package.

# 5. Design
## 5.1. Risks
This module is the most important part of the entire system, so the risk is the most important to be handled. If the conversion fails, the main purpose of the software is in danger.
So when the conversion is not able to complete, the user needs the most accurate message possible to adjust to the problem.
Another risk is the failure of the compressor module whose result is needed to return the result to the user. So eventual errors must be handled with the accurate messages to the user.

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