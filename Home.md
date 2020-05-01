# Welcome to the DD2AML-Converter wiki!

<img width="400" alt="Logot" src="https://user-images.githubusercontent.com/50714940/79757097-e0f91f80-831b-11ea-9681-fcf24288b423.png">

## The goals of this project

For the conversion of device description files for Profinet devices (called PN-GSD) to AML, a tool called GSD2AML exists. GSDML is short for “General Station Description Markup Language” and AML is short for “Automation Markup Language”. Both formats are based on XML.

The goal of this project is to develop a software which can convert other field-bus-specific formats to AML. Those formats will be IODD and CSP+ and the software should be able to recognize the given format on its own.  

The generated AML-DD (“AML-Device-Description") must contain an AML root file with all the necessary information. The AML-DD with its companion files shall be contained in an AMLX package which can be loaded into the AML editor.  

The software shall be implemented as a library and supplied with a command-line interface-based reference implementation and should also be usable trough a graphical user interface.  

The documentation of the software as well as the documentation of the development and project is also part of the goal. 
