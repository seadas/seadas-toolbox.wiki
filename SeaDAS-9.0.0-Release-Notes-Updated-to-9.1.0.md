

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

* **Earthdata-Cloud Tools**
>Modifications to add/improve platform dependent support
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
  * Big fix: improvements to progress monitor.

* **Mask Manager:** 
  * Minor reorganization of masks table.

* **Bathymetry Tool:** 
  * Modified to set units and description of the bathymetry, topography and elevation bands.

* **L1A File Reader:** 
  * Bug fix: supports SeaWiFS L1A files

* **Launcher Splash Image:** 
  * Minor revision.

* **SNAP Integration:** 
  * Uses a modification of SNAP 11.x (Aug 8, 2024) development code.

* **Performance/Memory:**
  * Modified GPT default virtual memory allocation to 8G



