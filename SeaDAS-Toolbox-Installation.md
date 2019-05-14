
SeaDAS Toolbox would need two files to be added into SNAP, updates.xml and *.nbm.

####  <text style="color:blue">Packaging</text>

   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Executing <code>mvn clean install -DskipTests=true </code> in the ${SNAP_HOME}/seadas-toolbox directory creates the nbm file, seadas-kit-${version_number}.nbm, in ${SNAP_HOME}/seadas-toolbox/seadas-kit/target/nbm directory
and the update.xml file in ${SNAP_HOME}/seadas-toolbox/seadas-kit/target/netbeans_site directory.
____
####  Configuration
SeaDAS Toolbox uses a seadas.properties file located in $HOME/.snap/etc directory. This file can be copied into that directory or can be created after installing SeaDAS Toolbox, through the "OCProcessing" -> "OCSSW Configuration" menu.

###### Property file content
| Property  Name      | Default Value           | Explanation  |
| ------------- |:-------------:| -----:|
| seadas.ocssw.branch | 7.5     |    ocssw git branch number |
| seadas.ocssw.location      | local      |   installation platform of ocssw: local, remote, or virtualMachine |
| seadas.ocssw.root      | $HOME/ocssw | install directory. This is only relative when seadas.ocssw.location is "local"|
seadas.ocssw.port   |   6400 |   |
|seadas.ocssw.processInputStreamPort|  6402 |    |
|seadas.ocssw.processErrorStreamPort|  6403   |     |
|seadas.ocssw.keepFilesOnServer|  false  |      |
|seadas.ocssw.sharedDir|   $HOME/seadasOCSSWSharedDir   |         |


#### Install 

Follow the SNAP Plugin [install guide](https://senbox.atlassian.net/wiki/spaces/SNAP/pages/41484298/Install+a+Plugin+.nbm+file+via+Plugin+Manager) to install SeaDAS Toolbox as a plugin in SNAP application. 


