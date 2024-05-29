

DTP Ganymede Project Plan
=========================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

  

Contents
--------

*   [1 Themes and Priorities](#Themes-and-Priorities)
*   [2 Release Deliverables](#Release-Deliverables)
*   [3 Release Milestones](#Release-Milestones)
*   [4 Summary Timeline](#Summary-Timeline)
*   [5 Target Operating Environments](#Target-Operating-Environments)
*   [6 1.6 M7 Rampdown Policy](#1.6-M7-Rampdown-Policy)
*   [7 Individual Project Plans](#Individual-Project-Plans)
*   [8 Work Items](#Work-Items)

Themes and Priorities
---------------------

*   Further stabilize the foundation of DTP by resolving as many bugs and _Discouraged Access_ warnings as possible.
*   If appropriate, promote select DTP 1.5 provisional API to _platform_ status.
*   Enhance user tools to make DTP a compelling choice for developing data centric applications in Eclipse.
*   Accurately prioritize and address bugs, especially those having a severity of _major_ or higher.
*   Grow the DTP community through direct contributions and external projects using DTP components.
*   Make DTP easier to understand and leverage, from both the extender and user perspectives.
*   Meet milestone dates in tight synchronization with Ganymede plans.

Release Deliverables
--------------------

The DTP Ganymede release will be distributed as follows:

*   A "end user" download, containing binaries for all DTP Ganymede components and end-user documentation
*   A "extender" (or "SDK") download, which adds extender documentation and source code to the "end user" distribution
*   An update site, containing feature definitions for component sets within DTP

The following feature definitions are planned for DTP Ganymede:

*   org.eclipse.datatools.connectivity.feature
*   org.eclipse.datatools.connectivity.oda.designer.feature
*   org.eclipse.datatools.connectivity.oda.feature
*   org.eclipse.datatools.doc.user
*   org.eclipse.datatools.enablement.apache.derby.feature
*   org.eclipse.datatools.enablement.feature
*   org.eclipse.datatools.enablement.hsqldb.feature
*   org.eclipse.datatools.enablement.ibm.feature
*   org.eclipse.datatools.enablement.jdbc.feature
*   org.eclipse.datatools.enablement.jdt.feature
*   org.eclipse.datatools.enablement.msft.feature
*   org.eclipse.datatools.enablement.mysql.feature
*   org.eclipse.datatools.enablement.oda.designer.feature
*   org.eclipse.datatools.enablement.oda.feature
*   org.eclipse.datatools.enablement.oracle.feature
*   org.eclipse.datatools.enablement.postgresql.feature
*   org.eclipse.datatools.enablement.sybase.feature
*   org.eclipse.datatools.intro
*   org.eclipse.datatools.modelbase.feature
*   org.eclipse.datatools.sdk.feature
*   org.eclipse.datatools.sqldevtools.data.feature
*   org.eclipse.datatools.sqldevtools.ddl.feature
*   org.eclipse.datatools.sqldevtools.feature
*   org.eclipse.datatools.sqldevtools.parsers.feature
*   org.eclipse.datatools.sqldevtools.results.feature

Additional features, or changes to the features above might occur based on evolving requirements. This document will be updated to reflect the current planned feature definitions for DTP Ganymede going forward.

Release Milestones
------------------

DTP Ganymede is part of the [Ganymede simultaneous release](https://wiki.eclipse.org/Ganymede_Simultaneous_Release "Ganymede Simultaneous Release"). As such, our milestones, release candidates, and final release date are determined by Ganymede. DTP is a "+1 dependency" on the Eclipse platform, and the dates of specific milestones can be found [here, _Milestones and Release Candidates_ section](https://wiki.eclipse.org/Ganymede_Simultaneous_Release "Ganymede Simultaneous Release").

Ganymede, like Europa, is designed to shrink the lag time between platform milestones and downstream projects as the release approaches. Thus, while DTP is a "+1" dependency at the current time, DTP builds for later platform releases (typically in the _release candidate_ periods) will appear in less than one week from the platform milestone. The DTP PMC interprets the downstream lag as an idealized upper limit, and will seek to make matching DTP builds available as soon as possible after platform milestones, typically with a 24 hour (business day) delay for testing. Hence, if a platform milestone appears on a Friday, DTP will seek to have its corresponding build by the end of the following Monday. Such builds will be designated as _Integration_ builds and subject to further testing past that date. The general disclaimer is that DTP can not guarantee hitting these dates due to bugs that might appear in integration tests and availability of additional dependencies other than the platform (for example, EMF and GEF). Timing of DTP integration and milestones builds are detailed [here](./DTP_Ganymede_Build_Schedule "DTP Ganymede Build Schedule").

Summary Timeline
----------------

![Dtp ganymede timeline summary.gif](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/Dtp_ganymede_timeline_summary.gif)

Target Operating Environments
-----------------------------

The build, test, and deployment environments for DTP Ganymede are described [here](./DTP_Ganymede_Build_Environment "DTP Ganymede Build Environment").

1.6 M7 Rampdown Policy
----------------------

To avoid last-minute regressions as we've seen at the end of M6, the PMC has decided to implement a new test period before declaring milestones. Since release candidates are subject to the [Rampdown Policy](./DTP_Ganymede_Rampdown_Policy "DTP Ganymede Rampdown Policy"), we're only concerned about DTP 1.6M7 here.

The new policy is:

*   Commits for M7 will be allowed through the [build start time](./DTP_Build_Transition "DTP Build Transition") on Tuesday, April 29th by 1:30pm PST
*   The testing period will start on April 30 and last through May 2 to be ready to push up to the site on May 5.
*   Committers wishing to include additional bug fixes in M7 between April 30 and May 2 must provide the following in an associated Bugzilla entry:
    *   Document the severity and impact of the bug: why should this be included in the milestone at such a late date?
    *   Document the proposed resolution, risk, and validation testing that will occur
    *   Petition the DTP PMC for permission to deliver the change to the build. At least two (2) of the four (4) PMC members must approve, with no PMC member objecting, for the bug to be authorized for the M7 build.

Individual Project Plans
------------------------

*   [ModelBase](./Model_Base#DTP_Model_Base_Ganymede "Model Base")
*   [Connectivity](./DTP_Connectivity_Ganymede_Project_Plan__First_Draft "DTP Connectivity Ganymede Project Plan: First Draft")
*   [SQL Development Tools](./DTP_SQLDevTools_Ganymede_Project_Plan "DTP SQLDevTools Ganymede Project Plan")
*   [Enablement](./DTP_Enablement_Ganymede_Project_Plan "DTP Enablement Ganymede Project Plan")

Work Items
----------

[This Bugzilla query](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&product=Data+Tools&target_milestone=Ganymede&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&emailtype1=substring&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) shows all items currently planned for DTP Ganymede.


(Migrated from [https://wiki.eclipse.org/DTP_Ganymede_Project_Plan](https://wiki.eclipse.org/DTP_Ganymede_Project_Plan)
