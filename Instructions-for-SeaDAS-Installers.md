### SeaDAS Windows Installer Instruction

1. Download the Windows installer file seadas_8.0.0_windows_installer.exe.
2. Navigate to the downloaded file location and double click on the installer icon.
3. Once the installer window launches, follow the instruction the complete the installation.
4. The installer will create a desktop icon for the SeaDAS application. 


### SeaDAS Linux Installer Instruction

1. Download the Linux installer file seadas_8.0.0_linux_installer.sh.
2. The Linux installer is a shell script. It can be executed as the following:

        $ sh seadas_<version>_linux[64]_installer.sh 
3. Once the installer window launches, follow the instruction the complete the installation. The installer will ask for SeaDAS installation location. This location will be referred as SEADAS_HOME.
4. Once installed, you can launch SeaDAS from $SEADAS_HOME/bin directory by executing the "seadas" script:
        $sh seadas

  You can $SEADAS_HOME/bin to your path to allow easy launching of SeaDAS, e.g. add the following to your .bashrc:

        $ export PATH=$SEADAS_HOME/bin:$PATH
 
  
### SeaDAS Mac Installer Instruction

1. Download the Mac installer file seadas_8.0.0_mac_installer.sh.
2. The Mac installer is a shell script. It can be executed as the following:

        $ sh seadas_<version>_mac_installer.sh 
3. Once the installer window launches, follow the instruction the complete the installation. The installer will ask for SeaDAS installation location. This location will be referred as SEADAS_HOME.
4. To launch SeaDAS, navigate to $SEADAS_HOME/bin and click on the "seadas.app" icon.

Enjoy!
