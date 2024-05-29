

DTP 1.7 RC1 New and Noteworthy
==============================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

This page documents a few of the things we think are New & Noteworthy for the DTP 1.7 (Galileo) RC1 milestone release.

Download the latest 1.7 RC1 milestone build [\[here](https://www.eclipse.org/datatools/downloads.php)\]. Our RC1 candidate will be released as part of the Galileo Release Train on May 18, 2009.

### Connectivity

An experimental API has been added to DTP during this milestone (yes, it's late, but it's experimental) to handle mapping via extension points from connection profile provider IDs (essentially the profile type ID) to driver template category IDs and from driver template category IDs down to vendor and version as returned by a particular database from a JDBC driver.

What this allows us to do is avoid hardcoding the profile provider ID as part of the wizard framework and gives the ability to get at the provider ID from the vendor/version via APIs. You can see more about this feature in the [bug 253584](https://bugs.eclipse.org/253584).

### Other Milestone New & Noteworthies

*   [Galileo (1.7) M5 New and Noteworthy](./DTP_1.7_M5_New_and_Noteworthy "DTP 1.7 M5 New and Noteworthy")
*   [Galileo (1.7) M6 New and Noteworthy](./DTP_1.7_M6_New_and_Noteworthy "DTP 1.7 M6 New and Noteworthy")
*   [Galileo (1.7) M7 New and Noteworthy](./DTP_1.7_M7_New_and_Noteworthy "DTP 1.7 M7 New and Noteworthy")


(Migrated from [https://wiki.eclipse.org/DTP_1.7_RC1_New_and_Noteworthy](https://wiki.eclipse.org/DTP_1.7_RC1_New_and_Noteworthy)
