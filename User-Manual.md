**Table of Contents**
- [1. Glossar](#1-glossar)
- [2. Introduction](#2-introduction)
- [3. Installation](#3-installation)
  * [3.1. Software requirements](#31-software-requirements)
  * [3.2. Installation process](#32-installation-process)
- [4. Command Line Interface](#4-command-line-interface)
  * [4.1. Usage](#41-usage)
  * [4.2. Options](#42-options)
  * [4.3. Examples](#43-examples)
- [5. Graphical User Interface](#5-graphical-user-interface)
  * [5.1. General](#51-general)
  * [5.2. Usage](#52-usage)
  * [5.3. Copyright](#53-copyright)
- [6. Log files](#6-log-files)
  * [6.1. Storage location](#61-storage-location)
  * [6.2. Log files](#62-log-files)

# 1. Glossar
**.NET**    The .NET Framework is a software development and runtime environment developed by Microsoft for Microsoft Windows.

**AML**  Automation Markup Language is an open standard data format for storing and exchanging plant planning data.

**AML DD**  AML Device Description

**AMLX**  AML Package

**CAEX**  Computer-Aided Engineering Exchange

**CLI**  Command Line Interface

**CSP+** Control and Communication System Profile

**GUI** Graphical User Interface

**GSD** General-Station-Description

**IODD** Input/Output Device Description

**PN** Profinet

**ZIP**   ( zipper ) is an archive file format that supports lossless data compression

# 2. Introduction
The main usage of the DD2AML-Converter is the conversion of a DD-File with the formats GSD, IODD and CSP+ to an AML file or even an AML Package.
AML is a file format developed as an exchange format with an open standard. For interoperability and an easier exchange, the data is normalized by conversion to AML.

To achieve this conversion there are three different ways:
1. The conversion can be done via a Command Line Interface (CLI).
2. The conversion can be started and the results get via a Graphical User Interface (GUI), especially for those who feel uncomfortable with a CLI.
3. Developers can use the Library - that is the main part of the software - to convert DD-files as well but return the corresponding AML file as a string to work with it in their own projects.

This software will be used in environments where users need to manage engineering data for Profinet devices. The data about Profinet devices can be saved in different xml based files like PN-GSD, IODD or CSP+. These files contain the basic information about what the Profinet device is capable of.

The DD2AML-Converter supports the conversion of syntactically valid GSD, IODD and CSP+ files. The returning AML file uses either the CAEX Version 2.15 or the newer CAEX Version 3.0. All the files refer-ring to the original DD-file are saved within the AML Package (AMLX).

# 3. Installation
## 3.1. Software requirements
The software requires the .NET Framework to be installed in Version 4.7 or higher. As a result, a PC with Windows 7 SP 1 or later is also required.

## 3.2. Installation process
To install the Command Line Interface and the Graphical User Interface, it is sufficient to download the installer available under [Release DD2AML Converter](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/releases). After downloading it, the users only need to follow the guidance of the installation wizard to install the program.
During the installation process, users can select the installation for all users working on the PC or only the current user. It is also possible to select the folder where the software should be installed and if a desktop icon and/or a shortcut into the start menu shall be created.
Users have the possibility to repair or uninstall the program using the installer again.
Please, notice that it is not possible to install only the CLI or the GUI.

The second possibility to get the program, is to download the provided zip file, available under h[Release DD2AML Converter](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/releases) as well, and extracting the content into a folder on the local disk. So, no installation is needed necessarily.

# 4. Command Line Interface
<img width="800" alt="CLI" src="https://user-images.githubusercontent.com/50714940/81539173-21bee400-9370-11ea-9516-cab5e436d807.png">

## 4.1. Usage
There are two ways how the CLI can output the result of the conversion:
1. The generated AMLX file containing the AML root file, the original DD-file, and all the other referred files like pictures of the device.
2. A string containing the content of the AML file.

After the installation of the program is finished, it is possible to call the help using the commands “dd2aml” or “dd2aml –help” in a terminal.

To start the conversion of a DD-file that is one of the listed formats (GSD, IODD or CSP+) to AML the file path must be entered after “dd2aml”.

## 4.2. Options
There are also a view different parameters that can be set to influence certain factors of the conversion:

| Parameter | Description and value range |
|-----------|-----------------------------|
| -i, --input ‘file’ _(required)_ | The path to the DD-file you want to convert. <br> For example: _‘C:\Users\User\Documents\example-IODD1.1.xml’_ |
| -o, --output ‘file’_(optional)_ | Set the path of the output directory. Default is the input path of the given DD-file. The path must end with the name of the AMLX pack-age, for example:_‘C:\Users\User\Documents\example_package.amlx’_ |
| -s, --string _(optional)_ | Set the output type to a string instead of storing a file. |
| -n, --novalidate _(optional)_ | Do not validate the input DD-file. |
| -v, --version _(optional)_ | Decide the AML CAEX Version. Choose either Version 2.15 or Version 3.0. Users need to enter either 2 (for Version 2.15) or 3 (for Version 3.0). The default value is CAEX Version 2.15. |

Note: --output and –string can’t be used together

## 4.3. Examples
### 4.3.1. Conversion to AMLX
Enter the following parameter to get result shown in the picture below:
* -i "C:\Users\User\Documents\IODD_Datei\Example-IODD1.1.xml"
* -o "C:\DD2AML\IODD_Example.amlx" 
* -v 3

<img width="800" alt="Conversion to AMLX successful" src="https://user-images.githubusercontent.com/50714940/81539380-6fd3e780-9370-11ea-95c1-9b61cd6909e9.png">

You will find the package at your requested output path:

<img width="400" alt="Generated AMLX output path" src="https://user-images.githubusercontent.com/50714940/81536541-094cca80-936c-11ea-9a57-0fd4d609d45c.png">

### 4.3.2. Conversion to string
Enter the following parameter to get result shown in the picture below:
* -i "C:\Users\User\Documents\IODD_Datei\Example-IODD1.1.xml"
* -s
* -v 3

<img width="800" alt="Conversion to string sucessful" src="https://user-images.githubusercontent.com/50714940/81536648-34cfb500-936c-11ea-8e1c-eadb97232c52.png">

# 5. Graphical User Interface
<img width="800" alt="GUI" src="https://user-images.githubusercontent.com/50714940/81536721-4dd86600-936c-11ea-85f9-e88df2e7a6c1.png">

## 5.1. General
The graphical user interface is designed especially for users who feel unfamiliar with the command line interface.
The GUI is also used to convert a DD-file to AML. However, it is only possible to generate an AMLX file containing the AML root file, the original DD-file, and the other references of the device descriptions like pictures.

## 5.2. Usage
### 5.2.1. Successful conversion
Please enter the following information:
* Input file: The path where the DD-file is stored that you want to convert to AML.<br> Either use drag and drop to enter the file or write the file path into the text box. You can also use the explorer dialog, clicking on the … button.
* Output file: The location where the generated AMLX Package will be stored. <br> Enter the location or use the explorer dialog.

<img width="800" alt="Conversion with GUI instructions" src="https://user-images.githubusercontent.com/50714940/81538059-74979c00-936e-11ea-9812-adffab6a2e40.png">

* After clicking on the Convert button, the conversion will start.

When the conversion has been successful, you will see the following:

<img width="800" alt="Conversion successfully completed" src="https://user-images.githubusercontent.com/50714940/81538130-9bee6900-936e-11ea-94b4-527f2101f3d6.png">

Then you will be asked if you want to open the generated AMLX Package in the AML Editor:

<img width="800" alt="Open in AML Editor" src="https://user-images.githubusercontent.com/50714940/81538218-bcb6be80-936e-11ea-91d9-297e6392f2af.png">

There you can have a look at the generated AMLX package.

### 5.2.2. Example for unsuccessful conversion
When the given DD-file is incorrect regarding the syntax of its format, you will receive an error message containing the error in the given DD-file:

<img width="800" alt="Conversion with flawed DD-file" src="https://user-images.githubusercontent.com/50714940/81538304-dfe16e00-936e-11ea-8cb7-e75479edeae0.png">

## 5.3. Copyright
<img width="800" alt="Copyright" src="https://user-images.githubusercontent.com/50714940/81538366-f4256b00-936e-11ea-95a9-7ae0dfcab6a2.png">

# 6. Log files
The software provides the user with information about the status of the program and the conversion process. Therefore, the software creates log files for every conversion with the CLI and the GUI.
The files are stored under the following file path: ‘C:\Users\${User}\AppData\Local\DD2AML\Logs’.

Users can access the log files very easily by entering ‘%LOCALAPPDATA%’ in the navigation bar of the Windows Explorer. Users will see a list of folders and need to search for ‘DD2AML’. If the folder does not exist, the program hasn’t been used yet and no logs have been created.

Log files are stored for every execution of the CLI or the GUI. The file names contain the timestamp of the execution and the messages include information about the log level and which logger (GUI or CLI) generated it.

## 6.1. Storage location
**GUI**

<img width="200" alt="GUI Log storage location" src="https://user-images.githubusercontent.com/50714940/81538644-4d8d9a00-936f-11ea-9914-1b28e74192c1.png">


**CLI**

<img width="200" alt="CLI Log storage location" src="https://user-images.githubusercontent.com/50714940/81538619-423a6e80-936f-11ea-9951-76feb7bb439d.png">

## 6.2. Log files
### 6.2.1 Successful conversion
<img width="800" alt="Log file successful conversion" src="https://user-images.githubusercontent.com/50714940/81538820-8fb6db80-936f-11ea-8e6c-98bdb8ead32e.png">

### 6.2.2. Conversion with flawed DD-file
<img width="800" alt="Log file unsuccessful conversion" src="https://user-images.githubusercontent.com/50714940/81538837-96455300-936f-11ea-9bd9-54c5d78e7790.png">