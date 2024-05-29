

DTP 1.9 New and Noteworthy
==========================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

This page documents a few of the things we think are New & Noteworthy for the DTP 1.9 (Indigo) release.

### [BZ 338997](https://bugs.eclipse.org/bugs/show_bug.cgi?id=338997) \- Enable the Connectivity runtime framework to run on OSGi-less platform

The Connectivity runtime framework currently requires the OSGi platform services for its operations. This enhancement calls for enabling support to run on OSGi-less platform, such as in a J2EE application that runs without OSGi, and where all the related plug-in jars are specified in the same class path. The existing capabilities to run on Equinox OSGi platform are maintained.  
The feature scope only applies to runtime environment, and does not involve any UI or IDE-related features.

#### Summary of Changes

The Connectivity component uses the Equinox OSGi platform bundle services and default workspace services quite extensively. When running without the OSGi platform, those services will no longer be available. For example, the call to Platform#getBundle would return _null_. To support the new feature, all the calls made directly to those platform services are re-factored to call new utility API methods in the _org.eclipse.datatools.connectivity.services.PluginResourceLocator_ class. The utility methods would first attempt to call the same OSGi platform services as before; and only if not available, it will then take the alternate approach. Thus, the enhancement should be transparent to existing adopters that continue to use the OSGi platform.

#### What to configure for OSGi-less platform

When the OSGi platform is not available, the _PluginResourceLocator_ utility would then use the class loader (that loaded the _org.eclipse.datatools.connectivity_ plug-in) to locate the desired resources. Thus all the plug-ins depending on the Connectivity runtime framework must have their jar files specified in the same class path.

In addition, a default workspace directory must be explicitly configured. A client application may configure a parent workspace path for all plug-ins that adopt the Connectivity framework, or a separate workspace location for individual plug-in. If both are specified, the individual plug-in workspace location would take precedence.

A workspace directory is specified in either

*   a system property, or
*   an environment variable

The system property, when set with a non-null value, takes precedence over that of corresponding environment variable.

Define the system property and/or environment variable under the name "_org.eclipse.datatools_workspacepath_" for the parent workspace path, or "{pluginName}__workspacepath_" for individual plug-in workspace directory.  
For example, define the system property in a VM argument:  
_-Dorg.eclipse.datatools_workspacepath=E:/myworkspace/.metadata/.plugins_  
_-Dorg.eclipse.datatools.connectivity_workspacepath=E:/workspace/.metadata/.plugins/org.eclipse.datatools.connectivity_


(Migrated from [https://wiki.eclipse.org/DTP_1.9_New_and_Noteworthy](https://wiki.eclipse.org/DTP_1.9_New_and_Noteworthy)
