### For Windows Users

#### To download SeaDAS:
1. Download the latest Windows installer file `test` **_seadas_{version}_windows_installer.exe_** from https://seadas.gsfc.nasa.gov/downloads (for example **_seadas_8.0.0_windows_installer.exe_**).


#### To install SeaDAS:

2. Navigate to the downloaded file location and double click on the installer icon.
3. Once the installer window launches, follow the prompted instructions to complete the installation.
4. The installer will create a desktop icon for launching the SeaDAS application. 


### For Linux Users

1. Download the Linux installer file: seadas_{version}_linux_installer.sh.

#### To install SeaDAS:

2. The Linux installer is a shell script. It can be executed in a terminal window with the following command line statement:

        $ sh seadas_<version>_linux_installer.sh 
3. Once the installer window launches, follow the prompted instructions to complete the installation. The installer will ask for the SeaDAS installation location (denoted here as {SEADAS_HOME}).

#### To run SeaDAS by clickable Desktop icons:

* (Optional) Add the SeaDAS icon launcher to your Linux Desktop Task Bar (see: https://oceancolor.gsfc.nasa.gov/forum/oceancolor/topic_show.pl?tid=6544)

#### To run SeaDAS from within a terminal window (at the command line):

* Once SeaDAS is installed, you can launch SeaDAS from the {SEADAS_HOME}/bin directory by executing the "seadas" script from within a terminal window:

        $sh seadas
* (Optional) You can add {SEADAS_HOME}/bin to your path to allow easy launching of SeaDAS, e.g. add the following to your .bashrc (replacing {SEADAS_HOME} with the actual director path):

        $ export PATH={SEADAS_HOME}/bin:$PATH


  
### For Mac Users

#### To download SeaDAS:

1. Download the Mac installer file: seadas_{version}_mac_installer.sh.

#### To install SeaDAS:

2. The Mac installer is a shell script. It can be executed in a terminal window with the following command line statement:

        $ sh seadas_<version>_mac_installer.sh 
3. Once the installer window launches, follow the instructions to complete the installation. The installer will ask for the SeaDAS installation location (denoted here as {SEADAS_HOME}).

#### To run SeaDAS by clickable Desktop icons:

* To launch SeaDAS, navigate to {SEADAS_HOME}/bin and click on the "seadas.app" icon.
* (Optional) Add the SeaDAS icon launcher to your Mac screen dock:  Once SeaDAS is open, its icon will appear in your Mac screen Dock.  To add SeaDAS to the dock, right click on the icon and select "Keep in Dock".

#### To run SeaDAS from within a terminal window (at the command line):

* From within a terminal window, execute the following command line:
 
         $ {SEADAS_HOME}/bin/seadas.app/Contents/MacOS/seadas

* For convenience you can add an alias to your system environment.  Just add the following line to the launcher login file (~/.profile):

         alias gpt={SEADAS_HOME}/bin/seadas.app/Contents/MacOS/seadas

* Once you have added the seadas alias then you can just execute the following command line statement:

         $ seadas



Enjoy!
