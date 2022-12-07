
# THIS FILE IS TBD AND NOT UP TO DATE

## Versioning


* Set remote SeaDAS Toolbox version
https://seadas.gsfc.nasa.gov/downloads/SEADAS_TOOLBOX_VERSION.txt

        1.3.0

* Set remote SeaDAS version
https://seadas.gsfc.nasa.gov/downloads/VERSION.txt

        8.3.0


## SeaDAS Platform Installers

### Upload installers

* https://seadas.gsfc.nasa.gov/downloads/

* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/8.3.0/seadas_8.3.0_windows64_installer.exe
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/8.3.0/seadas_8.3.0_mac_installer.sh
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/8.3.0/seadas_8.3.0_linux64_installer.sh


### Update ocssw images

Images TBD


## Update Main SeaDAS Page

https://seadas.gsfc.nasa.gov

            The latest version of SeaDAS is 8.3.0, which contains SeaDAS Toolbox (version 1.3.0) and Sentinel-3 Toolbox (version 9.0.3).


## Release Notes

* Update

https://seadas.gsfc.nasa.gov/release-notes/

see ...
https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-8.3.0-Release-Notes. (TBD)


## Release History

* Add entry for SeaDAS 8.3.0

https://seadas.gsfc.nasa.gov/history/

        Text TBD



## Help Pages

* Update with 8.3.0 Help

https://seadas.gsfc.nasa.gov/help/


## Update Center

### Update with 8.3.0 nbm files

* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/seadas-toolbox/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap-toolboxes/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap-supported-plugins/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap-community-plugins/updates.xml.gz



## Announcements

* Add to announcements page (which probably should be a listing of all announcements including releases, new video tutorials, conferences, etc.

https://seadas.gsfc.nasa.gov/announcement/


## SeaDAS Toolbox Plugin

Update plugin to SeaDAS Toolbox 1.3.0

https://seadas.gsfc.nasa.gov/installers/snap-seadas-toolbox/



## Creating the GIT Repository Tags (TBD on Versioning)

### Tag links
* https://github.com/seadas/seadas-toolbox/releases/tag/1.3.0 
* https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-8.3.0 
* https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-8.3.0 
* https://github.com/senbox-org/s3tbx/releases/tag/SEADAS-8.3.0 


### Tag commands

*  snap-engine and snap-desktop
branch SEADAS-8.3.0-SNAP-9.0.3
        
        GIT_COMMITTER_DATE="2022-03-23 13:00" git tag -a SEADAS-8.3.0 -m "Modification of SNAP 9.0.3 which is in SeaDAS 8.3.0 Platform"

* s3tbx
branch SEADAS-8.3.0-S3TBX-9.0.3-SNAP-9.0.3

        GIT_COMMITTER_DATE="2022-03-23 13:00" git tag -a SEADAS-8.3.0 -m "Modification of S3TBX 9.0.3 which is in SeaDAS 8.3.0 Platform"

* seadas-toolbox
branch SEADAS-8.3.0-seadas-toolbox-1.3.0-SNAP-9.0.3

        GIT_COMMITTER_DATE="2022-03-23 13:00" git tag -a 1.3.0 -m "Released in SeaDAS 8.3.0 Platform which implemented a modification of SNAP 9.0.3"
