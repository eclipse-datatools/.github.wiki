

How to Build DTP 0.7
====================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Introduction
------------

DTP 0.7 is built against the [Eclipse 3.1](https://www.eclipse.org/eclipse/) platform and the appropriate versions of [EMF](http://www.eclipse.org/emf) and [GEF](https://www.eclipse.org/gef). You'll also need to have the DTP compatibility pack installed to build DTP 0.7, whether or not you will use it ultimately in Eclipse 3.2. The easiest way to install the compatibility pack is to download and add it to your Eclipse plugins folder, since the code in this layer changes (typically) when a new Eclipse 3.2 milestone build is released.

If you would like to build DTP 0.7 compatibility as well, you will need to do that first, before attempting to build the main DTP code line. Instructions for doing so can be found [here](./How_to_Build_DTP_0.7_Compatibility "How to Build DTP 0.7 Compatibility").

Finally, you will need [Apache Ant](http://ant.apache.org/), version 1.6 or later.

Building DTP 0.7
----------------

*   Check out a copy of _org.eclipse.datatools.build_ from DTP CVS (/home/datatools). Naturally enough, this is found in the **org.eclipse.datatools.build** module.
*   Check out a copy of the DTP 0.7 plug-ins from each module:
    *   _org.eclipse.datatools.modelbase_
    *   _org.eclipse.datatools.connectivity_
    *   _org.eclipse.datatools.sqltools_

**Note:** Not all the plug-ins you will find in these modules are required. You can determine which plug-ins are required by inspecting the build files for each module found in the **org.eclipse.datatools.build** project you checked out in the first step.

*   Use the following ant command to build DTP 0.7:
    *   ant -Declipse.home=D:\\dtp\_build\\workfolder\\eclipse\_plugins -Dadd.javadoc=false dtp.build

**Note:** You will need to change the value of the _eclipse.home_ parameter to point at your Eclipse folder (_not_ to the plugins folder!). Also remember that the DTP compatibility plug-ins need to be present in this location.

*   When the build is done, look in the _org.eclipse.datatools.build_ project. You should see a _download\\eclipse\\plugins_ directory structure containing the plug-ins built.
*   The build scripts are designed to fail on compile errors, so a successful build means that all code compiled.


(Migrated from [https://wiki.eclipse.org/How_to_Build_DTP_0.7](https://wiki.eclipse.org/How_to_Build_DTP_0.7)
