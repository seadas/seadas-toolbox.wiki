# UNDER CONSTRUCTION


# Release blurb for Software History webpage
SeaDAS 8.3.9 is an emergency and temporary release only for Mac OS which enables SeaDAS to be run on Mac OS 13 (Ventura).   The latest Mac OS Ventura deprecated and stopped supporting some of SeaDAS's underlying Java and Netbeans software causing the SeaDAS GUI menu and GUI popups to no longer work in SeaDAS 8.3.0 and earlier.  SeaDAS 8.3.9 contains upgrades which fix this issue on Mac OS Ventura.  SeaDAS 8.3.9 does contain new tools and new features intended for the upcoming SeaDAS 8.4.0 which may not be complete.  It also contains help pages which have not been updated since SeaDAS 8.3.0.  SeaDAS 8.3.9 does not tie to a specific SNAP release version, but SeaDAS 8.4.0 is planned for release later this summer and will tie to SNAP 10 after it's release.





# Release Notes


>These release notes depict the primary changes which have occurred since the previous release (SeaDAS 8.3.9).

## Versioning
* Release Date: May 25, 2023
* SeaDAS Toolbox 1.3.0
* SeaDAS Platform 8.3.9 
  * Modification of ESA SNAP 9.0.3 
  * [View ESA SNAP release notes](https://senbox.atlassian.net/browse/SNAP-1570?jql=project%20%3D%20SNAP%20AND%20fixVersion%20in%20(9.0.0%2C%209.0.1%2C%209.0.2%2C%209.0.3))
* Sentinel-3 Toolbox (S3TBX) 9.0.3 
  * Modification of ESA S3TBX 9.0.3 
  * [View ESA S3TBX release notes](https://senbox.atlassian.net/browse/SIIITBX-429?filter=-4&jql=project%20%3D%20SIIITBX%20AND%20fixVersion%20in%20(9.0.0%2C%209.0.1%2C%209.0.2%2C%209.0.3))


## SeaDAS Toolbox 1.4.0
#### General


#### SeaDAS Processors (OCSSW)





#### Known Issues
* GPT:
  * Coastline, Land and Water mask tool operator not available at gpt command line
  * Bathymetry tool operator not available in gpt



## SeaDAS Platform 8.4.0

#### General


#### Tools
* Supports Mac OS Ventura and the Mac m1 chip.
* Image Animation Tool:
  * TBD
* Angular View Tool:
  * TBD
* Color Bar Legend Tool:
  * Title, Units, and Labels can be generated using a band lookup scheme
  * Title and Units supports some replacement variables such as wavelength, units and description contained with the band raster.
  * Title and Units support text formatting such as superscript and subscript
  * Legend placement on image can adapt of scene shape (vertical vs horizontal) based on a default scene image aspect ratio.  Scenes wider than an aspect of (TBD) will have the color bar legend placed horizontally below the image, otherwise the color bar legend will be placed vertically to the right on the scene image.   The default can be altered in the Preference for the Color Bar Legend 
  * Default legend placement is now outside image
  * Margins and spacing are fully adjustable
* Color Manipulation Tool
  * Reorganized and grouped the palettes within the color palette selector (TBD)
* Image Zoom
  * The default zoom when opening a band image will be slightly zoomed out to account for gridlines and color bar legend potentially being added.  This default can be altered in the Preferences for Image View.
  * Zooming behavior regarding the mouse wheel interaction has been reversed from earlier SeaDAS versions.  Now moving the mouse wheel forward results in zooming in.  This default can be altered in the Preferences for Image View.
* Gridlines (Graticules) Tool
  * Changed label orientation default to be in line with the axis to better allow room for the color bar legend default of its being placed outside the scene image.   This default can be set in the Preference for Map Gridlines.






#### Known Issues
* GPT
  * gpt (graph processing tool) command line entries require full file path




## Sentinel-3 Toolbox (S3TBX) 9.0.3 - (SeaDAS Modified)



#### Known Issues
* none 


## Getting Started with SeaDAS
To get started see: [SeaDAS 8.x Download, Installation, and Run Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-8.x-Download,-Installation-and-Run-Instructions)

## SNAP Users: Installing SeaDAS Toolbox
Please follow these [guidelines](https://seadas.gsfc.nasa.gov/installers/snap-seadas-toolbox/) to access and install the SeaDAS Toolbox




## SeaDAS General Overview

The SeaDAS 8 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Sentinel-3 Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Sentinel-3 Toolbox.
>_Note: SeaDAS 8 and onward is a significant modification over SeaDAS 7.5.3 regarding the core components and inner framework of the GUI. To get started see: SeaDAS 8.x Download, Installation, and Run Instructions_

## SeaDAS Legacy Software Overview

* SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
* SeaDAS 6 series was based on IDL and is no longer supported.
