

DTP PMC and Project Lead Meeting Minutes: January 29, 2007
==========================================================

← [Back to DTP PMC and Project Lead Meeting page](./DTP_Project_Lead_Meeting "DTP PMC and Project Lead Meeting")

Contents
--------

*   [1 Attendees](#Attendees)
*   [2 Regrets](#Regrets)
*   [3 Agenda](#Agenda)
*   [4 Minutes](#Minutes)
*   [5 Action Items](#Action-Items)

Attendees
---------

*   John Graham
*   Hung Hsi
*   Sheila Sholars
*   Rob Cernich
*   Linda Chan
*   Brian Payton

Regrets
-------

*   Der-Ping Chou

Agenda
------

*   DTP 1.5M5 specific tasks
    *   Add VM level to manifest
    *   Jar plug-ins where possible
*   Ramp-down policy for 1.5 milestones
*   "Discouraged" warning clean up
*   Individual project status

Minutes
-------

*   Need to add VM levels to manifest. Should do this for M5, and John offers to make these changes for all DTP plug-ins. An email to dtp-dev with this offer will be sent.
*   We will have milestone ramp-downs to ensure stability for downstream adopters and integration with new platform milestones as soon as possible. For M5, the schedule is:
    *   2/7 (W): All major changes in CVS
    *   2/9 (F): Eclipse 3.3M5 date
    *   2/12 (M): DTP 1.5M5 stable build, if all goes well with the 3.3M5 stack.
*   "Discouraged" warnings mean that internal code is being used. We should clean this up within DTP by setting the proper "friend" relationships, and outside DTP by (1) moving to API, (2) keeping, but documenting, use of internal code.

Action Items
------------

*   **Project leads:** Project plans by 2/16.
*   **Project leads:** (On-going) Internal code usage review and mitigation.


(Migrated from [https://wiki.eclipse.org/DTP_PMC_and_Project_Lead_Meeting_Minutes:_January_29,_2007](https://wiki.eclipse.org/DTP_PMC_and_Project_Lead_Meeting_Minutes:_January_29,_2007)
