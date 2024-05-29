

DTP Releng
==========

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Introduction](#Introduction)
*   [2 Building DTP](#Building-DTP)
*   [3 Contributing DTP Milestones and Releases](#Contributing-DTP-Milestones-and-Releases)
*   [4 Working with DTP Map Files](#Working-with-DTP-Map-Files)
*   [5 How to check out source code according to map files](#How-to-check-out-source-code-according-to-map-files)

Introduction
------------

This page collects resources Eclipse Data Tools Platform (DTP) release engineering.

Building DTP
------------

*   In early March, 2008, DTP has transitioned to a PDE-based build system managed by Xiaoying Gu. [This page](./DTP_Build_Transition "DTP Build Transition") describes the changes made as a result of this move.
*   [How to build DTP from CVS using PDE Basebuilder](./DTP_Releng_Instructions "DTP Releng Instructions")
*   Details about the former build system used for DTP 1.6 through mid-M6 (early March, 2008) can be found [here](./DTP_Ganymede_Build_Instructions "DTP Ganymede Build Instructions").

Contributing DTP Milestones and Releases
----------------------------------------

*   [How to contribute DTP Milestone Release](./DTPReleaseContributionInstructions "DTPReleaseContributionInstructions")

Working with DTP Map Files
--------------------------

*   An index from plug-in ID to map file(s) can be found [here](./DTP_Ganymede_Map_File_Index "DTP Ganymede Map File Index").
*   Information about a map file management plug-in can be found [here](./Releng_Map_File_Tool "Releng Map File Tool").

How to check out source code according to map files
---------------------------------------------------

An easier way is to use the org.eclipse.releng.tools plug-in (at the end of the platform download page for each build):

\- Check out org.eclipse.datatools.releng with the tag you like  
For release later than Galileo M5, you may need to check out map projects:

 org.eclipse.datatools.connectivity.releng or
 org.eclipse.datatools.enablement.releng or
 org.eclipse.datatools.modelbase.releng or
 org.eclipse.datatools.sqltools.releng or
 org.eclipse.datatools.incubator.releng

It depends on which sub-project you like to check out.

\- Choose the map file that contains the project that you are interested in  
\- Choose context menu > Team > Load Map Projects  

This should load all projects defined in map file into your workspace, with the tag in map file.


(Migrated from [https://wiki.eclipse.org/DTP_Releng](https://wiki.eclipse.org/DTP_Releng)
