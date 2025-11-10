




# snap-engine:

_________________________


Create the SNAP master branch at trunk fork of 13.x.
#### Create: SEADAS-master-13.0.0-2025-07-30 

1. `git checkout master`
1. `git pull`

Find commit at 13.x fork.

`git checkout 6ac91dd9cbccdd65eb92824e97249d5e1cf1af08 -b SEADAS-master-13.0.0-2025-07-30`

_________________________

Create new individual branches which merge the SNAP master with the previous version of the individual branches.


#### Create: SEADAS-band-group-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-band-group-13.0.0-2025-07-30`
1. `git merge SEADAS-band-group-12.0.0-2025-02-27`


#### Create: SEADAS-band-group-13.0.0-2025-07-30-branded (*)

1. `git checkout SEADAS-band-group-13.0.0-2025-07-30 -b SEADAS-band-group-13.0.0-2025-07-30-branded`
1. `git merge SEADAS-band-group-12.0.0-2025-02-27-branded`


#### Create: SEADAS-branding-13.0.0-2025-07-30
1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-branding-13.0.0-2025-07-30`
1. `git merge SEADAS-branding-12.0.0-2025-02-27`



#### Create: SEADAS-map-gridlines-13.0.0-2025-07-30 (* FUTURE)
1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-map-gridlines-13.0.0-2025-07-30`
1. `git merge SEADAS-map-gridlines-12.0.0-2025-02-27` (* FUTURE)


#### Create: SEADAS-layers-colors-zoom-13.0.0-2025-07-30 (*)
1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-layers-colors-zoom-13.0.0-2025-07-30`
1. `git merge SEADAS-layers-colors-zoom-12.0.0-2025-02-27`
1. `git merge SEADAS-map-gridlines-13.0.0-2025-07-30`


#### Create: SEADAS-layers-colors-zoom-13.0.0-2025-07-30-branded (*)

1. `git checkout SEADAS-layers-colors-zoom-13.0.0-2025-07-30 -b SEADAS-layers-colors-zoom-13.0.0-2025-07-30-branded`
1. `git merge SEADAS-layers-colors-zoom-12.0.0-2025-02-27-branded`



#### Create: SEADAS-layout-naming-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-layout-naming-13.0.0-2025-07-30`
1. `git merge SEADAS-layout-naming-12.0.0-2025-02-27`




#### Create: SEADAS-mask-defaults-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-mask-defaults-13.0.0-2025-07-30`
1. `git merge SEADAS-mask-defaults-12.0.0-2025-02-27`


#### Create: SEADAS-masking-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-masking-13.0.0-2025-07-30`
1. `git merge SEADAS-masking-12.0.0-2025-02-27`

#### Create: SEADAS-pixel-extraction-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-pixel-extraction-13.0.0-2025-07-30`
1. `git merge SEADAS-pixel-extraction-12.0.0-2025-02-27`

#### Create: SEADAS-reproject-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-reproject-13.0.0-2025-07-30`
1. `git merge SEADAS-reproject-12.0.0-2025-02-27`

#### Create: SEADAS-statistics-13.0.0-2025-07-30
1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-statistics-13.0.0-2025-07-30`
1. `git merge SEADAS-statistics-12.0.0-2025-02-27`

________________________

Create the merged branch (at the 13.x trunk).


#### Create: SEADAS-11.0.0-SNAP-13.0.0-2025-07-30
`git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-11.0.0-SNAP-13.0.0-2025-07-30`



Merge all the individual branches into "SEADAS-11.0.0-SNAP-13.0.0-2025-07-30".

1. `git merge SEADAS-band-group-12.0.0-2025-02-27-branded`
1. `git merge SEADAS-branding-12.0.0-2025-02-27`
1. `git merge SEADAS-layers-colors-zoom-12.0.0-2025-02-27-branded`
1. `git merge SEADAS-layout-naming-12.0.0-2025-02-27`
1. `git merge SEADAS-mask-defaults-12.0.0-2025-02-27`
1. `git merge SEADAS-masking-12.0.0-2025-02-27`
1. `git merge SEADAS-pixel-extraction-12.0.0-2025-02-27`
1. `git merge SEADAS-reproject-12.0.0-2025-02-27`
1. `git merge SEADAS-statistics-12.0.0-2025-02-27`




________________________

Example of later editing an unbranded branch (i.e. SEADAS-band-group-13.0.0-2025-07-30)
1. `git checkout SEADAS-band-group-13.0.0-2025-07-30-branded`
1. `git merge SEADAS-band-group-13.0.0-2025-07-30`

________________________

#### Create: SEADAS-11.0.0-SNAP-13.0.0

Checkout the latest tag as a local branch.
1. `git checkout 13.0.0`
1. `git pull`
1. `git checkout 13.0.0 -b SNAP-13.0.0-tag`

Merge trunk out to tag.

1. `git checkout SNAP-13.0.0-tag -b SEADAS-11.0.0-SNAP-13.0.0`
1. `git merge SEADAS-11.0.0-SNAP-13.0.0-2025-07-30`

________________________




# snap-desktop:

_________________________


Create the SNAP master branch at trunk fork of 13.x.
#### Create: SEADAS-master-13.0.0-2025-07-30 

1. `git checkout master`
1. `git pull`

Find commit at 13.x fork.

`git checkout 28499ddd241970b403ac8c5f18baf13cf96b2f41 -b SEADAS-master-13.0.0-2025-07-30`

_________________________

Create new individual branches which merge the SNAP master with the previous version of the individual branches.


#### Create: SEADAS-angular-NSIDC-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-angular-NSIDC-13.0.0-2025-07-30`
1. `git merge SEADAS-angular-NSIDC-12.0.0-2025-02-27`


#### Create: SEADAS-band-group-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-band-group-13.0.0-2025-07-30`
1. `git merge SEADAS-band-group-12.0.0-2025-02-27`


#### Create: SEADAS-branding-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-branding-13.0.0-2025-07-30`
1. `git merge SEADAS-branding-12.0.0-2025-02-27`


#### Create: SEADAS-color-palettes-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-color-palettes-13.0.0-2025-07-30`
1. `git merge SEADAS-color-palettes-12.0.0-2025-02-27`


#### Create: SEADAS-decimal-wavelengths-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-decimal-wavelengths-13.0.0-2025-07-30`
1. `git merge SEADAS-decimal-wavelengths-12.0.0-2025-02-27`


#### Create: SEADAS-layers-colors-zoom-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-layers-colors-zoom-13.0.0-2025-07-30`
1. `git merge SEADAS-layers-colors-zoom-12.0.0-2025-02-27`


#### Create: SEADAS-layers-colors-zoom-13.0.0-2025-07-30-branded

1. `git SEADAS-layers-colors-zoom-13.0.0-2025-07-30 -b SEADAS-layers-colors-zoom-13.0.0-2025-07-30-branded`
1. `git merge SEADAS-layers-colors-zoom-12.0.0-2025-02-27-branded`


#### Create: SEADAS-layout-naming-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-layout-naming-13.0.0-2025-07-30`
1. `git merge SEADAS-layout-naming-12.0.0-2025-02-27`


#### Create: SEADAS-reproject-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-reproject-13.0.0-2025-07-30`
1. `git merge SEADAS-reproject-12.0.0-2025-02-27`


#### Create: SEADAS-spectrum-view-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-spectrum-view-13.0.0-2025-07-30`
1. `git merge SEADAS-spectrum-view-12.0.0-2025-02-27`


#### Create: SEADAS-spectrum-view-13.0.0-2025-07-30-branded

1. `git checkout SEADAS-spectrum-view-13.0.0-2025-07-30 -b SEADAS-spectrum-view-13.0.0-2025-07-30-branded`
1. `git merge SEADAS-spectrum-view-13.0.0-2025-07-30-branded`



#### Create: SEADAS-statistics-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-statistics-13.0.0-2025-07-30`
1. `git merge SEADAS-statistics-12.0.0-2025-02-27`


#### Create: SEADAS-toolbar-icons-13.0.0-2025-07-30

1. `git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-toolbar-icons-13.0.0-2025-07-30`
1. `git merge SEADAS-toolbar-icons-12.0.0-2025-02-27`


________________________

Create the merged branch (at the 13.x trunk).


#### Create: SEADAS-11.0.0-SNAP-13.0.0-2025-07-30
`git checkout SEADAS-master-13.0.0-2025-07-30 -b SEADAS-11.0.0-SNAP-13.0.0-2025-07-30`



Merge all the individual branches into "SEADAS-11.0.0-SNAP-13.0.0-2025-07-30".

1. `git merge SEADAS-angular-NSIDC-13.0.0-2025-07-30`
1. `git merge SEADAS-band-group-13.0.0-2025-07-30`
1. `git merge SEADAS-branding-13.0.0-2025-07-30`
1. `git merge SEADAS-color-palettes-13.0.0-2025-07-30`
1. `git merge SEADAS-decimal-wavelengths-13.0.0-2025-07-30`
1. `git merge SEADAS-layers-colors-zoom-13.0.0-2025-07-30-branded`
1. `git merge SEADAS-layout-naming-13.0.0-2025-07-30`
1. `git merge SEADAS-reproject-13.0.0-2025-07-30`
1. `git merge SEADAS-spectrum-view-13.0.0-2025-07-30-branded`
1. `git merge SEADAS-statistics-13.0.0-2025-07-30`
1. `git merge SEADAS-toolbar-icons-13.0.0-2025-07-30`


________________________

#### Create: SEADAS-11.0.0-SNAP-13.0.0

Checkout the latest tag as a local branch.
1. `git checkout 13.0.0`
1. `git pull`
1. `git checkout 13.0.0 -b SNAP-13.0.0-tag`

Merge trunk out to tag.

1. `git checkout SNAP-13.0.0-tag -b SEADAS-11.0.0-SNAP-13.0.0`
1. `git merge SEADAS-11.0.0-SNAP-13.0.0-2025-07-30`

________________________
























# snap-desktop

## snap-desktop: Make a copied branch of latest release tag:
* `git checkout 9.0.4 -b SEADAS-8.4.0-SNAP-9.0.4`

## snap-desktop: Merge All Branches
* `git merge SEADAS-Branding-9.0.2`
* `git merge SEADAS-collocate-9.0.2`
* `git merge SEADAS-ColorBarLegend-9.0.0`
* `git merge SEADAS-ColorManipPalettes-9.0.0`
* `git merge SEADAS-ColorManipPreferences-9.0.0`
* `git merge SEADAS-ColorManipUserSchemes-9.0.0`
* `git merge SEADAS-LayoutNaming-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-Reproject-9.0.0`
* `git merge SEADAS-RGB-Profiles-9.0.0`
* `git merge SEADAS-Statistics-9.0.0`
* `git merge SEADAS-ToolbarIcons-9.0.0`
* `git merge SEADAS-VectorImport-GreyedOut-9.0.0`
* `git merge SEADAS-TimeSeries-9.0.0`
* `git merge SEADAS-angular-view-9.0.0`


# s3tbx

## s3tbx: Make a copied branch of latest release tag:
* `git checkout 9.0.3 -b SEADAS-8.4.0-S3TBX-9.0.3-SNAP-9.0.4`

## s3tbx: Merge All Branches
* `git merge SEADAS-Branding-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-seadas-reader-fixes-angular-9.0.0`
* `git merge SEADAS-sentinel3-reader-fixes-9.0.0`




# MASTER BRANCHES




# snap-engine



## snap-engine: Make a copied branch of latest release tag:
* `git checkout master -b SEADAS-8.x-SNAP-master`

## snap-engine: Merge All Branches
* `git merge SEADAS-Branding-9.0.0`
* `git merge SEADAS-collocate-master`
* `git merge SEADAS-ColorBarLegend-9.0.0`
* `git merge SEADAS-color-preferences-9.0.0`
* `git merge SEADAS-ColorManipUserSchemes-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-Reproject-9.0.0`
* `git merge SEADAS-Statistics-9.0.0`
* `git merge SEADAS-TimeSeries-9.0.0`
* `git merge SEADAS-angular-view-9.0.0`
* `git merge SEADAS-MOD_11_reader_fix-9.0.0`


# snap-desktop

## snap-desktop: Make a copied branch of latest release tag:
* `git checkout master -b SEADAS-8.x-SNAP-master`

## snap-desktop: Merge All Branches
* `git merge SEADAS-branding-master`
* `git merge SEADAS-collocate-master`
* `git merge SEADAS-ColorBarLegend-9.0.0`
* `git merge SEADAS-ColorManipPalettes-9.0.0`
* `git merge SEADAS-ColorManipPreferences-9.0.0`
* `git merge SEADAS-ColorManipUserSchemes-9.0.0`
* `git merge SEADAS-LayoutNaming-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-Reproject-9.0.0`
* `git merge SEADAS-RGB-Profiles-9.0.0`
* `git merge SEADAS-Statistics-9.0.0`
* `git merge SEADAS-ToolbarIcons-9.0.0`
* `git merge SEADAS-VectorImport-GreyedOut-9.0.0`
* `git merge SEADAS-TimeSeries-9.0.0`
* `git merge SEADAS-angular-view-9.0.0`


# s3tbx

## s3tbx: Make a copied branch of latest release tag:
* `git checkout master -b SEADAS-8.x-S3TBX-master-SNAP-master`

## s3tbx: Merge All Branches
* `git merge SEADAS-Branding-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-seadas-reader-fixes-angular-9.0.0`
* `git merge SEADAS-sentinel3-reader-fixes-9.0.0`

















Old
* `git merge SEADAS-HawkeyeL1aFix-9.0.0`
* `git merge SEADAS-L2QualityMasks-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-PACE-L1C-L1B-V8-9.0.0`


# OLDER NOTES

# snap-engine



## snap-engine: Make Base Branch (with commit before SNAP 9.0.0 versioning:

* `git checkout 9.0.0 -b 9.0.0-tag`
* `git log`
* `git checkout c0be089e407585f71a279e803c2b49c4b7d6ea82 -b SEADAS-master-9.0.0`


## snap-engine: Merge All Branches
* `git checkout SEADAS-master-9.0.0 -b SEADAS-8.3.0-SNAP-9.0.0-SNAPSHOT`
* `git merge SEADAS-Branding-9.0.0`
* `git merge SEADAS-Collocate-9.0.2`
* `git merge SEADAS-ColorBarLegend-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-Reproject-9.0.0`
* `git merge SEADAS-Statistics-9.0.0`
* `git merge SEADAS-TimeSeries-9.0.0`

## snap-engine: Merge to latest version
* `git checkout 9.0.1 -b 9.0.1-tag`
* `git checkout SEADAS-8.3.0-SNAP-9.0.0-SNAPSHOT -b SEADAS-8.3.0-SNAP-9.0.1`
* `git merge 9.0.1-tag`


# snap-desktop

## snap-desktop: Make Base Branch (with commit before SNAP 9.0.0 versioning:
* `git checkout 9.0.0 -b 9.0.0-tag`
* `git log`
* `git checkout 0e4840d16bf3ebf4ac5f2934f500715186ad4513 -b SEADAS-master-9.0.0`


## snap-desktop: Merge All Branches
* `git checkout SEADAS-master-9.0.0 -b SEADAS-8.3.0-SNAP-9.0.0-SNAPSHOT`
* `git merge SEADAS-Branding-9.0.0`
* `git merge SEADAS-Collocate-9.0.2`
* `git merge SEADAS-ColorBarLegend-9.0.0`
* `git merge SEADAS-ColorManipPalettes-9.0.0`
* `git merge SEADAS-ColorManipPreferences-9.0.0`
* `git merge SEADAS-LayoutNaming-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-Reproject-9.0.0`
* `git merge SEADAS-RGB-Profiles-9.0.0`
* `git merge SEADAS-Statistics-9.0.0`
* `git merge SEADAS-ToolbarIcons-9.0.0`
* `git merge SEADAS-VectorImport-GreyedOut-9.0.0`
* `git merge SEADAS-TimeSeries-9.0.0`

## snap-desktop: Merge to latest version
* `git checkout 9.0.1 -b 9.0.1-tag`
* `git checkout SEADAS-8.3.0-SNAP-9.0.0-SNAPSHOT -b SEADAS-8.3.0-SNAP-9.0.1`
* `git merge 9.0.1-tag`

# s3tbx

## s3tbx: Make Base Branch (with commit before SNAP 9.0.0 versioning:

* `git checkout 9.0.0 -b 9.0.0-tag`
* `git log`
* `git checkout c74dd67ebd9a359e7037bbcb63c03add22ab0127 -b SEADAS-master-9.0.0`

## s3tbx: Merge All Branches
* `git checkout SEADAS-master-9.0.0 -b SEADAS-8.3.0-S3TBX-9.0.0-SNAPSHOT`
* `git merge SEADAS-HawkeyeL1aFix-9.0.0`
* `git merge SEADAS-L2QualityMasks-9.0.0`
* `git merge SEADAS-NSIDC-9.0.0`
* `git merge SEADAS-PACE-L1C-L1B-V8-9.0.0`

## s3tbx: Merge to latest version
* `git checkout 9.0.2 -b 9.0.2-tag`
* `git checkout SEADAS-8.3.0-S3TBX-9.0.0-SNAPSHOT -b SEADAS-8.3.0-S3TBX-9.0.2`
* `git merge 9.0.2-tag`




# OLDER NOTES

##SNAP Branches Overview
  

### snap-engine:

Color Bar Layer:
* SEADAS-003-SNAP-8.0.2

Color Manipulation:
*   SEADAS-008f-SNAP-8.0.2
*   SEADAS-008f-SNAP-8.0.2-seadas-defaults

SeaDAS Branding:
*   SEADAS-Branding-SNAP-8.0.2

Help changes:
*  SEADAS-help-001-SNAP-8.0.2


### snap-desktop:

Color Bar Layer:
*  SEADAS-003-SNAP-8.0.2

Tool Bar Icon Shortcuts:
*  SEADAS-004-SNAP-8.0.2

Color Manipulation:
*  SEADAS-008f-SNAP-8.0.2

SeaDAS Branding:
*  SEADAS-Branding-SNAP-8.0.2

SeaDAS Default layout and numerical values/settings:
*  SEADAS-PackageDefaults-SNAP-8.0.2

Some Help mods:
*  SEADAS-help-001-SNAP-8.0.2



***

# Sample of possible branch merging for SeaDAS 8.0.1

### snap-engine:
1. Make branch from SNAP release tag
* git pull
* git checkout tags/8.0.3 -b "SNAP-8.0.3"
2. Update Branding branch
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-Branding-SNAP-8.0.3"
* git merge SEADAS-Branding-SNAP-8.0.2
3. Update Color Manipulation branch
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-008f-SNAP-8.0.3-seadas-defaults"
* git merge SEADAS-008f-SNAP-8.0.2-seadas-defaults
3b. Update Color Manipulation branch (SNAP Version)
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-008f-SNAP-8.0.3"
* git merge SEADAS-008f-SNAP-8.0.2
4. Create SEADAS branch and merge all branches
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-8.0.1"
* git merge SEADAS-Branding-SNAP-8.0.3
* git merge SEADAS-008f-SNAP-8.0.3-seadas-defaults

### snap-desktop:
1. Make branch from SNAP release tag
* git pull
* git checkout tags/8.0.3 -b "SNAP-8.0.3"
2. Update Branding branch
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-Branding-SNAP-8.0.3"
* git merge SEADAS-Branding-SNAP-8.0.2
3. Update Package Defaults branch
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-PackageDefaults-SNAP-8.0.3"
* git merge SEADAS-PackageDefaults-SNAP-8.0.2
4. Update Toolbar Icons branch
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-004-SNAP-8.0.3"
* git merge SEADAS-004-SNAP-8.0.2
5. Update Color Manipulation branch
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-008f-SNAP-8.0.3"
* git merge SEADAS-008f-SNAP-8.0.2
6. Create SEADAS branch and merge all branches
* git checkout SNAP-8.0.3
* git checkout -b "SEADAS-8.0.1"
* git merge SEADAS-Branding-SNAP-8.0.2
* git merge SEADAS-PackageDefaults-SNAP-8.0.2
* git merge SEADAS-004-SNAP-8.0.2
* git merge SEADAS-008f-SNAP-8.0.2

## Git Tags
1. Update local repository with new tags
git fetch --tags
2. Checkout out tag
git checkout tags/9.0.0 -b 9.0.0-tag

