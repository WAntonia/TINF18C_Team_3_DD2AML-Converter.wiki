**Table of Contents**
- [1. Introduction](#1-introduction)
  * [1.1. Product Environment](#11-product-environment)
  * [1.2. Use Cases](#12-use-cases)
- [2. Product Requirements](#2-product-requirements)
  * [2.1. /LF10/ File format analysis](#21-lf10-file-format-analysis)
  * [2.2. /LF20/ File validation](#22-lf20-file-validation)
  * [2.3. /LF30/ Conversion](#23-lf30-conversion)
  * [2.4. /LF40/ AML Packager](#24-lf40-aml-packager)
  * [2.5. /LF50/ Library](#25-lf50-library)
  * [2.6. /LF60/ Command Line Interface](#26-lf60-command-line-interface)
  * [2.7. /LF70/ Graphical User Interface](#27-lf70-graphical-user-interface)
  * [2.8. /LF80/ Error handling](#28-lf80-error-handling)
  * [2.9. /LF90/ Installation Wizard](#29-lf90-installation-wizard)
  * [2.10. /LF100/ CAEX Version](#210-lf100-caex-version)
- [3. Product Data](#3-product-data)
  * [3.1. /LD10/AML-DD](#31-ld10aml-dd)
  * [3.2. /LD20/AMLX Package](#32-ld20amlx-package)
  * [3.3. /LD30/File types](#33-ld30file-types)
- [4. Non-Functional Requirements](#4-non-functional-requirements)
  * [4.1. /NF10/ System Environment](#41-nf10-system-environment)
  * [4.2. /NF20/ Portable Program](#42-nf20-portable-program)
  * [4.3. /NF30/ License ](#43-nf30-license)
- [5. References](#5-references)
- [6. Glossar](#6-glossar)

# 1. Introduction
The goal of this project is to develop software that supports the conversion of a Fieldbus-specific device description file such as IODD and CSP+ to an AutomationML/CAEX V2.15 file or AutomationML/CAEX V3.0. For this purpose, an already created conversion tool named GSD2AML will be extended with the two mentioned conversion rules. The main function of the software is to convert the given device description (DD) file into the corresponding AML file. For this to be possible, the converter must automatically recognize the respective input format so that it can be converted according to the conversion rules. The software should include a library module that allows the software to be used in other projects to perform the conversions, a command-line program that directly converts the file, and a graphical user interface for better usability that has the same features but is more user-friendly.

## 1.1. Product Environment
The software is mainly used by manufacturers and other companies who need to manage various device description files. The device description files of the types GSD, IODD and CSP+ are supported, whereby an independent program only for the conversion of GSD files al-ready exists. Now it will be extended by the transformation rules mentioned above.

An IODD (IO Device Description) file describes the sensors and actuators of a system or components. It also contains information about identity, parameters, process data, communication and more. It is written in XML format, like AML, which ensures a conversion.
CSP+ (Control & Communication Profile) is used to describe components of the CC-Link Family or those which are compatible with them.

When working with different device description files, it may be useful to normalize them to make it easier to continue working with them. In this case, the files could be converted to AML, an exchange format developed as an open standard. During conversion, all important data and information are read from the device description file and stored in AML.
AutomationML (AML) is short for Automation MarkUp Language and is used to describe parts of automation plants as objects. These objects can consist of multiple other objects and be part of a larger assembly of objects. That way AML can be used to describe a single screw or an entire robot with the necessary level of detail. AML makes use of various stand-ards to describe plant components.
1.	CAEX (Computer-Aided Engineering Exchange) to describe attributes of objects and their relations in a hierarchical structure. This is called a system topology. In this respect, CAEX forms the overarching integration framework of AutomationML.
2.	COLLADA to describe the geometry and 3D models of objects
3.	COLLADA also integrates motion planning. It describes the connections and relations of moveable objects, which is called Kinematics
4.	PLCopen XML describes the logic. Internal behavior and states if objects, action-sequences and I/O connections are implemented via this format.

<img width="600" alt="Product Enviroment" src="https://user-images.githubusercontent.com/50714940/79961105-86300700-8486-11ea-86c6-06dadbe7bf50.jpeg">


## 1.2. Use Cases
The software includes a library that can be integrated into other software, a command-line interface and a graphical user interface, whereby the library and the program available as CLI or GUI are two independent programs.

<img width="450" alt="UseCases_Library_Übersicht" src="https://user-images.githubusercontent.com/56505951/68152369-cc7ac380-ff43-11e9-93df-6d248be79425.png">
<img width="450" alt="UseCases_GUI_Übersicht" src="https://user-images.githubusercontent.com/50714940/81335416-e12d4500-90a7-11ea-9d61-464d475d679a.png">

### 1.2.1. <UC.001> File conversion command line

|Related Business Process: |<BP.001>: File conversion|
|--------------------------|-|
|**Use Cases Objective:**|User wants to convert his DD file to an AMLX file using the command line interface.|
|**System Boundary:**|Program itself is the system boundary.|
|<br>**Precondition:** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| - The program must be installed on the device. <br> - “dd2aml” needs to be registered as an environment variable <br> - The DD file must be without errors.|
|**Postcondition on success:**|The command line interface should not be closed be-fore the conversion is finished.|
|**Involved roles:**|User and Converter|
|**Triggering Event:**|Typing dd2aml file with a valid FILEPATH in the command line|

<img width="450" alt="UseCase_CommandLine_Detailliert" src="https://user-images.githubusercontent.com/50714940/79948489-4102d980-8474-11ea-8045-51201f3acd57.png">

### 1.2.2. <UC.002> File conversion GUI
|Related Business Process: |<BP.001>: File conversion|
|--------------------------|-|
|**Use Cases Objective:**|User wants to convert his DD file to an AMLX file using the GUI.|
|**System Boundary:**|Program itself is the system boundary.|
|**Precondition:** &nbsp; &nbsp;|- The program must be installed on the device. <br> - The DD file must be without errors.|
|**Postcondition on success:**|The program should not be closed before the conversion is finished.|
|**Involved roles:**|User and Converter|
|**Triggering Event:**|Program is started.|

<img width="450" alt="UseCase_GUI_detailliert" src="https://user-images.githubusercontent.com/50714940/79948872-f2097400-8474-11ea-9273-1e280ec372a6.png">

### 1.2.3. <UC.003> Library usage
|Related Business Process: |<BP.002>: Library implementation|
|--------------------------|-|
|**Use Cases Objective:**|Possibility for a developers to implement this project in their software.|
|**System Boundary:**|Program itself is the system boundary.|
|**Precondition:** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;|The library needs to have a clearly documented interface and must be downloadable from GitHub. It needs to be published under the AGPL-license.|
|**Postcondition on success:**|The DD file was successfully converted into an AMLX package.|
|**Involved roles:**|Developer and library|
|**Triggering Event:**|Developer wants to implement a conversion function to his project.|

<img width="250" alt="UseCase_Library_Detailliert" src="https://user-images.githubusercontent.com/50714940/79948977-16655080-8475-11ea-8e98-95d84cad5872.png">

# 2. Product Requirements
The following functionalities shall be supported by the system.

### 2.1. /LF10/ File format analysis
Before starting the conversion to AML, it is necessary to import the file the user wants to convert. Therefore, the user selects an IODD or CSP+ file. The component shall check if it is one of the listed formats and recognize it as one of the given formats. In case of violation, the user is asked to import another file. Otherwise, it will continue with the “File validation".

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |

### 2.2. /LF20/ File validation
The „File validation“ shall check if the import file is serializable. In case of a successful serialization, the import file is considered valid and the file shall be checked for essential data regarding the conversion. If such data is missing an error shall be reported. Otherwise, the file will be accepted.

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |

### 2.3. /LF30/ Conversion
The main feature is to convert IODD and CSP+ files into AML-files. Therefore, the “Conversion” shall check the certain features of each file format and convert them into the AML notation. The conversion results are either returned as a string or stored with its dependencies in an AMLX package. This procedure is described in the component “AML Packager”.

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |
| filetype | the file is either IODD or CSP+ |

### 2.4. /LF40/ AML Packager
The “AML Packager” shall collect all files and resources and create the required AMLX. The package will contain the generated AML file and all the corresponding files. The name and the output directory of the AMLX are by default the same as those of the input file.

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |
| outputfilepath (optional) | location where the resulting AMLX package shall be stored |
| filename (optional)| filename of resulting AMLX package |

### 2.5. /LF50/ Library
The Library shall be used on its own, so developers can use it in their projects. So after converting the given DD-file, the resulting AML file will be either returned as a string or stored with its dependencies in an AML package.

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |
| return type | String or AMLX package |

### 2.6. /LF60/ Command Line Interface
The user can start the conversion with the command-line interface to interact with the program. The conversion will use the API of the library. The command-line tool shall provide the requests to the user for the needed inputs and provide error information to the user. The resulting AML file will be either returned as a string or stored with its dependencies in the AMLX package.

<img width="650" alt="Command Line Interface" src="https://user-images.githubusercontent.com/50714940/81335882-9bbd4780-90a8-11ea-8155-e4f7836353e2.png">

### 2.7. /LF70/ Graphical User Interface
The second option for the user to interact with the program is the GUI tool. It also uses the API of the library for the conversion. It shall provide the user with the necessary requests to start the conversion and give error information when needed.

<img width="650" alt="Graphical User Interface" src="https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/blob/master/SOURCE/res/GUI.jpg">

### 2.8. /LF80/ Error handling
The software shall be able to provide the user with understandable error messages. Therefore, an error mechanism is implemented. It should be comprehensible what type of problem occurred, so users and other developers who use the library can handle errors easily.

### 2.9. /LF90/ Installation wizard
The software shall be installed using an installation wizard (Graphical User Interface).

### 2.10. /LF100/ CAEX Version
The user shall decide which version of the AutomationML/CAEX he or she wants to have. So the software needs to give the opportunity to choose between the versions 2.15 and 3.0. The conversion into both AML/CAEX versions must be supported by the Library.


# 3. Product Data

This section describes the initial Logical Data Model from the previously described functionalities and the context level diagram.   The data requirements describe the (business) data needed by the application system via its interfaces.

### 3.1. /LD10/AML-DD
The system shall create an AML root file with versioning header and a "SystemUnitClass" with the descriptions, identification and interface information of the Profinet Device, also an external Reference to the original file.

### 3.2. /LD20/AMLX Package
The system shall store an AMLX file containing the AML root file, the original file and the device picture file. 

### 3.3. /LD30/File types
The system shall work with a valid GSD, IODD or CSP+ file.


# 4. Non-Functional Requirements
This section describes the non-functional requirements for the product. 

### 4.1. /NF10/ System Environment
The software requires Windows 7 or higher. It also requires the Framework to be installed in Version x or higher. 
The framework is automatically included in the required Windows version.

### 4.2. /NF20/ Portable Program
The software shall exist as a portable program. This can be achieved by packing the necessary files and the runnable program in a ZIP file.
During the installation no registry entry is required. So the installation is only performed for the current local user. Basically it is not an installation, but rather the unpacking of the program files on the PC.

### 4.3. /NF30/ License
The software shall be published under the AGPL v3.0 license.[1]

# 5. References
[1] [Free Software Foundation: GNU AFFERO GENERAL PUBLIC LICENSE Version 3, 19 November 2007. retrieved 05.11.2019](https://www.gnu.org/licenses/agpl-3.0.de.html)

# 6. Glossar
**AML**	Automation Markup Language is an open standard data format for storing and exchanging plant planning data.

**AML DD** AML Device Description

**AMLX** AML Package

**CAEX** Computer-Aided Engineering Exchange

**CLI** Command Line Interface

**CSP+** Control and Communication System Profile

**GUI**	Graphical User Interface

**GSD** General-Station-Description

**IODD** Input/Output Device Description

**PN** Profinet

**ZIP** ( _zipper_ ) is an archive file format that supports lossless data compression