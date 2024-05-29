

Data Tools Platform:Release Engineering
=======================================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

  
**This information is preliminary. While this system is available within CVS, it is not currently used to generate the DTP builds.**

This page details the build system utilised by DTP.

Contents
--------

*   [1 Overview](#Overview)
*   [2 Design](#Design)
    *   [2.1 org.eclipse.datatools.releng](#org.eclipse.datatools.releng)
    *   [2.2 org.eclipse.datatools.releng.builder](#org.eclipse.datatools.releng.builder)
        *   [2.2.1 components folder](#components-folder)
        *   [2.2.2 cruise folder](#cruise-folder)
        *   [2.2.3 distribution folder](#distribution-folder)
        *   [2.2.4 scripts folder](#scripts-folder)
    *   [2.3 Still to Do](#Still-to-Do)
*   [3 DTP Component Breakdown](#DTP-Component-Breakdown)
*   [4 Executing a Build](#Executing-a-Build)
    *   [4.1 Building a Distribution](#Building-a-Distribution)
    *   [4.2 Building a Component](#Building-a-Component)

Overview
--------

This system was derived from the system used by WTP and STP (and probably others). The system performs the following tasks:

*   Component builds
    *   builds plugins and features
    *   generates install ZIP
    *   generates update site JARs
*   Component testing
    *   executes unit tests
    *   generates results files
*   Update site generation
    
    \[TBD\]
    
*   Download site generation
    *   generates html for download site
    *   incorporates build settings
    *   incorporates build results (e.g. warnings/errors)
    *   incorporates test results
*   Uploading build information
    *   publishes generated files to DTP web site

Design
------

The build system is designed to organized as follows:

distribution

a group of one or more components

component

synonymous with feature; the input to the builder/assembler/packager

The system is comprised of custom Ant scripts which are used to initialize build properties, download dependencies, invoke the [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) for individual components, generate site files.

The head-less [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) is used to generate plugin JARs and ZIPs. The [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) executes a build using information in the feature and plugin manifests. This helps ensure the plugin build environment is similar to its execution environment.

The system is composed of two projects within CVS:

*   [org.eclipse.datatools.releng](#org.eclipse.datatools.releng)
*   [org.eclipse.datatools.releng.builder](#org.eclipse.datatools.releng.builder)

### org.eclipse.datatools.releng

This project contains the following files:

[*.map files](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_fetch_phase.htm)

used by the [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) to locate and fetch source for the build. These files are used to specify the following information:

*   plugin/fragment/bundle/feature ID
*   plugin/fragment/bundle/feature location in CVS (project and path)
*   tag to fetch

dependencies.properties

specifies names and download locations for dependencies (e.g. Eclipse platform, EMF, GEF)

build.cfg

specifies which tag of the [org.eclipse.datatools.releng.builder](#org.eclipse.datatools.releng.builder) should be used to execute the build

### org.eclipse.datatools.releng.builder

This project contains the scripts used to execute the build. It is divided into the following sections (by folder):

*   components
*   cruise
*   distribution
*   scripts

At the root is the build.xml file that drives the build for a particular distribution (i.e. the distribution must be specified when this file is invoked; e.g. _dtp_).

#### components folder

The components folder contains a folder for each component that will be built. These folders may be used directly with [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) as the _buildLocation_ for the build.

A component is synonymous with a feature. The feature specified by the component is used to drive the build. See the [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) documentation for more information.

This system deviates from the general [PDE build](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) integration by the following:

*   **allElements.xml** is incorporated directly within **customTargets.xml**
    
    The _allElements_ and _assemble.element.id\[.config.spec\]_ targets are defined directly within _customTargets.xml_.
    
*   most of the targets for _customTargets.xml_ are imported from _scripts/build/defaultCustomTargets.xml_
    
    _scripts/build/defaultCustomTargets.xml_ contains targets that are common to all component builds (e.g. fetching dependencies). (Note, individual components may override any targets imported from _defaultCustomTargets.xml_.)
    
*   **dependency.xml**
    
    This file is used to specify the dependencies required by the component. The _dependencies.properties_ file in [org.eclipse.datatools.releng](#org.eclipse.datatools.releng) must contain an entry for each of the group IDs specified in this file.
    

#### cruise folder

The cruise folder contains scripts for driving the main build from [CruiseControl](http://cruisecontrol.sourceforge.net/). The _build.xml_ file within this folder fetches the [org.eclipse.datatools.releng](#org.eclipse.datatools.releng) and [org.eclipse.datatools.releng.builder](#org.eclipse.datatools.releng.builder) projects, then invokes the main build file in the root of [org.eclipse.datatools.releng.builder](#org.eclipse.datatools.releng.builder).

TODO: Some files in this folder need to be updated for use with DTP; specifically the following files:

*   cc.sh
*   config.xml
*   cruise.properties

#### distribution folder

Contains distribution specific build files. Each folder in this directory uses the following naming convention:

<distribution name>.<target name>

e.g. _dtp.build_, _dtp.site_, etc.

The scripts within these folders are pretty specialized (although there may be an opportunity to refactor some of these scripts so common targets can be shared across distributions).

The breakdown of target types is as follows:

build

invokes the [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) for each component in the distribution.

site

generates the download site files for the build. (verify: does this also generate the update site)

api

TODO: document this

tests

invokes tests and consolidates results

upload

uploads generated build zips and site files to the web site

whatisfixed

TODO: document this

The following distributions and targets are defined for DTP:

dtp

the main DTP distribution

build

builds component zips

site

builds download site files (TODO: should update the html template files to fit in with the new-look Eclipse web site)

tests

TODO: needs to be updated for DTP

upload

TODO: needs to be updated for DTP

#### scripts folder

Contains common scripts available for use from distribution and component build scripts. For example, _scripts/dependency_ contains scripts for downloading dependencies required by a particular component; _scripts/build/build.xml_ contains targets for executing the [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) for a particular component.

### Still to Do

1.  Update ODA plugins for use with [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm)
    
    The ODA plugins are currently built using custom build scripts. Need to make sure the resources used by the [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) are consistent with the custom scripts.
    
2.  Integrate generation of ISV documentation
3.  Add documentation plugins (user and ISV) to respective featurs
4.  Integrate unit tests
5.  Fix upload target (verify/update settings in _upload.properties_)
6.  Ensure all relevant properties are passed to the [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm)
    
    The [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) is invoked through a Java task, meaning properties are not inherited. Need to make sure any [PDE builder](https://help.eclipse.org/help32/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tasks/pde_feature_build.htm) specific properties are passed through as vmargs.
    
7.  Notify tasks in _scripts/monitoring_ need to be updated
8.  Update html templates so they are compatible with [Phoenix](https://wiki.eclipse.org/Phoenix).

DTP Component Breakdown
-----------------------

**Note, this is preliminary and does not reflect the current Europa release strategy.**

The following components are defined:

**connectivity-core**

core connectivity plugins: connection profile framework, driver definition framework, data source explorer view

**connectivity-jdt**

provides JDT classpath container extension for driver definitions

**connectivity-oda**

base ODA framework

**sqldevtools**

SQL development tools framework

**enablement-db**

vendor specific plugins for use with _sqldevtools_

**enablement-oda**

specialized plugins for use with _connectivity-oda_

**dtp-all**

all DTP plugins, with the exception of source and ISV documentation

**dtp-all-sdk**

all DTP plugins including source and ISV documentation

Executing a Build
-----------------

### Building a Distribution

A distribution build may be exectuted through either of the following build files: (note, these may be invoked using a normal Ant install; i.e. no special tasks or additional libraries are required)

*   _org.eclipse.datatools.releng.builder/cruise/build.xml_
    
    This is the build file used with CruiseControl. Executing the build through this file will fetch the org.eclipse.datatools.releng and org.eclipse.datatools.releng.builder projects, the former will be fetched using the tag specified by the _mapVersionTag_ property, while the latter will be fetched using the tag specified by the _dtpBuilderVersion_ property located in the fetched org.eclipse.datatools.releng/maps/build.cfg file. The build is then executed through the fetched org.eclipse.datatools.releng.builder/build.xml file.
    
*   _org.eclipse.datatools.releng.builder/build.xml_
    
    This is the main build file for the DTP, containing targets for building a distribution's build, site, api, tests, upload and whatisfixed targets. There is no default target for this build file, so you must specify one or more on the command line.
    

The following properties must be defined when invoking either of the above targets:

basearch

The architecture (e.g. x86)

baseos

The operating system (e.g. win32)

basews

The windowing system (e.g. win32)

build.home

The working directory for the build (e.g. c:\\tmp\\dtp\\build)

env.J2SE14

The build classpath for plugins built against J2SE-1.4 execution environment. Currently, this must include rt.jar, jsse.jar and jce.jar (e.g. c:\\j2sdk1.4.2\\jre\\lib\\rt.jar;c:\\j2sdk1.4.2\\jre\\lib\\jsse.jar;c:\\j2sdk1.4.2\\jre\\lib\\jce.jar)

env.J2SE15

Similar to J2SE15, but applies to J2SE-1.5 execution environment.

lpgJavaRuntimeJarFileLocation

Location of lpgjavaruntime.jar file. This is required for building SQL tools. This file is copied into org.eclipse.datatools.lpg/lib prior to building and deleted prior to packaging.

build.trial

Set to true when testing the build system.

build.clean

Set to true to remove any existing build directory (only for cruise/build.xml)

### Building a Component

\[TBD\]


(Migrated from [https://wiki.eclipse.org/Data_Tools_Platform:Release_Engineering](https://wiki.eclipse.org/Data_Tools_Platform:Release_Engineering))
