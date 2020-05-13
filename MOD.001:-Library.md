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
### 8.1.6. Features
The transformation rules for supported Features are described here:

**In IODD:**
```
1.	<Features blockParameter="true" dataStorage="true">
2.	<SupportedAccess-Locks parameter="true" dataStorage="true" localUserInterface="false" localParameterization="false"  />
3.	</Features>
```

**In AML:**
```
1.	<InternalElement CAEXObject.Name="Features" CAEXObject.ID="Features">
2.	
3.	  <SystemUnitClassType.Attribute>
4.	    <Attrib-ute CAEXObject.Name="blockParameter" Attribute.AttributeDataType="xs:boolean">
5.	      <Attribute.Value>true</Attribute.Value>
6.	    </Attribute>
7.	    <Attrib-ute CAEXObject.Name="dataStorage" Attribute.AttributeDataType="xs:boolean">
8.	      <Attribute.Value>true</Attribute.Value>
9.	    </Attribute>
10.	  </SystemUnitClassType.Attribute>
11.	
12.	  <SystemUnitClassType.InternalElement>
13.	    <InternalElement CAEXObject.Name="SupportedAccessLocks" CAEXObject.ID="GUID">
14.	      <SystemUnitClassType.Attribute>
15.	        <Attrib-ute CAEXObject.Name="parameter" Attribute.AttributeDataType="xs:boolean">
16.	          <Attribute.Value>true</Attribute.Value>
17.	        </Attribute>
18.	        <Attrib-ute CAEXObject.Name="dataStorage" Attribute.AttributeDataType="xs:boolean">
19.	          <Attribute.Value> true </Attribute.Value>
20.	        </Attribute>
21.	        <Attrib-ute CAEXObject.Name="localUserInterface" Attribute.AttributeDataType="xs:boolean">
22.	          <Attribute.Value>false</Attribute.Value>
23.	        </Attribute>
24.	        <Attrib-ute CAEXObject.Name="localParameterization" Attribute.AttributeDataType="xs:boolean">
25.	          <Attribute.Value> false </Attribute.Value>
26.	        </Attribute>
27.	      </SystemUnitClassType.Attribute>
28.	    </InternalElement>
29.	  </SystemUnitClassType.InternalElement>
30.	</InternalElement>
```

### 8.1.7. VariableCollection
The part \<VariableCollection\> contains all device parameters. It is described in more detail within the following rules

### 8.1.8. StdVariableRef
The part \<VariableRef\> is a part of the <VariableCollection>. It contains all references to variables with their default values.

**In IODD:**
```
1.	<VariableCollection>
2.	  <StdVariableRef id = "V_DirectParameters_1"/>
3.	  <StdVariableRef id = "V_DirectParameters_2"/>
4.	  <StdVariableRef id = "V_SystemCommand">
5.	    <StdSingleValueRef value = "130"/>
6.	  </StdVariableRef>
7.	  <StdVariableRef id ="V_DeviceAccessLocks"/>
8.	  <StdVariableRef id = "V_VendorName" defaultValue="Balluff"/>
9.	  <StdVariableRef id = "V_VendorText" defaultValue="innovating automation"/>
10.	  <StdVariableRef id = "V_ProductName" defaultValue="BNI IOL-355-S02-Z013"/>
11.	  <StdVariableRef id = "V_ProductID" defaultValue="BNI00CL"/>
12.	  <StdVariableRef id = "V_ProductText" defaultValue="Sensor- / Aktorhub mit galvanischer Trennung"/>
13.	  <StdVariableRef id = "V_SerialNumber" />
14.	  <StdVariableRef id = "V_HardwareRevision" />
15.	  <StdVariableRef id = "V_FirmwareRevision" />
16.	  <StdVaria-bleRef id = "V_ApplicationSpecificTag" defaultValue = "********************************" fixedLengthRestriction = "32"/>
17.	 …
18.	</VariableCollection>
```

**In AML:**
```
1.	<InternalElement CAEXObject.Name="StdVariableRef" CAEXObject.ID="GUID">
2.	  <SystemUnitClassType.InternalElement>
3.	    <InternalElement CAEXObject.Name=" V_DirectParameters_1" CAEXObject.ID="GUID">
4.	      <InternalElement.Attribute>
5.	        <Attrib-ute CAEXObject.Name="defaultValue" Attribute.AttributeDataType="xs:string">
6.	          <Attribute.Value></Attribute.Value>
7.	        </Attribute>
8.	      </InternalElement.Attribute>
9.	    </InternalElement>
10.	    <InternalElement CAEXObject.Name=" V_DirectParameters_2" CAEXObject.ID="GUID">
11.	      <InternalElement.Attribute>
12.	        <Attrib-ute CAEXObject.Name="defaultValue" Attribute.AttributeDataType="xs:string">
13.	          <Attribute.Value></Attribute.Value>
14.	        </Attribute>
15.	      </InternalElement.Attribute>
16.	    </InternalElement>
17.	     …
18.	     …
19.	  </SystemUnitClassType.InternalElement>
20.	</InternalElement>
```

### 8.1.9. Variable
The part \<Variable\> also belongs to the <VariableCollection> and contains all information about the IODD parameters.

**In IODD:**
```
1.	<Variable id = "V_InputInversion" index = "64" accessRights = "rw">
2.	  <Datatype xsi:type = "RecordT" bitLength = "8" subindexAccessSupported = "true">
3.	    <RecordItem subindex = "1" bitOffset = "0">
4.	      <SimpleDatatype xsi:type = "BooleanT">
5.	        <SingleValue value = "false">
6.	          <Name textId = "TI_Not_Inverted"/>
7.	        </SingleValue>
8.	        <SingleValue value = "true">
9.	          <Name textId = "TI_Inverted"/>
10.	        </SingleValue>
11.	      </SimpleDatatype>
12.	      <Name textId = "TI_InversionPort0Pin4"/>
13.	    </RecordItem> 
14.	   …
15.	</Variable>
```

**In AML:**
```
1.	<InternalElement CAEXObject.Name="Variable" CAEXObject.ID="GUID">
2.	  <SystemUnitClassType.InternalElement>
3.	    <InternalEle-ment CAEXObject.Name="V_InputInversion" CAEXObject.ID="V_InputInversion">
4.	      <SystemUnitClassType.Attribute>
5.	        <Attrib-ute CAEXObject.Name="index" Attribute.AttributeDataType="xs:integer">
6.	          <Attribute.Value>64</Attribute.Value>
7.	        </Attribute>
8.	        <Attrib-ute CAEXObject.Name="accessRights" Attribute.AttributeDataType="xs:string">
9.	          <Attribute.Value>rw</Attribute.Value>
10.	        </Attribute>
11.	        <Attribute CAEXObject.Name="Name" Attribute.AttributeDataType="xs:string">
12.	          <Attribute.Value> Input Inversion </Attribute.Value>
13.	        </Attribute>
14.	        <Attrib-ute CAEXObject.Name="Description" Attribute.AttributeDataType="xs:string">
15.	          <Attribute.Value> Inversion of the states of input pins </Attribute.Value>
16.	        </Attribute>
17.	        <Attrib-ute CAEXObject.Name="xsi:type" Attribute.AttributeDataType="xs:string">
18.	          <Attribute.Value>RecordT</Attribute.Value>
19.	        </Attribute>
20.	        <Attrib-ute CAEXObject.Name="subindexAccessSupported" Attribute.AttributeDataType="xs:boolean">
21.	          <Attribute.Value>true</Attribute.Value>
22.	        </Attribute>
23.	       </SystemUnitClassType.Attribute>
24.	      <SystemUnitClassType.InternalElement>
25.	        <InternalElement CAEXObject.Name="RecordItem" CAEXObject.ID="GUID">
26.	          <SystemUnitClassType.InternalElement>
27.	            <InternalElement CAEXObject.Name="Inversion Port 0 Pin 4" CAEXObject.ID="GUID">
28.	              <SystemUnitClassType.Attribute>
29.	                <Attrib-ute CAEXObject.Name="subindex" Attribute.AttributeDataType="xs:integer">
30.	                  <Attribute.Value>1</Attribute.Value>
31.	                </Attribute>
32.	
33.	                <Attrib-ute CAEXObject.Name="bitOffset" Attribute.AttributeDataType="xs:integer">
34.	                  <Attribute.Value>0</Attribute.Value>
35.	                </Attribute>
36.	              </SystemUnitClassType.Attribute>
37.	              <SystemUnitClassType.InternalElement>
38.	                <InternalEle-ment CAEXObject.Name="SimpleDatatype" CAEXObject.ID="GUID">
39.	                  <SystemUnitClassType.Attribute>
40.	                   <Attribute CAEXObject.Name="Not Invert-ed" Attribute.AttributeDataType="xs:boolean">
41.	                    <Attribute.Value>false</Attribute.Value>
42.	                   </Attribute>
43.	                   <Attrib-ute CAEXObject.Name="$1" Attribute.AttributeDataType="xs:boolean">
44.	                    <Attribute.Value>true</Attribute.Value>
45.	                   </Attribute>
46.	                  </SystemUnitClassType.Attribute>
47.	                </InternalElement>
48.	              </SystemUnitClassType.InternalElement>
49.	             </InternalElement>
50.	            </SystemUnitClassType.InternalElement>
51.	        </InternalElement>
52.	      </SystemUnitClassType.InternalElement>
53.	    </InternalElement>
54.	  </SystemUnitClassType.InternalElement>
55.	</InternalElement>
``` 

### 8.1.10. ProcessDataCollection
The IODD part \<ProcessDataCollection\> contains all process data of the device.

**In IODD:**
```
1.	<ProcessDataCollection>
2.	  <ProcessData id = "V_PD">
3.	    <ProcessDataIn id = "V_PDI" bitLength = "24">
4.	      <Datatype xsi:type="UIntegerT" bitLength="24"/>
5.	      <Name textId = "TI_PDI"/>
6.	    </ProcessDataIn>
7.	    <ProcessDataOut id = "V_PDO" bitLength = "8">
8.	      <Datatype xsi:type="UIntegerT" bitLength="8"/>
9.	      <Name textId = "TI_PDO"/>
10.	    </ProcessDataOut>
11.	  </ProcessData>
12.	</ProcessDataCollection>
```

**In AML:**
```
1.	<InternalElement CAEXObject.Name="ProcessDataCollection" CAEXObject.ID="GUID">
2.	  <SystemUnitClassType.InternalElement>
3.	    <InternalElement CAEXObject.Name="V_PDI" CAEXObject.ID="V_PDI">
4.	      <SystemUnitClassType.Attribute>
5.	        <Attrib-ute CAEXObject.Name="bitLength" Attribute.AttributeDataType="xs:integer">
6.	          <Attribute.Value>24</Attribute.Value>
7.	        </Attribute>
8.	      </SystemUnitClassType.Attribute>
9.	        <SystemUnitClassType.InternalElement>
10.	          <InternalElement CAEXObject.Name="Process Data In-puts" CAEXObject.ID="GUID">
11.	            <SystemUnitClassType.Attribute>
12.	              <Attrib-ute CAEXObject.Name="xsi:type" Attribute.AttributeDataType="xs:string">
13.	                <Attribute.Value>UIntergerT</Attribute.Value>
14.	              </Attribute>
15.	              <Attrib-ute CAEXObject.Name="bitLength" Attribute.AttributeDataType="xs:integer">
16.	                <Attribute.Value>24</Attribute.Value>
17.	              </Attribute>
18.	            </SystemUnitClassType.Attribute>
19.	          </InternalElement>
20.	        </SystemUnitClassType.InternalElement>
21.	    </InternalElement>
22.	    <InternalElement CAEXObject.Name="V_PDO" CAEXObject.ID="V_PDO">
23.	      <SystemUnitClassType.Attribute>
24.	        <Attrib-ute CAEXObject.Name="bitLength" Attribute.AttributeDataType="xs:integer">
25.	          <Attribute.Value>8</Attribute.Value>
26.	        </Attribute>
27.	      </SystemUnitClassType.Attribute>
28.	        <SystemUnitClassType.InternalElement>
29.	          <InternalElement CAEXObject.Name="Process Data Out-puts" CAEXObject.ID="GUID">
30.	            <SystemUnitClassType.Attribute>
31.	              <Attrib-ute CAEXObject.Name="xsi:type" Attribute.AttributeDataType="xs:string">
32.	                <Attribute.Value> UIntegerT </Attribute.Value>
33.	              </Attribute>
34.	              <Attrib-ute CAEXObject.Name="bitLength" Attribute.AttributeDataType="xs:integer">
35.	                <Attribute.Value>8</Attribute.Value>
36.	              </Attribute>
37.	            </SystemUnitClassType.Attribute>
38.	          </InternalElement>
39.	        </SystemUnitClassType.InternalElement>
40.	  </InternalElement>
41.	</SystemUnitClassType.InternalElement>
```

### 8.1.11. ErrorTypeCollection / EventCollection
Because the two parts \<ErrorTypeCollection\> and \<EventCollection\> are very similar in structure, only one of them is discussed in detail.

**In IODD:**
```
1.	<EventCollection>
2.	  <StdEventRef code = "20753"/>
3.	  <StdEventRef code = "20754"/>
4.	  <StdEventRef code = "30480"/>
5.	</EventCollection>
```

**In AML:**
```
1.	<InternalElement CAEXObject.Name="EventCollection" CAEXObject.ID="GUID">
2.	  <SystemUnitClassType.Attribute>
3.	    <Attribute CAEXObject.Name="20753" Attribute.AttributeDataType="xs:integer">
4.	      <Attribute.Value></Attribute.Value>
5.	    </Attribute>
6.	    <Attribute CAEXObject.Name="20754" Attribute.AttributeDataType="xs:integer">
7.	      <Attribute.Value></Attribute.Value>
8.	    </Attribute>
9.	    <Attribute CAEXObject.Name="30480" Attribute.AttributeDataType="xs:integer">
10.	      <Attribute.Value></Attribute.Value>
11.	    </Attribute>
12.	  </SystemUnitClassType.Attribute>
13.	</InternalElement>
```

### 8.1.12. MenuCollection
The \<MenuCollection\>, which is located in the part \<UserInterface\>, is similar to the structure of the \<EventCollection\>, which is why it is not listed further. The only difference is that the \<MenuCollection\> has an attribute for "accessRightRestriction".

### 8.1.13. CommNetworkProfile
This part describes the NetworkProfile of the IODD device.

**In IODD:**
```
1.	<CommNetworkProfile xsi:type = "IOLinkCommNetworkProfileT" iolinkRevision = "V1.1">
2.	  <TransportLayers>
3.	    <PhysicalLay-er bitrate = "COM3" minCycleTime = "400" sioSupported = "false" mSequenceCapability = "11">
4.	      <Connection xsi:type = "M12-4ConnectionT">
5.	        <ProductRef productId = "BNI00CL"/>
6.	        <Wire1 function = "L+"/>
7.	        <Wire2 function = "Other"/>
8.	        <Wire3 function = "L-"/>
9.	        <Wire4 function = "C/Q"/>
10.	      </Connection>
11.	    </PhysicalLayer>
12.	  </TransportLayers>
13.	</CommNetworkProfile>
```

**In AML:**
```
1.	<InternalElement CAEXObject.Name="IO-Link Device Port" CAEXObject.ID="GUID">
2.	  <SystemUnitClassType.Attribute>
3.	    <Attrib-ute CAEXObject.Name="minCycleTime" Attribute.AttributeDataType="xs:integer">
4.	      <Attribute.Value>400</Attribute.Value>
5.	    </Attribute>
6.	    <Attrib-ute CAEXObject.Name="sioSupported" Attribute.AttributeDataType="xs:boolean">
7.	      <Attribute.Value>false</Attribute.Value>
8.	    </Attribute>
9.	    <Attribute CAEXObject.Name="bitrate" Attribute.AttributeDataType="xs:string">
10.	      <Attribute.Value>COM3</Attribute.Value>
11.	    </Attribute>
12.	    <Attrib-ute CAEXObject.Name="mSequenceCapability" Attribute.AttributeDataType="xs:integer">
13.	      <Attribute.Value>11</Attribute.Value>
14.	    </Attribute>
15.	  </SystemUnitClassType.Attribute>
16.	  <SystemUnitClassType.ExternalInterface>
17.	    <ExternalInterface CAEXObject.Name="IO-Link Device Port" CAEXObject.ID="GUID" RefBaseClassPath="physicalEndPoint/IOLD">
18.	      <ExternalInterface.Attribute>
19.	        <Attribute CAEXObject.Name="Socket" Attribute.AttributeDataType="xsi:type">
20.	          <Attribute.Value> BNI00CL </Attribute.Value>
21.	        </Attribute>
22.	      </ExternalInterface.Attribute>
23.	    </ExternalInterface>
24.	  </SystemUnitClassType.ExternalInterface>
25.	      <SystemUnitClassType.InternalElement>
26.	        <InternalElement CAEXObject.Name="Wire1" CAEXObject.ID="GUID">
27.	          <SystemUnitClassType.ExternalInterface>
28.	            <ExternalInter-face CAEXObject.Name="Pin1" CAEXObject.ID="GUID" RefBaseClassPath="physicalEndPoint/wire">
29.	              <ExternalInterface.Attribute>
30.	                <Attrib-ute CAEXObject.Name="function" Attribute.AttributeDataType="xsi:string">
31.	                  <Attribute.Value>L+</Attribute.Value>
32.	                </Attribute>
33.	                <Attrib-ute CAEXObject.Name="color" Attribute.AttributeDataType="xsi:string">
34.	                  <Attribute.Value></Attribute.Value>
35.	                </Attribute>
36.	              </ExternalInterface.Attribute>
37.	            </ExternalInterface>
38.	          </SystemUnitClassType.ExternalInterface>
39.	        </InternalElement>
40.	
41.	        <InternalElement CAEXObject.Name="Wire2" CAEXObject.ID="GUID">
42.	          <SystemUnitClassType.ExternalInterface>
43.	            <ExternalInter-face CAEXObject.Name="Pin2" CAEXObject.ID="GUID" RefBaseClassPath="physicalEndPoint/wire">
44.	              <ExternalInterface.Attribute>
45.	                <Attrib-ute CAEXObject.Name="function" Attribute.AttributeDataType="xsi:string">
46.	                  <Attribute.Value>Other</Attribute.Value>
47.	                </Attribute>
48.	                <Attrib-ute CAEXObject.Name="color" Attribute.AttributeDataType="xsi:string">
49.	                  <Attribute.Value></Attribute.Value>
50.	                </Attribute>
51.	              </ExternalInterface.Attribute>
52.	            </ExternalInterface>
53.	          </SystemUnitClassType.ExternalInterface>
54.	        </InternalElement>
55.	
56.	        <InternalElement CAEXObject.Name="Wire3" CAEXObject.ID="GUID">
57.	          <SystemUnitClassType.ExternalInterface>
58.	            <ExternalInter-face CAEXObject.Name="Pin3" CAEXObject.ID="GUID" RefBaseClassPath="physicalEndPoint/wire">
59.	              <ExternalInterface.Attribute>
60.	                <Attrib-ute CAEXObject.Name="function" Attribute.AttributeDataType="xsi:string">
61.	                  <Attribute.Value>L-</Attribute.Value>
62.	                </Attribute>
63.	                <Attrib-ute CAEXObject.Name="color" Attribute.AttributeDataType="xsi:string">
64.	                  <Attribute.Value></Attribute.Value>
65.	                </Attribute>
66.	              </ExternalInterface.Attribute>
67.	            </ExternalInterface>
68.	          </SystemUnitClassType.ExternalInterface>
69.	        </InternalElement>
70.	
71.	        <InternalElement CAEXObject.Name="Wire4" CAEXObject.ID="GUID">
72.	          <SystemUnitClassType.ExternalInterface>
73.	            <ExternalInter-face CAEXObject.Name="Pin4" CAEXObject.ID="GUID" RefBaseClassPath="physicalEndPoint/wire">
74.	              <ExternalInterface.Attribute>
75.	                <Attrib-ute CAEXObject.Name="function" Attribute.AttributeDataType="xsi:string">
76.	                  <Attribute.Value>C/Q</Attribute.Value>
77.	                </Attribute>
78.	                <Attrib-ute CAEXObject.Name="color" Attribute.AttributeDataType="xsi:string">
79.	                  <Attribute.Value></Attribute.Value>
80.	                </Attribute>
81.	              </ExternalInterface.Attribute>
82.	            </ExternalInterface>
83.	          </SystemUnitClassType.ExternalInterface>
84.	        </InternalElement>
85.	      </SystemUnitClassType.InternalElement>
86.	</InternalElement>
```

### 8.1.14. ExternalTextCollection
The part \<ExternalTextCollection\> contains all text references and their actual value. Its structure is similar to the already mentioned collections, so it is not listed again.

## 8.2.	CSP+
Since all CSP+ information in the device description file are very similar in structure, only the names and the number of attributes vary per element. Therefore, the translation rule is only presented as an example for one element. A \<DeviceInfoMember\> is used as an example.

**In CSP+**
```
1.	<p:device label="DeviceSection">
2.	    <p:comment>
3.	      <p:item>Device Section</p:item>
4.	    </p:comment>
5.	    <p:deviceInfo label="DeviceInformation">
6.	      <p:comment>
7.	        <p:item>Device Information</p:item>
8.	      </p:comment>
9.	      <p:deviceInfoMember label="VendorName">
10.	        <p:label2>
11.	          <p:item>VendorName</p:item>
12.	        </p:label2>
13.	        <p:category>
14.	          <p:item>COMMON</p:item>
15.	        </p:category>
16.	        <p:name>
17.	          <p:item>Vendor name</p:item>
18.	        </p:name>
19.	        <p:datatype>
20.	          <p:item>STRING_U(64)</p:item>
21.	        </p:datatype>
22.	        <p:data>
23.	          <p:item>BALLUFF</p:item>
24.	        </p:data>
25.	      </p:deviceInfoMember>
26.	        …
27.	        …
28.	    </p:deviceInfo>
29.	  </p:device>
```

**In AML**
```
1.	<InternalElement CAEXObject.Name="Device Information" CAEXObject.ID="GUID">
2.	  <SystemUnitClassType.InternalElement>
3.	    <InternalElement CAEXObject.Name= "Vendor name" CAEXObject.ID="GUID">
4.	      <SystemUnitClassType.Attribute>
5.	        <Attrib-ute CAEXObject.Name="Datatype" Attribute.AttributeDataType="xs:string">
6.	            <Attribute.Value>STRING_U(64)</Attribute.Value>
7.	          </Attribute>
8.	          <Attrib-ute CAEXObject.Name="Value" Attribute.AttributeDataType="xs:string">
9.	            <Attribute.Value> BALLUFF </Attribute.Value>
10.	          </Attribute>
11.	        </SystemUnitClassType.Attribute>
12.	    </InternalElement>
13.	  </SystemUnitClassType.InternalElement>
14.	</InternalElement>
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
