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
- [8. Summary](#8-summary)
- [9. Appendix](#9-appendix)
  * [9.1. References](#91-references)
  * [9.2. Code](#92-code)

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
This Module is the most important module because it contains the logic for converting the input file to an AML file. It also includes the AML Packer that generates an AMLX with the AML file and all its dependencies. This module contains the submodules “Converter” and “AML Packager” both described in an additional module documentation.

So from the users perspective, the module is supposed to:
1. Contain the important functionalities to convert a DD file and package it to the AMLX
2. Provide the logging interface for the conversion
3.Contain the necessary data about the DD-file formats and the AML formats in both CAEX Versions
4. Contain the ruleset used for the conversion
5. Provide a stand-alone library for developers

The Library module can be used as a stand-alone library. This means that this module can be separated from the rest of the project and it will work on its own. The purpose is that developers can implement the library in their own projects.

## 3.2. Requirements
The Library implements the requirements LF50 and part of LF80.

The LF50 requirement states the Library shall be used as a stand-alone library for developers. So, it needs to start the conversion and return either the generated AML as string or all dependencies within the AMLX package. Therefore the needed components (“Converter” and AML Packager”) must be co-ordinated and the output files shall be provided to the user. But most of all the library must contain the conversion rules.

According to LF80 the system should include error handling. The Library shall give details about problems in the form of helpful error messages both to the user and any other developers working with this software.

## 3.3. Module Context
The Library is the main engine of the whole system. So all the other modules work together with the Library module directly or indirectly.

External systems can use the APIs provided to access the library directly.
The AML file constructed by the “Converter” and its resources are passed to the module “AML pack-ager” to build the AMLX package. 
The Library also uses the module “Logger” to create and write log files.

To communicate with the user, the Library uses its submodules. For instance, the “Converter” provides the necessary information either to the “Graphical User Interface” or the “Command Line Interface”. These procedures are shown and described in additional module documentations.

![Komponentendiagramm_Library](https://user-images.githubusercontent.com/50714940/80136560-2af33700-85a2-11ea-89fa-e5fe65d2c15a.jpg)

# 4. Analysis
The Library module needs to be able to convert a given DD-file into the corresponding AML file and generate the AML Package.

Therefore, the module contains two other modules, the “Converter” and the “AML Packager”, as well as other important information needed for the conversion process.

The Library module is a collection of different modules and files that are important to complete the conversion. The purpose of this module is to collect the needed program code and files to deliver the requested stand-alone library. 

The essential element of the Library is the ruleset for the conversion.
Some questions remain open:
* How flexible is the ruleset?
* Is the ruleset easily extendable?
* Can all of the provided information in the given DD-file converted to AML?

# 5. Design
Based on the fact, that this module contains a lot of different files and program code, it is important to understand the file structure and coherences of the DD2AML.Lib folder.

**Structure of the DD2AML.Lib**

First of all, this part of the program can be found under [Dd2Aml.Lib](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/tree/master/SOURCE/src/Dd2Aml.Lib). This folder contains all the necessary information to convert and log the process of converting a DD-file into the corresponding AML file.

Below the important folders and files are listed:

* **Logging/**
This folder contains the logging service which is responsible for the log levels during the conversion process.
* **Models/**
This folder contains the classes representing the different file formats: AML, GSD, IODD and CSP+. For each of the requested CAEX Versions of the AML file, a different AML class is need-ed. The folder also contains the xsd files that were the foundation for the format classes.
* **Properties/**
The AssemblyInfo.cs is the content of this folder.
* **AML2/**
In this folder the most important information is saved. It contains the ruleset for the conversion of the DD-files into the AML CAEX Version 2.15. So, there are three xml-files for each of the given DD-file formats (GSD, IODD and CSP+).
* **AML3/**
Like the folder above, this folder contains the ruleset for the conversion into the AML CAEX Version 3.0. Therefore, there are also three different xml-files each representing one of the formats.
* **AMLPackager.cs**
This is the class responsible for the creation of the AML Package. It is described explicitly in the module documentation “AML Packager”.
* **Converter.cs**
This class file is one of the files that ensures the conversion and is described in the additional module documentation “Converter”.
* **Util.cs**
The Util.cs class is the second part of the “Converter” described in its module documentation as well. It is a helper class created to maintain clarity and comprehensibility.

## 5.1. Risks
This module is the main part of the entire system, so the risk is the most important to be handled. It contains the “Converter” that is responsible for the conversion and the “AML Packager” module whose result is needed to return to the user. These modules are described separately, so their risks and how to handle them, can be read in the mentioned module documentations.

However, this module contains the ruleset for the conversion and the descriptions of how a valid IODD or CSP+ must look like. 
So these rules must be appropriate and cover all the possible tags that a DD-file can include. For this it is very important to have correct and all the possible information about the given device description formats IODD and CSP+. Furthermore it is necessary to develop these rules very carefully and test their correctness most accurately.

# 6. Implementation
The implementation of the two modules “Converter” and “AML Packager” is described in sperate module documentations. These will contain the AMLPackager.cs, the Converter.cs and the Util.cs. 

All conversion rules can be found in the folder [Dd2Aml.Lib/AML2](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/tree/master/SOURCE/src/Dd2Aml.Lib/Aml2) for CAEX 2.15 or in the folder [Dd2Aml.Lib/AML3](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/tree/master/SOURCE/src/Dd2Aml.Lib/Aml3) for CAEX 3.0.

Below the ruleset for IODD and CSP+ will be explained as well as the models that represent a valid IODD and CSP+ file.

## 8.1 IODD

### 8.1.1 ProfileHeader

The IODD \<ProfileHeader\> contains fixed information to identity the IODD as IODD

**In IODD:**
```
1.	<ProfileHeader>
2.	  <ProfileIdentification>IO Device Profile</ProfileIdentification>
3.	  <ProfileRevision>1.1</ProfileRevision>
4.	  <ProfileName>Device Profile for IO Devices</ProfileName>
5.	  <ProfileSource>IO-Link Consortium</ProfileSource>
6.	  <ProfileClassID>Device</ProfileClassID>
7.	  <ISO15745Reference>
8.	    <ISO15745Part>1</ISO15745Part>
9.	    <ISO15745Edition>1</ISO15745Edition>
10.	    <ProfileTechnology>IODD</ProfileTechnology>
11.	  </ISO15745Reference>
12.	</ProfileHeader>
```
Instead of storing the IODD information there, the element is replaced by an \<AdditionalInfor-mation\> element, which contains data about the converter, which was used to create the AML file. When converting to AML, the profile header is differentiated between CAEX 2.15 and CAEX 3.0.

**In AML (CAEX 2.15):**
```
1.	<AdditionalInformation>
2.	  <WriterHeader>
3.	  <WriterName>DHBW Stuttgart TINF18C</WriterName>
4.	  <WriterID>D331B5B6-C3FA-4D3C-8F6D-93F6F0215EF4</WriterID>
5.	  <WriterVendor>DD2AML TINF18C</WriterVendor>
6.	  <WriterVersion>1.0.0</WriterVersion>
7.	  <WriterRelease>1.0.0</WriterRelease>
8.	  <LastWritingDateTime></LastWritingDateTime>
9.	  <WriterProjectTitle>DD2AML Converter</WriterProjectTitle>
10.	  <WriterProjectID>DD2AML Converter</WriterProjectID>
11.	  </WriterHeader>
12.	</AdditionalInformation>
```
**In AML (CAEX 3.0):**
```
1.	<AdditionalInformation>
2.	  <SuperiorStandardVersion>AutomationML 2.1</SuperiorStandardVersion>
3.	  <SourceDocumentInformation 
4.	    OriginName="DHBW Stuttgart TINF18C" 
5.	    OriginID="Test"
6.	    OriginVendor="DD2AML TINF18C"
7.	    OriginVendorURL="https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter"
8.	    OriginVersion="1.0.0"
9.	    OriginRelease="1.0.0"
10.	    OriginProjectTitle="DD2AML Converter"
11.	    OriginProjectID="DD2AML Converter">
12.	  </SourceDocumentInformation>
13.	</AdditionalInformation>
```

### 8.1.2. ProfileBody
The part \<ProfileBody\> contains the description of identity and functionality of the device.

**In IODD:**
```
1.	<ProfileBody>
2.	      …
3.	      …
4.	</ProfileBody>
```
The <ProfileBody> translates in the AML Root file to <SystemUnitClassLib>:

**In AML:**
```
5.	<CAEXFile.SystemUnitClassLib>
6.	  <SystemUnitClassLib CAEXObject.Name="ComponentSystemUnitClassLib">
7.	  </SystemUnitClassLib>
8.	</CAEXFile.SystemUnitClassLib>
```

### 8.1.3. DeviceIdentity

\<DeviceIdentity\> contains all information about the vendor. For example, VendorName, VendorId and VendorLogo.

**In IODD:**
```
1.	<DeviceIdentity vendorId = "888" vendorName ="Balluff" deviceId = "329494">
2.	  <VendorText textId = "TI_VendorText"/>
3.	  <VendorUrl textId = "TI_VendorUrl"/>
4.	  <VendorLogo name = "Balluff-logo.png"/>
5.	  <DeviceName textId = "TI_DeviceName"/>
6.	  <DeviceFamily textId = "TI_DeviceFamily"/>
7.	  <DeviceVariantCollection>
8.	    <DeviceVariant productId = "BNI00CL" deviceSymbol = "Balluff-BNI_IOL_355_S02_Z013-pic.png" deviceIcon = "Balluff-BNI_IOL_355_S02_Z013-icon.png">
9.	      <Name textId = "TI_Device1_Name"/>
10.	      <Description textId = "TD_Device1_Desc"/>
11.	    </DeviceVariant>
12.	  </DeviceVariantCollection>
13.	</DeviceIdentity>
```
**In AML:**
```
1.	<InternalElement CAEXObject.Name="DeviceIdentity" CAEXObject.ID="GUID">
2.	  <SystemUnitClassType.Attribute>
3.	    <Attribute CAEXObject.Name="VendorId" Attribute.AttributeDataType="xs:integer">
4.	      <Attribute.Value>888</Attribute.Value>
5.	    </Attribute>
6.	    <Attrib-ute CAEXObject.Name="VendorName" Attribute.AttributeDataType="xs:string">
7.	      <Attribute.Value>Balluff</Attribute.Value>
8.	    </Attribute>
9.	    <Attribute CAEXObject.Name="DeviceId" Attribute.AttributeDataType="xs:integer">
10.	      <Attribute.Value>329494</Attribute.Value>
11.	    </Attribute>
12.	    <Attrib-ute CAEXObject.Name="VendorText" Attribute.AttributeDataType="xs:string">
13.	      <Attribute.Value>innovating automation</Attribute.Value>
14.	    </Attribute>
15.	    <Attribute CAEXObject.Name="VendorUrl" Attribute.AttributeDataType="xs:anyURI">
16.	      <Attribute.Value>http://www.balluff.com/</Attribute.Value>
17.	    </Attribute>
18.	    <Attrib-ute CAEXObject.Name="DeviceFamily" Attribute.AttributeDataType="xs:string">
19.	      <Attribute.Value>BNI - Sensor/Actor hub metal</Attribute.Value>
20.	    </Attribute>
21.	    <Attrib-ute CAEXObject.Name="DeviceName" Attribute.AttributeDataType="xs:string">
22.	      <Attribute.Value>BNI IOL-355-S02-Z013</Attribute.Value>
23.	    </Attribute>
24.	  </SystemUnitClassType.Attribute>
25.	</InternalElement>
```

### 8.1.4. VendorLogo
\<VendorLogo\> contains the name of the vendor logo file. 

**In IODD:**
```
1.	<VendorLogo name = "Balluff-logo.png"/>
```
It is translated into AML by the following substitution.
**In AML:**
```
2.	<InternalElement CAEXObject.Name="ManufacturerIcon" CAEXObject.ID="GUID">
3.	  <SystemUnitClassType.SupportedRoleClass>
4.	    <Support-edRoleClass SupportedRoleClass.RefRoleClassPath="AutomationMLComponentStandardRCL/ManufacturerIcon" />
5.	  </SystemUnitClassType.SupportedRoleClass>
6.	
7.	  <SystemUnitClassType.ExternalInterface>
8.	    <ExternalInter-face CAEXObject.Name="ExternalDataConnector" CAEXObject.ID="GUID" ExternalInterface.RefBaseClassPath="AutomationMLInterfaceClassLib/AutomationMLBaseInterface/ExternalDataConnector">
9.	      <ExternalInterface.Attribute>
10.	        <Attrib-ute CAEXObject.Name="refURI" Attribute.AttributeDataType="xs:anyURI">
11.	          <Attribute.Value> Balluff-logo.png </Attribute.Value>
12.	        </Attribute>
13.	      </ExternalInterface.Attribute>
14.	    </ExternalInterface>
15.	
16.	  </SystemUnitClassType.ExternalInterface>
17.	</InternalElement>
```

### 8.1.5. DeviceVariantCollection
Within the \<DeviceIdentity\> element there is a \<DeviceVariantCollection\> element. The element contains device information like name, description and device symbol.

**In IODD:**
```
1.	<DeviceVariantCollection>
2.	<DeviceVariant productId = "BNI00CL" deviceSymbol = "Balluff-BNI_IOL_355_S02_Z013-pic.png" deviceIcon = "Balluff-BNI_IOL_355_S02_Z013-icon.png">
3.	<Name textId = "TI_Device1_Name"/>
4.	<Description textId = "TD_Device1_Desc"/>
5.	</DeviceVariant>
6.	</DeviceVariantCollection>
```

**In AML:**
```
1.	<InternalElement CAEXObject.Name="DeviceVariantCollection" CAEXObject.ID="GUID">
2.	<InternalElement CAEXObject.Name="BNI IOL-355-02-Z013" CAEXObject.ID="GUID">
3.	
4.	  <SystemUnitClassType.SupportedRoleClass>
5.	    <SupportedRoleClass SupportedRoleClass.RefRoleClassPath="DD2AML.Lib/"/>
6.	  </SystemUnitClassType.SupportedRoleClass>
7.	
8.	  <SystemUnitClassType.Attribute>
9.	    <Attribute CAEXObject.Name="productId" Attribute.AttributeDataType="xs:string">
10.	      <Attribute.Value>BNI00CL</Attribute.Value>
11.	    </Attribute>
12.	    <Attrib-ute CAEXObject.Name="Description" Attribute.AttributeDataType="xs:string">
13.	      <Attribute.Value> Sensor- / Aktorhub mit galvanischer Trennung </Attribute.Value>
14.	    </Attribute>
15.	  </SystemUnitClassType.Attribute>
16.	
17.	  <SystemUnitClassType.InternalElement>
18.	    <InternalElement CAEXObject.Name="deviceSymbol" CAEXObject.ID="GUID">
19.	      <InternalEle-ment.RoleRequirements InternalElement.RoleRequirements.RefBaseRoleClassPath="AutomationMLComponentStandardRCL/ComponentPicture"/>
20.	
21.	      <SystemUnitClassType.ExternalInterface>
22.	        <ExternalInter-face CAEXObject.Name="ExternalDataReference" CAEXObject.ID="GUID" ExternalInterface.RefBaseClassPath="AutomationMLInterfaceClassLib/AutomationMLBaseInterface/ExternalDataConnector">
23.	          <ExternalInterface.Attribute>
24.	            <Attrib-ute CAEXObject.Name="refURI" Attribute.AttributeDataType="xs:anyURI">
25.	              <Attribute.Value> Balluff-BNI_IOL_355_S02_Z013-pic.png </Attribute.Value>
26.	            </Attribute>
27.	          </ExternalInterface.Attribute>
28.	        </ExternalInterface>
29.	      </SystemUnitClassType.ExternalInterface>
30.	    </InternalElement>
31.	
32.	    <InternalElement CAEXObject.Name="deviceIcon" CAEXObject.ID="GUID">
33.	      <InternalEle-ment.RoleRequirements InternalElement.RoleRequirements.RefBaseRoleClassPath="AutomationMLComponentStandardRCL/ComponentIcon"/>
34.	
35.	      <SystemUnitClassType.ExternalInterface>
36.	        <ExternalInter-face CAEXObject.Name="ExternalDataReference" CAEXObject.ID="GUID" RefBaseClassPath="AutomationMLInterfaceClassLib/AutomationMLBaseInterface/ExternalDataConnector">
37.	          <ExternalInterface.Attribute>
38.	            <Attrib-ute CAEXObject.Name="refURI" Attribute.AttributeDataType="xs:anyURI">
39.	              <Attribute.Value> Balluff-BNI_IOL_355_S02_Z013-icon.png </Attribute.Value>
40.	            </Attribute>
41.	          </ExternalInterface.Attribute>
42.	        </ExternalInterface>
43.	      </SystemUnitClassType.ExternalInterface>
44.	    </InternalElement>
45.	  </SystemUnitClassType.InternalElement>
46.	</InternalElement>
47.	
48.	</InternalElement>
```



# 7. Module Test
This Library module contains the rules for the conversion to AML. These can’t be tested without any additional code for the actual conversion process. Therefore, no Unit Tests or any other tests are possible for this module.

The system tests that cover the whole functionality of this program contain tests to guarantee the correct function of this module as well. The system test plan provides more information about these tests.

# 8. Summary
The Library module is the most important and powerful module of all. It fulfills a lot of tasks and contains the ruleset for all the conversions.

A huge strength of this module is the extensibility to other problems related to conversion from XML based files to AML. For example it is possible to extend the conversion with other rule sets to enable the conversion from other XML based file types like ESI, SDDML, EDS, PB-GSD or XDD.

But the module has its limits: For example it is not possible to re-convert the AML file into one of the given DD-file formats or even re-convert the file back into its original format.

Another issue is the complexity of this module. On the one hand it is powerful but on the other hand, the source code is divided into many files, classes and functions which make it difficult to understand and to extend or enhance it.

The design of the library works but however it would be sensible to restructure and modularize it even further.

# 9. Appendix
## 9.1. References
1. [SRS](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/System-Requirements-Specification)
2. [STP](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/Systemtestplan)
3. [STR](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/wiki/Systemtestreport)

## 9.2. Code
The source code to this module can be found: [Dd2Aml.Lib](https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/tree/master/SOURCE/src/Dd2Aml.Lib)
