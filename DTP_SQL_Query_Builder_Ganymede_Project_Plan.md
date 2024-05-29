

DTP SQL Query Builder Ganymede Project Plan
===========================================

← [Back to DTP SQLDevTools Ganymede Project Plan](./DTP_SQLDevTools_Ganymede_Project_Plan "DTP SQLDevTools Ganymede Project Plan")

  

SQL Query Builder
-----------------

The SQL Query Builder Project Plan is broken down into the following bugzilla enhancement requests.

**PRIORITY 1**

*   Migrate Project Properties to Preferences and SQL Properties, [202585](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202585).

_These properties enable/disable the inclusion of the current schema name in generated SQL._

Target: **M3**

*   Make SQL Query Builder database and sql dialect Neutral, [202586](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202586).

Target: **M3**

*   Componentization, [202587](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202587).

\- _Rather than loading a file containing a SQL statement and a Connection Profile, the SQL statement and Connection Profile will be passed to/from the SQL Query Builder through an API._

\- _Make the SQL Query Builder a component which can be invoked through an API._

\- _Allow the SQL Query Builder to run in a dialog._

Target: **M3**

*   Integration with DTP SQLScrapbook, [202591](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202591).

_Allow SQLScrapbook to invoke the SQL Query Builder._

Target: **M4**

*   SQL Support: Variables, [202600](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202600).

_Includes support for variables and parameter markers._

Target: **M5**

*   Improved look and feel, [202589](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202589).

_Improve the layout of the SQL Query Builder's panes, making them customizable._

_This task will be viewed as a development pressure and will be ongoing throughout the period M3 - M6._

Target: **M6**

*   Improve Core UI, [202596](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202596).

_Usability enhancements to the UI._

Target: post Ganymede. Parts of this have been done for M5.

*   SQL Support: Comment Handling, [202602](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202602).

_Support comments preceding or inside SQL statements._

Target: post Ganymede

*   DTP Enablement: SQL Dialect Support / Extensibility, [202592](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202592).

_Define enablement framework to support SQL dialect variations._

Target: post Ganymede

*   DTP Enablement: User-Interface Enablement, [202593](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202593).

_Define enablement framework for UI_

Target: post Ganymede

*   DTP Enablement: Enablement for exemplary database, [202594](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202594).

_Enable the SQL Query Builder for an exemplary database, probably Apache Derby._

Target: post Ganymede

  
**PRIORITY 2**

*   Easy Access to Database objects, [202597](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202597).

_Enhanced support for accessing database objects._

Target: post Ganymede

*   Properties Pane, [202598](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202598).

_Re-work the bottom pane of the SQL Query Builder's UI, where detailed parts of SQL Queries are defined._

Target: post Ganymede

*   Integration with DTP SQLEditor, [202590](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202590).

_Make the SQL Query Builder use the DTP SQLEditor's editing control, rather than its own control._

Target: post Ganymede

*   DTP Enablement: Variables Support, [216556](https://bugs.eclipse.org/bugs/show_bug.cgi?id=216556).

_The enablement framework part of support for variables_

Target: post Ganymede

*   SQL Support: Quoted Identifiers, [202601](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202601).

_Support quoted and unquoted identifiers._

Target: post Ganymede

*   SQL Support: Qualified and Unqualified Names, [202603](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202603).

_Support qualified and unqualified names._

Target: post Ganymede

*   SQL Support: SQL Execution, [202604](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202604).

_Enhance ability to execute SQL queries from SQL Query Builder._

Target: post Ganymede

*   SQL Support: Subquery Support, [202605](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202605).

_The SQL Query Builder currently has very limited support for subqueries. This will be enhanced._

Target: post Ganymede

*   SQL Support: UNION, INTERSECT, EXCEPT, [202606](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202606).

_Improve support for UNION, INTERSECT, EXCEPT._

Target: post Ganymede

**PRIORITY 3**

*   Type mismatch detection, [202607](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202607).

_Detect type mismatches and suggest type conversions where possible._

Target: post Ganymede

*   SQL Validation, [202608](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202608).

_Apply SQL validation constraints._

Target: post Ganymede

*   Improve Expression and Condition Builder UI, [202609](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202609).

_Rewrite the expression and condition builder to make them more user friendly._

Target: post Ganymede

*   Undo and redo Support, [202610](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202610).

_Add undo and redo editing support._

Target: post Ganymede

**Milestone Dates for Ganymede**

M2: 09/26/07

M3: 11/07/07

M4: 12/19/07

M5: 02/13/08

M6: Est 03/26/08

M7: Est 05/07/08


(Migrated from [https://wiki.eclipse.org/DTP_SQL_Query_Builder_Ganymede_Project_Plan](https://wiki.eclipse.org/DTP_SQL_Query_Builder_Ganymede_Project_Plan)
