
<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" />  SeaDAS 12.1.0 `released December 16, 2026`

These release notes describe the changes since SeaDAS 12.0.0. For a short overview, see the [SeaDAS 12.1.0 Release Announcement](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.1.0-Release-Announcement).

SeaDAS 12.1.0 is a maintenance release. It updates the bundled Java to fix a security vulnerability, fixes several bugs, and adds a signed macOS installer. **All SeaDAS 12 users should upgrade.** You can install it over 12.0.0, and your settings and OCSSW are kept.

## Versioning
* SeaDAS 12.1.0 (contains SeaDAS Toolbox 12.1.0), released December 16, 2026.

* SeaDAS 12.1.0 is available in both JRE-bundled and non-JRE installer formats. Users who prefer to rely on their own system installation of Java 21 may download the non-JRE installers. Use Java 21.0.13.1 or later: older Java 21 releases have the security flaw described below. The following platform-specific installers are available:
  * Windows: 
    * JRE-bundled installer: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_windows64_installer.exe
    * Non-JRE installer: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_windows64_installer_no_bundled_jre.exe 
  * Linux: 
    * JRE-bundled installer: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_linux64_installer.sh
    * Non-JRE installer: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_linux64_installer_no_bundled_jre.sh 
  * Mac OS (Apple-Silicon): 
    * JRE-bundled installer (dmg): https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_mac_aarch64_installer.dmg
    * The `.sh` installers are replaced by the signed `.dmg`.
  * Mac OS (Intel): 
    * not available and no longer supported.  SeaDAS 9.2.0 was the final version to support Intel-based Macs. The science processors (V2025.1) was the final supported version for Intel-based Macs.

> Users installing the non-JRE versions can refer to the detailed setup instructions in the _SeaDAS Download, Installation and Run Instructions Without Bundled JRE_:
> https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-and-Run-Instructions-Without-Bundled-JRE

* Install guides:
  * macOS: [Installing SeaDAS on macOS](https://github.com/seadas/seadas-toolbox/blob/SEADAS-12.1.0-SNAP-14.0.1/docs/MACOS_INSTALL_GUIDE.md)
  * Windows: [SeaDAS on Windows](https://github.com/seadas/seadas-toolbox/blob/SEADAS-12.1.0-SNAP-14.0.1/docs/WINDOWS_USER_GUIDE.md)

* Code Repositories:
  * https://github.com/seadas/seadas-toolbox/releases/tag/SEADAS-12.1.0 
  * https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-12.1.0
  * https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-12.1.0
  * https://github.com/senbox-org/optical-toolbox/releases/tag/SEADAS-12.1.0

* SNAP Integration:
  * SeaDAS 12.1.0 integrates SNAP 14.0.1 (unchanged from 12.0.0).




## Security Update
>Fixes for security vulnerabilities in Java and in libraries SeaDAS uses.

* **Java:** This release addresses [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/cve-2026-114938) ("Java4Shell"), a flaw in Java's Base64 decoder. It affects only Intel and AMD (x86-64) processors with AVX-512 VBMI, such as Intel Ice Lake or AMD Zen 4 and newer. SeaDAS 12.0.0 bundles Java 21.0.8, which has the flaw.

| Platform | 12.0.0 affected? | In this release |
| --- | --- | --- |
| Mac OS (Apple silicon) | No | Bundled Java updated to 21.0.13.1+2 |
| Linux x64 | Yes, on AVX-512 VBMI processors | Bundled Java updated to 21.0.13.1+2, which fixes the flaw |
| Windows x64 | Yes, on AVX-512 VBMI processors | Bundled Java updated to 21.0.13.1+2, which fixes the flaw |

* **Non-JRE installers:** SeaDAS runs on your own Java. Update it to Java 21.0.13.1 or later from your Java vendor. On Linux and Windows, the non-JRE installer warns if the selected Java 21 is older than 21.0.13.1.
* **org.json:** updated to 20260814, fixing [CVE-2026-59171](https://github.com/advisories/GHSA-ghc9-756g-vrcv), where a malformed JSON reply could make SeaDAS hang while parsing it.

> **If you can't upgrade yet:** on Linux and Windows, you can protect SeaDAS 12.0.0 by turning off the vulnerable Java feature. Mac users don't need to do anything.
> 1. Quit SeaDAS.
> 2. Open `etc/seadas.conf` in your SeaDAS install folder:
>    * Linux: usually `~/SeaDAS/etc/seadas.conf`
>    * Windows: usually `C:\Program Files\SeaDAS\etc\seadas.conf` or `%USERPROFILE%\SeaDAS\etc\seadas.conf` (editing in Program Files needs administrator rights)
> 3. In the `default_options="..."` line, add `-J-XX:-UseBASE64Intrinsics` inside the quotes, for example right after `--branding snap`.
> 4. Save the file and start SeaDAS.
>
> If you also start SNAP from the same folder, make the same change in `etc/snap.conf`.




## SeaDAS Installer
>Modifications to the SeaDAS application installer.

* **(For Mac OS)**: 
  * New disk image installer (`seadas_12.1.0_mac_aarch64_installer.dmg`) that installs SeaDAS.app. It is signed by NASA and notarized by Apple, so macOS opens it without security workarounds. It replaces the old `.sh` installer.
  * Installs for all users in /Applications, or only for yourself in ~/Applications (no administrator password needed).
  * Replaces any previous SeaDAS.app found in the Applications folder, and removes any version specific configuration files which may be present in your `~/.seadas` directory. Any existing OCSSW installation and configuration is kept.
  * Start SeaDAS from the Apps view or from the Applications folder.
  * Requires an Apple silicon Mac (M1 or later) with macOS 12 or later.
* **(For Windows)**: 
  * Shortcuts are named "SeaDAS 12" and use the SeaDAS icon; the desktop shortcut is created by default.
  * The non-JRE installer shows no message box during a silent install.
* **(For Linux and Mac OS)**: 
  * Bug Fix: the installer again cleans up old settings when upgrading: it archives old ~/.seadas9 folders and clears the module cache, so an upgrade starts cleanly. On Mac OS this step no longer runs twice.




## Earthdata-Cloud Tools
>Tools which use Earthdata cloud services.

* **Earthdata downloads:**
  * Bug Fix: SeaDAS says when your Earthdata login is rejected, and lists the files that failed to download.




## File Readers
>Modifications to the file readers.

* **File/Sensor Support:**
  * Fixes bug where certain level-3 mapped files which have a combination of both 3d wavelength extract and also are not Plate Carrée projection would fail to open.




## General Tools
>Modifications to the general tools.

  * Bug Fix: closing a file now removes it from the File Manager. Before, a leftover module from SeaDAS 11 could keep it listed after its image windows closed; SeaDAS now turns that module off at startup.




## Science Processors
> Modifications to the GUI support of the SeaDAS science processors (OCSSW)

* **OCSSW Installer (Mac OS):**
  * When you install the processors (SeaDAS-Toolbox > Install/Update SeaDAS Processors), SeaDAS checks for Python 3 and the requests library that OCSSW needs. On a new Mac it offers to install Apple's Command Line Tools and requests, so you no longer need to set up Python yourself.
  * If your macOS is older than an installed OCSSW was built for, SeaDAS warns once before running the processors. You can continue.
* **General:**
  * The default OCSSW for SeaDAS 12.1.0 is V2026.5, the same as SeaDAS 12.0.0. On Mac OS it needs macOS 26 or later.
  * Bug Fix: if OCSSW isn't installed, SeaDAS says so instead of opening an empty processor window.
  * The OCSSW log folder defaults to ~/.seadas/log, with no dialog asking for one.




## Docker
  * Bug Fix: clicking OK in the OCSSW configuration always restarts the Docker container, so a changed folder, port or image takes effect.
  * Bug Fix: l2gen no longer warns that ancillary files "do not exist" when they do.
  * SeaDAS 12.1.0 uses the seadas/ocssw-run:12.1.0 image.




## Known Issues (New)
> Highlights some new or newly identified known issues.

* Science Processors:
  * **Mac OS (only):** The default OCSSW (V2026.5) for Mac needs macOS 26 or later. On an older macOS, SeaDAS warns before running the processors; set the OCSSW location to Docker instead (SeaDAS-Toolbox > SeaDAS Processor Location).
  * **Mac OS (only):** OCSSW for Mac needs Homebrew's gcc, openssl@3 and zstd packages, and XQuartz. See [Installing SeaDAS on macOS](https://github.com/seadas/seadas-toolbox/blob/SEADAS-12.1.0-SNAP-14.0.1/docs/MACOS_INSTALL_GUIDE.md).




## Known Issues (Recurring)
> The known issues listed in the [SeaDAS 12.0.0 Release Notes](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.0.0-Release-Notes) still apply.



## Getting Started with SeaDAS
To get started see: [SeaDAS Download, Installation, and Run Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-and-Run-Instructions)

## SeaDAS General Overview
SeaDAS 12.1.0 is an open-source comprehensive software package for the processing, display, analysis, and quality control of remote-sensing Earth data. SeaDAS serves as the official distribution point of the NASA OBPG Science Software. The science processing component of SeaDAS applies the OBPG algorithms to satellite data in order to characterize and calibrate the data and generate science quality OBPG products. 

The SeaDAS 12 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Optical Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Optical Toolbox.


## SeaDAS Legacy Software Overview
* SeaDAS 11 series integrated the ESA SNAP 13 software.
* SeaDAS 10 series integrated the ESA SNAP 12 software.
* SeaDAS 9 series continued an integration with the ESA SNAP software (used JAVA 11)
* SeaDAS 8 series began an integration with the ESA SNAP software (used JAVA 8)
* SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
* SeaDAS 6 series was based on IDL and is no longer supported.
