**Table of Contents**
- [1. Scope](#1-scope)

The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document. 

- [2. Definitions](#2-definitions)

**AML**		Automation Markup Language

**AMLX**		Automation Markup Language Package

**CLI**		Command Line Interface

**CSP+** Control and Communication System Profile

**GSDML**	        General Station Description Markup Language

**IODD**            Input/Output Device Description

**PN**              Profinet

- [3. Module Requirements](#3-module-requirements)

  * [3.1. User View](#31-user-view)

From the user's point of view, the module should make it possible to convert a GSD, IODD or CSP+ file into an AML file. This is done by passing the path of the source file with a command line flag. Optionally, the user can specify the output directory of the converted AMLX file. It is also possible for the CLI to output the contents of the AML file in the command line.

  * [3.2. Requirements](#32-requirements)

The module has the task of fulfilling the requirements under /LF60/ in the SRS.
Following features are part of this requirement:

1.	The CLI must be able to create an AML file in an AMLX package or output the contents of the AML file on the command line.
2.	The user shall be able to specify the output directory via a -o (--output) flag. If an explicit output directory is omitted, the output directory shall be the directory of the GSDML file.
3.	The user must be able to decide what the name of the resulting AMLX package is. This is done using -o (--output) flags, where a filename plus extension can be specified at the end of the file path.
4.	The CLI shall provide input validation.
5.	The CLI shall provide insightful error/help messages to the user.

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
    - [9.4.1 \<TC-002-001\> (View CLI help text)](#941-tc-002-001-view-cli-help-text)
    - [9.4.2 \<TC-002-002\> (Converting without output flag)](#942-tc-002-002-converting-without-output-flag)

# 1. Scope

# 2. Definitions

# 3. Module Requirements
## 3.1. User View
## 3.2. Requirements
## 3.3. Module Context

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
* [STP TINF18C DD2AML ](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/Systemtestplan)
## 9.2. Interface Definitions
## 9.3. Code
## 9.4. Module Test Cases

### 9.4.1 \<TC-002-001\> (View CLI help text)
|**Testcase ID:**| TC-002-001 |
|--|--|
|**Testcase Name:** | View CLI help text |
|**Req.-ID:**| LF60|
|**Description:** | The test case verifies that the converter displays all possible functions as help text as soon as the passed argument contains "--help". All other passed arguments are ignored.|

**Test Steps:**
|**Step**|**Action**|**Expected result**|
|:-:|-|-|
|1|Install the DD2AML tool and open the CLI by typing cmd in the windows search.| The DD2AML tool is installed on the system. The CLI is open.|
|2|Run the DD2AML CLI with valid arguments and use the help flag. |Regardless of the other valid arguments, only "--help" is executed and a help text is displayed, showing all possible functions.|

**Testdata: TD-002-001**
|**Dataset**|**File**|**Validation**|Permission Input|Permission Output|
|:-:|-|:-:|:-:|:-:|
|1|Balluff-BNI_IOL_355_S02_Z013-20170315-IODD1.1.xml|valid|given|given|
|2|0x1099_BNI CIE-508-105-Z015_2.0_en.cspp|valid|given|given|
|3|GSDML-V2.33.xml|valid|given|given|

### 9.4.2 \<TC-002-002\> (Converting without output flag)
|**Testcase ID:**| TC-002-002 |
|--|--|
|**Testcase Name:** |Converting without output flag|
|**Req.-ID:**| LF60|
|**Description:** | The test case verifies that a conversion is also possible without a given output path.|

**Test Steps:**
|**Step**|**Action**|**Expected result**|
|:-:|-|-|
|1|Install the DD2AML tool and open the CLI by typing cmd in the windows search.| The DD2AML tool is installed on the system. The CLI is open.|
|2|Run the DD2AML CLI with valid input flag, for example: dd2aml –input /filePathTo/Balluff-BNI_IOL_355_S02_Z013-20170315-IODD1.1.xml |The conversion is executed successfully. Since no output path is given, the output file is saved in the file path of the input file.|

**Testdata: TD-002-002**
|**Dataset**|**File**|**Validation**|Permission Input|Permission Output|
|:-:|-|:-:|:-:|:-:|
|1|Balluff-BNI_IOL_355_S02_Z013-20170315-IODD1.1.xml|valid|given|given|
|2|0x1099_BNI CIE-508-105-Z015_2.0_en.cspp|valid|given|given|
|3|GSDML-V2.33.xml|valid|given|given|