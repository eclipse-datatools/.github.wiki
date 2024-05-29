

DTP Ganymede Resolving Discouraged Access Warnings
==================================================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Overview](#Overview)
*   [2 Current Status](#Current-Status)
*   [3 Resolution of Warnings](#Resolution-of-Warnings)
    *   [3.1 Resolving Internal _Discouraged Access_ Warnings](#Resolving-Internal-Discouraged-Access-Warnings)
    *   [3.2 Resolving External _Discouraged Access_ Warnings](#Resolving-External-Discouraged-Access-Warnings)
*   [4 Related Bugs](#Related-Bugs)

Overview
--------

As described in the [DTP Ganymede Project Plan](./DTP_Ganymede_Project_Plan "DTP Ganymede Project Plan"), a main goal of DTP Ganymede is to resolve as many _Discouraged Access_ warnings in the DTP code line as possible. The reasoning and general process for doing this is outlined in the [DTP Ganymede Development Guildlines](./DTP_Ganymede_Development_Guidelines "DTP Ganymede Development Guidelines"). The purpose of this page is to collect specific information about how these _Discouraged Access_ warnings will be resolved.

Current Status
--------------

A check of DTP HEAD at the beginning of August 2007 reveals a large number of _Discouraged Access_ warnings. We will call a _Discouraged Access_ warning **internal** if the reference is within DTP itself, and **external** otherwise. Using this distinction, we find:

*   About 1800 internal warnings
*   About 160 external warnings

Resolution of Warnings
----------------------

While there are a large number of _Discouraged Access_ warnings, fortunately the vast majority of these are internal. Since we have decided that DTP components can freely use code among themselves, this means that most of the _Discouraged Access_ warnings are really not a problem. Hence, we only need to find a way of indicating, in project and/or plug-in meta-data, that no _Discouraged Access_ warnings should be registered for _org.eclipse.datatools.*_ classes using _org.eclipse.datatools.*_ code.

#### Resolving Internal _Discouraged Access_ Warnings

Ideally we'd like to make use of the _x-friend_ directive for plug-in manifests. Rather than setting certain packages to "internal," we would specify the exceptions ("friends") to default internal visibilty. Since there are a large number of DTP plug-ins, and this number is changing over time, we would like to use a pattern here: something like _x-friend=org.eclipse.datatools.*_ to indicate that any _org.eclipse.datatools_ code can free use other _org.eclipse.datatools_ code. Unfortunately, this is not possible: the _x-friend_ directive requires listing each "friend" bundle, and hence is not a good solution for DTP.

We can, however, at least filter the _Discouraged Access_ warnings at build time, giving us a clearer picture of warnings we should be addressing and allows us (if we wish) to choose error severity when reporting this class of warnings. Eclipse supports this type of build-time filtering, as described [here](./DTP_Resolving_Internal_Discouraged_Access_Warnings "DTP Resolving Internal Discouraged Access Warnings").

*   **Action Item (All plug-in owners):** Add the access rule exception filter to all plug-ins containing **internal** _Discouraged Access_ warnings.

Granted, this does not solve the problem at run time: if the OSGI loader is in "strict" mode, then package access restrictions, as expressed in the plug-ins' manifest file, will be enforced. Yet this is the best solution we have at the present time, and at least allows us to control for internal vs. external _Discouraged Access_ warnings at build time.

#### Resolving External _Discouraged Access_ Warnings

External _Discouraged Access_ warnings are seen as more serious that internal ones, since they represent DTP usage of Eclipse project code external to DTP that has not been exposed as API. As with any usage of non-API, DTP assumes [technical debt](http://en.wikipedia.org/wiki/Technical_debt) and risk with each case. Simply stated, use of non-API exposes DTP, and all DTP adopters/users, to the risk of sudden (potentially serious) breakage at any time, since internal code is allowed to vary freely without public notification and review of changes.

As part of providing the most stable components possible to the Eclipse community, DTP must make an effort to resolve as many as possible external _Discouraged Access_ warnings for the DTP Ganymede release. Since there are a number of factors, sometimes quite complex, that are involved in the motivation to use internal code and the process of removing its usage, we do not expect that every external _Discouraged Access_ warning will be resolved before release. The procedure described below takes this practicality into account.

For **all** external _Discouraged Access_ warnings in DTP, the plug-in owner responsible must:

*   Attempt to refactor the code to use API if possible.
*   If no equivalent API are found, then the plug-in owner must contact the relevant team (using whatever channel is appropriate: newsgroups, mailing lists, personal contacts, etc.) and seek advice.
*   If an alternative is suggested by the target plug-in team, the plug-in owner must (of course) make every attempt to apply the change.
*   If there is no alternative, or the suggested change is not acceptable, then the plug-in owner must:
    *   Open a bug for the target plug-in seeking (a better) API resolution
    *   Open a bug for the DTP plug-in involved, detailing the usage and setting a dependency on the bug opened for the target plug-in. The keyword "api" must be applied to the bug for the DTP plug-in.

All remaining cases (as documented in bug entries) will be reported to the community as part of the DTP release review presentation. This will give transparency to DTP adopters/users with respect to the API technical debt present in DTP.

*   **Action Item (All plug-in owners):** Following the process above, resolve or document all external _Discouraged Access_ warnings in DTP Ganymede.

Related Bugs
------------

The following bugs have been opened to track resolution of _Discouraged Access_ warnings.

*   External: All have been marked with the "api" keyword
    *   [201125](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201125): o.e.d.connectivity.ui
    *   [201126](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201126): o.e.d.enablement.jdt.classpath
    *   [201127](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201127): o.e.d.enablement.jdt.dbunit
    *   [201129](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201129): o.e.d.sqltools.common.ui
    *   [201132](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201132): o.e.d.sqltools.editor.core
    *   [201133](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201133): o.e.d.sqltools.routineeditor
    *   [201134](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201134): o.e.d.sqltools.sqleditor
*   Internal: As of early August 2007, internal _Discouraged Access_ warnings appear only in Connectivity and SQL Dev, so aggregate bugs for each project have been opened. If internal warnings later appear in other DTP projects, then aggregate bugs for those cases will be opened as well.
    *   [201136](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201136): Connectivity
    *   [201139](https://bugs.eclipse.org/bugs/show_bug.cgi?id=201139): SQL Dev Tools


(Migrated from [https://wiki.eclipse.org/DTP_Ganymede_Resolving_Discouraged_Access_Warnings](https://wiki.eclipse.org/DTP_Ganymede_Resolving_Discouraged_Access_Warnings)
