Release Date: October 04, 2024

We are pleased to announce the release of SeaDAS 9.1.0.


Highlights of what's new to SeaDAS 9.1.0:
* Now retains user custom auxiliary data (in ~/.seadas9) and archives the rest (in ~/.seadas_archive).
* File/Sensor Support: Support includes features such as reading a file, adding band groupings, flipping scene data, etc.
Bug fix: SeaWiFS L1A files is now supported
PACE OCI wavelength dependent products: the actual center-wavelength (floating-point value) is now read and displayed. The integerized band name is retained
* Angular View Tool: This tool enables a plot of values across data at different view angles.

Bug fix: improvements to progress monitor.
By default only the band grouping tied to the currently selected band is selected.
* Annotation Metadata Tool: This tool enables adding metadata and custom annotations to a scene image.

Help pages - minor update
* Bathymetry Mask Tool: This tool creates a bathymetry band and mask in a file.

Modified to set units and description of the bathymetry, topography and elevation bands.
* Color Bar Legend Tool: This tool creates a legend of the color palette and it's corresponding data values.

Help pages - minor update
* Color Manager Tool: This tool controls the color palette, along with its range and scaling, being applied to an image.

Preferences now supports setting value of UNIVERSAL and STANDARD palette.

* Software & System Info: This GUI shows system environment and configurations which SeaDAS is using

Added checks for Python including checking for installation of the Python requests module
Added a check for Earthdata login setup in the .netrc file
* Spectrum View Tool: This tool enables a plot of values across data at different wavelengths.

Bug fix: improvements to progress monitor.
By default only the band grouping tied to the currently selected band is selected.
* Statistics Tool: This tool computes statistical information, including histogram plots, for any bands in a file.

Bug fix: Spreadsheet can now display rows for all bands in a file.
Spreadsheet now includes wavelength (for wavelength dependent bands).
Spreadsheet now includes view angle (for polarimeter instruments - can be enabled in the Preferences).

* Visualization and analysis of PACE data (OCI, SPEXone, and HARP2) is now supported.
* Science processing of PACE OCI Data is now supported.
* The Spectrum View tool and Angular View tools have been revised to handle the needs of analyzing PACE data with its abundance of spectral and angular based bands.
* New tools refined (previously in Beta version) are: Angular View, Image Animator, Annotation Metadata, and the Soft Button user assignable feature. 
* Preferences pages and new fields have been added for many of the science processing tools. 
* Several new science processing tools have been added. 
* Visualization of level-2 files now is improved with a preference page which allows user configuration of mask colors and order as well as several configurable multi-flag composite masks. 
* Various other minor additions and bug fixes have been implemented. 
* Mac OS Ventura and the Mac M1/M2 chip is supported. 
* Docker images are available to support processing on Windows.
* Supports V2024.1 OCSSW release tag.

For more details, please visit https://seadas.gsfc.nasa.gov/release-notes/.
