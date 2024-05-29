

DTP Connectivity Project Committers Meeting Minutes: January 28, 2008
=====================================================================

Contents
--------

*   [1 Attendees](#Attendees)
*   [2 Agenda](#Agenda)
*   [3 To Do](#To-Do)
    *   [3.1 Review Process](#Review-Process)
    *   [3.2 BZ Entries](#BZ-Entries)
    *   [3.3 Driver Values Provider Discussion](#Driver-Values-Provider-Discussion)
    *   [3.4 Larry's Repository/Profile Injection Discussion](#Larry.27s-Repository.2FProfile-Injection-Discussion)

Attendees
=========

Brian Fitzpatrick

Larry Dunnell

Linda Chan

Agenda
======

*   Current Status

*   Discussion about patch/BZ reviews and some standards

*   Discussion about the IDriverValuesProvider class

*   Bugs To Discuss

\-\- [https://bugs.eclipse.org/bugs/show_bug.cgi?id=202648](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202648)

\-\- [https://bugs.eclipse.org/bugs/show_bug.cgi?id=200140](https://bugs.eclipse.org/bugs/show_bug.cgi?id=200140)

To Do
=====

Review Process
--------------

Will add some process for reviews. When we request a review from another committer, decide how long to wait for the review. If it's a simple change, request 1 week. If it's more complicated, give two weeks. After that, provide a warning to the reviewer (and your team lead) saying that you're going to deliver it within 2 days. If that still doesn't spawn a response, go ahead and deliver it. We can roll it back if needed.

If waiting on reviews from IBM folks, we can ask Larry to help that process along from his end also.

BZ Entries
----------

[https://bugs.eclipse.org/bugs/show_bug.cgi?id=202648](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202648)

Pushed off to next release due to significant API impact

[https://bugs.eclipse.org/bugs/show_bug.cgi?id=200140](https://bugs.eclipse.org/bugs/show_bug.cgi?id=200140)

Linda is looking at this this week

[https://bugs.eclipse.org/bugs/show_bug.cgi?id=213266](https://bugs.eclipse.org/bugs/show_bug.cgi?id=213266)

Larry will wait to M6

Driver Values Provider Discussion
---------------------------------

1\. Add property to driverTemplateOverride extension also.

2\. The only property that the class shouldn't be able to provide a value for is the valuesProvider attribute itself.

3\. We need to add the ability to override a driverTemplateOverride by ID.

4\. We also need the ability to prioritize driverTemplateOverrides. 3 and 4 are related and required to handle conflicts.

Larry's Repository/Profile Injection Discussion
-----------------------------------------------

1\. Need the ability to inject one or more profiles at startup (and react to changes after startup).

2\. Larry will update the BZ entry with specific use cases.

3\. Determine how BIRT is shipping a Derby driver. Is it in Orbit? Ask John


(Migrated from [https://wiki.eclipse.org/DTP_Connectivity_Project_Committers_Meeting_Minutes:_January_28,_2008](https://wiki.eclipse.org/DTP_Connectivity_Project_Committers_Meeting_Minutes:_January_28,_2008)
