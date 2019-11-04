Test Tabelle

| Erste Zeile | Zweite Spalte|
|------------|----------------|
|Test Inhalt| Test Inhalt|


**Table of Contents**
- [Introduction](#introduction)
  * [Product Environment](#product-environment)
  * [Use Cases](#use-cases)
- [Product Requirements](#product-requirements)
- [Product Data](#product-data)
- [Non-Functional Requirements](#non-functional-requirements)
- [References](#references)
- [Glossary](#glossary)

# Introduction
The goal of this project is to develop software that supports the conversion of a Fieldbus-specific device description file such as IODD, CSP+, and ESI to an AutomationML/CAEX V3 file. For this purpose, an already created conversion tool Names GSD2AML will be extended with the three mentioned conversion rules. The main function of the software is to convert one file into another. For this to be possible, the converter must automatically recognize the respective input format so that it can be converted according to the conversion rules. The software should include a library module that allows the software to be used in other projects to perform the conversions, a command-line program that directly converts the file, and a graphical user interface for better usability that has the same features but is more user-friendly.

## Product Environment
![Product Enviroment](https://user-images.githubusercontent.com/56505951/68145196-90406680-ff35-11e9-97ac-e1d065d7f79e.png)


## Use Cases

# Product Requirements
The following functionalities shall be supported by the system.

### 1. /LF10/ File import
Before starting the conversion to AML, it is necessary to import the file the user wants to convert. Therefore, the user selects an IODD, ESI or CSP+ file. 
The component shall check if it is one of the listed formats and recognize it as one of the given formats. In case of violation the user is asked to import another file.  Otherwise it will continue with the “Input validation".

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |

### 2. /LF20/ Input validation
The „Input validation“ shall check if the import file is serializable. In case of a successful serialization the import file is considered valid and the file shall be checked for essential data in regard to the conversion. If such data is missing an error shall be reported. Otherwise the file will be accepted.

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |

### 3. /LF30/ Conversion
The main feature is to convert IODD, ESI and CSP+ files into AML-files. Therefore, the Conversion shall check the certain features of each file format and convert them into the AML notation. The conversion results are either returned as a string or stored with its dependencies in an AMLX package. This procedure is described in the component “Compressor”.

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |
| filetype | the file is either IODD, ESI or CSP+ |
| outputfilepath (optional) | location where the resulting AMLX package shall be stored |
| filename (optional)| filename of resulting AMLX package |

### 4. /LF40/ Compressor
The Compressor shall collect all files and resources and create the required AMLX package. The AMLX package will contain the generated AML file and all the corresponding files. The name and the output directory of the AMLX package are by default the same as those of the input file.

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |
| outputfilepath (optional) | location where the resulting AMLX package shall be stored |
| filename (optional)| filename of resulting AMLX package |

### 5. /LF50/ File conversion library
The library shall provide an API for the file conversion. After acceptance the conversion shall be performed. The resulting AML file will be either returned as a string or stored with its dependencies in an AMLX package. For this, the library uses the “File import” and the “Conversion” component and eventually the “Compressor” to create the AMLX package. 

| Input field | Value Range |
|------------|----------------|
| filepath | absolute location of the import file |

### 6. /LF60/ File conversion command line
The user can start the conversion with the command line interface to interact with the program. The conversion will use the API of the library. The command line tool shall provide the requests to the user for the needed inputs and provide error information to the user. The resulting AML file will be either returned as a string or stored with its dependencies in the AMLX package.

<img width="582" alt="CLI DD2AML Converter" src="https://user-images.githubusercontent.com/50714940/68146434-41480080-ff38-11e9-9f08-63b075eb0e06.png">

### 7. /LF70/ File conversion GUI
The second option for the user to interact with the program is the GUI tool. It also uses the API of the library for the conversion. It shall provide the user with the necessary requests to start the conversion and give error information when needed.

<img width="384" alt="GUI DD2AML Converter" src="https://user-images.githubusercontent.com/50714940/68146128-9b949180-ff37-11e9-8bcb-93bb0ef1ba5b.png">

# Product Data

# Non-Functional Requirements
This section describes the non-functional requirements for the product. 

4.x./NFx0/ System Environment

The software requires Windows 7 or higher. It also requires  the  Framework  to  be  installed  in  Version  x or higher. 
The framework is automatically included in the required Windows version.

4.x./NFx0/ Portable Program

The  software  shall  exist  as  a  portable  program. This means, that there is no installation required.
This can be achieved by packing the necessary files and the runable program in a ZIP file.
# References

# Glossary