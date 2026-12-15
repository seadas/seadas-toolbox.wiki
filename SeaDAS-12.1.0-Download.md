## <img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" />  SeaDAS 12.1.0 


Release Date: `released December 16, 2026`

Downloads for the SeaDAS application.

SeaDAS 12.1.0 updates SeaDAS 12.0.0. It updates the bundled Java for a security flaw ([CVE-2026-114938](https://nvd.nist.gov/vuln/detail/cve-2026-114938)), fixes several bugs, and installs on macOS from a signed disk image. All SeaDAS 12 users should upgrade: install it over 12.0.0, and your settings and OCSSW are kept. See the [SeaDAS 12.1.0 Release Notes](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.1.0-Release-Notes).


Platform | Download | Download No-JRE | Install guide
--- | --- | --- | ---
Mac OS (.dmg) | [Download](https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_mac_aarch64_installer.dmg) | | [Installing SeaDAS on macOS](https://github.com/seadas/seadas-toolbox/blob/SEADAS-12.1.0-SNAP-14.0.1/docs/MACOS_INSTALL_GUIDE.md)
Linux | [Download](https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_linux64_installer.sh) | [Download No-JRE](https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_linux64_installer_no_bundled_jre.sh) | 
Windows | [Download](https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_windows64_installer.exe) | [Download No-JRE](https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/12.1.0/seadas_12.1.0_windows64_installer_no_bundled_jre.exe) | [SeaDAS on Windows](https://github.com/seadas/seadas-toolbox/blob/SEADAS-12.1.0-SNAP-14.0.1/docs/WINDOWS_USER_GUIDE.md)





> [!NOTE]
> * No-JRE: SeaDAS is available in both JRE-bundled and non-JRE installer formats. Users who prefer to rely on their own system installation of Java may download the non-JRE installers. Use Java 21.0.13.1 or later: older Java 21 releases have the security flaw above. For detailed setup instructions see [SeaDAS User Guide for Installers Without Bundled JRE](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-User-Guide-for-Installers-Without-Bundled-JRE)
> * Mac OS: the `.sh` installers are replaced by the signed and notarized `.dmg`, which installs SeaDAS.app. The science processors (OCSSW V2026.5) for Mac need macOS 26 or later, Homebrew packages and XQuartz; see the macOS install guide.



> [!WARNING]
> * Mac OS (Intel) is no longer supported.  SeaDAS 9.2.0 was the final version to support Intel-based Macs. The science processors (V2025.1) was the final supported version for Intel-based Macs.


## <img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> SeaDAS Toolbox 12.1.0 Plugin for SNAP
SeaDAS Toolbox can be installed directly into the SNAP software.  With this plugin you get all the SeaDAS processing tools and the SeaDAS Earthdata Cloud Tool.  However the core SNAP visualization tools will NOT be updated to use any the revisions included in the full SeaDAS application package.


> [!WARNING]
> The SeaDAS Toolbox Plugin is highly version specific and you must use the version which matches your SNAP version.  

SNAP Version | Download 
--- | --- 
SNAP 14.0.0 | Update SNAP to 14.0.2 first, then use the SNAP 14.0.2 plugin
SNAP 14.0.2 | [Download SeaDAS Toolbox](https://oceandata.sci.gsfc.nasa.gov/directdataaccess/SeaDAS/installer/12.1.0/seadas-toolbox-12.1.0-plugin-for-snap-14.0.2.zip)
