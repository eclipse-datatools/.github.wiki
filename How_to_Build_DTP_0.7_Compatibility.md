

How to Build DTP 0.7 Compatibility
==================================

← [Back to How to Build DTP 0.7 page](./How_to_Build_DTP_0.7 "How to Build DTP 0.7")

Introduction
------------

If you would like to build the DTP 0.7 compatibility pack, you will need the Eclipse platform, EMF, GEF, and Apache Ant as described in the [How to Build DTP 0.7](./How_to_Build_DTP_0.7 "How to Build DTP 0.7") page.

Building the Compatibility Layer
--------------------------------

*   Check out a copy of _org.eclipse.datatools.build_ from DTP CVS (/home/datatools). Naturally enough, this is found in the **org.eclipse.datatools.build** module.
*   Check out a copy of _org.eclipse.datatools.connectivity.compatibility_ from the **org.eclipse.datatools.connectivity** module
*   Change location into the org.eclipse.datatools.connectivity.compatibility directory
*   Run the following ant command:
    *   ant -Declipse.home=D:\\dtp\_build\\workfolder\\eclipse\_plugins

**Note:** You will need to change the value of the _eclipse.home_ parameter to point at your Eclipse folder (_not_ to the plugins folder!).

*   Retrieve the compatibility plug-in built from the _download_ folder


(Migrated from [https://wiki.eclipse.org/How_to_Build_DTP_0.7_Compatibility](https://wiki.eclipse.org/How_to_Build_DTP_0.7_Compatibility)
