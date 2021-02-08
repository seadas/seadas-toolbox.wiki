# SNAP Branches 
  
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

# Sample of branch merging for SeaDAS 8.0.1

### snap-engine:
* git checkout tags/8.0.2 -b SEADAS-8.0.2
* git merge SEADAS-008f-SNAP-8.0.2-seadas-defaults
* git merge SEADAS-Branding-SNAP-8.0.2

### snap-desktop:
* git checkout tags/8.0.2 -b SEADAS-8.0.2
* git merge SEADAS-004-SNAP-8.0.2
* git merge SEADAS-008f-SNAP-8.0.2
* git merge SEADAS-Branding-SNAP-8.0.2
* git merge SEADAS-PackageDefaults-SNAP-8.0.2