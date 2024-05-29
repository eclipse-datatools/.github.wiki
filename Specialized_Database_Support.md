

Specialized Database Support
============================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

  

Contents
--------

*   [1 Introduction](#Introduction)
*   [2 Suggested Development Environment](#Suggested-Development-Environment)
*   [3 Outline of Steps Required](#Outline-of-Steps-Required)
*   [4 Model Specialization](#Model-Specialization)
*   [5 Driver Definition and Connection Profiles](#Driver-Definition-and-Connection-Profiles)
*   [6 SQL Dev Tools](#SQL-Dev-Tools)
    *   [6.1 Routine Editor Framework](#Routine-Editor-Framework)
    *   [6.2 SQL Results View](#SQL-Results-View)
    *   [6.3 SQL Parsers](#SQL-Parsers)

Introduction
============

This document outlines the steps necessary to specialize DTP frameworks and tools in support of a specific database. The intention is to grow this document (into perhaps a family of linked documents) as community experience grows and contributes to this knowledge base. Questions, suggestions and offers for additional content are appreciated. Please use the [DTP Development mailing list](https://dev.eclipse.org/mailman/listinfo/dtp-dev) or the _Discussion_ section of this page for such conversations.

Suggested Development Environment
=================================

If you are going to do serious work extending DTP, then it will pay to have the DTP plug-ins code loaded into an Eclipse development environment, and then to run test by launching platforms from there. This will give to the ability to step through code, capture additional debug output, and generally understand what is happening much quicker than using DTP binary distributions. The current list of DTP plug-ins and instructions for Eclipse CVS access can be found [here](./Working_with_the_DTP_0.9_Source "Working with the DTP 0.9 Source").

Outline of Steps Required
=========================

The amount of work necessary to support a specific database in DTP depends on the level of integration you seek. Starting out at the entry level:

*   Try to create a connection to the database using the generic JDBC connection profile. Note the level of correctness and completeness available in the resulting Data Source Explorer (DSE) tree for that database.
*   The deviation from the completely correct answer to what has actually happened in step 1 will give you a sense of the work required.

Correcting any deviations in the DSE typically requires model specialization and probably a custom driver definition and connection profile.

Once you have a complete content provider for DSE, the next level of support is within SQL Dev Tools, specifically the SQL editor, the routine (stored procedure) editor, and the results view. SQL Dev uses the models provided by the connection profiles, so you probably will be pleasantly surprised with how much works. No doubt there will be dark corners. To shed light on those, plug-ins extending SQL Dev will be required. Again, the Apache Derby examples in DTP are a good place to start. Finally, unless your database is 100% SQL compliant, and offers nothing beyond the standard (is there any example of this?), then you might want to consider writing a SQL dialect parser for the SQL Parser Framework. This specialized parser will then become a very strong enabling component for specialized editor, and other tooling, support.

Model Specialization
====================

Specializing a model for DTP means taking one or both of the _SQL_ and _DBDefinition_ models and extending them. This is [EMF territory](https://eclipse.dev/modeling/emf): the _SQL_ and _DBDefinition_ models are built using EMF, and hence you will need to use EMF knowledge and techniques to extend them. Fortunately, the Apache Derby examples give a good place to start, and the EMF page linked above has a number of good articles and tutorials.

(More to come in this section...)

Driver Definition and Connection Profiles
=========================================

More to come later, but you can start by looking at the following articles:

*   [Connectivity Guide](https://www.eclipse.org/datatools/project_connectivity/connectivity_doc/DTPConnectivityFrameworkDevelopersQSGuide.htm)
*   [DSE Guide](https://www.eclipse.org/datatools/project_connectivity/connectivity_doc/dse/DTP%20Connectivity%20DSE%20Design%200_5.htm)
*   [Connection Management Framework](https://www.eclipse.org/datatools/project_connectivity/connectivity_doc/CMF_I101905.html)
*   [Driver Management Framework](https://www.eclipse.org/datatools/project_connectivity/connectivity_doc/DMF_I101205.html)

SQL Dev Tools
=============

Just some links for now; more to come later.

Routine Editor Framework
------------------------

SQL Results View
----------------

SQL Parsers
-----------

[Parsers Overview](https://www.eclipse.org/datatools/project_sqldevtools/sqltools_doc/SQL%20Query%20Parser%20User%20documentation.htm)


(Migrated from [https://wiki.eclipse.org/Specialized_Database_Support](https://wiki.eclipse.org/Specialized_Database_Support)
