

DTP Build Transition
====================

← [Back to DTP Release Engineering](./DTP_Releng "DTP Releng")

Contents
--------

*   [1 Introduction](#Introduction)
*   [2 Changes](#Changes)
    *   [2.1 Map Files](#Map-Files)
    *   [2.2 Use of ".qualifier"](#Use-of-.22.qualifier.22)
    *   [2.3 Format of Distribution Version Stamp](#Format-of-Distribution-Version-Stamp)
    *   [2.4 Build Schedule](#Build-Schedule)
    *   [2.5 Contacting the Build Team](#Contacting-the-Build-Team)

Introduction
------------

This page describes the changes that will occur when the DTP build transitions from the current system to a PDE based build infrastructure. While the output of both build systems is functionally equivalent, there are some details that will impact both DTP committers and consumers of DTP.

Changes
-------

**Note:** There is a tool, described on [this page](./Releng_Map_File_Tool "Releng Map File Tool") that helps with tagging and updating map files.

### Map Files

The new DTP build process will use map files. These files specify the features and plug-ins to be included in the build. Further, map files specify a CVS tag for each plug-in and feature. The use of map files is fairly common among Eclipse Foundation projects and brings a number of advantages:

*   Committers can use tags to manage which code appears in which build.
*   Committers can update the map files to add or remove plug-ins.
*   Consumers of DTP interested in duplicating the build process have a specification of exactly what code was used for a given build.

There are 5 map projects to hold DTP map files. Each sub-project now has its own "releng" project. (Incubator will also be changed as soon as we finish up a committer election.) So now you have:

*   HEAD/org.eclipse.datatools.connectivity/releng/org.eclipse.datatools.connectivity.releng
*   HEAD/org.eclipse.datatools.enablement/releng/org.eclipse.datatools.enablement.releng
*   HEAD/org.eclipse.datatools.modelbase/releng/org.eclipse.datatools.modelbase.releng
*   HEAD/org.eclipse.datatools.sqltools/releng/org.eclipse.datatools.sqltools.releng
*   HEAD/org.eclipse.datatools.incubator/releng/org.eclipse.datatools.incubator.releng
*   HEAD/org.eclipse.datatools.releng

We will keep top-level features and doc plugins entries in the top-level map project. And the other 4 are used to hold plugin entries for each sub-projects.

Naturally, with power comes responsibility. Aside from the obvious requirement to keep the map files and CVS tags current, committers should be very care when adding or removing plug-ins, since doing so can introduce dependencies and build breakage. Therefore, aside from update the existing tags used in the map files, we encourage committers to file bugs with proposed changes (additions/removals/etc.) for review by the release engineering team and PMC _before_ making such changes.

### Use of ".qualifier"

As described in the [DTP Plug-in Versioning Policy](./DTP_Plug-in_Versioning_Policy "DTP Plug-in Versioning Policy"), "A DTP plug-in version number has four fields, separated by a ".": **Major.Minor.Service.Qualifier**"

Previously DTP committers where required to update the qualifier field with each plug-in change. Starting with the new build system, the time stamps in all DTP 1.6 plug-ins will be changed to ".qualifier" and the DTP build process will control update of these values.

For DTP builds, the source code will be taken from the tags specified in the map files, and the ".qualifier" field in each plug-in will be stamped with the value of the tag. The [DTP Plug-in Versioning Policy](./DTP_Plug-in_Versioning_Policy "DTP Plug-in Versioning Policy") details the format of the tags.

### Format of Distribution Version Stamp

Currently DTP distributions (end user and extender zips) have the following format:

*   dtp-sdk\_1.6M6\_20080227.zip
*   dtp\_1.6M6\_20080227.zip

with the exact time stamp varying according to the build date. In the new build system, the format will be like:

*   dtp-sdk-1.6M6-200802251143.zip
*   dtp-1.6M6-200802251143.zip

again, with the exact time stamp varying according to the build date. Consumers relying on a specific format (say for automatic consumption in a build process) might need to update their matching patterns for this change.

### Build Schedule

*   Nightly builds take place from Monday to Thursday. Integration builds takes place on Friday.
*   DTP builds will take place at [5am (Shanghai time)](http://www.timeanddate.com/worldclock/fixedtime.html?month=2&day=29&year=2008&hour=5&min=0&sec=0&p1=237).
*   **DTP committers should refrain from updating map files for +/- 30 minutes around the start of the build, to avoid version inconsistencies in the map file set.**

### Contacting the Build Team

There are a number of ways to contact the build team:

*   Create a Bugzilla entry for DTP, using the "releng" component
*   Send mail to the [DTP development](mailto:dtp-dev@eclipse.org) mailing list


(Migrated from [https://wiki.eclipse.org/DTP_Build_Transition](https://wiki.eclipse.org/DTP_Build_Transition)
