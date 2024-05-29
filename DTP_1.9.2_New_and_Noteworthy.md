

DTP 1.9.2 New and Noteworthy
============================

This page documents the New & Noteworthy features in the DTP 1.9.2 (Indigo SR2) release.

### [BZ 358686](https://bugs.eclipse.org/bugs/show_bug.cgi?id=358686) \- Customizable Encryption of Connection Profile Stores

The Connectivity encryption framework encrypts/decrypts an exported connection profile store file by using an embedded encryption key spec by default. Customization of the encryption key spec was not readily accessible.  
A new extension point (_org.eclipse.datatools.connectivity.cipherProvider_) is now introduced for adopters to extend the encryption framework, by applying a customized cipher provider for connection profile store files with a registered file extension.

See the Extension Point reference in the Help content under "Data Tools Platform Plug-in Developer Guide" (or the source _schema/cipherProvider.exsd_ in org.eclipse.datatools.connectivity project) for the schema definition and documentation of the new extension point.


(Migrated from [https://wiki.eclipse.org/DTP_1.9.2_New_and_Noteworthy](https://wiki.eclipse.org/DTP_1.9.2_New_and_Noteworthy)
