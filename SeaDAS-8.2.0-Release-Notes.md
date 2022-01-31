The SeaDAS development team is pleased to announce the SeaDAS 8.2.0 release.  To get started see: [SeaDAS 8.x Download, Installation, and Run Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-8.x-Download,-Installation-and-Run-Instructions)

>These release notes depict the primary changes which have occurred since the previous SeaDAS 8.1.0 release.

## Versioning
* SeaDAS Toolbox 1.2.0
* SeaDAS Platform 8.2.0 (a modification of ESA SNAP 8.0.9)
* Sentinel-3 Toolbox 8.0.4 (a modification of ESA S3TBX 8.0.4)








## SeaDAS Toolbox 1.2.0
#### General
* New: SeaDAS Toolbox preferences page added
* Modification: System Information GUI modified and cleaned up

#### SeaDAS-OCSSW 
* New: mapgen processer (replaces l1mapgen and l2mapgen)
* Modification: multilevel_processor script major revision
* Bug fix: multilevel_processor can now read list input files.
* Removal: processors l1mapgen, l2mapgen and smigen removed from multilevel_processor

#### SeaDAS-OCSSW GUI
* New: OCSSW tags are monitored for new releases
* New: l2gen GUI shortcuts can be enabled/disabled in preferences
* New: mapgen processer
* Modification: multilevel_processor GUI layout and functionality revised
* Bug fix: l2gen GUI now supports near infrared bands of some products (i.e. rhot, rhos, ...)

#### Known Issues
* Coastline, Land and Water mask tool operator not available at gpt command line
* Bathymetry tool operator not available in gpt
* Extractor GUI doesn't allow user to specify a custom ofile name



## SeaDAS Platform 8.2.0
>Extends from ESA SNAP 8.0.9: [release notes](https://senbox.atlassian.net/browse/SNAP-1489?jql=project%20%3D%20SNAP%20AND%20fixVersion%20in%20(8.0.4%2C%208.0.5%2C%208.0.6%2C%208.0.7%2C%208.0.8%2C%208.0.9)) for ESA SNAP 8.0.4 - SNAP 8.0.9

* New: gpt (graph processing tool) now supported
* New: Color Bar Layer help page added
* Modification: Color Bar Layer has preferences modifications and minor functionality fixes
* Modification: Configuration initialization file "snap.properties" now implemented
* Modification: Color Manipulation Tool has preferences added to initialization file "snap.properties"
* Modification: collocation tool modification of variable names
* Bug fix: Virtual memory allocation can now be set
>View [release notes](https://senbox.atlassian.net/browse/SNAP-1489?jql=project%20%3D%20SNAP%20AND%20fixVersion%20in%20(8.0.4%2C%208.0.5%2C%208.0.6%2C%208.0.7%2C%208.0.8%2C%208.0.9)) for ESA SNAP 8.0.4 - SNAP 8.0.9

#### Known Issues
* gpt (graph processing tool) command line entries require full file path
* Statistics Tool does not contain the functionality of SeaDAS 7.5.3



## Sentinel-3 Toolbox S3TBX 8.0.4
> Extends from ESA S3TBX Version 8.0.4.
* Modification: LANDSAT OLI collection 2 now supported
* Bug fix: reads meris L2 files with bad nav lines
* Bug fix: reads PACE data correctly (Not flipping east west)
* Bug fix: reads a special type of Hawkeye L1A file
* Bug fix: reads HICO L1B files

> View [release notes](https://senbox.atlassian.net/browse/SIIITBX-377?filter=-4&jql=project%20%3D%20SIIITBX%20AND%20fixVersion%20%3D%208.0.2) for ESA S3TBX 8.0.4


## SeaDAS Platform 8.2.0 Known Issues
* gpt (graph processing tool) command line entries require full file path
* Statistics Tool does not contain the functionality of SeaDAS 7.5.3

## SeaDAS Toolbox 1.2.0 Known Issues
* Coastline, Land and Water mask tool operator not available at gpt command line
* Bathymetry tool operator not available in gpt
* Extractor GUI doesn't allow user to specify a custom ofile name


## SeaDAS Toolbox installation guide for SNAP users
Please follow these [guidelines](https://seadas.gsfc.nasa.gov/installers/snap-seadas-toolbox/) to access and install the SeaDAS Toolbox




## General SeaDAS Overview

The SeaDAS 8 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Sentinel-3 Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Sentinel-3 Toolbox.
SeaDAS Platform
>_Note: SeaDAS 8 and onward is a significant modification over SeaDAS 7.5.3 regarding the core components and inner framework of the GUI. To get started see: SeaDAS 8.x Download, Installation, and Run Instructions_

## Legacy Software Notes

* SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
* SeaDAS 6 series was based on IDL and is no longer supported.
