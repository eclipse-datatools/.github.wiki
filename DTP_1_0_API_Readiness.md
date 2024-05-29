

DTP 1 0 API Readiness
=====================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Purpose](#Purpose)
*   [2 API Readiness Summary](#API-Readiness-Summary)
    *   [2.1 DTP 1.0 Extension Points](#DTP-1.0-Extension-Points)
    *   [2.2 DTP 1.0 Domain Models](#DTP-1.0-Domain-Models)
    *   [2.3 DTP 1.0 API Packages](#DTP-1.0-API-Packages)

Purpose
-------

This page is used to collect status about DTP 1.0 API readiness. Essentially, is summarizes the results of API reviews and other studies relevant to the DTP 1.0 effort.

We seek to complete coverage based on the [API policy](https://www.eclipse.org/projects/dev_process/eclipse-quality.php) described by the Eclipse Quality guidelines. In the table below, the following columns map onto the Eclipse API characterization as follows:

| Column Name | Eclipse API Column | Purpose |
| --- | --- | --- |
| DTP Package | _none_ | DTP Java package name |
| Usage | _none_ | Why a package is present |
| Specification | Specification | Whether a specification for the API exists |
| Test Suite | Test Suite | Whether a test suite for the API exists |
| Implementation | Implementation | Whether an implementation of the API exists |
| Clients | Clients | Whether an exemplary client for the API exists |
| Package Visibility | Package | Whether the DTP package matches the expected visibility |
| Disposition | _none_ | DTP 1.0 disposition of this API |

API Readiness Summary
---------------------

(All package and extension point names are prefixed by _org.eclipse.datatools_)

### DTP 1.0 Extension Points

| Extension Point | Purpose |
| --- | --- |
| connectivity.connectionProfile | Contribute a connection profile |
| connectivity.driverExtension | Contribute a driver definition (template) |
| connectivity.oda.consumer.driverBridge |  |
| connectivity.oda.consumer.propertyProvider |  |
| connectivity.oda.datasource |  |
| connectivity.oda.design.ui.datasource |  |
| connectivity.sqm.core.catalog |  |
| connectivity.sqm.core.databaseDefinition |  |
| connectivity.sqm.core.ddlGeneration |  |
| connectivity.sqm.core.ddlParser |  |
| connectivity.sqm.core.logicalContainment |  |
| sqltools.common.ui.preferenceSections |  |
| sqltools.plan.planService |  |
| sqltools.result.reExecuteScript |  |
| sqltools.routineeditor.documentprovider |  |
| sqltools.routineeditor.launchConfigurationTypes |  |
| sqltools.sqleditor.texthover |  |

### DTP 1.0 Domain Models

DTP 1.0 contains a number of [EMF](https://www.eclipse.org/emf) based domain models for data-centric applications. These include:

| Model Plug-in | Model Name | Purpose |
| --- | --- | --- |
| modelbase.sql | SQL Model | Represents SQL 99/03 structures |
| modelbase.sql.query | SQL Query Model | Represents a SQL query |
| modelbase.sql.xml.query | SQL XML Query Model | Represents an XML SQL query |
| modelbase.definition | DB Definition Model | Represents specific database details |

### DTP 1.0 API Packages

| DTP Package | Usage | Specification | Test Suite | Implementation | Clients | Package Visibility | Disposition |
| --- | --- | --- | --- | --- | --- | --- | --- |
| connectivity | connectivity.connectionProfile | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.db.generic | connectivity.connectionProfile | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.drivers | connectivity.driverExtension | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.oda | ? | yes | yes | yes | yes | yes | _TBD_ |
| connectivity.oda.consumer.helper | ? | yes | ? | yes | yes | yes | _TBD_ |
| connectivity.oda.consumer.services | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.oda.design | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.oda.design.ui.designsession | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.oda.design.ui.manifest | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.oda.design.ui.wizards | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.oda.util.manifest | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.sqm.core |  | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.sqm.internal.core.connection | ? | ? | ? | yes | yes | no | _TBD_ |
| connectivity.sqm.internal.core.rte | ? | ? | ? | yes | yes | no | _TBD_ |
| connectivity.sqm.server.internal.ui.explorer.providers | ? | ? | ? | yes | yes | no | _TBD_ |
| connectivity.ui | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.ui.dse.views | ? | ? | ? | yes | yes | yes | _TBD_ |
| connectivity.ui.wizards | ? | ? | ? | yes | yes | yes | _TBD_ |
| modelbase.dbdefinition | DB Definition Model |  |  | yes |  | yes | _TBD_ |
| modelbase.dbdefinition.impl | DB Definition Model |  |  | yes |  | yes | _TBD_ |
| modelbase.dbdefinition.util | DB Definition Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.accesscontrol | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.accesscontrol.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.accesscontrol.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.accesscontrol.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.constraints | SQL Model |  |  |  |  | yes | _TBD_ |
| modelbase.sql.constraints.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.constraints.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.constraints.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.datatypes | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.datatypes.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.datatypes.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.datatypes.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.expressions | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.expressions.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.expressions.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.expressions.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.query | SQL Query Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.query.helper | SQL Query Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.query.impl | SQL Query Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.query.util | SQL Query Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.routines | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.routines.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.routines.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.routines.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.schema | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.schema.helper | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.schema.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.schema.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.schema.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.statements | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.statements.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.statements.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.statements.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.tables | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.tables.helper | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.tables.impl | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.tables.provider | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.tables.util | SQL Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.xml.query | SQL XML Query Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.xml.query.impl | SQL XML Query Model |  |  | yes |  | yes | _TBD_ |
| modelbase.sql.xml.query.util | SQL XML Query Model |  |  | yes |  | yes | _TBD_ |
| sqltools.common.ui.preferences |  |  |  | yes |  | yes | _TBD_ |
| sqltools.core |  |  |  | yes |  | yes | _TBD_ |
| sqltools.core.dbitem |  |  |  | yes |  | yes | _TBD_ |
| sqltools.core.profile |  |  |  | yes |  | yes | _TBD_ |
| sqltools.core.services |  |  |  | yes |  | yes | _TBD_ |
| sqltools.debugger.breakpoint |  |  |  | yes |  | yes | _TBD_ |
| sqltools.debugger.core |  |  |  | yes |  | yes | _TBD_ |
| sqltools.debugger.model |  |  |  | yes |  | yes | _TBD_ |
| sqltools.editor |  |  |  | yes |  | yes | _TBD_ |
| sqltools.editor.contentassist |  |  |  | yes |  | yes | _TBD_ |
| sqltools.editor.contentassist.model |  |  |  | yes |  | yes | _TBD_ |
| sqltools.editor.core.connection |  |  |  | yes |  | yes | _TBD_ |
| sqltools.editor.template |  |  |  | yes |  | yes | _TBD_ |
| sqltools.launching |  |  |  | yes |  | yes | _TBD_ |
| sqltools.plan |  |  |  | yes |  | yes | _TBD_ |
| sqltools.plan.treeplan |  |  |  | yes |  | yes | _TBD_ |
| sqltools.result |  |  |  | yes |  | yes | _TBD_ |
| sqltools.routineeditor |  |  |  | yes |  | yes | _TBD_ |
| sqltools.routineeditor.result |  |  |  | yes |  | yes | _TBD_ |
| sqltools.sql |  |  |  | yes |  | yes | _TBD_ |
| sqltools.sqleditor |  |  |  | yes |  | yes | _TBD_ |
| sqltools.sqleditor.result |  |  |  | yes |  | yes | _TBD_ |
| sqltools.sqleditor.sql |  |  |  | yes |  | yes | _TBD_ |

(_Note that roughly half of the API packages are for the domain models._)


(Migrated from [https://wiki.eclipse.org/DTP_1_0_API_Readiness](https://wiki.eclipse.org/DTP_1_0_API_Readiness)
