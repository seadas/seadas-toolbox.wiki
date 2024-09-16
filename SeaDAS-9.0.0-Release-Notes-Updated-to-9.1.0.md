

## Versioning
* SeaDAS 9.0.0 (containing SeaDAS Toolbox 2.0.0) released April 11, 2024

  * Updates: SeaDAS 9.0.1 (containing SeaDAS Toolbox 2.0.0) released May 14, 2024
    * See below in section "Minor Release SeaDAS 9.0.1" for details.
  

  * Updates: SeaDAS 9.1.0 (containing SeaDAS Toolbox 2.1.0) released TBD
    * See below in section "Minor Release SeaDAS 9.1.0" for details.


* SeaDAS Download:
  * Windows: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.1.0_windows64_installer.exe
  * Mac OS: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.1.0_mac_installer.sh
  * Linux: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.1.0_linux64_installer.sh

* Code Repositories:
  * https://github.com/seadas/seadas-toolbox/releases/tag/SEADAS-9.1.0 
  * https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-9.1.0 
  * https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-9.1.0 
  * https://github.com/senbox-org/optical-toolbox/releases/tag/SEADAS-9.1.0 

* SNAP Integration:
  * SeaDAS 9.0.0 uses a modification of SNAP 10.x (Jan 5, 2024) development code.
  * SeaDAS 9.0.1 uses a modification of SNAP 11.x (Apr 30, 2024) development code.
  * SeaDAS 9.1.0 uses a modification of SNAP 11.x (Aug 8, 2024) development code.





## Minor Release SeaDAS 9.1.0
* Release Date: TBD

* **Earthdata-Cloud Tools**  _This new set of tools uses Earthdata cloud services_
  * Adds Harmony search tool.

* **SeaDAS Application Installer**
  * Automatically archives the ~/.seadas9 application data directory into ~/.seadas_archive.
  * Removes the "modify existing application" option.

* **Statistics:** 
  * Bug fix: Spreadsheet can now display rows for all bands in a file.
  * Spreadsheet now includes wavelength (for wavelength dependent bands).
  * Spreadsheet now includes view angle (for polarimeter instruments - can be enabled in the Preferences).

* **L2Gen GUI:** 
  * Bug fix: field "l2prod" now sorts wavelength dependent products correctly by wavelength.

* **File Reader:** 
  * For PACE OCI wavelength dependent products: the actual center-wavelength (floating-point value) is now read and displayed.  The integerized band name is retained.

* **Color Manager:** 
  * Preferences now supports setting value of UNIVERSAL and STANDARD palette.

* **Spectrum View:** 
  * Bug fix: improvements to progress monitor.

* **Mask Manager:** 
  * Minor reorganization of masks table.

* **Bathymetry Tool:** 
  * Modified to set units and description of the bathymetry, topography and elevation bands.

* **L1A File Reader:** 
  * Bug fix: supports SeaWiFS L1A files

* **Help:** 
  * Bug fix: fixed Menu link to point to SeaDAS help pages.


* **OCSSW Installer:** 
  * Bug fix: now correctly displays tags selector when launched from a Mac dock.

* **Version Checker:** 
  * Bug fix: no longer directs users to update center. SeaDAS updates should be done via a full download installation.
  * Version check message only displays if a new version is available.


* **Launcher Splash Image:** 
  * Minor revision.

* **Installer:** 
  * Improved update by retaining user custom auxilliary data (in ~/.seadas9) and archiving the rest (in ~/.seadas_archive).
  * Removed "Modify installation" step in installer.

* **SNAP Integration:** 
  * Uses a modification of SNAP 11.x (Aug 8, 2024) development code.

* **Performance/Memory:**
  * Modified GPT default virtual memory allocation to 8G



