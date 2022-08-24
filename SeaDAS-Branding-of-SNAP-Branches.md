#

## snap-engine

1. Make a base branch on 9.0.0 (with commit before SNAP 9.0.0 versioning:

a. git checkout 9.0.0 -b 9.0.0-tag

b. git log

c. git checkout c0be089e407585f71a279e803c2b49c4b7d6ea82 -b SEADAS-master-9.0.0


2.  Make a branch for seadas version:
`git checkout SEADAS-master-9.0.0 -b SEADAS-8.3.0-SNAP-9.0.0-SNAPSHOT`

3. Merge all branches:
git merge SEADAS-Branding-9.0.0
git merge SEADAS-COLORBAR-LEGEND-9.0.0



# SNAP Branches Overview
  

## snap-engine
1  SEADAS-Branding-9.0.0

4  SEADAS-ColorManip-Preferences-9.0.0
*5  SEADAS-COLORBAR-LEGEND-9.0.0
6  SEADAS-Reproject-9.0.0

## snap-desktop
1  SEADAS-Branding-9.0.0
2  SEADAS-LAYOUT-NAMING-9.0.0
3  SEADAS-TOOLBAR_ICONS-9.0.0
4  SEADAS-ColorManip-9.0.0
4  SEADAS-ColorManip-Preferences-9.0.0
*5  SEADAS-COLORBAR-LEGEND-9.0.0
6  SEADAS-Reproject-9.0.0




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

