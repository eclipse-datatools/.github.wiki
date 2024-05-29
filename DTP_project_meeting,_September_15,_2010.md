

DTP project meeting, September 15, 2010
=======================================

← [Back to DTP Meetings, 2010 page](./DTP_Meetings,_2010 "DTP Meetings, 2010")

  

Attendees
---------

*   Linda Chan (Actuate)
*   Brian "Fitz" Fitzpatrick (Red Hat)
*   Hemant Kolwalkar (IBM)
*   Brian Payton (IBM)

Minutes
-------

*   The 1.8.1 RC4 build is done. It includes bug 325087 (the SQL Builder Criteria Grid fix)
*   The build team branched 1.8.1 this week, so head is now 1.8.2
*   Recently opened defects:
    *   324947 - LPG hang
        *   This is a puzzler, since we've never seen anything like this before. Fitz suggested that we ask what JDK level the reporter of bug is on
    *   324551 - Datapools problem in RFT (Rational Functional Tester)
        *   From discussion in the bug, this is actually a TPTP issue. Should reassign to TPTP
    *   325101 - Cancel database process doesn't work
        *   This is probably JDBC driver-dependent. Not much we can do
    *   325106 - Results view issues
        *   Requirements. Assign to Future
    *   325107 - No auto complete for mySQL in editor
        *   Need to look into this one
    *   325317 - Results view should show multiple results
        *   Need to look into this one
*   Fitz has responded to some newsgroup entries. No recent activity
*   We discussed 1.8.1 and 1.9. We won't branch for 1.9 before 1.8.2 is done unless we find a need for it. (New API changes from IBM might require that, but that will depend on the nature of the changes)
*   Brian P. asked Linda about whether the build team is going to move the build to the eclipse.org build server. Linda said the build team decided not to. Things are OK as they are
*   We decided to move our meetings from Tuesday to Wednesday each week


(Migrated from [https://wiki.eclipse.org/DTP_project_meeting,_September_15,_2010](https://wiki.eclipse.org/DTP_project_meeting,_September_15,_2010)
