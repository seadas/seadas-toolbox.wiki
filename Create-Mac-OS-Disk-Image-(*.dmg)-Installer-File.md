
All the following commands are to be done in a terminal window.

### 1. Create Empty 'installer' Directory
In a terminal window, create an empty directory.  For this example, we'll call the directory '**installer**', but the actual name doesn't matter.

     mkdir installer


### 2. Put SeaDAS Installer Script File into 'installer' Directory
Put installer '**seadas_[VERSION]_mac_aarch64_installer.sh**' file inside the empty '**installer**' directory.  
Note: the '**installer**' directory needs to contain only the installer file '**seadas_[VERSION]_mac_aarch64_installer.sh**' and no other files.

### 3. Go to 'installer' Directory
At terminal window, 'cd' into the empty directory which contains the installer '**seadas_[VERSION]_mac_aarch64_installer.sh**' file.

     cd installer


### 4. Remove Installer Script File's Extension
Rename '**seadas_[VERSION]_mac_aarch64_installer.sh**' file removing the '**sh**' extension.

      mv seadas_11.0.0_mac_aarch64_installer.sh  seadas_11.0.0_mac_aarch64_installer


### 5. Make Installer Script File Executable
Change permissions on the installer to make it executable.

      chmod +x seadas_11.0.0_mac_aarch64_installer

### 6. Create Application '.app' Directory
Create directory for the Mac app.  This directory name must precisely match the installer script file name with the extension '.app' added to it.
      mkdir seadas_11.0.0_mac_aarch64_installer.app

### 7. Move Installer Executable into App Directory
      mv seadas_11.0.0_mac_aarch64_installer seadas_11.0.0_mac_aarch64_installer.app






[Skip to content](https://github.com/seadas/seadas-toolbox/wiki/Videos-%28SeaDAS-Tutorial-Series%3A-Level-2-Flags%29/_edit#start-of-content)
[seadas](https://github.com/seadas)
[seadas-toolbox](https://github.com/seadas/seadas-toolbox)
Repository navigation
[Code](https://github.com/seadas/seadas-toolbox)
Issues
1
 (1)
Pull requests
4
 (4)
[Actions](https://github.com/seadas/seadas-toolbox/actions)
[Projects](https://github.com/seadas/seadas-toolbox/projects)
[Wiki](https://github.com/seadas/seadas-toolbox/wiki)
Security and quality
3
 (3)
[Insights](https://github.com/seadas/seadas-toolbox/pulse)
[Settings](https://github.com/seadas/seadas-toolbox/settings)
Editing Videos (SeaDAS Tutorial Series: Level 2 Flags)
 
 
Videos (SeaDAS Tutorial Series: Level 2 Flags)
Write
Preview
    Edit mode: 
Markdown
src/l2gen/setflags_l2.c


        if (l2rec->chl[ip] == BAD_FLT)
            l1rec->flags[ip] |= CHLFAIL;

        else if (l2rec->chl[ip] > CHL_MAX || l2rec->chl[ip] < CHL_MIN)
            l1rec->flags[ip] |= CHLWARN;


SeaDAS Reader (java)
                flagCoding.addFlag("CHLWARN", 0x200000, "Chlorophyll out-of-bounds (<0.01 or >100 mg m^-3)");


product.xml
    <product name="chlor_a">
        <standardName>mass_concentration_of_chlorophyll_in_sea_water</standardName>
        <units>mg m^-3</units>
        <category>Derived</category>
        <displayScale>log</displayScale>
        <range>
            <validMin>0.001</validMin>
            <validMax>100</validMax>
            <displayMin>0.01</displayMin>
            <displayMax>20</displayMax>
        </range>

product.xml governs valid pixel expression setting (BUT must run l2gen as it is stored in the level2 file)






CHLWARN
chlthreshold = 100
Triggers when "chlor_a" band value > chlthreshold
What determines the min valid = 0.01 ?




CHLFAIL



      <flag_masks>1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072, 262144, 524288, 1048576, 2097152, 4194304, 8388608, 16777216, 33554432, 67108864, 134217728, 268435456, 536870912, 1073741824</flag_masks>
      <flag_meanings>ATMFAIL LAND PRODWARN HIGLINT HILT HISATZEN COASTZ SPARE STRAYLIGHT CLDICE COCCOLITH TURBIDW HISOLZEN SPARE LOWLW CHLFAIL NAVWARN ABSAER SPARE MAXAERITER MODGLINT CHLWARN ATMWARN SPARE SEAICE NAVFAIL FILTER SPARE5 BOWTIEDEL HIPOL PRODFAIL</flag_meanings>





No file chosen
Attach files by dragging & dropping, selecting or pasting them.
Edit message
Write a small message here explaining this change. (Optional)
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies
Do not share my personal information