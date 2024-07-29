

## Versioning
* SeaDAS 9.0.0 (containing SeaDAS Toolbox 2.0.0) released April 11, 2024

  * Updates: SeaDAS 9.0.1 (containing SeaDAS Toolbox 2.0.0) released May 14, 2024
    * See below in section "Minor Release SeaDAS 9.0.1" for details.
  
  * Updates: SeaDAS 9.0.2 (containing SeaDAS Toolbox 2.0.0) released TBD
    * See below in section "Minor Release SeaDAS 9.0.2" for details.

* SeaDAS Download:
  * Windows: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.2_windows64_installer.exe
  * Mac OS: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.2_mac_installer.dmg
  * Mac OS (alternate): https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.2_mac_installer.sh
  * Linux: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.2_linux64_installer.sh

* Code Repositories:
  * https://github.com/seadas/seadas-toolbox/releases/tag/SEADAS-9.0.2
  * https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-9.0.2 
  * https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-9.0.2 
  * https://github.com/senbox-org/optical-toolbox/releases/tag/SEADAS-9.0.2 

* SNAP Integration:
  * SeaDAS 9.0.0 uses a modification of SNAP 10.x (Jan 5, 2024) development code.
  * SeaDAS 9.0.1 uses a modification of SNAP 11.x (Apr 30, 2024) development code.
  * SeaDAS 9.0.2 uses a modification of SNAP 11.x (Apr 30, 2024) development code.





## Minor Release SeaDAS 9.0.2
* Release Date: TBD

* **Application Launcher**
  * Revised launcher splash image
* **SeaDAS Reader:** 
  * Uses actual center wavelengths for PACE OCI files instead of the short name version.
* **L2Gen GUI:** 
  * The wavelength dependent products no longer get incorrectly sorted.
* **Statistics:** 
  * Added "wavelength" field to the statistics spreadsheet.
  * Fixed bug where not all rows of statistics spreadsheet get created if a large amount of bands were selected.




