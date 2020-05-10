**Table of Contents**
- [1. Scope](#1-scope)
- [2. Author of this document](#2-author-of-this-document)
- [3. Definitions](#3-definitions)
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

**Temp/TMP**	Temporary, temporary file directory

# 4. Module Requirements
## 4.1. User View
The task of the AML Packager is to create the AMLX package with all the needed dependencies. These are the original DD-file and the specified resource files. At last the resulting package shall be saved at the given output path.

From the users point of view the AML Packager should complete the following tasks:
1.Accept the converted AML file
2.Take the specified resource files that contain the original DD-file
3.Build the AML and all the referenced files into the AMLX package
4.Save the generated package to the given output path

## 4.2. Requirements
The functional requirements mentioned in the SRS LF40 and part of LF80 are implemented by the AML Packager module.

According to the LF40 three different exercises shall be accomplished: Collect all the necessary resources like the original DD-file, create the required AMLX package and store it at the given output directory. The default directory for the generated package is the same as those of the input file.

The resulting AMLX package should contain all the dependencies of the AML file:
1. All graphic files which were used by the original DD-file
2. All linked files
3. The original file itself
4. The generated AML file corresponding to the original DD-file

Furthermore the module should fulfill the requirements specified in LF80. The user or any other developer working on the project should receive meaningful exception and error messages that help to identify an eventually occurring problem.

## 4.3. Module Context
The AML Packager Module is called from the “Converter” module when it has successfully finished converting the given DD-file into the AML specification. The “Converter” also provides the necessary information regarding to all resources needed for the AMLX package and the desired output path.
An existing library can be used to fulfill the task of generating an AMLX package. It is part of the class “AML.Engine.AmlObjects.AutomationMLContainer” and shown as a component in the diagram as well.
After building the required AMLX package the AML Packager returns the output path to the calling module.

<img width="600" alt="Component Diagramm AML Packager" src="https://user-images.githubusercontent.com/50714940/80133905-3e9c9e80-859e-11ea-90d5-fa8000f9102a.jpg">

# 5. Analysis
The main goal of this module is to create the AMLX package. This process contains packaging all re-quired dependencies regarding to the generated AML file and the AML file itself. The dependencies that refer to the given DD-file, are for example images that need to be considered and included in the package.

Therefore, the module needs some information: The desired output directory, all the dependencies and the AML file. 

There are some problems that need to be considered for the implementation: An AMLX package with the same name could already exits at the given output path. In this case there shall be the option to overwrite the existing package.
The module assumes that the AML file is correct and the list of all given dependencies is complete. However, it needs to find all of the listed files and transfer them to a central place to generate the package. For this purpose the Windows Temp directory is suitable.

To complete the packaging, an existing library can be used. It is part of the AML.Engine NuGet pack-age and can be found in the class “AML.Engine.AmlObjects.AutomationMLContainer.”

# 6. Design
The following activity diagram shows the process that shall be stared when calling the “compress” method. This method will be the main part of the module. It can be implemented in a single class called AMLPackager.cs.

<img width="800" alt="Activity Diagramm" src="https://user-images.githubusercontent.com/50714940/81501956-52a10980-92db-11ea-8c5c-462a17fea69c.png">

_*Algorithm designed by TINF17C/GSD2AML-Converter Team_

## 6.1. Risks
The AML Packager module interacts with the Converter module and while it assumes that all the given information is correct that could be wrong. This would lead to an incomplete AMLX package or even to an incorrect AML file.
These problems can be minimized by performing tests on all the modules, described in each module documentation and the System Test Plan and the System Test Report.
One of the biggest problems that could occur working with this module regards the operating system. It is possible that the right to access the file system and special directories are missing. This risk can be minimized by starting the program with administrator privileges. When users try to start the program without sufficient rights, the user receives a suitable error message.

# 7. Implementation
All the functionality described in the module documentation “Compressor” from the original developers are still describing the implementation accurately, because there was no addition to make.

The process described in chapter 8 can be implemented in the class AMLPackager.cs with different methods. Their functionality will be explained in the following:

_**1. “Zip”:**_ <br> _A function taking a directory path as input and packaging the content to a .amlx package. It also gets a destination path as input where the resulting zip file is saved. It catches any exceptions and uses the logger module to inform the user using logging level “error”._ <br>
_**2. “CreateTmpDirectory”:**_ <br> _A function that takes in a name as input and creates an equally named folder in the Windows-Temp directory and returns the path to it. It catches any exceptions and uses the logger module to inform the user using log-ging level “error”._ <br>
_**3. “CopyFile”:**_ <br> _A wrapper function taking a source and a destination path. The function will copy the source file to the destination. It catches any exceptions and uses the logger module to inform the us-er using logging level “error”._ <br>
_**4. “DeleteFolder”:**_ <br> _Given a path deletes the folder specified by that path. The function catches any exceptions and uses the logger module to inform the user using logging level “error”._ <br>
_**5. “Compress”:**_ <br> _A function wrapping functions 1-4 to an end-to-end process. This function takes as input the path to the AML file, a list of resource paths and the destination. From that it uses functions 1-4 to do the following:_ <br> 
* _Creates a folder called “DD2AML” in the Windows-TMP directory._
* _Copies all resources to that folder._
* _Copies the AML file to that folder._ 
* _Uses the AML.Engine library to package the content of the “DD2AML” folder. The input destination path includes information about how the package shall be named and where it will be stored. The function catches occurring exceptions and uses the logger module on level “error” to inform the user. On success the function logs a success message on level “info”._

<img width="900" alt="Log File success" src="https://user-images.githubusercontent.com/50714940/81502075-0b674880-92dc-11ea-919c-3ef1ef1b8b44.png">
<br>
<br>

_**6. “CreateDirectory”:**_ <br> _A helper function for creating directories that might or might not already exist. This function is used by “CreateTmpDirectory”._

_*Main tasks of the function described by TINF17C/GSD2AML-Converter Team_

All log files mentioned above can be found in “C:/Users/[your user]/AppData/Local/DD2AML/Logs/[GUI | CLI]/”.

The .Net IO functionality is used to interact with the file system and handle the different paths.
All the functions contained in the AMLPackager class are “private” except the “compress” method that is used as an interface. All the other modules and programs that want to use the library can start the packaging process.
Additionally, the whole code is documented using C#XML documentation comments. These comments can be read by machines and therefore used to provide useful information to the developers of the stand-alone library.

# 8. Module Test
The AML Packager module can be tested with four different Unit Tests with the White-Box view.
All the source code regarding these four tests are available: [https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Test/AmlPackagerTest.cs ](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Test/AmlPackagerTest.cs )

## 8.1. Component Testplan
| Test-ID | Feature ID | Test Specification (Description or TCS) |
|---------|------------|-----------------------------------------|
| 1 | LF40 | This test simulates a complete compression process and validates the results. <br> To achieve this kind of test, the AML Packager needs some information: <br> 1. Test AML file <br> 2. Resource file <br> 3. valid destination path <br> The AML Packager should compress these files to an AMLX package and stores it to the given destination path. The test will be successful, when the package is stored to the correct destination path and if it is complete.|
| 2 | LF40 | Tests if the AML Packager fails when users forget to enter a name for the AML file that should be packed. |
| 3 | LF40 | Tests if the AML Packager fails when the destination path is empty. |
| 4 | LF40 | Tests if the AML Packager works with an empty resource array. |

## 8.2. Component Testreport
| Test-ID | Pass/Fail | If failed: Test Oberservation | Date | Tester |
|---------|-----------|-------------------------------|------|--------|
| 1 | Pass | - | 10.05.2020 | N.Baitinger |
| 2 | Pass | - | 10.05.2020 | N.Baitinger |
| 3 | Pass | - | 10.05.2020 | N.Baitinger |
| 4 | Pass | - | 10.05.2020 | N.Baitinger |

# 9. Summary
This module implements all the necessary requirements and it is sufficiently tested. Relevant information regarding the packaging process is logged to inform the user.

The current version of this module stores all the resource files of the given DD-file into the top-level directory of the AMLX directory. To improve this file structure future versions of this AML Packager could distinguish between different types of resources like pictures and the original DD-file for example. All the different types of resources could be stored into different sub-directories. However this feature would not improve the functionality of this module, so the priorities lied elsewhere.

# 10. Appendix
## 10.1. References
1. [SRS](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/System-Requirements-Specification)
2. [STP](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/Systemtestplan)
3. [STR](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/Systemtestreport)

## 10.2. Code
The functionality described above can be found in the library path of the project: [AMLPackager](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Lib/AMLPackager.cs )

## 10.3. Module Test Cases
|Test-ID | Name | Description | 
|--------|------|-------------|
| 1 | TestAML-Packager | Complete packaging process |

| Step | Action | Expected Result |
|--------|------|-------------|
| 1 | Assume a test AML and a test resource file to be given. | |
| 2 | Call function with test data and an appropriate test directory path “tst/myAMLX.xml”. | myAMLX.xml is created correctly |
| 3 | Unzip the myAMLX.xml file and compare the content with the test files | The archives con-tent is equal to the test files. |

***

|Test-ID | Name | Description | 
|--------|------|-------------|
| 2 | FailOnO-mittedAMLName | Checks if an empty AML name string is passed correctly. |

| Step | Action | Expected Result |
|--------|------|-------------|
| 1 | Assume a test AML and a test resource file to be given. | |
| 2 | Call compress but with empty AML string instead of the file name. | Compress function raises an error.|

***

|Test-ID | Name | Description | 
|--------|------|-------------|
| 3 | FailOnO-mittedDes-tina-tionPath | Checks if an empty desti-nation path is handled correctly. |

| Step | Action | Expected Result |
|--------|------|-------------|
| 1 | Assume a test AML and a test resource file to be given. | |
| 2 | Call compress but with an empty destination string. | Compress function raises an error.|

***

|Test-ID | Name | Description | 
|--------|------|-------------|
| 4 | TestEmpty-Resources | Checks if an empty resource array is handled correctly. |

| Step | Action | Expected Result |
|--------|------|-------------|
| 1 | Assume a test AML and a test resource file to be given. | |
| 2 | Call compress but with an empty resource array string. | Compress function successfully builds the package.|