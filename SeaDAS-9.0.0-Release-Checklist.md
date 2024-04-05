# ** THIS PAGE IS UNDER CONSTRUCTION **


## Versioning


* Edit this file 
https://seadas.gsfc.nasa.gov/downloads/SEADAS_TOOLBOX_VERSION.txt (which sets remote SeaDAS Toolbox version):

        2.0.0

* Edit this file 
https://seadas.gsfc.nasa.gov/downloads/VERSION.txt (which sets remote SeaDAS version):

        9.0.0


## SeaDAS Platform Installers

### Upload installers

On this page: https://seadas.gsfc.nasa.gov/downloads/ add the following links:

1. Add Link: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.0_windows64_installer.exe
2. Add Link: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.0_mac_installer.sh
3. Add Link: https://oceandata.sci.gsfc.nasa.gov/SeaDAS/installer/9.0.0/seadas_9.0.0_linux64_installer.sh

### Update installer instructions

1. Change this link:
    * To install and run SeaDAS, follow the instructions on [this page](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-8.x-Download,-Installation-and-Run-Instructions).
  * Point to new version independent link:
    * To install and run SeaDAS, follow the instructions on [this page](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-and-Run-Instructions).

2. Update this image: https://seadas.gsfc.nasa.gov/files/OCSSW_Location_2.png which is on this page https://seadas.gsfc.nasa.gov/downloads/

<img width="652" alt="OCSSW_Location_2" src="https://github.com/seadas/seadas-toolbox/assets/825620/dfeb924b-bf29-4f10-bdd7-539c1c00982b">




3. Update this image: https://seadas.gsfc.nasa.gov/files/install_ocssw_2.png which is on this page https://seadas.gsfc.nasa.gov/downloads/

<img width="748" alt="install_ocssw2" src="https://github.com/seadas/seadas-toolbox/assets/825620/7b00574b-0647-4c1f-a515-db6bc4f498fe">


## Update Main SeaDAS Page


Add following summary announcement to https://seadas.gsfc.nasa.gov 

            The latest version of SeaDAS is 9.0.0, which contains SeaDAS Toolbox (version 2.0.0).


## Release Notes

Update https://seadas.gsfc.nasa.gov/release-notes/ with the contents of
https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-9.0.0-Release-Notes.


## Release History

Add following brief announcement to https://seadas.gsfc.nasa.gov/history/

        SeaDAS 9.0.0 supports the visualization and analysis of PACE data (OCI, SPEXone, and HARP2) and supports the science processing of PACE OCI Data.  The Spectrum View tool and Angular View tools have been revised to handle the needs of analyzing PACE data with its abundance of spectral and angular based bands.  New tools refined (previously in Beta version) are: Angular View, Image Animator, Annotation Metadata, and the Soft Button user assignable feature.  Preferences pages and new fields have been added for many of the science processing tools.  Several new science processing tools have been added.  Visualization of level-2 files now is improved with a preference page which allows user configuration of mask colors and order as well as several configurable multi-flag composite masks.  Various other minor additions and bug fixes have been implemented. Mac OS Ventura and the Mac M1/M2 chip is supported.  Docker images are available to support processing on Windows. Supports V2024.0 OCSSW release tag



## Help Pages

* Update command line help for SeaDAS processors in GUI
* Update with 9.0.0 Help

https://seadas.gsfc.nasa.gov/help/


## Update Center

### MAYBE SKIP THIS SECTION
Update with 8.4.0 nbm files

* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/seadas-toolbox/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap-toolboxes/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap-supported-plugins/updates.xml.gz
* https://oceandata.sci.gsfc.nasa.gov/SeaDAS/updatecenter/8.0/snap-community-plugins/updates.xml.gz



## Announcements

* Add to announcements page (which probably should be a listing of all announcements including releases, new video tutorials, conferences, etc.

https://seadas.gsfc.nasa.gov/announcement/


## SeaDAS Toolbox Plugin

Update plugin to SeaDAS Toolbox 2.0.0

https://seadas.gsfc.nasa.gov/installers/snap-seadas-toolbox/



## Creating the GIT Repository Tags

### Tag links
* https://github.com/seadas/seadas-toolbox/releases/tag/2.0.0 
* https://github.com/senbox-org/snap-desktop/releases/tag/SEADAS-9.0.0 
* https://github.com/senbox-org/snap-engine/releases/tag/SEADAS-9.0.0 
* https://github.com/senbox-org/s3tbx/releases/tag/SEADAS-9.0.0 


### Tag commands

*  snap-engine, snap-desktop and optical-toolbox
branch SEADAS-9.0.0-SNAP-10.0.0-09-19-23
        
        git tag -a SEADAS-9.0.0 -m "Released in SeaDAS 9.0.0 Platform (modification of unreleased SNAP 10.x development code)"


* seadas-toolbox
branch master

        git tag -a 2.0.0 -m "Released in SeaDAS 9.0.0 Platform which implemented a modification of unreleased SNAP 10.x development code"
