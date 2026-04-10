
These are instructions on how to download and install the latest SeaDAS Toolbox Plugin into SNAP.  This example will illustrate using SNAP version 13 and the SeaDAS-Toolbox version 11.0.0.

### 1. Download the SeaDAS-Toolbox Plugin
1. * Download the file '**seadas-toolbox-plugin-11.0.0.zip**' which is located at [https://www.earthdata.nasa.gov/data/tools/seadas/installers-source-code](https://www.earthdata.nasa.gov/data/tools/seadas/installers-source-code)

### 2. Unzip SeaDAS-Toolbox Plugin
1. * Unzip the file '**seadas-toolbox-plugin-11.0.0.zip**' by double-clicking on it.  A folder should then be generated called '**seadas-toolbox-plugin**' which contains all the **SeaDAS-Toolbox** '**.nbm**' files.  

<img width="581" height="270" alt="SNAP-Plugin-Folder" src="https://github.com/user-attachments/assets/c3865cff-5986-4562-9b8c-e9faacb8a340" />


### 3. Open SNAP and its Plugins GUI
1. * Open SNAP GUI and go to Menu > Tools > Plugins.  The Plugins GUI will open.  
2. * Go to the '**Downloaded**' Tab.  
3. * If you have previously installed the **SeaDAS-Toolbox** plugins, they will show up listed here, in which case you will want to first '**Uninstall**' your existing **SeaDAS-Toolbox** plugins.  (For more on this, got to step 22 and then come back to this step.)
3. * Click '**Add Plugin**'

<img width="858" height="368" alt="SNAP-Plugin-Downloaded" src="https://github.com/user-attachments/assets/7d935989-1d57-4c04-93a4-a83dfb024b2c" />


### 4. Select Plugin Files to Install
1. * Select all the files which have names starting with '**seadas**'.

<img width="550" height="383" alt="SNAP-Plugin-Add-Plugins" src="https://github.com/user-attachments/assets/9ab81d44-6be6-4a94-9548-4df7bf89fab5" />




### 1. Create Empty 'installer' Directory
In a terminal window, create an empty directory.  For this example, we'll call the directory '**installer**', but the actual name doesn't matter.

     mkdir installer


### 2. Put SeaDAS Installer Script File into 'installer' Directory
Put the installer '**seadas_[VERSION]_mac_aarch64_installer.sh**' file inside the empty '**installer**' directory.  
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
Move the intaller executable file into the '.app' directory.  This should now be a working SeaDAS application.
 
      mv seadas_11.0.0_mac_aarch64_installer seadas_11.0.0_mac_aarch64_installer.app



### 8. Download the SeaDAS Icon Image to App Directory
Download the SeaDAS '**seadas_icon.icns**' icon image file.  Place it anywhere on your computer, but NOT in the directories created in this example.

SeaDAS application image file is available here: [seadas_icon.icns](https://github.com/seadas/seadas-toolbox/blob/SEADAS-11.0.0-SNAP-13.0.0/seadas-installer/izpack-installer/src/main/izpack/images/seadas_icon.icns)

### 9. Copy SeaDAS Icon Image to Clipboard

In a Finder window, left-click on the downloaded file '**seadas_icon.icns**' and with keyboard do '**control-C**' to copy it to the clipboard.

### 10. Paste SeaDAS Icon Image onto Application File
Still in a Finder window, right-click on the '**seadas_[VERSION]_mac_aarch64_installer.app**' file, then select "**Get Info**".  In the window which opens, at the top left, left-click on default icon.  Then do '**control-V**' to paste the SeaDAS icon.

<img width="389" height="97" alt="GetInfo" src="https://github.com/user-attachments/assets/5924ce2d-4751-4a04-bda3-a174effbf14f" />

It should now look like this:

<img width="385" height="91" alt="GetInfo2" src="https://github.com/user-attachments/assets/17ea46b0-f274-407c-9662-a877d66a7226" />


### 11.0 Create the Disk Image '*.dmg' File
In the terminal, still in the '**installer**' directory run:

      hdiutil create -volname seadas_10.0.0_mac_aarch64_installer.app  -srcfolder .  -ov -format UDZO seadas_10.0.0_mac_aarch64_installer.dmg


### 12.0 Test the Disk Image File
The SeaDAS '.dmg' is now created.  Test the disk image installer file by double-clicking on it to make sure it works correctly.


