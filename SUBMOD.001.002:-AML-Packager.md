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
The task of the compressor is to create the AMLX package with all the needed dependencies. These are the original DD-file and the specified resource files. At last the resulting package shall be saved at the given output path.

From the users point of view the compressor should complete the following tasks:
1. Accept the converted AML file
2. Take the specified resource files that contain the original DD-file
3. Build the AML and all the referenced files into the AMLX package
4. Save the generated package to the given output path

## 3.2. Requirements
The functional requirements mentioned in the SRS LF40 and part of LF80 are implemented by the Compressor module.

Furthermore the module should fulfill the requirements specified in LF80. The user or any other developer working on the project should receive meaningful exception and error messages that help to identify an eventually occurring problem.

The resulting AMLX package should contain all the dependencies of the AML file:
1. All graphic files which were used by the original DD-file
2. All linked files
3. The original file itself
4. The generated AML file corresponding to the original DD-file

Furthermore the module should fulfill the requirements specified in LF80. The user or any other developer working on the project should receive meaningful exception and error messages that help to identify the problem.

## 3.3. Module Context
The Compressor Module is called from the “Converter” module when it has successfully finished converting the given DD-file into the AML specification. The “Converter’” also provides the necessary information regarding all resources needed for the AMLX package and the desired output path.
An existing library can be used to fulfill the task of generating an AMLX package. It is part of the class “AML.Engine.AmlObjects.AutomationMLContainer” and shown as a component in the diagram as well.
After building the required AMLX package the Compressor returns the output path to the calling module.

![Komponentendiagramm_AML_Packager](https://user-images.githubusercontent.com/50714940/80133905-3e9c9e80-859e-11ea-90d5-fa8000f9102a.jpg)

# 4. Analysis
The main goal of this module is to create the AMLX package. This process contains packaging all required dependencies regarding to the generated AML file and the AML file itself. The dependencies that refer to the given DD-file, are for example images that need to be considered and included in the package.

Therefore, the module needs some information: The desired output directory, all the dependencies and the AML file.

There are some problems that need to be considered for the implementation: An AMLX package with the same name could already exits at the given output path. In this case there shall be the option to overwrite the existing package.
The module assumes that the AML file is correct and the list of all given dependencies is complete. However, it needs to find all of the listed files and transfer them to a central place to generate the package. For this purpose the Windows Temp directory is suitable.

To complete the packaging, an existing library can be used. It is part of the AML.Engine NUGet package and can be found in the class “AML.Engine.AmlObjects.AutomationMLContainer.”

# 5. Design
## 5.1. Risks
The Compressor module interacts with the Converter module and while it assumes that all the given information is correct that could be wrong. This would lead to an incomplete AMLX package or even to an incorrect AML file.
These problems can be minimized by performing tests on all the modules, described in each module documentation and the System Test Plan and the System Test Report.
One of the biggest problems that could occur working with this module regards the operating system. It is possible that the right to access the file system and special directories are missing. This risk can be minimized by starting the program with administrator privileges. When users try to start the program without sufficient rights, the user receives a suitable error message.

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