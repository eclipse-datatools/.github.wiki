

DTP New Committer Info
======================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Last updated: February 29, 2012

Congratulations on becoming a committer for the Data Tools Platform (DTP) Project at Eclipse!

Now that you're here, what exactly does that mean?

We'll boil it down to three steps:

1.  Check out the [Development Resources](https://wiki.eclipse.org/Development_Resources "Development Resources") site at the Eclipse Wiki. That will give you an overview of Eclipse Foundation guidelines and general resources for committers, leads, and so on.
2.  Don't hesitate to contact us:

**DTP Newsgroup**
| Name | Details |
| --- | --- |
| eclipse.dtp Newsgroup | [DTP Newsgroup (eclipse.dtp)](https://www.eclipse.org/newsportal/thread.php?group=eclipse.dtp)  [DTP Newsgroup RSS](http://dev.eclipse.org/newslists/news.eclipse.dtp/maillist.rss)  [DTP Newsgroup on the Web](http://dev.eclipse.org/newslists/news.eclipse.dtp/maillist.html)   |

**DTP Mailing Lists**
| Name | Details |
| --- | --- |
| <dtp-dev@eclipse.org> | [Setup](https://dev.eclipse.org/mailman/listinfo/dtp-dev)  [dtp-dev Mailing List RSS](http://dev.eclipse.org/mhonarc/lists/dtp-dev/maillist.rss)  [dtp-dev Mailing List on the Web](http://dev.eclipse.org/mhonarc/lists/dtp-dev/maillist.html)   |
| <dtp-pmc@eclipse.org> | [Setup](https://dev.eclipse.org/mailman/listinfo/dtp-pmc)  [dtp-pmc Mailing List RSS](http://dev.eclipse.org/mhonarc/lists/dtp-pmc/maillist.rss)  [dtp-pmc Mailing List on the Web](http://dev.eclipse.org/mhonarc/lists/dtp-pmc/maillist.html)   |
| <dtp-connect-dev@eclipse.org> | [Setup](https://dev.eclipse.org/mailman/listinfo/dtp-connect-dev)  [dtp-connect-dev Mailing List RSS](http://dev.eclipse.org/mhonarc/lists/dtp-connect-dev/maillist.rss)  [dtp-connect-dev Mailing List on the Web](http://dev.eclipse.org/mhonarc/lists/dtp-connect-dev/maillist.html)   |
| <dtp-models-dev@eclipse.org> | [Setup](https://dev.eclipse.org/mailman/listinfo/dtp-models-dev)  [dtp-models-dev Mailing List RSS](http://dev.eclipse.org/mhonarc/lists/dtp-models-dev/maillist.rss)  [dtp-models-dev Mailing List on the Web](http://dev.eclipse.org/mhonarc/lists/dtp-models-dev/maillist.html)   |
| <dtp-sqldevtools-dev@eclipse.org> | [Setup](https://dev.eclipse.org/mailman/listinfo/dtp-sqldevtools-dev)  [dtp-sqldevtools-dev Mailing List RSS](http://dev.eclipse.org/mhonarc/lists/dtp-sqldevtools-dev/maillist.rss)  [dtp-sqldevtools-dev Mailing List on the Web](http://dev.eclipse.org/mhonarc/lists/dtp-sqldevtools-dev/maillist.html)   |

  
You can also find a variety of information on the DTP Wiki:

[Main Data Tools Platform Project Wiki](./Data_Tools_Platform_Project)

Contents
--------

*   [1 Some additional bits of information](#Some-additional-bits-of-information)
    *   [1.1 DTP Git Repository](#DTP-Git-Repository)
    *   [1.2 DTP CVS Repository](#DTP-CVS-Repository)
*   [2 Creating a Patch](#Creating-a-Patch)

Some additional bits of information
-----------------------------------

For bug tracking, all eclipse projects use Bugzilla. To Create a Bugzilla account, click [here](https://bugs.eclipse.org/bugs/createaccount.cgi).

For source code control, DTP uses Git for its source code repository starting from DTP 1.9.1 release and on. Prior to that, DTP source code repository was maintained in Eclipse CVS.

### [DTP Git Repository](./DTP_Source_Code_Repository)

### DTP CVS Repository

The DTP source code repository has been migrated from Eclipse CVS to [Git](./DTP_Source_Code_Repository) after the Indigo release (DTP 1.9.0).

To get anonymous access to archived DTP source code in Eclipse CVS, you can do the following:

1.  Go to Window->Open Perspective->Other. Select CVS Repository Exploring.
2.  In the CVS Repositories view, click the +CVS button on the toolbar or right-click on an empty part of the view, to bring up the Add CVS Repository dialog.
3.  In the Add CVS Repository dialog, use the following values:
    *   Host: dev.eclipse.org
    *   Repository path: /cvsroot/datatools
    *   User: anonymous
    *   Connection type: pserver (should be the default)
4.  Click Finish.

That creates a CVS repository in the view that you can then drill into to check out DTP projects.

The important things to know are:

**Important DTP CVS Locations**
| Name | Details |
| --- | --- |
| HEAD/org.eclipse.datatools.build | This directory holds build-related information about plug-ins and features to include in builds. It is mostly maintained by our build team. |
| HEAD/org.eclipse.datatools.connectivity | This directory holds Connectivity sub-project plug-ins. |
| HEAD/org.eclipse.datatools.enablement | This directory holds Enablement sub-project plug-ins. |
| HEAD/org.eclipse.datatools.incubator | This directory holds Incubator sub-project plug-ins. |
| HEAD/org.eclipse.datatools.modelbase | This directory holds Model Base sub-project plug-ins. This includes the DB Definition and SQL Models. |
| HEAD/org.eclipse.datatools.releng | This is a special project for managing .map files for our builds. |
| HEAD/org.eclipse.datatools.sqltools | This directory holds SQL Dev Tools sub-project plug-ins. |

Creating a Patch
----------------

Once you have code checked out, you can make your changes. And if you want to contribute a patch back for a particular Bugzilla entry, the quickest way into the DTP team's heart!

To create a patch:

1.  Make your changes
2.  Right-click on the project in your workspace and find the Team->Create Patch menu on the popup.
3.  Follow the steps to create a file to save in your local file system.
4.  Go to the Bugzilla entry and attach the patch file.

Pretty simple!


(Migrated from [https://wiki.eclipse.org/DTP_New_Committer_Info](https://wiki.eclipse.org/DTP_New_Committer_Info)
