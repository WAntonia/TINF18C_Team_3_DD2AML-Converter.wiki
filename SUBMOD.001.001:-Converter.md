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
The converter is a very important part of the system because its duty is the actual conversion.
It is part of the “Library” module which can be used in any case where a conversion from DD-file (GSD, IODD and CSP+) to an AML file is needed.

The Converter must be able to read the DD-file and translate the most important information like the vendor, devices and ports. Its main functionality is to construct the corresponding AML file.

So from the users perspective, the module is supposed to:
1. Take the given DD-file and check the file type
2. Validate the given DD-file
3. Convert the DD-file to AML
4. Return the AML as string or AMLX package

## 3.2. Requirements
The Converter implements the requirements LF10, LF20 and LF30.

The LF10 requirement describes the necessity to check if the file is one of the listed formats and recognize it as one of them. So before the conversion to AML can start, the imported file format must be verified.

According to the LF020 requirement the module should handle the file validation. The user wants to convert a DD-file, either in the IODD, CSP+ or GSD format. All the file types shall be validated against their specification to check if a conversion is able to complete.

The LF30 describes the conversion of the specified file. The converter is designed to convert the indicated DD-file to AML. Therefore it works with the specified rules that are different for each of the formats GSD, IODD and CSP+.
Two public methods provide the external systems with the generated information.

## 3.3. Module Context
The Converter is the most important part of the system because it is responsible for the conversion of the given DD-fil. It is part of the “Library”, so naturally it works together with the “AML Packager”. After converting the original DD-file into the corresponding AML file, it is passed to the “AML Packager” that generates the AMLX package.
The trigger to start the conversion is given from either the Command Line Interface or the Graphical User Interface.

![Komponentendiagramm_Converter](https://user-images.githubusercontent.com/50714940/80139620-05b4f780-85a7-11ea-8a28-e562f1da2ca6.jpg)

# 4. Analysis
The first step is the file format analysis where the Converter needs to check if the given file is one of the listed formats.

The next step is the file validation. This raises a few problems: The file does not only be a valid XML file, but confirm the exact specification (IODD or CSP+).

The main task is the correct translation of the CSP+ and IODD files into corresponding AML elements. This is a major challenge, especially when the formats contain different information to translate. So the main issue is to establish fitting rules to accomplish a corresponding AML.

Some questions remain open:
- How flexible is the ruleset?
- Is the ruleset easily extendable?
- Can all of the provided information in the given DD-file converted to AML?


# 5. Design
## 5.1. Risks
This module is the most important part of the entire system, so the risk is the most important to be handled. If the conversion fails, the main purpose of the software is in danger.
So when the conversion is not able to complete, the user needs the most accurate message possible to adjust to the problem.
The rules included in the converter are the most complex part of the program, so we as devel-opers of them, need to be very careful while we develop and test them. The only method to guarantee the functionality of the Converter is to test it very carefully and extensively.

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