

# Release blurb for Software History webpage
SeaDAS 9.0.0 supports the visualization and analysis of PACE data (OCI, SPEXone, and HARP2) and supports the science processing of PACE OCI Data.  The Spectrum View tool and Angular View tools have been revised to handle the needs of analyzing PACE data with its abundance of spectral and angular based bands.  New tools refined (previously in Beta version) are: Angular View, Image Animator, Annotation Metadata, and the Soft Button user assignable feature.  Preferences pages and new fields have been added for many of the science processing tools.  Several new science processing tools have been added.  Visualization of level-2 files now is improved with a preference page which allows user configuration of mask colors and order as well as several configurable multi-flag composite masks.  Various other minor additions and bug fixes have been implemented. Mac OS Ventura and the Mac M1/M2 chip is supported.  Docker images are available to support processing on Windows. Supports V2024.0 OCSSW release tag


# Release Notes


>These release notes depict the primary changes which have occurred since the previous release (SeaDAS 8.4.0).

## Versioning
* SeaDAS 9.0.0 (containing SeaDAS Toolbox 2.0.0) released April 11, 2024

  * Updates: SeaDAS 9.0.1 (containing SeaDAS Toolbox 2.0.0) released May 14, 2024
    * See below in section "Minor Release SeaDAS 9.0.1" for details.
  



* SeaDAS Download:
  * Windows: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.0_windows64_installer.exe
  * Mac OS: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.0_mac_installer.sh
  * Linux: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.0_linux64_installer.sh

* Code Repositories:
  * https://github.com/seadas/seadas-toolbox/releases/tag/SEADAS-9.0.0 
  * https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-9.0.0 
  * https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-9.0.0 
  * https://github.com/senbox-org/optical-toolbox/releases/tag/SEADAS-9.0.0 

* SNAP Integration:
  * SeaDAS 9.0.0 uses a modification of SNAP 10.x (Jan 5, 2024) development code.
  * SeaDAS 9.0.1 uses a modification of SNAP 11.x (Apr 30, 2024) development code.


## Operating Systems and Platform
>Modifications to add/improve platform dependent support
* Mac OS:
  * Mac OS Ventura support added.
  * Mac M1/M2 chip support added.
* **Docker:** _The tool provides capability of science processing operations on Windows._
  * Software & System Info works now
  * l2gen on OCI/OLI/OLCI/MSI works now


## SeaDAS Installer
>Modifications to the SeaDAS application installer.

  * Now retains user custom auxiliary data (in ~/.seadas9) and archives the rest (in ~/.seadas_archive).
  * Removed "Modify installation" step in installer.



## Earthdata-Cloud Tools
>New: Tools which use Earthdata cloud services

  * Adds Harmony search tool.


## File Readers
>Modifications to the file readers.

* **File/Sensor Support:** _Support includes features such as reading a file, adding band groupings, flipping scene data, etc._ 
  * Bug fix: SeaWiFS L1A files is now supported
  * PACE OCI wavelength dependent products: the actual center-wavelength (floating-point value) is now read and displayed.  The integerized band name is retained.



## General Tools
>Modifications to the general tools.



* **Annotation Metadata Tool:** _This tool enables adding metadata and custom annotations to a scene image._  
  * Help pages - minor update 


* **Bathymetry Mask Tool:** _This tool creates a bathymetry band and mask in a file._
  * Modified to set units and description of the bathymetry, topography and elevation bands.


* **Color Bar Legend Tool:**  _This tool creates a legend of the color palette and it's corresponding data values._
  * Help pages - minor update 
  

* **Color Manager Tool:** _This tool controls the color palette, along with its range and scaling, being applied to an image._
  * Preferences now supports setting value of UNIVERSAL and STANDARD palette.



* **Help:** 
  * Bug fix: fixed Menu link to point to SeaDAS help pages.


* **Launcher Splash Image:** 
  * Minor revision.


* **Mask Manager:** _This tool creates and manages masks._
  * Minor reorganization of masks table.


* **Performance/Memory:**
  * Modified GPT default virtual memory allocation to 8G


* **Spectrum View Tool:** _This tool enables a plot of values across data at different wavelengths._
  * Bug fix: improvements to progress monitor.


* **Statistics Tool:** _This tool computes statistical information, including histogram plots, for any bands in a file._
  * Bug fix: Spreadsheet can now display rows for all bands in a file.
  * Spreadsheet now includes wavelength (for wavelength dependent bands).
  * Spreadsheet now includes view angle (for polarimeter instruments - can be enabled in the Preferences).



* **Version Checker:** 
  * Bug fix: no longer directs users to update center. SeaDAS updates should be done via a full download installation.
  * Version check message only displays if a new version is available.




## Science Processors
> Modifications to the GUI support of the SeaDAS science processors (OCSSW)


* **OCSSW: Installer:** 
  * Bug fix: now correctly displays tags selector when launched from a Mac dock.


* **Georegion_gen:** _This tool creates a raster region mask file based on either a Shapefile or WKT file._
  * Bug fix: GUI support has been added.


* **L2Gen:** _This tool creates a level-2 file from an input level-1 file._
  * Bug fix: field "l2prod" now sorts wavelength dependent products correctly by wavelength.




## Minor Release SeaDAS 9.0.1
* Release Date: May 14, 2024

* **Application Launcher**
  * MacOS: SeaDAS Application now launches by clicking on SeaDAS app icon
* **Level-2 File Reader:** 
  * Level-2 flags and corresponding masks are now dynamically named from the value stored in the level-2 file metadata.
* **Level-3 File Reader:** 
  * 3D array products are now supported.
  * General map projections are now supported enabling use of tools such as Spectrum View tool.  Previously, only smi (plate carree) projection was supported.
* **Band Properties GUI:** 
  * "View Angle" field is only displayed for relevant missions (currently used only by PACE polarimeters)
* **SNAP Integration:** 
  * Uses SNAP development code dated April 30, 2024



## Known Issues
> Highlights some known issues or helpful hints to user stumbling blocks

* General
  * Layer Editor can get out of sync with selected layer in Layer Manager (user workaround: the layer editor still works, but it is one-layer click event behind, and the user can activate the desired layer by clicking another layer in Layer Manager) 
  * Clicking a view window tab selects the view window as the active view, but does not auto-select the corresponding band as the active band.  This can lead to confusion when run band-based tools.  (user workaround: click the band in the File Manager will auto-select both the band and its view window and will avoid this issue).

  * System performance is a concern with large files and the user should adjust the settings in the "Performance" preferences page which defaults VM to 8Gig.  But 8Gig virtual memory may not ideally be enough for some files, so if the user has a computer with sufficient RAM then this VM can be increased if needed.

* GPT
  * gpt (graph processing tool) command line entries require full file path.
  * Coastline, Land and Water mask tool operator not available at gpt command line.
  * Bathymetry tool operator not available in gpt.



## Getting Started with SeaDAS
To get started see: [SeaDAS Download, Installation, and Run Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-and-Run-Instructions)



## SeaDAS General Overview
SeaDAS 9.0.0 is an open-source comprehensive software package for the processing, display, analysis, and quality control of remote-sensing Earth data. SeaDAS serves as the official distribution point of the NASA OBPG Science Software. The science processing component of SeaDAS applies the OBPG algorithms to satellite data in order to characterize and calibrate the data and generate science quality OBPG products. 

The SeaDAS 9 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Optical Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Optical Toolbox.


## SeaDAS Legacy Software Overview
* SeaDAS 8 series began an integration with the ESA SNAP software.
* SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
* SeaDAS 6 series was based on IDL and is no longer supported.
