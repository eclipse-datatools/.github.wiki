

DTP Galileo Planning
====================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Status](#Status)
*   [2 General Themes and Priorities](#General-Themes-and-Priorities)
    *   [2.1 ODA-related](#ODA-related)
    *   [2.2 IBM's Goals for DTP Galileo](#IBM.27s-Goals-for-DTP-Galileo)
    *   [2.3 Need Community Feedback](#Need-Community-Feedback)
*   [3 Release Deliverables](#Release-Deliverables)
*   [4 Release Milestones](#Release-Milestones)
*   [5 Summary Timeline](#Summary-Timeline)
*   [6 Target Operating Environments](#Target-Operating-Environments)
*   [7 New and Noteworthy Policy](#New-and-Noteworthy-Policy)
*   [8 Rampdown Policy](#Rampdown-Policy)
*   [9 Individual Project Plans](#Individual-Project-Plans)
*   [10 Work Items](#Work-Items)

Status
------

*   DRAFT started August 18, 2008
*   Updated August 20, 2008

General Themes and Priorities
-----------------------------

*   Further stabilize the foundation of DTP by resolving as many bugs as possible.
*   If appropriate, promote select DTP 1.6 provisional APIs to _platform_ status.
*   If appropriate, promote select DTP Incubator projects to "full" project status.
*   Enhance user tools to make DTP a compelling choice for developing data centric applications in Eclipse by providing additional exemplary tools in a variety of areas, including creation of database objects such as catalogs, schemas, tables, columns, constraints, and so on.
*   Enhance DTP to work better in headless and RCP applications.
*   Accurately prioritize and address bugs, especially those having a severity of _major_ or higher.
*   Grow the DTP community through direct contributions and external projects using DTP components.
*   Make DTP easier to understand and leverage, from both the extender and user perspectives.
*   Meet milestone dates in tight synchronization with Galileo plans.

### ODA-related

*   Define filtering spec for support by any ODA data source queries
*   Enhance ODA Framework and API to support advanced features requested by the community. For example, dynamic creation of connection profile instance, support ODA data source-defined object type.

[ODA 3.2 API Change Specification](./Galileo_DTP_ODA_API_Changes_Spec "Galileo DTP ODA API Changes Spec")

*   ~~Support for Multi-dimensional Result Sets~~

_deferred to future release due to limited resources_

### IBM's Goals for DTP Galileo

*   Additional SQL syntax coverage in the SQL Parser/Model
*   Enhancements and bug fixes in the SQL Query Builder
*   Enhancements for Model base
*   And an overall theme of quality, usability, and reducing inhibitors to adoption

### Need Community Feedback

*   DTP is wondering about JDK support. Some Eclipse projects have moved to using JDK 1.5 as their base level of JDK support. DTP has been supporting JDK 1.4 and up. Are there compelling reasons to move to JDK 1.5 as the Java level we use during builds?
*   What other issues exist preventing your adoption of DTP? Are there any key issues we need to address to help new and existing adopters get more out of what's available in DTP?

Release Deliverables
--------------------

Release Milestones
------------------

DTP Ganymede is part of the [Galileo simultaneous release](https://wiki.eclipse.org/Galileo_Simultaneous_Release "Galileo Simultaneous Release"). As such, our milestones, release candidates, and final release date are determined by Ganymede. DTP is a "+1 dependency" on the Eclipse platform, and the dates of specific milestones can be found [here, _Milestones and Release Candidates_ section](https://wiki.eclipse.org/Galileo_Simultaneous_Release "Ganymede Simultaneous Release").

Galileo, like Ganymede, is designed to shrink the lag time between platform milestones and downstream projects as the release approaches. Thus, while DTP is a "+1" dependency at the current time, DTP builds for later platform releases (typically in the _release candidate_ periods) will appear in less than one week from the platform milestone. The DTP PMC interprets the downstream lag as an idealized upper limit, and will seek to make matching DTP builds available as soon as possible after platform milestones, typically with a 24 hour (business day) delay for testing. Hence, if a platform milestone appears on a Friday, DTP will seek to have its corresponding build by the end of the following Monday. Such builds will be designated as _Integration_ builds and subject to further testing past that date. The general disclaimer is that DTP can not guarantee hitting these dates due to bugs that might appear in integration tests and availability of additional dependencies other than the platform (for example, EMF and GEF). Timing of DTP integration and milestones builds are detailed \[[here](http://wiki.eclipse.org/Galileo_Simultaneous_Release#Milestones_and_Release_Candidates)\].

Important milestones to note: M6 is the API freeze and M7 is the feature freeze (note them here: [https://www.eclipse.org/projects/project-plan.php?projectid=galileo](https://www.eclipse.org/projects/project-plan.php?projectid=galileo))

Summary Timeline
----------------

Target Operating Environments
-----------------------------

The build, test, and deployment environments for DTP Ganymede are described [here](./DTP_Ganymede_Build_Environment "DTP Ganymede Build Environment").

New and Noteworthy Policy
-------------------------

Starting with Galileo, all projects in the release train have been asked to provide a "New and Noteworthy" page for each milestone. In order to do that, we need some help from DTP committers who will be delivering features and fixes for those milestones.

When you add a new feature or fix a bug for Galileo, and you think it deserves mention for users or adopters for the release, we'd like you to do the following when you set a bugzilla entry (bug or enhancement) as fixed:

1) Add the "noteworthy" keyword to the bug

2) Add a comment to the bug with what you'd like noted as the New & Noteworthy entry for the bug - specifically calling it out with a \[NN\] or some other flag to let us know what text you want to be used

We will then compile a New and Noteworthy Wiki page for each milestone to be available. This is a new requirement for the Galileo release train, so please remember to do this!

Rampdown Policy
---------------

To avoid last-minute regressions as we saw at the end of the Ganymede M6 milestone, the PMC has decided to implement a new test period before declaring milestones. Since release candidates are subject to the Rampdown Policy, we're only concerned about later DTP milestones here (M5/M6/M7).

The new policy is: (Update dates)

*   Commits for M5/M6/M7 will be allowed through the [build start time](./DTP_Build_Transition "DTP Build Transition") on (date) by 1:30pm PST
*   The testing period will start on (Date) and last through (Date) to be ready to push up to the site on (Date).
*   Committers wishing to include additional bug fixes in M7 between (Dates) must provide the following in an associated Bugzilla entry:
    *   Document the severity and impact of the bug: why should this be included in the milestone at such a late date?
    *   Document the proposed resolution, risk, and validation testing that will occur
    *   Petition the DTP PMC for permission to deliver the change to the build. At least two (2) of the four (4) PMC members must approve, with no PMC member objecting, for the bug to be authorized for the M7 build.

Individual Project Plans
------------------------

*   [DTP Connectivity Galileo Plan](./DTP_Connectivity_Galileo_Plan "DTP Connectivity Galileo Plan")
*   [DTP Enablement Galileo Plan](./DTP_Enablement_Galileo_Plan "DTP Enablement Galileo Plan")
*   [DTP Model Base Galileo Plan](./DTP_Model_Base_Galileo_Plan "DTP Model Base Galileo Plan")
*   [DTP SQL Dev Tools Galileo Plan](./DTP_SQL_Dev_Tools_Galileo_Plan "DTP SQL Dev Tools Galileo Plan")
*   Incubator?

Work Items
----------

*   Individual BZ entries


(Migrated from [https://wiki.eclipse.org/DTP_Galileo_Planning](https://wiki.eclipse.org/DTP_Galileo_Planning)
