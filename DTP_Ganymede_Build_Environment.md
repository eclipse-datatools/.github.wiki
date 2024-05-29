

DTP Ganymede Build Environment
==============================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

  

Contents
--------

*   [1 Introduction](#Introduction)
*   [2 How Do I Get This Right?](#How-Do-I-Get-This-Right.3F)
*   [3 DTP Ganymede Build Environment](#DTP-Ganymede-Build-Environment)
*   [4 DTP Ganymede Model Generation and Extension](#DTP-Ganymede-Model-Generation-and-Extension)
*   [5 DTP Ganymede & Eclipse 3.4 Build Tests](#DTP-Ganymede-.26-Eclipse-3.4-Build-Tests)
*   [6 DTP Ganymede Test Environment](#DTP-Ganymede-Test-Environment)
*   [7 DTP Ganymede Supported Platforms](#DTP-Ganymede-Supported-Platforms)

Introduction
------------

DTP Ganymede is part of the [Ganymede simultaneous release](https://wiki.eclipse.org/Ganymede_Simultaneous_Release "Ganymede Simultaneous Release") around Eclipse 3.4, and hence targets Eclipse 3.4 with associated dependencies as the primary execution environment. The DTP PMC believes, however, that our adopter community will better be served if DTP Ganymede is able to run in Eclipse 3.3.x as well. Therefore, we will _attempt_ to make DTP Ganymede available for both the Eclipse 3.3 and 3.4 platforms. Be advised that if supporting both platform versions becomes too difficult, DTP Ganymede will have to favor Eclipse 3.4, since that is the Ganymede target. The DTP PMC is very interested in feedback from the community about requests for platform version support: please send all messages to the [dtp-pmc](mailto:dtp-pmc@eclipse.org) mailing list.

How Do I Get This Right?
------------------------

All development for DTP Ganymede should follow the instructions [here](./DTP_Ganymede_Development_Environment "DTP Ganymede Development Environment").

DTP Ganymede Build Environment
------------------------------

All DTP Ganymede posted builds will be created using:

*   Eclipse 3.3.x (latest x available)
*   EMF 2.2.4
*   GEF 3.3.x (latest x available)
*   Sun J2SE 1.4.2

DTP Ganymede Model Generation and Extension
-------------------------------------------

All DTP Ganymede models will be created, updated and extended using EMF 2.2.4. We _strongly_ advise the adopter community to do the same: generation of models in EMF 2.3 or 2.4 for use in DTP Ganymede is _not recommended._

DTP Ganymede & Eclipse 3.4 Build Tests
--------------------------------------

In order to catch incompatibilities as early as possible, we will also build, on a weekly basis, the DTP Ganymede using Eclipse 3.4 with associated dependencies. These build results will not be posted, but any compile errors will be addressed.

DTP Ganymede Test Environment
-----------------------------

The _primary_ test environment for DTP Ganymede will be:

*   Eclipse 3.4 (latest milestone or release candidate)
*   EMF 2.4 (latest milestone or release candidate)
*   GEF 3.4 (latest milestone or release candidate)
*   Sun J2SE 1.5.0
*   Locale: English (US)

A _secondary_ test environment for DTP Ganymede will be:

*   Eclipse 3.3.x (latest x available)
*   EMF 2.2.x (latest x available)
*   GEF 3.3.x (latest x available)
*   Sun J2SE 1.4.2
*   Locale: English (US)

DTP Ganymede Supported Platforms
--------------------------------

Since DTP is built on Eclipse 3.4, the platforms we support are chosen from the [set supported by Eclipse 3.4](https://www.eclipse.org/eclipse/development/eclipse_project_plan_3_4.html). In particular, our main VM level is 1.5 with the aim of backward compatibility to 1.4.2. The 1.6 VM level is **not** a target for DTP Ganymede, though Eclipse 3.4 and DTP 1.6 (Ganymede) work to some extent on that version. Specific problems (such as [building DTP Ganymede on a 1.6 VM due to JDBC 4.0 issues](https://bugs.eclipse.org/bugs/show_bug.cgi?id=218563)) have been noted.

DTP Ganymede will be built and tested primarily on Windows XP. Additional testing, _as resources permit_, will include the following variations:

*   Use of the IBM Java 1.5/1.6 VM instead of Sun J2SE specified above
*   Linux (Ubuntu)
*   Locales: Japanese, Chinese (Mandarin)

Note that the primary test environment will be used to validate all milestone, release candidate and release builds.

As always, DTP would welcome additional help from the community in testing wider/deeper. Please contact the [DTP PMC](mailto:dtp-pmc@eclipse.org), if you would like to establish a testing schedule.


(Migrated from [https://wiki.eclipse.org/DTP_Ganymede_Build_Environment](https://wiki.eclipse.org/DTP_Ganymede_Build_Environment)
