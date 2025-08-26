# UNDER CONSTRUCTION





# Release blurb for Software History webpage
TBD


# Release Notes


>These release notes depict the primary changes which have occurred since the previous release (SeaDAS 9.2.0).



## Versioning
* SeaDAS 10.0.0 (containing SeaDAS Toolbox 10.0.0), released Sept 30, 2025. TBD





* SeaDAS Download:
  * Windows: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_windows64_installer.exe
  * Mac OS: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_mac_aarch64_installer.sh
  * Mac OS: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_mac_aarch64_installer.dmg
  * Linux: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/10.0.0/seadas_10.0.0_linux64_installer.sh


* Code Repositories:
  * https://github.com/seadas/seadas-toolbox/releases/tag/SEADAS-10.0.0 
  * https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-10.0.0
  * https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-10.0.0
  * https://github.com/senbox-org/optical-toolbox/releases/tag/SEADAS-10.0.0

* SNAP Integration:
  * SeaDAS 10.0.0 uses a modification of SNAP 12.0.1 




## Operating Systems and Platform
>Modifications for Platform-Specific Support  
- Separate SeaDAS installers are provided for Mac, Unix and Windows Intel-based and Apple-Silicon (“M”-chip) Macs:  
  - **Apple-Silicon Mac (seadas_10.0.0_mac_aarch64_installer.dmg & seadas_10.0.0_mac_aarch64_installer.sh)**  
  - **Linux (seadas_10.0.0_linux64_installer.sh)**  
  - **Windows (seadas_10.0.0_windows64_installer.exe)**  

> **Deprecation Notice:** SeaDAS 9.2.0 was the final version to support Intel-based Macs. All future releases will run only on Apple Silicon.


## SeaDAS Installer
>Modifications to the SeaDAS application installer.
* No modifications



## Earthdata-Cloud Tools
>Tools which use Earthdata cloud services.

* **OB_CLOUD Data Browser:** _A browser for the Ocean Biology OB.DAAC satellite data in the NASA Earthdata cloud.  This tool interfaces with the Harmony Search Service and leverages CMR (Common Metadata Repository) for granule-level metadata retrieval.  This is a new tool to SeaDAS 9.2.0_ 
  * Features: 
    * Fixed issue where mouse hover gets slow and seemingly frozen (especially when poor network connection or slow website occurs).
    * Fixed issue where the preference field for ‘region’ does not get retained.


TBD (see https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-9.2.0-Release-Notes for sample entry)
* **OB_CLOUD Subset Tool:** _Description (TBD)  This tool interfaces with the Harmony Search Service and leverages CMR (Common Metadata Repository) for granule-level metadata retrieval.  This is a new tool to SeaDAS 10.0.0_ 
  * Features: 
    * feature entry
    * feature entry


## File Readers
>Modifications to the file readers.

TBD (see https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-9.2.0-Release-Notes for sample entry)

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



 



## Science Processors
> Modifications to the GUI support of the SeaDAS science processors (OCSSW)
* **L2bin GUI:** 
  * Fields dependent on input file and suite are now auto-populated with default values.
  * Field "flaguse" has been improved: 
    * Configuration is based on the flags found in the metadata of the input level-2 file.
    * Supports the use of the logical complement of each of the flags.
  * Fields Added: output_wavelengths
  * Fields Removed: oformat and pversion
  * Layout was reorganized to better accommodate the fields.
  * Preferences Options:
    * Custom naming schemes for output file available
    * User can now store and load groupings of favorite settings.
    * User can force all values to be sent when run (the default is to only send non-default values).
* **L3bin GUI:** 
  * Several fields were added.
  * Layout was reorganized to better accommodate the fields.
  * Preferences Options:
    * Custom naming schemes for output file available
    * User can force all values to be sent when run (the default is to only send non-default values).
* **L3mapgen GUI:** 
  * Fields dependent on input file and suite are now auto-populated with default values.
  * Many fields were added.
  * Fields Removed: pversion and palette_dir
  * Layout was reorganized to better accommodate the fields.
  * Preferences Options:
    * Custom naming schemes for output file available
    * User can now store and load groupings of favorite projections.
    * User can force all values to be sent when run (the default is to only send non-default values).
    * User can optionally override projection 'smi' (default is to override 'smi' with 'platecarree')


Bug 1: Ifile selector goes unresponsive after reselecting an ifile.
Affects: all OCSSW processor GUIs (l2bin, l2gen, l3mapgen, etc. ):

Bug 2: ofile does not get autofilled for processors
Affects: OCSSW processor GUIs (modis_GEO, geolocate_viirs, geolocate_hawkeye, l3bin)

Bug 3: ‘Update LUTS’ button is missing
Affects: OCSSW processor GUIs (modis_GEO, modis_L1B)

Bug 4: GUI reloads slowly when changing suite. (takes roughly 2-3 seconds)
Affects: OCSSW processor GUIs (l2bin, l3mapgen)

Bug 5: field ‘suite’ is not autoloaded from preferences
Affects: OCSSW processor GUIs (l2bin, l3mapgen)





## Known Issues (New and Specific to SeaDAS 9.2.0)
> Highlights some known issues specific to SeaDAS 9.2.0 or offers helpful hints for users encountering stumbling blocks
* Science Processor GUIs:
    * modis_GEO: 
      * Does not auto-fill an output GEO file name, so the user will need to specify a name.  
    * modis_L1B: 
      * Does not auto-fill an input GEO file name, so the user will need to specify a name.
    * l2bin: 
      * Takes a couple seconds to load an ifile or change a suite (this is due to the improvement that it now auto-fills the form with mission/suite dependent defaults).  This is a big improvement in functionality, but time-efficiency will be addressed in a future release.
    * l3mapgen: 
      * Takes a couple seconds to load an ifile or change a suite (this is due to the improvement that it now auto-fills the form with mission/suite dependent defaults).  This is a big improvement in functionality, but time-efficiency will be addressed in a future release.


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
SeaDAS 9.2.0 is an open-source comprehensive software package for the processing, display, analysis, and quality control of remote-sensing Earth data. SeaDAS serves as the official distribution point of the NASA OBPG Science Software. The science processing component of SeaDAS applies the OBPG algorithms to satellite data in order to characterize and calibrate the data and generate science quality OBPG products. 

The SeaDAS 9 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Optical Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Optical Toolbox.


## SeaDAS Legacy Software Overview
* SeaDAS 8 series began an integration with the ESA SNAP software.
* SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
* SeaDAS 6 series was based on IDL and is no longer supported.
