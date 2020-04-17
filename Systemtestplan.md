**Table of Contents**
- [1. Scope](#1-scope)
- [2. Definitions](#2-definitions)
- [3. Product Names and Attributes](#3-product-names-and-attributes)
- [4. Features](#4-features)
- [5. Test Preparation Strategy](#5-test-preparation-strategy)
- [6. Test Execution Strategy](#6-test-execution-strategy)
- [7. Test Equipment](#7-test-equipment)
- [8. Test Schedule and Budget](#8-test-schedule-and-budget)
- [9. Test Planning](#9-test-planning)
- [10. References / Standards](#10-references--standards)
- [11. Appendix: Testcases](#11-appendix-testcases)
  * [11.1. Testsuite \<TS-001: Conversion Library\>](#111-testsuite-ts-001--conversion-library)
  * [11.2. Testsuite \<TS-002: Command Line Interface\>](#112-testsuite-ts-002-command-line-interface)
  * [11.3. Testsuite \<TS-003: Graphical User Interface\>](#113-testsuite-ts-003-graphical-user-interface)

# 1. Scope
The STP (System Test Plan) specifies the test strategy and test planning. It references tests to be performed to verify the accordance of the demanded features given by the SRS (System Requirements Specification) to the implemented features. The document derived from the STP is the STR (System Test Report) where additionally the results are given. 

# 2. Definitions

TC Testcase

TS Testsuite

MC Multicast

CLI Command Line Interface

GUI Graphical User Interface

# 3. Product Names and Attributes
The following test objects must be verified: 
|Ref.-Id &nbsp; |Product Number|Product Name| Product Description|
|--------------------------|-|-|-|
|1|Build v1.0 | DD2AML Conversion Library |Library which is responsible for the conversion to AML |
|2|Build v1.0 | DD2AML CLI and GUI| Command Line Interface and Graphical User Interface for conversion|

# 4. Features
The following requirements must be verified, as long as they are not classified as “not to be tested”.
This table shows the test coverage between functionality and test suites or test cases.
|Req.-Id &nbsp;|Functionality|Prioritiy|Testsuite ID|
|--------------------------|-|-|-|
|LF10: Format analysis|Checks which file format was selected |A|TS-001: Conversion Library|
|LF20: Input validation|Checks whether input file can be serialized|A|TS-001: Conversion Library |
|LF30: Conversion|- Converting an IODD file to AML <br> - Converting a CSP+ file to AML | A <br> A |TS-001: Conversion Library||
|LF40: Compressor|Creates the AMLX package | B |TS-001: Conversion Library|
|LF50: File conversion library| - Converts a file to an AML string <br>  - Converts a file to an AMLX package| B <br> A |TS-001: Conversion Library|
|LF60: File conversion command line| Conversion using a CLI | A | TS-002: CLI|
|LF70: File conversion GUI|Conversion using a GUI | B | TS-003: GUI |
|LF80: Error handling| Provides the user with understandable error messages  | B |TS-001: Conversion Library |
# 5. Test Preparation Strategy
The creation of tests will be application case-based. Three main application cases can be identified, the conversion library, the CLI, and the GUI.

The Conversion Library contains the main functions of the converter. The correct conversion of an IODD file and a CSP+ file must be tested. The conversion can only be triggered by using the provided interfaces. The functionality of the library is therefore tested particularly using the CLI, which the library uses for the conversion.

The CLI is another main application case. It is used to pass arguments like the file path of the input file and optionally the output path to the application to start the conversion. As there are several flags that can be passed to the command line tool, the equivalence class method will be used to reduce the number of tests.

The GUI is the last main application case. Unlike the CLI, the Gui provides input fields in which the respective file path is inserted. These fields must be checked.
# 6. Test Execution Strategy
Since it is a further development of an already existing software, a complete test is not necessary, but it is still useful. The test should be divided into the following phases:

1) Command Line Interface 
2) Conversion Library
3) Graphical User Interface

Since the CLI is needed for the conversion so that the conversion library can be tested and used, the CLI is tested first. 

To verify that the conversion of an IODD or CSP+ file to an AML file works correctly, which is the main function of the program, it is tested next.

In the end, the GUI is tested.

# 7. Test Equipment
The following equipment must be available for testing:
* A computer with Windows 10
* Installed AutomationML Editor ([Download here](https://www.automationml.org/o.red/uploads/dateien/1581316979-AMLEditor%205.3.3.SetupX64.zip))
* The DD2AML software to be tested

# 8. Test Schedule and Budget
EVENTUELL BILD VON GANNT-CHART EINFÜGEN

Testing of the CLI begins as soon as the CLI is completed. This makes it possible to make necessary corrections quickly.
The conversion library can only be tested once the rules for one input format, but preferably both input formats, have been established. Since only minimal changes are made in the installer of the GUI, the GUI can be tested as soon as all adjustments intended for the GUI have been made. 

No budget is needed for the tests, as they are all performed by hand.

# 9. Test Planning
|Testsuite|Test objective &nbsp; |Testplan Creator &nbsp;|Testplan Reviewer &nbsp; |Tester|
|--------------------------|-|-|-|-|
|TS-001|Conversion Library | Antonia Wermerskirch |Bastiane Storz| Nora Baitinger | 
|TS-002|Command Line Interface | Antonia Wermerskirch |Bastiane Storz | Lara Mack |
|TS-003|Graphical User Interface | Antonia Wermerskirch |Bastiane Storz | Bastiane Storz |
# 10. References / Standards
[1] SRS TINF18C DD2AML

# 11. Appendix: Testcases
## 11.1 Testsuite \<TS-001:  Conversion Library\>
## 11.2. Testsuite \<TS-002: Command Line Interface\>
## 11.3. Testsuite \<TS-003: Graphical User Interface\>