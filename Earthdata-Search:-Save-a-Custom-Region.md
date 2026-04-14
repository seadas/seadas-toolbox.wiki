
<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" />  
This tutorial demonstrates how to create and save your own custom user region which will be selectable in the Region Selector of the Earthdata Cloud Browser.

`This tutorial is based on SeaDAS 11.0.0`


***

### Specific Objectives of this Demo: 

* Create a selectable region which spans the Arctic Circle from Iceland to Norway.
    * In the GUI (see below) the region "**Arctic Circle: Iceland-Norway**" will be available as a selectable region in the 'User Regions' selector.  
    * When the user selects this region it will auto-populate the '**North**', '**South**', '**West**' and '**East**' fields with the region's bounding box criteria.
* The specific bounds for this custom user region are:
    * North 70.0°N
    * South 60.0°N
    * West 25.0°W
    * East 10.0°E


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="821" height="348" alt="GreenlandNorwayGUI" src="https://github.com/user-attachments/assets/658f0f0e-2aa4-492d-aca8-bddff600456e" />


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="759" height="284" alt="GreenlandNorway" src="https://github.com/user-attachments/assets/07c0bf07-c870-4e46-bf04-1f362a3076fc" />









***

### Demo: 

### 1. Open the Earthdata Cloud Data Browser
Select '****Menu>Earthdata-Cloud>OB_CLOUD Data Browser****'.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="824" height="326" alt="Earthdata_Cloud_1" src="https://github.com/user-attachments/assets/e98a992f-354f-44e2-83e8-eb71408c0e7b" />




### 2. Enable the User Regions Selector
1. If the selector '****User Regions****' does not appear in the GUI, you can add it by going to the Preferences.
To open preferences select:

* (Mac, Linux): Menu>SeaDAS>Settings>Seadas-Toolbox>Earthdata-Cloud
* (Windows): Menu>Tools>Options>Seadas-Toolbox>Earthdata-Cloud

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="515" height="468" alt="Earthdata_Cloud_Pref" src="https://github.com/user-attachments/assets/6205ba12-3ade-4b36-9660-340b08634979" />


2. Check the box 'Include 'User Regions' selector'.
3. Click 'OK'

### 3. Close and Reopen the Earthdata Cloud Data Browser
Select '****Menu>Earthdata-Cloud>OB_CLOUD Data Browser****'.

1. Close and reopen the Earthdata Cloud Browser GUI and the 'User Regions' selector will now be enabled in the GUI.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="824" height="345" alt="Earthdata_Cloud_2b" src="https://github.com/user-attachments/assets/fc57e722-bc6c-4ed1-8a29-b4ef8ef0c47a" />

***



70.0°N, 60.0°N, 25.0°W, 10.0°E

Note May 19, 2025 is a good scene for PACE OCI


