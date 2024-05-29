

DTP 1.6.2 Schedule and Rampdown Policy
======================================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Status](#Status)
*   [2 Purpose](#Purpose)
*   [3 Schedule](#Schedule)
*   [4 Things to Keep in Mind](#Things-to-Keep-in-Mind)
    *   [4.1 Builds Reminder](#Builds-Reminder)
*   [5 Integration Builds](#Integration-Builds)
*   [6 Testing & Fix Pass](#Testing-.26-Fix-Pass)
*   [7 Rampdown Cycles](#Rampdown-Cycles)

Status
------

*   9/24/08 - Draft, to be reviewed by PMC
*   9/30/08 - Approved by PMC

Purpose
-------

This document defines a schedule and set of ramp-down policies for DTP 1.6.2. The goal is to ensure that DTP stability and completeness converges on the 1.6.2 release dates, while allowing mechanisms for changes as necessary.

Schedule
--------

*   1.6.2M1 - November 5, 2008 (publicly available 11/12/08)
*   1.6.2M2 - December 12, 2009
*   1.6.2RC1 - February 3, 2009
*   1.6.2RC2 - February 10, 2009
*   1.6.2RC3 - February 17, 2009
*   1.6.2 Release - February 25, 2009
    *   Ganymede SR2 release train as a +1 project. Those dates are [\[here](https://wiki.eclipse.org/Ganymede#Coordinated_Service_Releases_.28Proposed.29)\].

Things to Keep in Mind
----------------------

*   As an aside, the branch for DTP Galileo (most likely DTP 1.7) will tentatively happen on November 12, 2008

### Builds Reminder

*   Nightly builds take place from Monday to Thursday. Integration builds takes place on Friday.
*   During a test phase, there are no builds. We take the build before the test phase and test it. If we run across extreme issues, we will respin and retest.
*   During the test/fix phase for the RC, we will do regular daily builds. Once we are in the test/fix phase, where PMC approvals are needed, we will not build nightly, but will build as needed (9/5 and beyond).
*   On Push days, we will take the Monday Shanghai build (which is our Sunday at 2pm PST) and if it's good, we will push it to the update site that Monday evening (SH Tuesday a.m.). If things are not good, we will fix the issues and respin the build, taking the respun build and pushing it to the update site.
*   DTP builds will take place at [5am (Shanghai time)](http://www.timeanddate.com/worldclock/fixedtime.html?month=2&day=29&year=2008&hour=5&min=0&sec=0&p1=237).
*   In general, builds occur Mon - Fri at 2pm Shanghai time, which is equivalent to Sun - Thu 2pm PST.
*   **DTP committers should refrain from updating map files for +/- 30 minutes around the start of the build, to avoid version inconsistencies in the map file set.**
*   See the Build Transition page for additional details about regular [DTP builds](./DTP_Build_Transition)

Integration Builds
------------------

Starting on Friday, January 30, and continuing through Tuesday, February 10, the latest available DTP 1.6.2 integration build (done each Friday, as noted above) will be tested for promotion. If no substantial defects are found, then the build will be promoted.

Testing & Fix Pass
------------------

A period of intensive testing, including bug fixes based on the approval policies described below. Nightly build will be produced during this period as necessary to make bug fixes available to the DTP community.

Rampdown Cycles
---------------

**Note:** Builds occur on the days noted, at [5am (Shanghai time)](http://www.timeanddate.com/worldclock/fixedtime.html?month=2&day=29&year=2008&hour=5&min=0&sec=0&p1=237).

*   1.6.2M1 build occurs on Monday, October 27 (SH time)
    *   After this build, we will be in a Test and Fix phase and only delivering critical fixes
    *   We will continue to do M1 nightly builds during this period
    *   All commits must be approved by a component lead
    *   1.6.2M1 publicly available Friday, October 31, 2008 (SH time)
    *   After release, 1.6.2 will again be open for code delivery

*   1.6.2M2 build occurs on Monday, December 8 (SH time)
    *   After this build, we will be in a Test and Fix phase and only delivering critical fixes
    *   We will continue to do M2 nightly builds during this period
    *   All commits must be approved by a component lead
    *   1.6.2M2 publicly available on Friday, December 12, 2008 (SH time)
    *   After release, 1.6.2 will again be open for code delivery

*   1.6.2RC1 I-build occurs on January 30, 2009 (SH time)
    *   After this build, we will be in a Test and Fix phase and only delivering critical fixes
    *   We will continue to do RC2 nightly builds during this period
    *   If a RC1 respin is required, it will be requested on an as-needed basis
    *   All commits must be approved by a team lead
    *   After release, 1.6.2 will again be open for code delivery

*   1.6.2RC2 I-build occurs on Friday, February 6, 2009 (SH time)
    *   After this build, we will be in a Test and Fix phase only and delivering critical, showstopper bug fixes as necessary
    *   There will be no nightly or integration builds during this period
    *   If a build is required, it will be requested on an as-needed basis and any respin will be considered our RC3 candidate. If no build is required, the final RC2 candidate will become our RC3 candidate
    *   Committers must annotate bugs proposed for inclusion in 1.6.2 with risks and nature of fix
    *   Committers must get modifications reviewed by one other committer on project
    *   Committers must petition DTP PMC using BZ for inclusion of specific bugs
    *   Four positive PMC votes allows modifications to fix a specific bug to be delivered (unless a PMC member is abstaining, in which case all remaining PMC members must still vote positive)
    *   Though we would like to have our final RC3 candidate build ready by February 13, we can perform builds as late as February 20th to be ready for EPP packaging on February 23rd. We would prefer to have a RC3 candidate done by February 17th at the latest, but can build (if a critical, showstopper bug appears) as late as February 20th.

*   1.6.2 Release - February 25, 2009


(Migrated from [https://wiki.eclipse.org/DTP_1.6.2_Schedule_and_Rampdown_Policy](https://wiki.eclipse.org/DTP_1.6.2_Schedule_and_Rampdown_Policy)
