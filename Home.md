Welcome to the com.castsoftware.labs.sqlserver.postgresql.migration wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content

- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
  * [Use cases](#use-cases)
- [SQL Server  versions compatibility](#sql-server--versions-compatibility)
- [CAST AIP compatibility](#cast-aip-compatibility)
- [Supported DBMS servers](#supported-dbms-servers)
- [Configuration instructions](#configuration-instructions)
- [Operation instructions](#operation-instructions)
  * [Source preparation and analysis configuration instructions](#source-preparation-and-analysis-configuration-instructions)
  * [Analysis Dependency](#analysis-dependency)
- [What results can you expect?](#what-results-can-you-expect)
  * [List of custom objects:](#objects)
  * [List of links between custom objects:](#links)
  * [Sample graphical view in Enlighten:](#graphical)
  * [List of quality rules](#rules)
- [Known issues](#knownIssues)
- [Limitations and potential enhancements](#limit)
- [Versions](#rn)


>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

<a name="introduction"></a>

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

<a name="situation"></a>
  
# In what situation should you install this extension?
This extension is a client-specific User community extension,  When your application needs SQL Server to PostgreSQL migration and has **.SQL** file especially need to capture a list of code lines that need to be refactored during migration progress and sizing.

<a name="use-cases"></a>

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of code Migration bookmark Rules category exists and needs manual attention.

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 


<a name="sql-server--versions-compatibility"></a>

# SQL Server  versions compatibility

This extension is compatible with the following versions :

|  version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| Microsoft SQL Server 2019, 2017, 2016, 2014, 2012, 2008, 2005 and 2000      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| PostgreSQL 14.x, 13.x, 12.x, 11.x, 10.x and 9.x     |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

<a name="cast-aip-compatibility"></a>

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

<a name="supported-dbms-servers"></a>

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

This extension is compatible with the following DBMS servers (hosting the Analysis Service):


| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration-instructions"></a>

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension process .SQL SQL ServerPostgreSQL migration after analysis in Application unit.

* Save settings


<a name="operation-instructions"></a>

# Operation instructions

<a name="source-preparation-and-analysis-configuration-instructions"></a>

## Source preparation and analysis configuration instructions
Extension  will work  at application level (after all analyzers)
Check that there are no errors/warnings in the applicationextensions*.log file.

 
<a name="analysis-dependency"></a>

## Analysis Dependency 
    
    product SQL Analyzer >= 2.1.0
   
<a name="checks"></a>

* Check Application Unit content
   ![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.sqlserver.postgresql.migration/main/ObjectProperty.jpg)
  * properties created will be reported in the log. The content will also reflect this.
    
<a name="what-results-can-you-expect"></a>

# What results can you expect?
Support for PostgreSQL SQL Server migration and code reference line
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.sqlserver.postgresql.migration/main/Dashboard.JPG)

<a name="objects"></a>


## List of custom objects: 
None

<a name="links"></a>

## List of links between custom objects:
None

<a name="graphical"></a>

## Sample graphical view in Enlighten:
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.sqlserver.postgresql.migration/main/ObjectProperty.jpg)

<a name="rules"></a>

## List of quality rules 
*  Built-in SQL Functions need to be refactored.
*  Converting SQL language elements variations from SQL Server to PostgreSQL.
*  Datetime interval expressions need to be refactored.
*  Data Types variations  from SQL Server to PostgreSQL.
*  SELECT Statements from SQL Server to PostgreSQL need to be refactored.
*  CREATE TABLE statement from SQL Server to PostgreSQL need to be refactored


<a name="knownIssues"></a>

# Known issues

- Since its plain text search in CS files, expect false positive violations

<a name="limit"></a>

# Limitations and potential enhancements

No

<a name="rn"></a>

# Release Notes

## Version 1.0.0 Release Notes
Initial Version created by Labs community

## Version 1.0.1 Release Notes
Added following patterns DATENAME,CHARINDEX,NEWID

## Version 1.0.2 Release Notes
fixed a bug with CHARINDEX