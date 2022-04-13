Welcome to the com.castsoftware.labs.sqlserver.postgresql.migration wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content

- [Introduction](#introduction)
- [In what situation should you install this extension?](#in-what-situation-should-you-install-this-extension-)
  * [Use cases](#use-cases)
- [SQL Server  versions compatibility](#sql-server--versions-compatibility)
- [CAST AIP compatibility](#cast-aip-compatibility)
- [Supported DBMS servers](#supported-dbms-servers)
- [Configuration instructions](#configuration-instructions)
- [Operation instructions](#operation-instructions)
  * [Source preparation and analysis configuration instructions](#source-preparation-and-analysis-configuration-instructions)
  * [Analysis Dependency](#analysis-dependency)
- [What results can you expect?](#what-results-can-you-expect-)
  * [List of custom objects:](#list-of-custom-objects-)
  * [List of links between custom objects:](#list-of-links-between-custom-objects-)
  * [Sample graphical view in Enlighten:](#sample-graphical-view-in-enlighten-)
  * [List of quality rules](#list-of-quality-rules)
- [Known issues](#known-issues)
- [Limitations and potential enhancements](#limitations-and-potential-enhancements)
- [Versions](#versions)
  * [Version 1.0.0 Release Notes](#version-100-release-notes)


>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***
# Introduction
This extension adds support for **MS SQL Server** .sql , *.CS , *.edmx file and xml files.
It manages the following aspects:
* Create property for the code line to address the modified specification of SQL Server to PostgreSQL 
* Application reference pattern  ***.sql** ,***.cs** , ***.edmx** and xml files.
* Reference pattern  pre-defined in  xml config  file  of the extension. 

Support for SQL Server ..**.sql files
Reference pattern pre-defined in  XML config file xmlSQLSearch tag of the extension. 

Support for ..**.cs files
Reference pattern pre-defined in  XML config file csfileSearch tag of the extension. 
 
Support for ..**.edmx  files and xml files
Reference pattern pre-defined in xml config file csfileSearch tag of the extension. 
  > Define the following in config 
* 	RegexPattern (Default)
* 	propertyname (pre-defined in the extension) 
* 	Rulename(pre-defined in the extension) 


It manages the following aspects:
* Create a property for following SQL Server Ref in SQL code to help PostgreSQL code specification:
  - Modified Built-In functions between SQL Server & PostgreSQL
  - Modified Data Types  between SQL Server & PostgreSQL
    Modified language expressions between SQL Server & PostgreSQL
   

  
# In what situation should you install this extension?
This extension is a client-specific User community extension,  When your application needs SQL Server to PostgreSQL migration and has **.SQL** file especially need to capture a list of code lines that need to be refactored during migration progress and sizing.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of code Migration bookmark Rules category exists and needs manual attention.

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 


# SQL Server  versions compatibility

This extension is compatible with the following versions :

|  version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| Microsoft SQL Server 2019, 2017, 2016, 2014, 2012, 2008, 2005 and 2000      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| PostgreSQL 14.x, 13.x, 12.x, 11.x, 10.x and 9.x     |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

This extension is compatible with the following DBMS servers (hosting the Analysis Service):


| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension process .SQL SQL ServerPostgreSQL migration after analysis in Application unit.

* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
Extension  will work  at application level (after all analyzers)
Check that there are no errors/warnings in the applicationextensions*.log file.

 
## Analysis Dependency 
    
    product SQL Analyzer >= 2.1.0
   

* Check Application Unit content
   ![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.sqlserver.postgresql.migration/main/ObjectProperty.jpg)
  * properties created will be reported in the log. The content will also reflect this.
    

# What results can you expect?
Support for PostgreSQL SQL Server migration and code reference line
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.sqlserver.postgresql.migration/main/Dashboard.JPG)

## List of custom objects: 
None
## List of links between custom objects:
None
## Sample graphical view in Enlighten:
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.sqlserver.postgresql.migration/main/ObjectProperty.jpg)

## List of quality rules 
*  Built-in SQL Functions need to be refactored.
*  Converting SQL language elements variations from SQL Server to PostgreSQL.
*  Datetime interval expressions need to be refactored.
*  Data Types variations  from SQL Server to PostgreSQL.
*  SELECT Statements from SQL Server to PostgreSQL need to be refactored.
*  CREATE TABLE statement from SQL Server to PostgreSQL need to be refactored


# Known issues

- Since its plain text search in CS files, expect false positive violations

# Limitations and potential enhancements

No

# Versions

## Version 1.0.0 Release Notes
Initial Version created by Labs community