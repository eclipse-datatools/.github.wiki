

DTP PMC and Project Lead Meeting Minutes: April 14, 2008
========================================================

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

*   Brian Fitzpatrick
*   John Graham
*   Sheila Sholars
*   Larry Dunnell
*   Brian Payton
*   Linda Chan

Regrets
-------

*   Hung Hsi
*   Der Ping Chou

Agenda
------

*   DTP 1.6M6 status
    *   \[BZ 226848 [\[1\]](https://bugs.eclipse.org/bugs/show_bug.cgi?id=226848)\]
*   DTP 1.6M7 status (32 set for 1.6M7(RC0) milestone, 20 of them are mine)
*   Update on usability UI work
*   Thanks for whittling down the # of bugs with no target milestone
*   Review of [bugs with no target milestone set](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&product=Data+Tools&target_milestone=---&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=UNCONFIRMED&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&emailtype1=substring&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=).
*   Open discussion

Minutes
-------

*   Welcomed John back to the meeting from his new Red Hat role
*   \[BZ 226848 [\[2\]](https://bugs.eclipse.org/bugs/show_bug.cgi?id=226848)\] has been addressed. "Sybase Confidential" comments have been changed to standard EPL block. Changes were delivered. John updated the M6 build with the updated source plug-ins and has published a link on the website to the M6a build.
*   Need to investigate 3.3/3.4 manifest property changes to support both lazy start and bundle activation policy properties. EMF (Ed Merks) mentioned to Linda that they'd been doing that and it was the recommended way to handle backward compatibility.

Action Items
------------

*   John Graham updated website with M6a build. Website link will only be good for 24 hours until the build servers are unfrozen and the link gets published tomorrow sometime.
*   Need to test 3.3/3.4 manifest fix to support old lazy start and new bundle-activation-policy properties to make sure we don't break anything
    *   If test goes well, we will create one BZ entry for each sub-project and have someone from each sub-project go through and update the relevant plug-ins accordingly


(Migrated from [https://wiki.eclipse.org/DTP_PMC_and_Project_Lead_Meeting_Minutes:_April_14,_2008](https://wiki.eclipse.org/DTP_PMC_and_Project_Lead_Meeting_Minutes:_April_14,_2008)
