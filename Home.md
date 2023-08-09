Welcome to the com.castsoftware.labs.visual.foxpro wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an Technology Extension for Microsoft Visual FoxPro.
The Extension should be used in the following situation:
****The application boundary has Microsoft Visual Foxpro and that should be covered for Function point computation and Application Discovery in CAST Imaging.

Extension is Compatible with AIP Console.

Use Cases:
1. Application Discovery

<a name="situation"></a>
# In what situation should you install this extension?
If your application contains Microsoft Visual Foxpro and you want to view these object types and their links with other objects, then you should install this extension.

The Extension is covering the following use cases: please indicate here the Use cases of the Extension.

* Technology: Microsoft Visual Foxpro
* Techno type: Programming Language
* KD: Yes
* FP count: Yes
* Sizing: Yes
* Quality: No

Transaction entry Point: SCT/VCT Files
Transaction end point: DBASE file or Database objects

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It relies on UA.  
Furthermore, it has been tested with:    
- CAST AIP 8.3.40

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Add dependencies between Microsoft Foxpro AU and SQL AU. This is mandatory.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories.

Source code Delivery instructions:

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments   |
| ------------- | ----------------- |  ------------------ | -------------   |
| Visual FoxPro program| *.prg | Mandatory   | 1 file per program  |
| Visual FoxPro form| *.sct| Mandatory   | 1 file   |
| Visual FoxPro Class Library| *.vct| Mandatory   | 1 file   |
| dBase II file| *.dbf| Mandatory   | 1 file   |

<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio/AIP Console using a User Defined UA Job by Selecting Microsoft Power BI from the technology list.

<a name="checks"></a>
## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten

1. Read the UA log
See messages prefixed by [com.castsoftware.labs.power.bi]



<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
##  List of custom objects

The following objects will be displayed in CAST Enlighten.

|Object ID |Object Type   | Description |  
| -------------| ------------- | ----------------- | 
||4800005|FoxPro_Header|Foxpro Header Files|
|4800007|FoxPro_Procedure|Foxpro Procedure|
|4800008|FoxPro_Class|Foxpro Class|
|4800009|FoxPro_Constructor|Foxpro Constructor|
|4800010|FoxPro_Destructor|Foxpro Destructor|
|4800011|FoxPro_Function|Foxpro Function|
|4800012|FoxPro_Program|Foxpro Program|
|4800013|FoxPro_Memo|FoxPro Memo|
|4800016|FoxPro_Dbase|DBASE File|
|4800015|Call_to_Dbase|Call to DBASE File|

This translates to the following in CAST Enlighten: 

<a name="links"></a>
## List of links between custom objects
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
|useLink|Call_to_Dbase|FoxPro_Dbase|
|callLink|FoxPro_Program|FoxPro_Function|
|callLink|FoxPro_Program|FoxPro_Procedure|
|useInsertLink|FoxPro_Program|FoxPro_Dbase|
|useSelectLink|FoxPro_Program|FoxPro_Dbase|
|callLink|FoxPro_Procedure|FoxPro_Class|


<a name="graphical"></a>
## Sample graphical view in Enlighten
![Language Links](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.power.bi/main/Flow.JPG)

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

Transaction entry points are not defined.
<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.
