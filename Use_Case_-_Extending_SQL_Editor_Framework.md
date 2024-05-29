

Use Case - Extending SQL Editor Framework
=========================================

← [Back to API Use Case Page](./DTP_1_0_API_USE_CASES "DTP 1 0 API USE CASES")

Contents
--------

*   [1 Purpose](#Purpose)
*   [2 Extension Points Involved](#Extension-Points-Involved)
*   [3 Java API Classes](#Java-API-Classes)
*   [4 Exemplary Clients](#Exemplary-Clients)

Purpose
-------

To provide a central place for customization of SQL dev tools. Extensions register a dbConfiguration of the type org.eclipse.datatools.sqltools.core.SQLDevToolsConfiguration which will be responsible for creating vendor-specific algorithms that will be used to customize the default behavior of the SQL Dev Tools framework.

Extension Points Involved
-------------------------

*   org.eclipse.datatools.sqltools.editor.core.dbConfigurations

Java API Classes
----------------

*   org.eclipse.datatools.sqltools.core.SQLDevToolsConfiguration: Core class for contributing vendor-specific services;
*   org.eclipse.datatools.sqltools.core.services: A service is responsible for providing a group of related strategy objects.

Exemplary Clients
-----------------

DTP 1.0 contains 2 sample extension to the dbConfigurations extension point, including the generic db implementation and derby implementation. The generic db implementation would be used by the framework when no other specific implementations can be found.


(Migrated from [https://wiki.eclipse.org/Use_Case_-_Extending_SQL_Editor_Framework](https://wiki.eclipse.org/Use_Case_-_Extending_SQL_Editor_Framework)
