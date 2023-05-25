

## Versioning


Do nothing here.


## SeaDAS Platform Installers

### Upload installers

On this page: https://seadas.gsfc.nasa.gov/downloads/:


Add Link: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/8.3.9/seadas_8.3.9_mac_installer.sh
Add some colorful text like "(Fixes Mac OS Ventura issue)"

Keep the old link in case pre-Ventura users want to use the solid 8.3.0 release:
https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/8.3.0/seadas_8.3.0_mac_installer.sh



### Update ocssw images

Do nothing here


## Update Main SeaDAS Page


Add following summary announcement to https://seadas.gsfc.nasa.gov 

            The latest version of SeaDAS is 8.3.0, which contains SeaDAS Toolbox (version 1.3.0) and Sentinel-3 Toolbox (version 9.0.3).


## Release Notes

Update https://seadas.gsfc.nasa.gov/release-notes/ with the contents of
https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-8.3.9-Release-Notes.


## Release History

Add following brief announcement to https://seadas.gsfc.nasa.gov/history/

SeaDAS 8.3.9 is an emergency and temporary release only for Mac OS which enables SeaDAS to be run on Mac OS 13 (Ventura). The latest Mac OS Ventura deprecated and stopped supporting some of SeaDAS's underlying Java and Netbeans software causing the SeaDAS GUI menu and popup tool windows to no longer work in SeaDAS 8.3.0 and in earlier versions of SeaDAS 8. SeaDAS 8.3.9 contains upgrades which fix this issue on Mac OS Ventura. SeaDAS 8.3.9 does contain new tools and new features intended for the upcoming SeaDAS 8.4.0 which may not be complete. It also contains help pages which have not been updated since SeaDAS 8.3.0. SeaDAS 8.3.9 does not tie to a specific SNAP release version, but SeaDAS 8.4.0 is planned for release later this summer and will tie to SNAP 10 after it's release.



## Help Pages

Do nothing here


## Update Center

Do nothing here



## Announcements

* Add to announcements page (which probably should be a listing of all announcements including releases, new video tutorials, conferences, etc.

https://seadas.gsfc.nasa.gov/announcement/ with the contents of

https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-8.3.9-Release-Announcement




## SeaDAS Toolbox Plugin

Update plugin to SeaDAS Toolbox 1.3.0

https://seadas.gsfc.nasa.gov/installers/snap-seadas-toolbox/



## Creating the GIT Repository Tags

### Tag links
* https://github.com/seadas/seadas-toolbox/releases/tag/1.3.0 
* https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-8.3.0 
* https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-8.3.0 
* https://github.com/senbox-org/s3tbx/releases/tag/SEADAS-8.3.0 


### Tag commands

*  snap-engine and snap-desktop
branch SEADAS-8.3.0-SNAP-9.0.3
        
        GIT_COMMITTER_DATE="2022-12-12 12:00" git tag -a SEADAS-8.3.0 -m "Modification of SNAP 9.0.3 which is in SeaDAS 8.3.0 Platform"

* s3tbx
branch SEADAS-8.3.0-S3TBX-9.0.3-SNAP-9.0.3

        GIT_COMMITTER_DATE="2022-12-12 12:00" git tag -a SEADAS-8.3.0 -m "Modification of S3TBX 9.0.3 which is in SeaDAS 8.3.0 Platform"

* seadas-toolbox
branch SEADAS-8.3.0-seadas-toolbox-1.3.0-SNAP-9.0.3

        GIT_COMMITTER_DATE="2022-12-12 12:00" git tag -a 1.3.0 -m "Released in SeaDAS 8.3.0 Platform which implemented a modification of SNAP 9.0.3"
