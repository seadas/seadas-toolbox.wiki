# ** THIS PAGE IS UNDER CONSTRUCTION **

# Release blurb for Software History webpage
SeaDAS 9.0.0 refines new tools (tools which were introduced in 8.4.0 in Beta form): Angular View, Image Animator (band images, angular view plots, spectrum view plots), Annotation Metadata Layer, and the Soft Button user assignable tool.  

more text TBD
 
Various other minor additions and bug fixes have been implemented. 

This version supports Mac OS Ventura and the Mac M1/M2 chip.  SeaDAS 9.0.0 uses a modification of unreleased versions of ESA SNAP 10.0.0 and ESA Optical Toolbox 10.0.0.



# Release Notes


>These release notes depict the primary changes which have occurred since the previous release (SeaDAS 8.4.0).

## Versioning
* Release Date: April ?, 2024
* SeaDAS Toolbox 2.0.0
* SeaDAS Platform 9.0.0 
  * Modification of ESA SNAP 10.0.0* (extends from unreleased SNAP development code dated Jan 5, 2024) 
* Optical Toolbox 10.0.0 
  * Modification of ESA Optical Toolbox 10.0.0*  (extends from unreleased SNAP development code dated Jan 5, 2024)



#### General
* Supports Mac OS Ventura and the Mac M1/M2 chip.


#### File Support

* File/Sensor Support
  * Supports OCI files (TBD: elaborate on levels/support)
  * Supports SPEXOne files (TBD: elaborate on levels/support)
  * Supports HARP2 L1C files (TBD: elaborate on levels/support)


#### General Tools



* Angular View Tool: This tool enables a plot of values across data at different angles (view angle, sensor zenith angle, sensor azimuth angle and scattering angle).
  * Refinements with minor bugs fixes and organization (previous version 8.4.0 was a Beta version of this tool)  
  * Band groupings added for PACE sensors
  * System performance improved with bug fixes which will reduce the chance of freeze events.  
  * Progress monitor added which will be helpful for the longer run durations of files containing a lot of angular bands  

* **Spectrum View Tool:** _This tool enables a plot of value across data at different wavelengths._
  * System performance improved with bug fixes which will reduce the chance of freeze events.  
  * Progress monitor added which will be helpful for the longer run durations of files containing a lot of spectral bands 
  * Plot boundary fields added to help the user readily define a specific range of values for the x-axis and the y-axis.  
  * Preference page added to enable the user to predefine plot properties such as axis bounds and color.

* Annotation Metadata Tool: This tool enables adding metadata and custom annotations to a scene image.  
  * Refinements with minor bugs fixes and organization (previous version 8.4.0 was a Beta version of this tool)  
  * RGB images can now be annotated.  

* Soft Button Tool: This tool enables multiple layer tools to be assigned to a single button.  For instance: with a single click the user can enable the Map Gridlines Layer, Color Bar Legend Layer, Annotation Metadata Layer, and turn on a list of their favorite masks.  This tool also enables setting the scene image zoom and position.
  * Refinements with minor bugs fixes and organization (previous version 8.4.0 was a Beta version of this tool)  
  * Image positioning and zoom is now supported.
  * Toggle behavior can now be applied simultaneously to all open band view windows.


* Image Animator Tool (refinement - introduced in SeaDAS 8.4.0 as a Beta version):
  * This tool can create an animation of band scene images, an animation of the Angular View plot and an animation of the Spectrum View plot.  These animations can be bound to user specified bands.
  * SeaDAS 9.0.0 refines this tool.  Specific band groupings of PACE HARP2 and PACE SPEXone have been added.
 
* Level-2 File Flag Masks
  * Level-2 flag masks are now fully configurable in preferences regarding color, transparency and sort order.  Default order is now alphabetical (with LAND being unique and place at the top of the layer stack).  Order is easily changeable to bit order within the preferences.
  * Level-2 Composite masks are now configurable in the preferences to conveniently provide the user with their own multi-mask composite.



* Color Bar Legend Tool (modification):
  * Minor reorganization of the layer editor (with some fields being moved to the preferences)
  * Enablement issue of the title and units fields is fixed in the layer editor
  

* Color Manager Tool (modification):
  * Performance issues in the colorbar image selector are improved by reducing the number of color palettes images to display in this selector (this is user configurable and all color palettes are available with the direct palette file selector tool).
  * CYAN color palette has been added

* RGB Image Tool:
  * A master "valid pixel expression" has been added to optionally override individual band level "valid pixel expressions".  Band level No-Data values are retained.
  * Color range can be now configured in the preferences to automatically be applied.
  * True Color RGB profiles added for PACE OCI


* Image Export:
  * Bug fixed where export of image to full size was sometimes off by one pixel 
  * Bug fixed where export of image view region was incorrectly allowing full resolution


* Image View:
  * Image zoom and image positioning can configured in the preferences to be applied when an image is opened. 
  * Layers can be configured in preferences to be automatically added when an image is opened.

* Land Mask Tool:
  * Refined to improve system performance in default run scenarios.  Now coastline masks are not automatically created unless user specified.

* Bathymetry Mask Tool:
  * Refined to improve system performance in default run scenarios.  Now topography and elevation bands are not automatically created unless user specified.


* No-Data Layer:
  * Preference added to specify whether or not pixels which do not contain geocoding are flagged as no data. 

* Statistics Tool:
  * ROI masking and flag masking are more clearly delineated, with all masks in the file now being available to both masking functions.






#### SeaDAS Processors (OCSSW)
* Adds GUI processing support for PACE OCI
* Georegion_Gen GUI added
* L2merge GUI added
* L3binmerge GUI added
* L2-Gen GUI: issue fixed where product selector only functioned for OC suite.   Supports PACE OCI.
* L2bin GUI: 
  * Revised format to give larger user-input textfields to certain parameters.
  * Fields added: area_weighting, composite_scheme, composite_prod and lat/lon fields.
  * Field "flaguse" textfield much wider.
  * Bug fix: Field "flaguse" now interacts correctly with its checkbox selector sub-component GUI
  * Preferences page added.
* L3mapgen GUI:
  * Revised format to give larger user-input textfields to certain parameters.
  * Fields added: num_cache
  * Preferences page added
* L3bin GUI:
  * Fields added: reduce_fac, composite_scheme and composite_prod






#### Known Issues
* GPT
  * gpt (graph processing tool) command line entries require full file path
* General
  * Layer Editor can get out of sync with selected layer in Layer Manager (user workaround: the layer editor still works, but it is one-layer click event behind, and the user can activate the desired layer by clicking another layer in Layer Manager) 
  * Clicking a view window tab selects the view window as the active view, but does not auto-select the corresponding band as the active band.  This can lead to confusion when run band-based tools.  (user workaround: click the band in the File Manager will auto-select both the band and its view window and will avoid this issue).

  * System performance is a concern with large files and the user should adjust the settings in the "Performance" preferences page which defaults VM to 8Gig.  But 8Gig virtual memory may not ideally be enough for some files, so if the user has a computer with sufficient RAM then this VM can be increased if needed.



#### Known Issues
* GPT:
  * Coastline, Land and Water mask tool operator not available at gpt command line
  * Bathymetry tool operator not available in gpt


#### Known Issues
* none 


## Getting Started with SeaDAS
To get started see: [SeaDAS 8.x Download, Installation, and Run Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-8.x-Download,-Installation-and-Run-Instructions)

## SNAP Users: Installing SeaDAS Toolbox
Please follow these [guidelines](https://seadas.gsfc.nasa.gov/installers/snap-seadas-toolbox/) to access and install the SeaDAS Toolbox




## SeaDAS General Overview

The SeaDAS 9 platform (an extension of the ESA SNAP platform) serves as an application platform to the NASA SeaDAS Toolbox and the ESA Sentinel-3 Toolbox. The core elements of NASA SeaDAS science processing (both command line and GUI-based) are contained within the SeaDAS ToolBox. The NASA satellite mission data file readers and the ESA processors for the Sentinel-3 missions are contained within the Sentinel-3 Toolbox.
>_Note: SeaDAS 8 and onward is a significant modification over SeaDAS 7.5.3 regarding the core components and inner framework of the GUI. To get started see: SeaDAS 8.x Download, Installation, and Run Instructions_

## SeaDAS Legacy Software Overview

* SeaDAS 7 series contained the NASA OBPG processors and the GUI is a variant of the BEAM software. This series culminated in version 7.5.3 and will no longer be revised. It won't use the latest NASA processors.
* SeaDAS 6 series was based on IDL and is no longer supported.
