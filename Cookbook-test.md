***

# Example 1: Aggregation with full masking 
## Overview: 

**Goal:** Create a level-3 binned file and a level-3 mapped file of the “chlor_a” product from one or more source PACE-OCI level-2 files while applying full quality masking.


**Input:** Two PACE-OCI level-2 OC_BGC files ("chlor_a" product is shown in images).
<p align="center">
<img width="256" height="324" alt="image" src="https://github.com/user-attachments/assets/8be56414-8738-4ba3-a506-5b31a827a2a9" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="256" height="325" alt="image" src="https://github.com/user-attachments/assets/50854166-52bf-41d1-9ff0-c62dc2b12bc3" />
</p>

**Output:** A level-3 binned file and a level-3 mapped file ("chlor_a" product is shown in image):
 
<p align="center">
<img width="704" height="325" alt="image" src="https://github.com/user-attachments/assets/ecde9308-6bb9-4206-9179-0c8717578447" />

</p>

> [!NOTE]
> * It can be observed in this case, that a lot of data of the Black Sea (that was originally in the level-2 files, has been masked out in the output level-3 binned file, and consequently the level-3 mapped image.  This is due to full science quality masking.  Relaxing the masks used can better retain the original data if that is desired.





## Workflow:

<p align="center">
<img width="833" height="432" alt="image" src="https://github.com/user-attachments/assets/192fa7da-008a-44e0-892b-0c7390522601" />
</p>

## To run from the command line

### Step 0:

Create a text-based file containing all input level-2 file names.

Contents of text-based file `l2files_BGC.txt`:

```
[full_path_to_file]PACE_OCI.20250626T084848.L2.OC_BGC.V3_2.nc
[full_path_to_file]PACE_OCI.20250626T102709.L2.OC_BGC.V3_2.nc
```

> [!CAUTION] 
> * You should in general always use the full path name to the file.  However, using just the file name without the path will work provided you run this at the command line from the same directory as the input files.




### Step 1: 

Run the science processor `l2bin` (using `suite=CHL_SB` which applies full quality masking).

Command:
```
l2bin par=l2bin_chl_full_masking.par
```

Contents of text-based file `l2bin_chl_full_masking.par`:
```
ifile=l2files_BGC.txt	
ofile=PACE_OCI.2025062620250626.L3b.DAY.chl_full_masking.nc
suite=CHL_SB
prodtype=regional
l3bprod=chlor_a
resolution=1
rowgroup=2000
```




### Step 2: 

Run the science processor `l3mapgen` to create a level-3 mapped image of the level-3 binned file.

Command:
```
l3mapgen par=l3mapgen_chl_full_masking.par
```

Contents of text-based file `l3mapgen_chl_full_masking.par`:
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


<img alt="l2bin_full_masking" src="https://github.com/user-attachments/assets/dca849b6-1235-4df1-b048-33bc269f564e" />


### Step 2: 

* Run the science processor `l3mapgen`

<img alt="l3mapgen_full_masking" src="https://github.com/user-attachments/assets/44a48d9f-f8e3-44a0-9516-5d0be8a46e40" />



***

> [!NOTE]
> * STEP 1:
>   * You may alternatively define all parameters and not include the suite. 
>   * Setting suite=CHL_SB causes the default value of the parameter “l3bprod” to become “chlor_a” and the default value of the parameter “flaguse” to be set for a full set of quality flags.  Any parameters can be modified to override the suite default values by explicitly setting them.
>   * The parameter “rowgroup” is increased over the smaller default to improve performance when run at high resolution for many files.
>
> * STEP 2:
>   * The parameter “num_cache” is increased over the smaller default to improve performance when run for many files at high resolution.
>   * The parameter “product” may be left blank, as a blank entry will map all products in the binned file.


> [!TIP]
> TBD


