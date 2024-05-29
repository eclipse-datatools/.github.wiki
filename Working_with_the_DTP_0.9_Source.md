

Working with the DTP 0.9 Source
===============================

← [Back](./Specialized_Database_Support "Specialized Database Support")

CVS Location of DTP 0.9 Plug-ins
================================

(Looking for information about DTP 0.7? [Here](./Working_with_the_DTP_0.7_Source "Working with the DTP 0.7 Source") you go.)

DTP 0.9 is housed in three CVS modules at eclipse.org:

*   org.eclipse.datatools.modelbase
*   org.eclipse.datatools.connectivity
*   org.eclipse.datatools.sqldevtools

You can access these modules via anonymous pserver at:

*   Server: dev.eclipse.org
*   Path: /home/datatools

Environment Settings
====================

*   You should set you default Java compliance level to "1.4" for both source and class files, or else you will get errors, since some DTP components use the "assert" method.
*   You will also need to get a copy of the third party libraray _lpg.jar_ in order to compile the _org.eclipse.datatools.sqldevtools.parsers.*_ plug-ins. Instructions for obtaining and installing this jar can be found [here.](https://www.eclipse.org/datatools/project_sqldevtools/sqltools_doc/sqlqueryparser_lpg_readme.html)

Plug-in List
============

The following plug-in comprise the DTP 0.9 code line:

*   org.eclipse.datatools.connectivity
*   org.eclipse.datatools.connectivity.db.derby
*   org.eclipse.datatools.connectivity.db.generic
*   org.eclipse.datatools.connectivity.db.generic.ui
*   org.eclipse.datatools.connectivity.dbdefinition.db2.luw
*   org.eclipse.datatools.connectivity.dbdefinition.derby
*   org.eclipse.datatools.connectivity.dbdefinition.genericJDBC
*   org.eclipse.datatools.connectivity.dbdefinition.oracle
*   org.eclipse.datatools.connectivity.dbdefinition.sybase
*   org.eclipse.datatools.connectivity.derby
*   org.eclipse.datatools.connectivity.derby.ui
*   org.eclipse.datatools.connectivity.oda
*   org.eclipse.datatools.connectivity.oda.consumer
*   org.eclipse.datatools.connectivity.oda.design
*   org.eclipse.datatools.connectivity.oda.design.ui
*   org.eclipse.datatools.connectivity.oda.flatfile
*   org.eclipse.datatools.connectivity.oda.flatfile.ui
*   org.eclipse.datatools.connectivity.oda.profile
*   org.eclipse.datatools.connectivity.sqm.core
*   org.eclipse.datatools.connectivity.sqm.core.ui
*   org.eclipse.datatools.connectivity.sqm.server.ui
*   org.eclipse.datatools.connectivity.ui
*   org.eclipse.datatools.connectivity.ui.dse
*   org.eclipse.datatools.modelbase.dbdefinition
*   org.eclipse.datatools.modelbase.derby
*   org.eclipse.datatools.modelbase.sql
*   org.eclipse.datatools.modelbase.sql.edit
*   org.eclipse.datatools.modelbase.sql.query
*   org.eclipse.datatools.modelbase.sql.xml.query
*   org.eclipse.datatools.sqltools.common.ui
*   org.eclipse.datatools.sqltools.db.derby
*   org.eclipse.datatools.sqltools.db.generic
*   org.eclipse.datatools.sqltools.debugger.core
*   org.eclipse.datatools.sqltools.editor.core
*   org.eclipse.datatools.sqltools.parsers.sql
*   org.eclipse.datatools.sqltools.parsers.sql.lexer
*   org.eclipse.datatools.sqltools.parsers.sql.query
*   org.eclipse.datatools.sqltools.parsers.sql.test
*   org.eclipse.datatools.sqltools.parsers.sql.xml.query
*   org.eclipse.datatools.sqltools.plan
*   org.eclipse.datatools.sqltools.result
*   org.eclipse.datatools.sqltools.routineeditor
*   org.eclipse.datatools.sqltools.sql
*   org.eclipse.datatools.sqltools.sqleditor
*   org.eclipse.datatools.sqltools.sqlscrapbook


(Migrated from [https://wiki.eclipse.org/Working_with_the_DTP_0.9_Source](https://wiki.eclipse.org/Working_with_the_DTP_0.9_Source)
