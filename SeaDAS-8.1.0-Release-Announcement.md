The SeaDAS development team is pleased to announce the release of SeaDAS 8.1.0 which contains SeaDAS Toolbox (version 1.1.0) and Sentinel-3 Toolbox (extends from version 8.0.3). 

Summary of Key Changes:
* Added full support for Hawkeye
* Added processing support for SGLI
* Added visualization support for generic 3D bands
* Bug fix: NASA OBDAAC distributed OLCI extract files now supported
* Bug fix: NASA OBDAAC distributed MERIS (R4) files now supported
* Bug fix: PACE L1B files can now be visualized
* Bug fix: MERRA2 can now be visualized
* Color Bar Layer: color bar can now be added to a scene view as a raster layer (includes preferences page)


Known Issues:
* gpt command line processing not yet supported
* geolocate_hawkeye GUI sometimes will have 2 geofile textfield input entries
* l2gen GUI will not support near infrared bands of rhot or rhos
* Color Bar Layer help pages not yet fully written


Itemized Changes by Platform and Toolboxes

1. SeaDAS Platform (Version 8.1.0):
>Extends from ESA's SNAP 8.0.3.  Since SeaDAS 8.0.0, the following has been added which is additionally not in SNAP 8.0.3:
* Color Bar Layer help pages not yet fully written
* Bug fix: MERRA2 can now be visualized

2. SeaDAS Toolbox (Version: 1.1.0):
>Modifications since SeaDAS Toolbox version 1.1.0
* Added full support for Hawkeye
* Added processing support for SGLI
* Bug fix: NASA OBDAAC distributed MERIS (R4) files now supported
SeaDAS Toolbox 1.1.0 release notes: https://seadas.gsfc.nasa.gov/help/release-notes/seadas-toolbox/1.1.0


3. Sentinel-3 Toolbox S3TBX (Version 8.0.3):
> Extends from ESA's S3TBX Version 8.0.3.  The following have been added to NASA's version of S3TBX which are not in ESA's S3TBX 8.0.3.  But these modifications are expected to be in ESA's S3TBX 9.0.0.
* Added visualization support for Hawkeye
* Added visualization support for generic 3D bands
* Bug fix: NASA OBDAAC distributed OLCI extract files can now be visualized in GUI
* Bug fix: NASA OBDAAC distributed MERIS (R4) files can now be visualized in GUI
* Bug fix: PACE L1B files can now be visualized in GUI









General SeaDAS Overview:

The SeaDAS 8 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Sentinel-3 Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Sentinel-3 Toolbox.
SeaDAS Platform


_Note: this is a significant modification over SeaDAS 7.5.3 regarding the core components and inner framework of the GUI. To get started see: SeaDAS 8.x Download, Installation, and Run Instructions_

    Version 8.1.0 (Beta) – (extends from SNAP 8.0.3)
    Graticules (Map Gridlines) Tool: major revision. (Implemented in SNAP 8.0.3)
    Color Manipulation Tool: major revision. (Estimated to be implemented in SNAP 9.0.0)
    Toolbar Arrangement: Arrangement of the toolbars slightly differs from SNAP.
    A few tools only available in the menu system have been added to the toolbars. (Not implemented in SNAP)
    SNAP 8.0.3 release notes: https://senbox.atlassian.net/browse/SNAP-1351?filter=-4&jql=project%20%3D%20SNAP%20AND%20fixVersion%20%3D%208.0.0
    SeaDAS Platform 8.1.0: release notes: https://seadas.gsfc.nasa.gov/help/release-notes/seadas-platform/8.1.0




SeaDAS Toolbox installation guide for SNAP users

Please follow the guidelines in the following link to access and install the SeaDAS Toolbox. https://seadas.gsfc.nasa.gov/installers/snap-seadas-toolbox/
Known Platform Issues

    Module update system not yet implemented (for new releases you will need to manually download software from website)
    Virtual Memory allocation custom settings not yet implemented.
    Color Bar layer not yet implemented.

Legacy Software Notes

    SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
    SeaDAS 6 series was based on IDL and is no longer supported.
