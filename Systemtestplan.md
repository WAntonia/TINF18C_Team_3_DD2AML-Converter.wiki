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
     + [11.3.1 \<TC-003-001\> (GUI Input field verification)](#1131-tc-003-001-gui-input-field-verification)
     + [11.3.2 \<TC-003-002\> (GUI Input file selection via file explorer)](#1132-tc-003-002-gui-input-file-selection-via-file-explorer)
     + [11.3.3 \<TC-003-003\> (GUI Input field verification)](#1133-tc-003-003-gui--input-file-selection-via-drag-and-drop)
     + [11.3.4 \<TC-003-004\> (GUI Output file path generation)](#1134-tc-003-004-gui-output-file-path-generation)

# 1. Scope
The STP (System Test Plan) specifies the test strategy and test planning. It references tests to be performed to verify the accordance of the demanded features given by the SRS (System Requirements Specification) to the implemented features. The document derived from the STP is the STR (System Test Report) where additionally the results are given. 

# 2. Definitions

**TC** Testcase

**TS** Testsuite

**MC** Multicast

**CLI** Command Line Interface

**GUI** Graphical User Interface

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
|LF80: Error handling| Provides understandable error messages to the user| B |TS-001: Conversion Library |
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
* A computer with Windows 7 or higher.
* Installed AutomationML Editor ([Download here](https://www.automationml.org/o.red/uploads/dateien/1581316979-AMLEditor%205.3.3.SetupX64.zip))
* The DD2AML software

# 8. Test Schedule and Budget
![image](https://user-images.githubusercontent.com/56505951/81472834-b1428680-91fa-11ea-9253-50449584a59f.png)

The testing of the CLI begins as soon as the CLI is completed. This makes it possible to make the necessary corrections quickly.
The conversion library can only be tested once the rules for one input format, but preferably both input formats, have been established. Since only minimal changes are made in the installer of the GUI, the GUI can be tested as soon as all adjustments intended for the GUI have been made. 

No budget is needed for the tests, as they are all performed by hand.

# 9. Test Planning
|Testsuite|Test objective &nbsp; |Testplan Creator &nbsp;|Testplan Reviewer &nbsp; |Tester|
|--------------------------|-|-|-|-|
|TS-001|Conversion Library | Antonia Wermerskirch |Bastiane Storz| Nora Baitinger | 
|TS-002|Command Line Interface | Antonia Wermerskirch |Bastiane Storz | Lara Mack |
|TS-003|Graphical User Interface | Antonia Wermerskirch |Bastiane Storz | Antonia Wermerskirch |

# 10. References / Standards
[1] [SRS TINF18C DD2AML](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/System-Requirements-Specification)

# 11. Appendix: Testcases
## 11.1 Testsuite \<TS-001:  Conversion Library\>
## 11.2. Testsuite \<TS-002: Command Line Interface\>
### 11.2.1 \<TC-002-001\> (View CLI help text)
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

### 11.2.2 \<TC-002-002\> (Converting without output flag)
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

## 11.3. Testsuite \<TS-003: Graphical User Interface\>
### 11.3.1 \<TC-003-001\> (GUI Input field verification)
|**Testcase ID:**| TC-003-001 |
|--|--|
|**Testcase Name:** | GUI Input field verification |
|**Req.-ID:**| LF70|
|**Description:** | Run converter via a graphical user interface with an empty Input field. The test case ensures that a conversion is not possible without an input file.|

**Test Steps:**
|**Step**|**Action**|**Expected result**|
|:-:|-|-|
|1|Install the DD2AML Software and open the GUI.|The software is installed and the GUI window opens.|
|2|Try to start the conversion by pressing the “Convert” button at the bottom center.|Conversion not possible, because "Convert" button stays deactivated.|

### 11.3.2 \<TC-003-002\> (GUI Input file selection via file explorer)
|**Testcase ID:**| TC-003-002 |
|--|--|
|**Testcase Name:** | GUI Input file selection via file explorer |
|**Req.-ID:**| LF70|
|**Description:** |The test case verifies that only the permitted file formats can be selected as input via file explorer. Permitted file formats: .xml and .cspp. |

**Test Steps:**
|**Step**|**Action**|**Expected result**|
|:-:|-|-|
|1|Install the DD2AML Software and open the GUI.|The software is installed and the GUI window opens.|
|2|Click on the "..." button at the end of the input text field.|The file explorer opens in a new window.|
|3|Click on "Files" in the lower right corner directly above the buttons for open and cancel|A drop-down menu opens showing that only file suffix with .xml or .cspp are allowed.|

### 11.3.3 \<TC-003-003\> (GUI Input file selection via drag and drop)
|**Testcase ID:**| TC-003-003 |
|--|--|
|**Testcase Name:** | GUI Input file selection via drag and drop |
|**Req.-ID:**| LF70|
|**Description:** |The test case verifies that only the permitted file formats can be selected as input via drag and drop. Permitted file formats: .xml and .cspp|

**Test Steps:**
|**Step**|**Action**|**Expected result**|
|:-:|-|-|
|1|Install the DD2AML Software and open the GUI.|The software is installed and the GUI window opens.|
|2|Open the file explorer and select any file. Drag the selected file and drop it into the GUI input text field.|If the selected file has a valid file suffix, its absolute file path will appear in the input field. If it has an invalid suffix, it is not possible to drop the file into the input field.|

### 11.3.4 \<TC-003-004\> (GUI Output file path generation)
|**Testcase ID:**| TC-003-004 |
|--|--|
|**Testcase Name:** | GUI Output file path generation |
|**Req.-ID:**| LF70|
|**Description:** |The test case verifies whether an output file is automatically suggested for a given input. This output file should no longer have the file format of the input file in its name.|

**Test Steps:**
|**Step**|**Action**|**Expected result**|
|:-:|-|-|
|1|Install the DD2AML Software and open the GUI.|The software is installed and the GUI window opens.|
|2|Select a valid file of IODD, CSP+ or GSD format in the Input text box.|As soon as the file including file path is in the input field, an output file is suggested for the same directory. The output file has the suffix .amlx and does not have the file format of the input file in its name.|

**Testdata: TD-003-004**
|**Dataset**|**Input File**|**Output File**|
|:-:|-|-|
|1|.\Balluff-BNI_IOL_355_S02_Z013-20170315-IODD1.1.xml|.\Balluff-BNI_IOL_355_S02_Z013-20170315.amlx|
|2|. \0x1099_BNI CIE-508-105-Z015_2.0_en.cspp|.\0x1099_BNI CIE-508-105-Z015_2.0_en.amlx|
|3|.\GSDML-V2.33.xml|.\V2.33.amlx|