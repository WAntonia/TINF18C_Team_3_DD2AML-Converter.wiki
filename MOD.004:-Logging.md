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
The Logging module interacts with most of the other modules. It is called every time an error occurs, a waring must be displayed or information about the program sequence should be logged.
There is a difference between the logging mechanism regarding the library, the GUI tool and the CLI.

![Komponentendiagramm_Logging](https://user-images.githubusercontent.com/50714940/80134150-9c30eb00-859e-11ea-826e-d42e01ebcb5f.jpg)

# 5. Analysis
This module deals with warnings, error messages and logging information about the program. This information shall be understandable to users and developers and should be sorted in one log file per execution. The logfiles should be available for the users and therefore be stored locally to a concise directory.

# 6. Design
The logging module is divided into three different parts. There is the logging interface used in the library and the logger for the command line interface and for the graphical user interface.

First of all the design for the logging interface: It has to provide a log function that includes an enumeration for the different log levels. These different log levels have the values “Info”, “Warning”, “Error”, “Trace”, “Debug”, “Fatal” and “Off”.
All the logs that are provided by this interface contain the log level and a message. Both are written as a new line into the log file for the current conversion execution.
In order to work properly, the library needs a variable to hold a static logger that can be used by other modules. This variable should be set by all programs (in this case the CLI or the GUI) that want to use the library. 

The logger of the GUI and the CLI will be implemented as two different classes, one for each of the interfaces. They both define the function called log that is used by the logging interface of the library.
These functions need to fulfill some tasks:
1. Create a log file at the beginning of each execution.
2. Write all the log levels into this file.
3. Add the log messages.
4. Provide the user with important information about the conversion process and eventually occurring problems.

To achieve these goals an external free and open-source logging platform “NLog” can be used. It is a NuGet package available for the .Net platform. The advantage of this platform is that it is widely spread and can be used easily.

## 6.1. Risks
The Logging module uses the platform “NLog” as an external reference. Only the main function of “NLog” is used so the risk of bugs or other changes in this interface is not very high.

Another problem that could arise is missing privileges regarding the operating system. Missing rights for accessing the file system will endanger the need to write log files and therefore prevent the mod-ule from fulfilling its task. However that risk can be eliminated by using administrator privileges.

# 7. Implementation
The tasks described in chapter 6 shall all be implemented by the Logger. Therefore the three different parts mentioned will be implemented as follows: 

_The library interface is implemented using the example of the “NLog” log function. The log levels cor-respond to the log levels of “NLog”._
_The “Converter” class of the library gets a public static property to provide the other modules of the library with the same logger._
_The “Logger” classes of the Dd2Aml.CLI and the Dd2Aml.Gui defines an “NLog.Logger” on which only the log function is called with the corresponding log level and message. All described parts were set public, because they are only used by other modules and programs.*_

_*TINF17C/GSD2AML-Converter Team_

# 8. Module Test
Two parts of the Logger module can be tested. The logging interface implemented in the Library mod-ule can’t be tested because it doesn’t implement its own functions.
However the Logger classes “Logger.cs” of the CLI module and the GUI module are tested with Unit Tests and White-Box view.

The source code this these Unit Tests can be found: [https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Test/LoggingTest.cs ](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Test/LoggingTest.cs ) 

## 8.1. Component Testplan
| Test-ID | Feature ID | Test Specification (Description or TCS) |
|---------|------------|-----------------------------------------|
| 1 | LF80 | This test verifies if the CLI creates log files and writes logs into this file. |
| 2 | LF80 | This test verifies if the GUI creates log files and writes logs into this file. |

## 8.2. Component Testreport
| Test-ID | Pass/Fail | If failed: Test Oberservation | Date | Tester |
|---------|-----------|-------------------------------|------|--------|
| 1 | Pass | - | 10.05.2020 | N.Baitinger |
| 2 | Pass | - | 10.05.2020 | N.Baitinger |

# 9. Summary
The module implements the requirements completely. If an error during the logging process occurs, no information can be shown to the user, because this module is responsible for error documentation.
However this module implements a state-of-the-art logging mechanism for desktop environments and therefore no enhancements are currently needed.

# 10. Appendix
## 10.1. References
1. [SRS](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/System-Requirements-Specification )
2. [STP](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/Systemtestplan )
3. [STR](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/Systemtestreport )
## 10.2. Code
The code for this module can be found at four different locations:
* [CLI Logger](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.CLI/Logger.cs) 
* [GUI Logger](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Gui/Logger.cs) 
* [Library Logging Interface](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Lib/Logging/ILoggingService.cs)
* [Logging Variable Converter](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/src/Dd2Aml.Lib/Converter.cs)

## 10.3. Module Test Cases
| Test-ID | Name | Description | 
|---------|------|-------------|
| TC-001-002 | File Validation with invalid input file | The test case verifies that errors are detected during the validation of the input file and a corresponding error message is displayed with a description of the error and line details in the log.|

| Test Step | Test Action | Expected Result |
|-----------|-------------|-----------------|
| 1 | Install the DD2AML tool and open the CLI by typing cmd in the windows search. | The DD2AML tool is installed on the system. The CLI is open. |
| 2 | Select a valid input file for the validation, for example: dd2aml –input /filePathTo/BrokenBalluff-BNI_IOL_355_S02_Z013-20170315-IODD1.1.xml | The conversion is aborted after the failed validation. |
| 3 | Then open the logs of the CLI. These can be found under: C:\Users\USERNAME\AppData\Local\DD2AML\Logs\CLI | After replacing the USERNAME tag with the real username, the CLI folder with all logs opens. The most recent log is opened. |
| 4 | Look at the first error message in the logs. | The error message can be found ap-proximately in the 5th line. Detailed information about the error, as well as line details are given. |