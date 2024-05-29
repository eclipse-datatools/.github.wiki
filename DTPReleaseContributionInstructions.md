

DTPReleaseContributionInstructions
==================================

Contents
--------

*   [1 Prepare a DTP Milestone Release](#Prepare-a-DTP-Milestone-Release)
    *   [1.1 Prepare the DTP Milestone Update Site](#Prepare-the-DTP-Milestone-Update-Site)
    *   [1.2 Contribute a DTP Milestone to Eclipse Simultaneous Release](#Contribute-a-DTP-Milestone-to-Eclipse-Simultaneous-Release)
    *   [1.3 Update a Milestone build on the DTP Downloads page](#Update-a-Milestone-build-on-the-DTP-Downloads-page)
*   [2 Prepare a DTP GA Release](#Prepare-a-DTP-GA-Release)
    *   [2.1 Prepare the DTP GA Update Site](#Prepare-the-DTP-GA-Update-Site)
    *   [2.2 Prepare the DTP GA Release Download Files](#Prepare-the-DTP-GA-Release-Download-Files)
    *   [2.3 Update the DTP Downloads page for a GA Release](#Update-the-DTP-Downloads-page-for-a-GA-Release)
*   [3 Update the Version of a DTP Build](#Update-the-Version-of-a-DTP-Build)

Prepare a DTP Milestone Release
-------------------------------

The uploading of nightly builds is automatically done by the DTP build scripts, including files upload and downloads page updates.

### Prepare the DTP Milestone Update Site

To promote a nightly/integration build as Milestone build, login to “build.eclipse.org” with shell access.  
A build administrator user account has a $HOME/downloads link, which should already be setup as a symbolic link to the downloads site.

1\. Copy the update site contents from the appropriate Nightly build directory to the Milestone build directory on "build.eclipse.org". For example,

DTP 1.12.0 Milestone update site directory:

_~/downloads/datatools/downloads/drops/M\_updates\_1.12.0_

DTP 1.12.0 Nightly update site directory:

_~/downloads/datatools/downloads/drops/N\_updates\_1.12.0/v<buildTimestamp>_

1.1 Create a new directory for staging milestone update site. For example,

     cd ~/downloads/datatools/downloads/drops
     mkdir M\_updates\_1.12.0__staging_

1.2 Copy the **features** and **plugins** folders from a Nightly build directory to the staging milestone directory. For example,

     cd ~/downloads/datatools/downloads/drops/N\_updates\_1.12.0/v<buildTimestamp>
     cp -pr features plugins ../../M\_updates\_1.12.0_staging
     cd ~/downloads/datatools/downloads/drops/M\_updates\_1.12.0_staging
     chmod g+w features plugins

1.3 Copy the file “site.xml” from the last milestone directory to the staging directory. For example,

     cd ~/downloads/datatools/downloads/drops/M\_updates\_1.12.0_staging 
     cp ../M\_updates\_1.12.0/site.xml .

1.4 Edit the site.xml file in the staging milestone directory

Update the value of the feature _url_ and _version_ attributes to the version of the 2 top-level feature jars found in the features directory (that were copied in a previous step). For example,

  <feature url="features/org.eclipse.datatools.sdk.feature_1.12.0.v201402260523-7PB13FEpPZQWdrtqnY7SM0Geyqpc.jar" 
    id="org.eclipse.datatools.sdk.feature" 
    version="1.12.0.v201402260523-7PB13FEpPZQWdrtqnY7SM0Geyqpc">

  <feature url="features/org.eclipse.datatools.enablement.sdk.feature_1.12.0.v201402250837-7IAB-FE9JgeWia2S7rHTvaz0iuBF.jar" 
    id="org.eclipse.datatools.enablement.sdk.feature" 
    version="1.12.0.v201402250837-7IAB-FE9JgeWia2S7rHTvaz0iuBF">

1.5 Generate the P2 metadata files (artifacts.jar and content.jar) in the staging milestone directory

(See the script and related directories packaged in ~/downloads/datatools/tools/dtp-tools.tar.

Extract from dtp-tools.tar to your own account working area, as needed. Then “unzip jdk15.zip” for the JVM to use in below command.)

Run below script command, having substituted the appropriate target update site directory name, e.g. substitute "_M\_updates\_<version>_staging_" with “_M\_updates\_1.11.2_staging_”.

The generated artifacts.jar and content.jar files will be written to the directory specified by the _–targetDir_ argument.

 ./buildUpdateSiteMetadata.sh -p DTP -basebuilderDir ${HOME}/dtp-tools/org.eclipse.releng.basebuilder 
    -targetDir ${HOME}/downloads/datatools/downloads/drops/M\_updates\_<version>_staging  
    -vm ${HOME}/dtp-tools/jdk1.5.0_09/bin/java &

  
When ready to promote the milestone build,  

1.6 Rename the last milestone directory for backup. For example,

     mv  M\_updates\_1.12.0  M\_updates\_1.12.0_rc1

1.7 Rename the staging milestone directory to the milestone directory, as specified in _site.xml_. For example,

     mv M\_updates\_1.12.0\_staging M\_updates_1.12.0

### Contribute a DTP Milestone to Eclipse Simultaneous Release

See [Contributing\_to\_Simrel\_Aggregation\_Build](https://wiki.eclipse.org/Simrel/Contributing_to_Simrel_Aggregation_Build) for how to install the “b3 Aggregator Editor”, and how to clone the simrel Git repository.  
As of 2/2014, the master branch is for Luna release, and the Kepler_maintenance branch is for the Kepler SR2 release. Pushing the same content in the _dtp.b3aggrcon_ file to both branches would mean promoting the same DTP build to both Luna and Kepler SR2 release.

Git repo URI: _ssh://<eclipseid>@git.eclipse.org/gitroot/simrel/org.eclipse.simrel.build.git_

2.1. Edit the _dtp.b3aggrcon_ file.

*   Update the _versionRange_ attribute value of the 2 feature elements. The "*.feature.group" suffix in name attribute are used by the simrel build scripts.

The _versionRange_ value must match those specified in _site.xml_ file for the 2 top-level feature jars (listed below), as found in the drops’ features directory:

*   org.eclipse.datatools.sdk.feature
*   org.eclipse.datatools.enablement.sdk.feature

*   Save the _dtp.b3aggrcon_ file.
*   Now use the b3 Aggregator Model Editor to open the top level _simrel.b3aggr_ file. Then run the _contextMenu->Validate_ command on "Contribution: DataTools", and make sure the validation completes successfully, with no errors flagged with red X's.
*   Commit and push the _dtp.b3aggrcon_ file changes to master branch (for Luna), and/or Kepler_maintenance branch (for Kepler SR2)

2.2. Add your email as contact, and remove obsolete ones, as appropriate. You will get emails if simrel build failure is caused by DTP contribution.

*   Use the b3 Aggregator Model Editor to open and edit the top level _simrel.b3aggr_ file, which will also automatically update the _dtp.b3aggrcon_ file, as appropriate.
*   Add Contacts; show Property View to specify both Email and Name.
*   Save the _simrel.b3aggr_ file. Now run the _contextMenu->Validate_ command.

This would make the changes in two places: 1) _dtp.b3aggrcon_ file, and 2) _simrel.b3aggr_ file. They contain "model element" that "points both ways". The b3 aggregator would 'validate' that its model is correct.

*   Commit and push **both** changed files to the simrel Git repo.

### Update a Milestone build on the DTP Downloads page

*   Update the DTP downloads page with the downloadable zip files path in the Milestone and/or Integration Builds sections.

The _downloads.php_ file is in the DTP Project Git repository:

     _ssh://<user>@git.eclipse.org/gitroot/www.eclipse.org/datatools.git_

*   Commit and push the modified _downloads.php_ file to the DTP project Git repository.

Prepare a DTP GA Release
------------------------

DTP contributes to the Eclipse Simultaneous Release, which has specific schedule for all contributing projects to make each of their GA releases visible to the public.  
See [Simultaneous Release FAQ](https://wiki.eclipse.org/SimRel/Simultaneous_Release_FAQ#How_is_a_final_build_made_.22invisible.22_until_release.3F) for related guidelines.

To promote a Release Candidate build to be the GA build, login to “_build.eclipse.org_” with shell access to manually update the GA Release update site directory.

### Prepare the DTP GA Update Site

Copy the update site contents from the RC Milestone directory to the GA directory on "_build.eclipse.org_". For example,

DTP 1.12.0 Milestone update site directory:

_~/downloads/datatools/downloads/drops/M\_updates\_1.12.0_

DTP 1.12 GA update site directory for all 1.12.x releases:

_~/downloads/datatools/updates/1.12_

1.1 Copy the **features** and **plugins** folders from the RC Milestone directory to the GA directory. For example,

     cd ~/downloads/datatools/downloads/drops/M\_updates\_1.12.0
     cp -pur features/* ~/downloads/datatools/updates/1.12/features
     cp -pur plugins/* ~/downloads/datatools/updates/1.12/plugins

1.2 Archive the metadata of the previous SR<n> release, if applicable

     cd ~/downloads/datatools/updates/1.12
     cp -p site.xml *.jar ~/downloads/datatools/archives/dtpUpdates/1.12
     rm *.jar

1.3 Edit the _site.xml_ file in the GA directory

Copy the the DTP _<feature>_ elements and _<category-def>_ elements in _site.xml_ file from the RC Milestone directory,

and append to the _site.xml_ file in the GA directory.

1.4 Generate the P2 metadata files (artifacts.jar and content.jar) for the GA directory

Run below script command, having substituted the target directory name to that of the GA directory.

The generated artifacts.jar and content.jar files will be written to the directory specified by the _–targetDir_ argument.

 cd ~/dtp-tools
 ./buildUpdateSiteMetadata.sh -p DTP -basebuilderDir ${HOME}/dtp-tools/org.eclipse.releng.basebuilder 
    -targetDir ${HOME}/downloads/datatools/updates/<GA_version>  
    -vm ${HOME}/dtp-tools/jdk1.5.0_09/bin/java &

**NOTE**: There is no need to update the Eclipse Simultaneous Release file, such as dtp.b3aggrcon file, for the GA release.

### Prepare the DTP GA Release Download Files

Copy the download zip files from the appropriate download directory to the GA download directory on "_build.eclipse.org_". For example,

DTP 1.12.0 daily download directory:

_~/downloads/datatools/downloads/drops/N\_DTP\_1.12.0_

DTP 1.12 GA download directory for all 1.12.x downloads:

_~/downloads/datatools/downloads/1.12_

2.1 Copy the last RC download zip files and map file from the daily download directory to the GA download directory. For example,

     cd ~/downloads/datatools/downloads/drops/N\_DTP\_1.12.0
     cp -p directory_I.txt dtp\*RC4\*.zip  ~/downloads/datatools/downloads/1.12

     cd ~/downloads/datatools/downloads/1.12
     mv directory\_I.txt directory\_1.12.0.txt
     mv dtp-1.12.0RC4-<timestamp>.zip  dtp_1.12.0.zip
     mv dtp-p2repo-1.12.0RC4-<timestamp>.zip  dtp-p2repo_1.12.0.zip
     mv dtp-sdk-1.12.0RC4-<timestamp>.zip  dtp-sdk_1.12.0.zip
     chmod 664  \*_1.12.0.\*

### Update the DTP Downloads page for a GA Release

3.1 Update the DTP downloads page file (_downloads.php_) with the download-able zip files path in the Current Release section.

3.2 Commit and push the modified _downloads.php_ file to the DTP project Git repository.

Update the Version of a DTP Build
---------------------------------

For each new DTP release version, update the following source files to the new version number.

1\. Update the _feature.xml_ file of all DTP Feature projects (prefixed with _org.eclipse.datatools.*_ in the _org.eclipse.datatools.build_ Git repository).

For example, if updating the DTP build version to "1.12.0", change the:

*   Feature version to _1.12.0.qualifier_
*   Feature version of all required DTP feature dependencies to _1.12.0_
*   Update Site URL and Discovery site URL to the DTP update site URL that is used for all 1.12.x releases: _[http://download.eclipse.org/datatools/updates/1.12](http://download.eclipse.org/datatools/updates/1.12)_

  <url>
     <update label="%updateSiteName" url="[http://download.eclipse.org/datatools/updates/1.12](http://download.eclipse.org/datatools/updates/1.12)"/>
     <discovery label="%updateSiteName" url="[http://download.eclipse.org/datatools/updates/1.12](http://download.eclipse.org/datatools/updates/1.12)"/>
  </url>

2\. Update the plugin version of _org.eclipse.datatools.doc.isv_ to _1.12.0.qualifier_

The plugin source is kept in the _org.eclipse.datatools.doc_ Git repository.


(Migrated from [https://wiki.eclipse.org/DTPReleaseContributionInstructions](https://wiki.eclipse.org/DTPReleaseContributionInstructions)
