

DTP project meeting, January 5, 2011
====================================

← [Back to DTP Meetings, 2011 page](./DTP_Meetings,_2011 "DTP Meetings, 2011")

  

Attendees
---------

*   Linda Chan (Actuate)
*   Brian Payton (IBM)

Minutes
-------

*   Linda is still working on getting portions of DTP to run without the OSGi plugin infrastructure. She has ODA working in this way, and is working on the Connectivity classes, which have a much stronger dependency on the plugin infrastructure.
*   A problem has come up in DTP 1.9 regarding the SQL Result view's dependency on Lucene (org.apache.lucene). The Lucene plugins that are included in Eclipse 3.7 have been reorganized, and the difference from the plugin structure in Eclipse 3.6 appears to cause a run-time error that prevents the SQL Results view from opening. Brian P. is investigating possible fixes.


(Migrated from [https://wiki.eclipse.org/DTP_project_meeting,_January_5,_2011](https://wiki.eclipse.org/DTP_project_meeting,_January_5,_2011)
