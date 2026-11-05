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



### Step 2: 

* Run the science processor `l3mapgen`

```
l3mapgen par=l3mapgen_chl_full_masking.par
```

* With text file `l3mapgen_chl_full_masking.par`:
```
ifile=PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc
ofile=PACE_OCI.2025062620250626.L3m.DAY.chl_full_masking.nc
product=chlor_a
projection=platecarree
resolution=1km
num_cache=2000
```




## To run from the SeaDAS GUI

### Step 1: 

* Run the science processor `l2bin` (using `suite=CHL_SB` which applies full quality masking)


<img width="975" height="753" alt="l2bin_full_masking" src="https://github.com/user-attachments/assets/dca849b6-1235-4df1-b048-33bc269f564e" />


### Step 2: 

* Run the science processor `l3mapgen`

<img width="1131" height="856" alt="l3mapgen_full_masking" src="https://github.com/user-attachments/assets/44a48d9f-f8e3-44a0-9516-5d0be8a46e40" />



***



> [!TIP]
> After adding your region, verify it by selecting it in the GUI to see whether the fields '**North**', '**South**', '**West**' and '**East**' are correctly populated.  Be aware that these fields get converted to a signed decimal format.  So in example, an entry in the '****~/.seadas/auxdata/regions/user_regions.txt****' whose '**West**' component is '**77°30′00″W**' would appear in the '**West**' field as '**-77.5**'.


