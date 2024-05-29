

DTP Component Catalog
=====================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

  

Contents
--------

*   [1 Introduction](#Introduction)
*   [2 Components](#Components)
    *   [2.1 C](#C)
        *   [2.1.1 Connection Management Framework](#Connection-Management-Framework)
    *   [2.2 D](#D)
        *   [2.2.1 Database Definition Model](#Database-Definition-Model)
        *   [2.2.2 Data Source Explorer](#Data-Source-Explorer)
        *   [2.2.3 Driver Definition Framework](#Driver-Definition-Framework)
    *   [2.3 O](#O)
        *   [2.3.1 ODA Framework](#ODA-Framework)
    *   [2.4 S](#S)
        *   [2.4.1 SQL Model](#SQL-Model)
        *   [2.4.2 SQL Query Model](#SQL-Query-Model)

Introduction
============

The purpose of this document is to collect components in DTP that can be reused in other Eclipse projects or, more generally, by anyone extending the Eclipse platform. We do not intend to document each component in detail (this is the purpose of the ISV and other supporting documentation), but rather to provide a convenient place where the entire DTP component set is listed based on functionality provided. Since this document concerns components that can be used by other plug-ins, the scope is limited declared API and extension points. As always, if you discover a non-API DTP component that you would like to re-use, please send email to [dtp-dev](mailto:dtp-dev@eclipse.org) to start a conversation about the possibilities.

Components
==========

C
-

### Connection Management Framework

*   Description: Framework and tools for defining and using connections to data sources.
*   Available: DTP 1.0
*   Subproject: Connectivity
*   Status: Provisional

D
-

### Database Definition Model

*   Description: An EMF model for specifying database detail.
*   Available: DTP 1.0
*   Subproject: Model Base
*   Status: Provisional

### Data Source Explorer

*   Description: An Eclipse Navigator based viewer for connections created in the connection framework.
*   Available: DTP 1.0
*   Subproject: Connectivity
*   Status: Provisional

### Driver Definition Framework

*   Description: Framework and tools for defining and manipulating driver templates.
*   Available: DTP 1.0
*   Subproject: Connectivity
*   Status: Provisional

O
-

### ODA Framework

*   Description: Framework and tools for Open Data Access (ODA) drivers.
*   Available: DTP 1.0
*   Subproject: Connectivity
*   Status: Provisional

S
-

### SQL Model

*   Description: An EMF model based on the SQL99/03 specification.
*   Available: DTP 1.0
*   Subproject: Model Base
*   Status: Provisional

### SQL Query Model

*   Description: An EMF model for SQL queries.
*   Available: DTP 1.0
*   Subproject: Model Base
*   Status: Provisional


(Migrated from [https://wiki.eclipse.org/DTP_Component_Catalog](https://wiki.eclipse.org/DTP_Component_Catalog)
