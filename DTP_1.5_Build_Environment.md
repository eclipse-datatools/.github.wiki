

DTP 1.5 Build Environment
=========================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Introduction](#Introduction)
*   [2 How Do I Get This Right?](#How-Do-I-Get-This-Right.3F)
*   [3 DTP 1.5 Build Environment](#DTP-1.5-Build-Environment)
*   [4 DTP 1.5 Model Generation and Extension](#DTP-1.5-Model-Generation-and-Extension)
*   [5 DTP 1.5 & Eclipse 3.3 Build Tests](#DTP-1.5-.26-Eclipse-3.3-Build-Tests)
*   [6 DTP 1.5 Test Environment](#DTP-1.5-Test-Environment)
*   [7 DTP 1.5 Supported Platforms](#DTP-1.5-Supported-Platforms)

Introduction
------------

DTP 1.5 is part of the [Europa coordinated release](https://wiki.eclipse.org/Europa_Simultaneous_Release "Europa Simultaneous Release") around Eclipse 3.3, and hence targets Eclipse 3.3 with associated dependencies as the primary execution environment. The DTP PMC believes, however, that our adopter community will better be served if DTP 1.5 is able to run in Eclipse 3.2.x as well. Therefore, we will _attempt_ to make DTP 1.5 available for both the Eclipse 3.3 and 3.2 platforms. Be advised that if supporting both platform versions becomes too difficult, DTP 1.5 will have to favor Eclipse 3.3, since that is the Europa target. The DTP PMC is very interested in feedback from the community about requests for platform version support: please send all messages to the [dtp-pmc](mailto:dtp-pmc@eclipse.org) mailing list.

How Do I Get This Right?
------------------------

All development for DTP 1.5 should follow the instructions [here](./DTP_1.5_Development_Environment "DTP 1.5 Development Environment").

DTP 1.5 Build Environment
-------------------------

All DTP 1.5 posted builds will be created using:

*   Eclipse 3.2.2
*   EMF 2.2.2
*   GEF 3.2.2
*   Sun J2SE 1.4.2

DTP 1.5 Model Generation and Extension
--------------------------------------

All DTP 1.5 models will be created, updated and extended using EMF 2.2.x. We _strongly_ advise the adopter community to do the same: generation of models in EMF 2.3 for use in DTP 1.5 is _not recommended._

DTP 1.5 & Eclipse 3.3 Build Tests
---------------------------------

In order to catch incompatibilities as early as possible, we will also build, on a weekly basis, the DTP 1.5 using Eclipse 3.3 with associated dependencies. These build results will not be posted, but any compile errors will be addressed.

DTP 1.5 Test Environment
------------------------

The _primary_ test environment for DTP 1.5 will be:

*   Eclipse 3.3 (latest milestone or release candidate)
*   EMF 2.3 (latest milestone or release candidate)
*   GEF 3.3 (latest milestone or release candidate)
*   Sun J2SE 1.5
*   Locale: English (US)

A _secondary_ test environment for DTP 1.5 will be:

*   Eclipse 3.2.2
*   EMF 2.2.2
*   GEF 3.2.2
*   Sun J2SE 1.4.2
*   Locale: English (US)

DTP 1.5 Supported Platforms
---------------------------

DTP 1.5 will be built and tested primarily on Windows XP. Additional testing, _as resources permit_, will include the following variations:

*   Use of the IBM Java 1.4/1.5 VM instead of Sun J2SE specified above
*   Linux (Ubuntu)
*   Locales: Japanese, Chinese (Mandarin)

Note that the primary test environment will be used to validate all milestone, release candidate and release builds.

As always, DTP would welcome additional help from the community in testing wider/deeper. Please contact the [DTP PMC](mailto:dtp-pmc@eclipse.org), if you would like to establish a testing schedule.


(Migrated from [https://wiki.eclipse.org/DTP_1.5_Build_Environment](https://wiki.eclipse.org/DTP_1.5_Build_Environment)
