

DTP 1.7.2 Schedule and Rampdown Policy
======================================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Status](#Status)
*   [2 Note](#Note)
*   [3 Purpose](#Purpose)
*   [4 Schedule](#Schedule)
*   [5 Things to Keep in Mind](#Things-to-Keep-in-Mind)
    *   [5.1 Builds Reminder](#Builds-Reminder)
*   [6 Integration Builds](#Integration-Builds)
*   [7 Testing & Fix Pass](#Testing-.26-Fix-Pass)
*   [8 Rampdown Cycles](#Rampdown-Cycles)

Status
------

*   9/28/09 - Draft, to be reviewed by PMC

Note
----

At this point we don't have a firm date for a branch of the HEAD (currently 1.7.2) development stream for the DTP 1.8 (Helios - June 2010) release. We suspect this will occur sometime in November 2009.

Purpose
-------

This document defines a schedule and set of ramp-down policies for DTP 1.7.2. The goal is to ensure that DTP stability and completeness converges on the 1.7.2 release dates, while allowing mechanisms for changes as necessary.

Schedule
--------

*   1.7.2RC1 - 1/19/2010
*   1.7.2RC2 - 2/2/2010
*   1.7.2RC3 - 2/9/2010
*   1.7.2RC4 - 2/16/2010
*   1.7.2 Release - 2/26/2010 (last Friday of February)
    *   Galileo SR2 release train as a +1 project. Those dates are [\[here](https://wiki.eclipse.org/Galileo#Coordinated_Service_Releases)\].

Things to Keep in Mind
----------------------

### Builds Reminder

*   Nightly builds take place from Monday to Thursday. Integration builds takes place on Friday.
*   During a test phase, there are no builds. We take the build before the test phase and test it. If we run across extreme issues, we will respin and retest.
*   During the test/fix phase for the RC, we will do regular daily builds. Once we are in the test/fix phase, where PMC approvals are needed, we will not build nightly, but will build as needed (2/9/2010 and beyond).
*   On Push days, we will take the Monday Shanghai build (which is our Sunday at 2pm PST) and if it's good, we will push it to the update site that Monday evening (SH Tuesday a.m.). If things are not good, we will fix the issues and respin the build, taking the respun build and pushing it to the update site.
*   DTP builds will take place at [5am (Shanghai time)](http://www.timeanddate.com/worldclock/fixedtime.html?month=2&day=29&year=2008&hour=5&min=0&sec=0&p1=237).
*   In general, builds occur Mon - Fri at 2pm Shanghai time, which is equivalent to Sun - Thu 2pm PST.
*   **DTP committers should refrain from updating map files for +/- 30 minutes around the start of the build, to avoid version inconsistencies in the map file set.**
*   See the Build Transition page for additional details about regular [DTP builds](./DTP_Build_Transition)

Integration Builds
------------------

Starting on Friday, 1/15/2010, and continuing through Tuesday, 2/16/2010, the latest available DTP 1.7.2 integration build (done each Friday, as noted above) will be tested for promotion. If no substantial defects are found, then the build will be promoted.

Testing & Fix Pass
------------------

A period of intensive testing, including bug fixes based on the approval policies described below. Nightly build will be produced during this period as necessary to make bug fixes available to the DTP community.

Rampdown Cycles
---------------

**Note:** Builds occur on the days noted, at [5am (Shanghai time)](http://www.timeanddate.com/worldclock/fixedtime.html?month=2&day=29&year=2008&hour=5&min=0&sec=0&p1=237).

*   1.7.2RC1 I-build occurs on 1/15/2010 (SH time)
    *   After this build, we will be in a Test and Fix phase and only delivering critical fixes
    *   We will continue to do RC2 nightly builds during this period
    *   If a RC1 respin is required, it will be requested on an as-needed basis
    *   All commits must be approved by a team lead
    *   After release, 1.7.2 will again be open for code delivery

*   1.7.2RC2 I-build occurs on 1/29/2010 (SH time)
    *   After this build, we will be in a Test and Fix phase and only delivering critical fixes
    *   We will continue to do RC3 nightly builds during this period
    *   If a RC2 respin is required, it will be requested on an as-needed basis
    *   All commits must be approved by a team lead
    *   After release, 1.7.2 will again be open for code delivery

*   1.7.2RC3 I-build occurs on 2/5/2010 (SH time)
    *   After this build, we will be in a Test and Fix phase only and delivering critical, showstopper bug fixes as necessary
    *   There will be no nightly or integration builds during this period
    *   If a build is required, it will be requested on an as-needed basis and any respin will be considered our RC4 candidate. If no build is required, the final RC3 candidate will become our RC4 candidate
    *   Committers must annotate bugs proposed for inclusion in 1.7.2 with risks and nature of fix
    *   Committers must get modifications reviewed by one other committer on project
    *   Committers must petition DTP PMC using BZ for inclusion of specific bugs
    *   Three positive PMC votes allows modifications to fix a specific bug to be delivered (unless a PMC member is abstaining, in which case all remaining PMC members must still vote positive)
    *   Though we would like to have our final RC3 candidate build ready by 2/9/2010, we can perform builds as late as 2/18/2010 to be ready for EPP packaging. We would prefer to have a RC4 candidate done by 2/5/2010 at the latest, but can build (if a critical, showstopper bug appears) as late as 2/18/2010.

*   1.7.2 Release - 2/26/2010


(Migrated from [https://wiki.eclipse.org/DTP_1.7.2_Schedule_and_Rampdown_Policy](https://wiki.eclipse.org/DTP_1.7.2_Schedule_and_Rampdown_Policy)
