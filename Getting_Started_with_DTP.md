

Getting Started with DTP
========================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

  

Contents
--------

*   [1 Requirements](#Requirements)
*   [2 Introduction](#Introduction)
*   [3 Connecting to Apache Derby](#Connecting-to-Apache-Derby)
    *   [3.1 Defining a Driver Template](#Defining-a-Driver-Template)
    *   [3.2 Creating a Connection Profile for Apache Derby Embedded](#Creating-a-Connection-Profile-for-Apache-Derby-Embedded)
    *   [3.3 Connecting to Apache Derby](#Connecting-to-Apache-Derby-2)
    *   [3.4 Using the Apache Derby Connection](#Using-the-Apache-Derby-Connection)
*   [4 Conclusion](#Conclusion)

Requirements
============

This page describes steps to get started with DTP 0.7 through 1.0 streams. We assume that you have installed the appropriate version of the Eclipse platform, [EMF](https://wiki.eclipse.org/EMF "EMF") and [GEF](https://wiki.eclipse.org/GEF "GEF") as described on the [DTP download](https://www.eclipse.org/datatools/downloads.html) page for your specific DTP build. We also assume that you have downloaded [Apache Derby](http://db.apache.org/derby/) version 10.x, and are generally familiar with it. Finally, we assume that you are familiar with using Eclipse features such as preference pages, editors, views, and so on.

Introduction
============

While DTP is not solely about databases, we have used relational databases as our primary set of examples through 1.0. Further, we have selected Apache Derby as our sample database. Therefore, this guide will show the basic steps required for connecting to, and working with, Apache Derby using DTP.

Connecting to Apache Derby
==========================

The following are the essential steps for connecting to Apache Derby using DTP.

Defining a Driver Template
--------------------------

*   Once Eclipse+DTP is running, open the Preferences dialog and select _Connectivity-->Driver Definitions_:

![DriverPrefs.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/DriverPrefs.jpg)

Since this is the first time to create a driver definition, there will be no entries under _Derby Embedded_. Select _Derby Embedded_ and click on _Add_, launching the driver definition wizard:

![DriverWiz1.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/DriverWiz1.jpg)

Select _Derby Embedded JDBC Driver..._ for the version of Apache Derby you have, change the name of the driver name (if you wish), and click on _OK_. This opens the driver details dialog:

![DriverDefDetails.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/DriverDefDetails.jpg)

Clear the sample _derby.jar_ location and point to the correct one for your Apache Derby install. An embedded Apache Derby database doesn't require a user name or password, so those properties can be left blank. You might want to alter the _url_ to point to another location for the embedded database.

Creating a Connection Profile for Apache Derby Embedded
-------------------------------------------------------

Once you have created an Apache Derby embedded driver definition, you can then use that as the basis to create a connection profile. Open the _Perspective_ selection dialog in Eclipse, and choose the _Database Development_ perspective. Once open, this perspective should look like the following:

![DBPerspective.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/DBPerspective.jpg)

The _Data Source Explorer_ (DSE) is found on the lefthand side. Right click on the _Databases_ category and select _New_. This opens the new connection profile wizard:

![CPWizard.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/CPWizard.jpg)

Select _Derby Embedded Database_ and click _Next_. After you give the connection profile a name and, optionally, a description, a dialog will open where the driver definition is to be selected:

![SelectDriverDef.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/SelectDriverDef.jpg)

Drop the combo box and choose the Apache Derby driver definition that you previously created, and click on _Finish_. The connection profile has now been created.

Connecting to Apache Derby
--------------------------

With the connection profile in place, you are now ready to connect to the embedded Apache Derby instance. Expand the _Databases_ node in the DSE, select the connection profile you created, right click, and select _Connect_. After a few moments (the initial contents for the database instance are being created), you should be able to expand into the connection profile an examine the contents of the embedded Apache Derby database. The following shows an example expansion set:

![DerbyExpanded.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/DerbyExpanded.jpg)

Using the Apache Derby Connection
---------------------------------

The are a number of ways to use a connection in DTP. Below we will discuss two of the most common for relational databases. The first is to call a stored procedure in the database. We can do this with Apache Derby by expanding into the _Stored Procedures_ node under the _SYSIBM_ schema. As an example, let's choose the _SQLTABLES_ stored procedure. Right click on it, and choose _Run..._. This causes the routine editor to open, and a dialog for input value entry. Leave the defaults in the input value dialog, and choose _OK_. The stored procedure is executed, and the output is shown in the _SQL Results_ view:

![StoredProcResults.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/StoredProcResults.jpg)

You can also create a SQL file and run it against as given database instance. First, create an Eclipse project, and then add a _SQL File_ (under the _SQL Development_ category in the _New.._ wizards) to it (via the standard Eclipse _New..._ wizard). (**Note:**You need to open the connection for the following to work correctly.) When the DTP SQL Editor opens, the first thing you'll want to do is define which database connection it should target. Right click in the editor and choose _Set Connection Info_. The following dialog appears:

![SetConnInfo.jpg](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/SetConnInfo.jpg)

Once the connection information is set, you will then get richer content assist (ctrl+space) in the editor for table and column names. You can try various SQL statements such as:

**select** \* **from** _SYS.SYSTABLES_

and selecting _Execute All_ from the editor's context menu. The results of the query will then appear in the _SQL Results_ view. Notice that there is a lefthand pane in the _SQL Results_ view. This is the execution history. For each statements (including stored procedures) that you execute, an entry and Eclipse launch configuration is added. This lets you quickly retest the execution, perhaps with slighly different values or settings (see the launch configuration dialog). As is standard with Eclipse launch configurations, you can rename or delete them as you wish.

Conclusion
==========

While this guide only scratches the surface of DTP frameworks and tools, we believe that it will give you enough familarity with DTP to continue exploring it on your own. Please feel free to engage the DTP team with bug reports, feature requests, and general comments, since the strength of DTP depends on involvement from the community to a large extent.


(Migrated from [https://wiki.eclipse.org/Getting_Started_with_DTP](https://wiki.eclipse.org/Getting_Started_with_DTP)
