***

# Example 1: Aggregation with masking 
## Overview: 

#### Goal: Create a level-3 binned file and a level-3 mapped file of the “chlor_a” product from one or more source PACE-OCI level-2 files while applying full quality masking.


* Source PACE-OCI level-2 OC_BGC files:
<p align="center">
<img width="256" height="324" alt="image" src="https://github.com/user-attachments/assets/8be56414-8738-4ba3-a506-5b31a827a2a9" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="256" height="325" alt="image" src="https://github.com/user-attachments/assets/50854166-52bf-41d1-9ff0-c62dc2b12bc3" />
</p>

* Output level-3 mapped file (scene1, scene2)
 
<p align="center">
<img width="704" height="325" alt="image" src="https://github.com/user-attachments/assets/ecde9308-6bb9-4206-9179-0c8717578447" />

</p>

> [!NOTE]
> Input files used: 
> * PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc
> * PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc





## Workflow:

<p align="center">
<img width="833" height="432" alt="image" src="https://github.com/user-attachments/assets/192fa7da-008a-44e0-892b-0c7390522601" />
</p>

## To run from the command line

### Step 1: 

* Run the science processor `l2bin` (using `suite=CHL_SB` which applies full quality masking)

```
l2bin par=l2bin_chl_full_masking.par
```

* With text file `l2bin_chl_full_masking.par`:
```
ifile=l2files_BGC.txt	
ofile=PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc
suite=CHL_SB
prodtype=regional
l3bprod=chlor_a
resolution=1
rowgroup=2000
```

* And with text file `l2files_BGC.txt`:

```
PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc
PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc
```



## To run from the SeaDAS GUI

### Step 1: 

* Run the science processor `l2bin` (using `suite=CHL_SB` which applies full quality masking)


<img width="975" height="753" alt="l2bin_full_masking" src="https://github.com/user-attachments/assets/dca849b6-1235-4df1-b048-33bc269f564e" />





***

## Specific Objectives of this Demo: 

* In the **Earthdata Cloud Browser GUI** create a custom user region '**Arctic Circle: Iceland-Norway**' which will be available as a selectable region entry in the '**User Regions**' selector. 

* The specific bounds for this '**Arctic Circle: Iceland-Norway**' region are: 

    * North = 70.0°N
    * South = 60.0°N
    * West = 25.0°W
    * East = 10.0°E



<p align="center">
  <img width="488" height="175" src="https://github.com/user-attachments/assets/39e86b5d-dae8-43b1-b258-2eb04736cab7" />
</p>


$${\color{black}Arctic \space Circle: \space Iceland-Norway}$$

&nbsp;

<p align="center">
<img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector}$$

&nbsp;



> [!NOTE]
> When a region is selected with the '**User Regions**' or '**Preset Regions**' selector, it will auto-populate the '**North**', '**South**', '**West**' and '**East**' fields with the region's bounding box criteria.







***

## Demo Start: 



### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 1. Open the Earthdata Cloud Data Browser
1. Select '****Menu > Earthdata-Cloud > OB_CLOUD Data Browser****'.

2. If the selector '****User Regions****' does not appear in the **Earthdata Cloud GUI**, go to **Step 2** otherwise skip ahead to **Step 3**.



 
&nbsp;

<p align="center">
<img width="824" height="326" alt="Earthdata_Cloud_1" src="https://github.com/user-attachments/assets/e98a992f-354f-44e2-83e8-eb71408c0e7b" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector \space not \space included}$$

&nbsp;





### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 2. Add the User Regions Selector
1. To add the selector '****User Regions****' to the GUI, go to the **Earthdata Cloud Preferences GUI**.


    * (For **Mac, Linux**): Select '**Menu > SeaDAS > Settings > Seadas-Toolbox >Earthdata-Cloud**'.
    * (For **Windows**): Select '**Menu > Tools > Options > Seadas-Toolbox > Earthdata-Cloud**'.


2. Check the box '**Include 'User Regions' selector**'.
3. Click '**OK**'





&nbsp;

<p align="center">
<img width="515" height="468" alt="Earthdata_Cloud_Pref" src="https://github.com/user-attachments/assets/6205ba12-3ade-4b36-9660-340b08634979" />
</p>

$${\color{black}Earthdata \space Cloud \space Preferences \space GUI: \space include \space 'User \space Regions' \space selector}$$

&nbsp;


> [!NOTE]
> Preferences are applied when the Earthdata Cloud Data Browser GUI is opened.  So if your Earthdata Cloud Data Browser GUI is already opened, you will need to close it and reopen it in order for the 'User Regions' selector to appear.


&nbsp;







### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 3. Add the New Region to the 'User Regions' Selector
1. There is no GUI editor for adding and removing entries for the '**User Regions**' selector.  But this can be done manually by editing  the following file: '****~/.seadas/auxdata/regions/user_regions.txt****'. 

2. Add the following line to the file:
``Arctic Circle: Iceland-Norway = 70.0°N, 60.0°N, 25.0°W, 10.0°E``

    * The formatting is: `Name = North, South, West,  East` 
    * The coordinates can be space and/or comma delimited.


3. Save the file.  

&nbsp;

> [!WARNING]
> Make sure that your editor doesn't add any extra formatting to the file.  The file '****~/.seadas/auxdata/regions/user_regions.txt****' needs to remain a **plain text** file.

&nbsp;


### <img width="16" height="16" alt="*" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" /> Step 4. Close and Reopen the Earthdata Cloud Data Browser
1. To re-initialize the 'User Regions' selector you will need to close and reopen the **Earthdata Cloud Browser GUI**.


&nbsp;

<p align="center">
<img width="824" height="345" alt="Earthdata_Cloud_0" src="https://github.com/user-attachments/assets/b29d580c-fc72-44b9-a9a4-b9b5452b4020" />
</p>

$${\color{black}Earthdata \space Cloud \space GUI: \space with \space 'User \space Regions' \space selector \space not \space included}$$

&nbsp;



> [!TIP]
> After adding your region, verify it by selecting it in the GUI to see whether the fields '**North**', '**South**', '**West**' and '**East**' are correctly populated.  Be aware that these fields get converted to a signed decimal format.  So in example, an entry in the '****~/.seadas/auxdata/regions/user_regions.txt****' whose '**West**' component is '**77°30′00″W**' would appear in the '**West**' field as '**-77.5**'.





***


> Note May 19, 2025 is a good scene for PACE OCI


