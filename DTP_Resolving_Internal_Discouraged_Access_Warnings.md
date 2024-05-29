

DTP Resolving Internal Discouraged Access Warnings
==================================================

← [Back to the DTP Ganymede Discouraged Access page](./DTP_Ganymede_Resolving_Discouraged_Access_Warnings "DTP Ganymede Resolving Discouraged Access Warnings")

Purpose
-------

This document shows how to set access rule exceptions for filtering out **internal** _Discouraged Access_ warning in DTP Ganymede and future versions.

Procedure
---------

An access rule exception needs to be set for the plug-in project's build configuration.

*   For the plug-in project, open the build configuration page (either <alt-enter> or "Properties" from the context menu for the plug-in project), and select the "Libraries" tab for "Java Build Path":

![Build path page.JPG](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/Build_path_page.JPG)

*   Expand the "Plug-in Dependencies" node (**note:** watch out, since the "JRE System Library" node has an "Access rules" child too, and setting the filter there will not work as expected) and select "Access rules":

![Build path page access rule.JPG](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/Build_path_page_access_rule.JPG)

*   "Edit" then "Add" to define the following rule:

![Build path page add access rule.JPG](https://raw.githubusercontent.com/wiki/eclipse-datatools/.github/images/Build_path_page_add_access_rule.JPG)

*   Accept the changes to the Access Rules, and rebuild the plug-in

*   The **internal** _Discouraged Access_ warnings should disappear for that plug-in


(Migrated from [https://wiki.eclipse.org/DTP_Resolving_Internal_Discouraged_Access_Warnings](https://wiki.eclipse.org/DTP_Resolving_Internal_Discouraged_Access_Warnings)
