

Ecore ODA Driver
================

Contents
--------

*   [1 Introduction](#Introduction)
*   [2 Data Tools Platform Incubating Ecore ODA Driver](#Data-Tools-Platform-Incubating-Ecore-ODA-Driver)
    *   [2.1 Tutorial](#Tutorial)
    *   [2.2 Installation](#Installation)
    *   [2.3 DTP Git Source Repository](#DTP-Git-Source-Repository)
    *   [2.4 Backport to Eclipse 3.2, EMF 2.2 and JDK 1.4](#Backport-to-Eclipse-3.2.2C-EMF-2.2-and-JDK-1.4)
    *   [2.5 Connection Properties and Profiles](#Connection-Properties-and-Profiles)
*   [3 EMF Driver](#EMF-Driver)
    *   [3.1 Tutorial](#Tutorial-2)
    *   [3.2 Classloader Issue](#Classloader-Issue)
    *   [3.3 EclipseCon Talk](#EclipseCon-Talk)
    *   [3.4 Installation](#Installation-2)
    *   [3.5 CVS](#CVS)
*   [4 Dependencies](#Dependencies)
*   [5 Using the Driver to Create BIRT Reports](#Using-the-Driver-to-Create-BIRT-Reports)
    *   [5.1 Create a Report](#Create-a-Report)
    *   [5.2 Create an Ecore ODA Data Source](#Create-an-Ecore-ODA-Data-Source)
    *   [5.3 Create an Ecore ODA Data Set](#Create-an-Ecore-ODA-Data-Set)

Introduction
------------

The Ecore ODA Driver was created to allow an [EMF ECore](https://wiki.eclipse.org/EMF_ECore "EMF ECore") model to serve as an [ODA](./Connectivity#Open_Data_Access_.28ODA.29_Framework "Connectivity") data source. This makes it simple for [BIRT](https://wiki.eclipse.org/BIRT_Project "BIRT Project") reports to draw data from Ecore models.

The Ecore ODA Driver has been implemented in two projects:

1.  An interim driver was created as a [DTP Incubator](./DTP_Incubator "DTP Incubator") project. Its latest status can be found in [Bugzilla 132958](https://bugs.eclipse.org/bugs/show_bug.cgi?id=132958).
2.  A second _official_ and more functional ODA driver has been added to [EMF ECore](https://wiki.eclipse.org/EMF_ECore "EMF ECore") for [Indigo](https://wiki.eclipse.org/Indigo "Indigo") M4. See [bug 330988](https://bugs.eclipse.org/bugs/show_bug.cgi?id=330988) for details. This official [EMF](https://wiki.eclipse.org/EMF "EMF") implementation effectively obsoletes the interim [DTP Incubator](./DTP_Incubator "DTP Incubator") implementation.

Data Tools Platform Incubating Ecore ODA Driver
-----------------------------------------------

### Tutorial

Tim Myer has written a tutorial for the Ecore ODA Driver at [Overcoming Fear](http://timezra.blogspot.com/2008/04/oda-ecore-getting-started-guide.html).

### Installation

The DTP Incubating ECore ODA Driver build package (for the Indigo release) is available on the [DTP downloads](https://www.eclipse.org/datatools/downloads.php) page.  
Due to no new development activities, the incubating project will no longer be built for the Juno release.

### DTP Git Source Repository

The Ecore ODA Driver and UI source codes are maintained in the Eclipse DTP Git repository: org.eclipse.datatools.incubator.git.  
For anonymous read access, use the git or http protocol. E.g.

 [git://git.eclipse.org/gitroot/datatools/org.eclipse.datatools.incubator.git](git://git.eclipse.org/gitroot/datatools/org.eclipse.datatools.incubator.git)

Browse:  
Or use a web browser to browse the content of the [DTP Incubator Git](http://git.eclipse.org/c/datatools/org.eclipse.datatools.incubator.git/)

### Backport to Eclipse 3.2, EMF 2.2 and JDK 1.4

For the original driver, a backport of these plug-ins was checked-in to [CVS](http://dev.eclipse.org/viewcvs/index.cgi/org.eclipse.datatools.incubator/plugins/?root=Datatools_Project) for use with Eclipse 3.2, EMF 2.2 and JDK 1.4. The backport has no guarantee of future support. If you would like instructions for using these versions of the plug-ins, please look [here](http://timezra.blogspot.com/2008/05/oda-ecore-driver-backport.html).

### Connection Properties and Profiles

In order to support requests for [Connection Profiles](https://bugs.eclipse.org/bugs/show_bug.cgi?id=243099) and [Connection Properties](https://bugs.eclipse.org/bugs/show_bug.cgi?id=243499), we made some changes as of August 22, 2008 that will affect existing reports, i.e., the Model file location is now stored directly as a URI, the property for this URI has been renamed, Column Selections are contained in a single property (instead of in properties with increasing numbers), and the name of the Column Selection property has been changed. Hopefully these fixes will not be too disruptive to existing reports and the benefit of dynamic property binding will outweigh the inconvenience of either manually editing existing reports or re-creating those reports.

EMF Driver
----------

### Tutorial

*   Download and install the BIRT All-In-One from [http://download.eclipse.org/birt/downloads/](http://download.eclipse.org/birt/downloads/)
*   Start up Eclipse and and install EMF and the EMF ODA Driver
    *   Help | Install New Software | Site: Indigo
    *   In the Modeling folder select
        *   EMF - Eclipse Modeling Framework SDK
        *   EMF Model Query SDK
        *   EMF ODA SDK
        *   OCL End User SDK
*   After the install of the EMF Framework and ODA SDKs, reboot Eclipse and create sample EMF model, edit and the editor projects in your workspace:
    *   New | Examples | Eclipse Modeling Framework | Extended Library Model Example.
*   In order to write reports on instances of the Extended Library Model, the library model has to be registered. The easiest way to do this is to launch an Eclipse Application using the 3 library projects.
    *   Right click on the org.eclipse.emf.examples.library.editor project and launch an Eclipse Application
        *   Run as | Eclipse Application
*   After the launched workspace comes up create a BIRT Report project.
*   Create an instance of the library model in order to report on it.
    *   New | Example EMF Model Creation Wizards | EXTLibrary Model
    *   A New Dialog window will be displayed
        *   Use your new BIRT Report Project as the parent of the library model document
        *   For the Model Object select Library, keep UTF-8 as the encoding
    *   The library model document will be created and will open in a EXTLibrary Editor.
*   Edit the Library document to set something for the name and an address properties.
    *   In the editor unfold the root entity to expose the Library element of the model
    *   Select the Library element and right click to open a popup menu.
    *   Select _Show Properties View_
    *   In the properties view edit the properties for Name and Address and save your file.
*   Create a blank BIRT report and add a datasource pointing to the model instance document you just created.
    *   _You can browse the Workspace to your BIRT Report Project and select the library model document you just saved_
*   Create a dataset referencing the just created datasource with the values:

   Query Delegate: [https://www.eclipse.org/emf/2002/ECore/OCL](https://www.eclipse.org/emf/2002/ECore/OCL)
   Context Type:  extlibrary.Library
   Query Text:    self
   Result Type:    extlibrary.Library

*   You should now be able to create your BIRT Report using this dataset

### Classloader Issue

Depending on your model you may or may not encounter the need to configure Report Designer Classpath user preferences. [See Bugzilla 359306](https://bugs.eclipse.org/bugs/show_bug.cgi?id=359306)

### EclipseCon Talk

2011 [EclipseCon](https://wiki.eclipse.org/EclipseCon "EclipseCon") Session: [Reports and Charts right from your EMF models](http://eclipsecon.org/2011/sessions/?page=sessions&id=2028)

  

### Installation

EMF ODA Driver SDK can be obtained through the [p2](https://wiki.eclipse.org/P2 "P2") Eclipse Modeling Project Update Site - [https://www.eclipse.org/modeling/updates/](https://www.eclipse.org/modeling/updates/)

*   _The EMF ODA Driver builds are not yet available for download as a zips._

### CVS

The EMF Ecore ODA Driver and UI can be checked out of CVS from the Modeling Repository of dev.eclipse.org with a path of /cvsroot/modeling.

You will find the EMF Driver implemented as features under org.eclipse.emf/features:

*   org.eclipse.emf.oda-feature
*   org.eclipse.emf.oda.ecore-feature
*   org.eclipse.emf.oda.ecore.ui-feature

  

Dependencies
------------

After obtaining the code, you may notice the drivers have a number of dependencies that might be un-met in your workspace:

| Dependency | Download Site |
| --- | --- |
| [BIRT Report Designer](https://www.eclipse.org/birt/phoenix/) | [http://download.eclipse.org/birt/downloads/](http://download.eclipse.org/birt/downloads/) |
| [Datatools Connectivity](./Connectivity "Connectivity") | [https://www.eclipse.org/datatools/downloads.php](https://www.eclipse.org/datatools/downloads.php) |
| [EMF Query](https://www.eclipse.org/modeling/emf/?project=query#query) | [https://www.eclipse.org/modeling/emf/downloads/?project=query](https://www.eclipse.org/modeling/emf/downloads/?project=query) |
| [Object Constraint Language (OCL) Integration](https://www.eclipse.org/modeling/mdt/?project=ocl) | [https://www.eclipse.org/modeling/mdt/downloads/?project=ocl](https://www.eclipse.org/modeling/mdt/downloads/?project=ocl) |

Using the Driver to Create BIRT Reports
---------------------------------------

Those less familiar with EMF or without a handy EMF model should install the EMF Examples from [https://www.eclipse.org/modeling/emf/updates](https://www.eclipse.org/modeling/emf/updates) and create an instance of an .extlibrary file with some data. It's outside the scope of this document to describe this process, but typical readers will already have familiarity with EMF editors.

Of course, any serialized EMF model will do, as long as the package has been registered so that the Java classes representing the model are available at runtime.

### Create a Report

The primary consumer of ODA data sources is [BIRT](https://wiki.eclipse.org/BIRT_Project "BIRT Project"). Typically, creating a [BIRT](https://wiki.eclipse.org/BIRT_Project "BIRT Project") report is the first step to using the Ecore ODA Driver.

### Create an Ecore ODA Data Source

Any ODA driver registered with the platform show up within BIRT as data source types, each with a wizard to allow for the entry of connection information. In the case of the Ecore ODA Driver, the only information required by the connection is the path to a serialized Ecore model of a registered model type. (If you aren't familiar with registering EMF models, see [this question](https://wiki.eclipse.org/EMF/FAQ#I_get_a_PackageNotFoundException:_e.g..2C_.22Package_with_uri_.27http:.2F.2Fcom.example.company.ecore.27_not_found..22_What_do_I_need_to_do.3F) in the [EMF/FAQ](https://wiki.eclipse.org/EMF/FAQ) ) Attempting to load a serialized model for an unregistered package will result in an error.

### Create an Ecore ODA Data Set

Once a data source has been created for your Ecore model, use the New Data Set wizard to launch the Ecore ODA Data Set Wizard.

_...to be continued... Feature changes in process--screen shots forthcoming..._


(Migrated from [https://wiki.eclipse.org/Ecore_ODA_Driver](https://wiki.eclipse.org/Ecore_ODA_Driver)
