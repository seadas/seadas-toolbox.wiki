Release Date: October 04, 2024

We are pleased to announce the release of SeaDAS 9.1.0.


Highlights of what's new to SeaDAS 9.1.0:
* Now retains user custom auxiliary data (in ~/.seadas9) and archives the rest (in ~/.seadas_archive).
* File/Sensor Support: Support includes features such as reading a file, adding band groupings, flipping scene data, etc.
* PACE OCI wavelength dependent products: the actual center-wavelength (floating-point value) is now read and displayed. The integerized band name is retained.
* Angular View Tool: By default only the band grouping tied to the currently selected band is selected.
* Bathymetry Mask Tool: Modified to set units and description of the bathymetry, topography and elevation bands.
* Color Manager Tool: Preferences now supports setting value of UNIVERSAL and STANDARD palette.
* Software & System Info:Added checks for Python including checking for installation of the Python requests module
Added a check for Earthdata login setup in the .netrc file
* Spectrum View Tool: By default only the band grouping tied to the currently selected band is selected.
* Statistics Tool: Spreadsheet now includes wavelength (for wavelength dependent bands).
Spreadsheet now includes view angle (for polarimeter instruments - can be enabled in the Preferences).
* Supports V2024.1 OCSSW release tag.

For more details, please visit https://seadas.gsfc.nasa.gov/release-notes/.
