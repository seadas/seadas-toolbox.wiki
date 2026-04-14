
<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" />  
This tutorial demonstrates how to create and save your own custom user region which will be selectable in the Region Selector of the Earthdata Cloud Browser.

`This tutorial is based on SeaDAS 11.0.0`

Note May 19, 2025 is a good scene for PACE OCI

***

### Demo Specific Objective: 

* Create a selectable region which spans the Arctic Circle from Iceland to Norway.
* The specific bounds for this region will be:
    * North 70.0°N
    * South 60.0°N
    * West 25.0°W
    * East 10.0°E


<img width="759" height="284" alt="GreenlandNorway" src="https://github.com/user-attachments/assets/07c0bf07-c870-4e46-bf04-1f362a3076fc" />

* In the GUI (see below) the region "**Arctic Circle: Iceland-Norway**" will be available as a selectable region in the 'User Regions' selector.  When the user selects this region it will auto-populate the '**North**', '**South**', '**West**' and '**East**' fields with the region's bounding box criteria.

<img width="821" height="348" alt="GreenlandNorwayGUI" src="https://github.com/user-attachments/assets/658f0f0e-2aa4-492d-aca8-bddff600456e" />






70.0°N, 60.0°N, 25.0°W, 10.0°E


***

### 1. Download the SeaDAS-Toolbox Plugin
1. * Download the file '**seadas-toolbox-11.0.0-plugin.zip**' which is located at [https://www.earthdata.nasa.gov/data/tools/seadas/installers-source-code](https://www.earthdata.nasa.gov/data/tools/seadas/installers-source-code)