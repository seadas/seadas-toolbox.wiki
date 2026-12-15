  **Release Date:** December 16, 2026

  We are pleased to announce the release of **SeaDAS 12.1.0.**

  SeaDAS 12.1.0 is a maintenance release with a security update. **All SeaDAS 12 users should upgrade.** You can install it over SeaDAS 12.0.0, and your settings and OCSSW installation are kept.

  **Highlights of what's new:**

- **Security Update** – Updates the bundled Java to 21.0.13.1 to fix a Java security flaw (CVE-2026-114938) on Linux and Windows computers with recent Intel or AMD processors.  Users of the non-JRE installers should update their own Java to 21.0.13.1 or later.  Also updates the org.json library (CVE-2026-59171).


- **New macOS Installer** – SeaDAS for Mac now comes as a disk image (.dmg), signed by NASA and notarized by Apple, so macOS opens it without security workarounds.  It installs SeaDAS.app in /Applications or in your own home Applications folder.


- **Easier OCSSW Setup on Mac** – When installing the science processors, SeaDAS checks for the Python tools OCSSW needs and offers to install them.  The default science processors are now OCSSW V2026.7, which runs on macOS 11 and later.

- **File Reader** – Fixes bug where certain level-3 mapped files which have a combination of both 3d wavelength extract and also are not Plate Carrée projection would fail to open.


- **Bug Fixes** – Closing a file now removes it from the File Manager.  Changes to the OCSSW Docker configuration take effect right away.  Clearer messages when OCSSW is not installed or an Earthdata login is rejected.  Cleaner upgrades from older SeaDAS versions on Linux and Mac.



  For complete details, see SeaDAS 12.1.0 Release Notes: (https://www.earthdata.nasa.gov/data/tools/seadas/release-notes)

  Download SeaDAS 12.1.0 (installers for Linux, macOS and Windows, and the SeaDAS Toolbox plugin for SNAP):
  https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.1.0-Download

  SeaDAS and all related documentation are available on NASA Earthdata:
  https://www.earthdata.nasa.gov/data/tools/seadas
