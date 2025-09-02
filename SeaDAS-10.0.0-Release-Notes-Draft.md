# UNDER CONSTRUCTION





# Release blurb for Software History webpage
TBD.   Uses JAVA 21


# Release Notes


>These release notes depict the primary changes which have occurred since the previous release (SeaDAS 9.2.0).



## Versioning
* SeaDAS 10.0.0 (containing SeaDAS Toolbox 10.0.0), released Sept 30, 2025. TBD





* SeaDAS Download:
  * Windows: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_windows64_installer.exe
  * Linux: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_linux64_installer.sh
  * Mac OS (Apple-Silicon): https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_mac_aarch64_installer.sh
  * Mac OS (Apple-Silicon): https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_mac_aarch64_installer.dmg
  * Mac OS (Intel): not available and no longer supported.  SeaDAS 9.2.0 was the final version to support Intel-based Macs. The science processors (V2025.1) was the final supported version for Intel-based Macs.


* Code Repositories:
  * https://github.com/seadas/seadas-toolbox/releases/tag/SEADAS-10.0.0 
  * https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-10.0.0
  * https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-10.0.0
  * https://github.com/senbox-org/optical-toolbox/releases/tag/SEADAS-10.0.0

* SNAP Integration:
  * SeaDAS 10.0.0 uses a modification of SNAP 12.0.1 




## Operating Systems and Platform

- Uses JAVA 21

> **Deprecation Notice:** SeaDAS 9.2.0 was the final version to support Intel-based Macs. All future Mac OS releases of SeaDAS will run only on Apple Silicon.


## SeaDAS Installer
>Modifications to the SeaDAS application installer.
* No modifications



## Earthdata-Cloud Tools
>Tools which use Earthdata cloud services.

* **OB_CLOUD Data Browser:** _A browser for the Ocean Biology OB.DAAC satellite data in the NASA Earthdata cloud.  This tool interfaces with the Harmony Search Service and leverages CMR (Common Metadata Repository) for granule-level metadata retrieval_ 
  * Features: 
    * Fixed issue where mouse hover gets slow and seemingly frozen (especially when poor network connection or slow website occurs).
    * Fixed issue where the preference field for ‘region’ does not get retained.

* **OB_CLOUD Subset Tool:** _Description (TBD)  This tool interfaces with the Harmony Search Service and leverages CMR (Common Metadata Repository) for granule-level metadata retrieval._ 
  * This is a new tool to SeaDAS 10.0.0
  * Features: 
    * feature entry (TBD)
    * feature entry (TBD)


## File Readers
>Modifications to the file readers.

* **File/Sensor Support:** _Support includes features such as reading a file, adding band groupings, flipping scene data, etc._ 
  * TBD files: (processing version V3) files now supported
  * Modification: TBD files now supported


* **SeaDAS File Readers Preferences Tool:** _This preferences tool enables the user to set default behavior regarding the how SeaDAS loads into its interface, the files produced by the NASA OB.DAAC and those produced by the SeaDAS-OCSSW Science Processors.
  * This tool is new to SeaDAS 10.0.0.
  * Flip options have been moved into this tool (previously in Flip Preferences).
  * Band Grouping options have been moved into this tool (previously in Band Grouping Preferences)
  * Valid Pixel Expression Significant Figures has been added.





## General Tools
>Modifications to the general tools.

* **Angular View Tool:** _This tool enables a plot of values across data at different angles (view angle, sensor zenith angle, sensor azimuth angle and scattering angle)._
  * Band groupings refined for PACE HARP2 and PACE SPEXone. sensors.
  * System performance further improved with bug fixes which will reduce the chance of freeze events. 
  * Progress information is displayed in the plot during processing.  This is especially useful in Cursor Mode where a progress monitor cannot be used.
  * Progress monitor refined to better track processing progress in Pins Mode.
  * Plot boundary fields added to help the user readily define a specific range of values for the x-axis and the y-axis.  
  * Preference page added to enable the user to predefine plot properties such as axis bounds and color.


* **Bathymetry Mask Tool:** _This tool create a bathymetry band and mask in a file._
  * Improved to help reduce occurrence of SeaDAS application freeze events.  


* **Color Bar Legend Tool:**  _This tool creates a legend of the color palette and it's corresponding data values._
  * Many new color schemes have been added to support PACE products.
  * Better handle null units with options in the preferences regarding how to display null units.
  

* **Color Manager Tool:** _This tool controls the color palette, along with its range and scaling, being applied to an image._
  * Many new color schemes have been added to support PACE products.


* **Image Animator Tool:** _This tool can create an animation of: scene images, Angular View plots and Spectrum View plots._  
  * Band groupings modified added for PACE HARP2 and PACE SPEXone.


* **Land Mask Tool:** _This tool creates a land band and mask in a file._
  * Improved to help reduce occurrence of SeaDAS application freeze events.  


* **Spectrum View Tool:** _This tool enables a plot of values across data at different wavelengths._
  * Band groupings refined for PACE HARP2 and PACE SPEXone sensors.
  * System performance further improved with bug fixes which will reduce the chance of freeze events. 
  * Progress information is displayed in the plot during processing.  This is especially useful in Cursor Mode where a progress monitor cannot be used.
  * Progress monitor refined to better track processing progress in Pins Mode.


* **Help:**
  * Fixed bug where the help "question mark" links in many of the tools did not work.
  * Fixed bug where the help links on the preferences tools did not work.

* **File Properties Editor:** 
  * Band grouping now better supports wildcard expressions.

* **Layer Editor:** 
  * Fixed bug where the Layer Editor tool gets out of sync with selected layer in Layer Manager
  * Band grouping now better supports wildcard expressions.

* **General GUI:** 
  * Fixed bug where the SeaDAS GUI would freezes when closing with files that are still open.
  * Mouse Zoom direction now matches in World Map, World View, and Image View tools.
  * Fixed bug which caused duplicate menu system entries of 'Tile Horozontally' and 'Tile Vertically'

* **Software & System Info GUI:** 
  * Added a progress monitor when opening since initialization can sometime take many seconds.







## Science Processors
> Modifications to the GUI support of the SeaDAS science processors (OCSSW)

* **Geolocate VIIRS GUI:** _This tool 'geolocate_viirs' does this TBD._
  * Fixed bug where ofile does not get auto-filled when selecting an ifile.

* **Geolocate Hawkeye GUI:** _This tool 'geolocate_hawkeye' does this TBD._
  * Fixed bug where ofile does not get auto-filled when selecting an ifile.

* **L1bextract OCI GUI:** _This tool 'l1bextract_oci' does this TBD._
  * This tool is new to SeaDAS 10.0.0

* **L2bin GUI:** _This tool 'l2bin' does this TBD._
  * Fixed bug where ifile selector goes unresponsive after reselecting an ifile.
  * Fixed bug where GUI reloads slowly when changing suite.
  * Fixed bug where the textfield ‘suite’ was not being autofilled with the value defined in the preferences.

* **L3bin GUI:** _This tool 'l3bin' does this TBD._
  * Fixed bug where ifile selector goes unresponsive after reselecting an ifile.
  * Fixed bug where ofile does not get auto-filled when selecting an ifile.

* **L3mapgen GUI:** _This tool 'l3mapgen' does this TBD._
  * Fixed bug where ifile selector goes unresponsive after reselecting an ifile.
  * Fixed bug where GUI reloads slowly when changing suite.
  * Fixed bug where the textfield ‘suite’ was not being autofilled with the value defined in the preferences.

* **MODIS GEO GUI:** _This tool 'modis_GEO' does this TBD._
  * Fixed bug where ofile does not get auto-filled when selecting an ifile.
  * Fixed bug where 'Update LUTS' button was not available.


* **MODIS L1B GUI:** _This tool 'modis_L1B' does this TBD._
  * Fixed bug where 'Update LUTS' button was not available.







## Known Issues (New)
> Highlights some new or newly identified known issues.
* General:
  * **Time Series Tool:** _This tool collocates a set of files and provides tools for analysis of time series._
    * This tool is currently unavailable as of SeaDAS 10.0.0.  This is due to the merge with SNAP 12.0, where this tool has compatibility issues.  We do hope to restore this tool in a future SeaDAS release.

* Science Processors:
  * **Specific to Mac OS:**  As of science processor OCSSW tag V2025.2 and later, SeaDAS must be launched from the command line in order to use the GUI for running the science processors.  Launching SeaDAS via mouse-click on the application icon will likely cause the processor code to fail.  This bug would apply to any SeaDAS version which tries to run V2025.2 or later.

## Known Issues (Recurring)
> Highlights some known issues and offers helpful hints for users encountering stumbling blocks
* General:
  * Open File/Product: 
    * Seems to not open a file if the directory has 400+ files with some of the files not being netCDF files.  
  * Layer Editor: 
    * Can get out of sync with selected layer in Layer Manager (user workaround: the layer editor still works, but it is one-layer click event behind, and the user can activate the desired layer by clicking another layer in Layer Manager) 
  * Band Selection:
    * Clicking a view window tab selects the view window as the active view, but does not auto-select the corresponding band as the active band.  This can lead to confusion when run band-based tools.  (user workaround: click the band in the File Manager will auto-select both the band and its view window and will avoid this issue).
  * System performance:
    * This is a concern with large files and the user should adjust the settings in the "Performance" preferences page which defaults VM to 8Gig.  But 8Gig virtual memory may not ideally be enough for some files, so if the user has a computer with sufficient RAM then this VM can be increased if needed.
* GPT:
  * gpt (graph processing tool) command line entries require full file path.
  * Coastline, Land and Water mask tool operator not available at gpt command line.
  * Bathymetry tool operator not available in gpt.



## Getting Started with SeaDAS
To get started see: [SeaDAS Download, Installation, and Run Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-and-Run-Instructions)



## SeaDAS General Overview
SeaDAS 10.0.0 is an open-source comprehensive software package for the processing, display, analysis, and quality control of remote-sensing Earth data. SeaDAS serves as the official distribution point of the NASA OBPG Science Software. The science processing component of SeaDAS applies the OBPG algorithms to satellite data in order to characterize and calibrate the data and generate science quality OBPG products. 

The SeaDAS 10 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Optical Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Optical Toolbox.


## SeaDAS Legacy Software Overview
* SeaDAS 9 series continued an integration with the ESA SNAP software (used JAVA 11)
* SeaDAS 8 series began an integration with the ESA SNAP software (used JAVA 8)
* SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
* SeaDAS 6 series was based on IDL and is no longer supported.
