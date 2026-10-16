Instructions for the download, installation, and run of **SeaDAS 12**.  
These instructions are platform specific.  
For instructions on subsequent installation of the OCSSW science processors click [here.](https://www.earthdata.nasa.gov/data/tools/seadas/build-seadas-science-processing-code)

The installers below include Java (a bundled Java 21 JRE), so no separate Java installation is needed. If you prefer to use your own Java, see [SeaDAS-Download,-Installation-Without-Bundled-JRE-and-Run-Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-Without-Bundled-JRE-and-Run-Instructions).

---

### Generic Notation

* `{version}` = the SeaDAS Platform version number.  
  * Example: `12.0.0`
* `{SEADAS_HOME}` = the full directory path where SeaDAS is installed.  
  * Example: `/Users/jdoe/Applications/seadas-12.0.0`

---
### For Windows Users

SeaDAS 12 supports Windows 11 (64-bit).

#### To download SeaDAS
1. Download the latest Windows installer file  
   `seadas_{version}_windows64_installer.exe`  
   from the [SeaDAS 12.0.0 Download](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.0.0-Download) page.  
   * Example: `seadas_12.0.0_windows64_installer.exe`

#### To install SeaDAS
1. Close any running SeaDAS.
2. Navigate to the downloaded file location and double-click the installer icon.  
3. Follow the on-screen instructions to complete installation.  
   * The default install location is `C:\Program Files\SeaDAS`.
   * Check **Create a desktop shortcut** if you want a desktop icon.
4. On the last page you can choose to start SeaDAS and to **archive the .seadas directory**. That option moves settings left by an older SeaDAS from `%USERPROFILE%\.seadas` to `%USERPROFILE%\.seadas_archive`. Settings from a current SeaDAS are kept.

#### To run SeaDAS
1. Launch from **Start Menu → SeaDAS 12**, or double-click the **SeaDAS 12** desktop icon.  
   The shortcut is named "SeaDAS 12" so it doesn't replace the shortcut of an older SeaDAS installed side by side.
2. Or run `{SEADAS_HOME}\bin\seadas64.exe`.

#### OCSSW science processors on Windows
On Windows, SeaDAS runs the OCSSW science processors in Docker. See the [SeaDAS 12 on Windows – User Guide](https://github.com/seadas/seadas/wiki/SeaDAS-12-on-Windows-%E2%80%93-User-Guide) for setup and a quick start.

---

### For Linux Users

#### To download SeaDAS
1. Download the latest Linux installer file  
   `seadas_{version}_linux64_installer.sh`  
   from the [SeaDAS 12.0.0 Download](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.0.0-Download) page.  
   * Example: `seadas_12.0.0_linux64_installer.sh`

#### To install SeaDAS
1. The Linux installer is a shell script.  
   You may need to make it executable first:  
   ```bash
   $ chmod +x seadas_{version}_linux64_installer.sh
   ```
2. Then run it in a terminal window:  
   ```bash
   $ ./seadas_{version}_linux64_installer.sh
   ```
   * Example: `$ ./seadas_12.0.0_linux64_installer.sh`
3. Follow the on-screen instructions and choose your install location (`{SEADAS_HOME}`).

#### To run SeaDAS

1. Launch directly from a terminal:  
   ```bash
   $ {SEADAS_HOME}/bin/seadas
   ```
2. (Optional) Add SeaDAS to your PATH for easier launching:  
   ```bash
   export PATH={SEADAS_HOME}/bin:$PATH
   ```
   Then run:  
   ```bash
   $ seadas
   ```
3. (Optional) Or create an alias instead:  
   ```bash
   alias seadas="{SEADAS_HOME}/bin/seadas"
   ```
   Then run:  
   ```bash
   $ seadas
   ```

---
### For macOS Users

**Note:** The SeaDAS 12 macOS installer is available only for Apple Silicon (ARM / aarch64) systems. Intel macOS is not supported.

#### To download SeaDAS

1. Download the latest macOS installer file from the [SeaDAS 12.0.0 Download](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.0.0-Download) page.  
   The file is provided as either:
   * a shell script (`seadas_{version}_mac_aarch64_installer.sh`), or  
   * a disk image (`seadas_{version}_mac_aarch64_installer.dmg`).
2. Example:  
   * `seadas_12.0.0_mac_aarch64_installer.sh`  
   * `seadas_12.0.0_mac_aarch64_installer.dmg`

#### To install SeaDAS

##### Option A – Using the `.sh` installer

1. The macOS installer script may need execution permission:  
   ```bash
   $ chmod +x seadas_{version}_mac_aarch64_installer.sh
   ```
2. Run the installer in a terminal window:  
   ```bash
   $ ./seadas_{version}_mac_aarch64_installer.sh
   ```
   * Example: `$ ./seadas_12.0.0_mac_aarch64_installer.sh`
3. Follow the on-screen instructions and choose your installation directory (`{SEADAS_HOME}`).

##### Option B – Using the `.dmg` installer

1. Double-click the `.dmg` file to open it.
2. Drag the SeaDAS.app icon into the Applications folder.
3. When finished, eject the disk image.

**Note:**
If macOS shows a security warning (**"unverified developer"**), go to
**System Settings → Privacy & Security**, then click **Allow Anyway** next to the SeaDAS installer.

#### To run SeaDAS

##### 1. From Finder
Double-click the application file:  
`{SEADAS_HOME}/bin/seadas.app`

##### 2. From the Dock
1. Once SeaDAS is open, its icon appears in the Dock.  
2. Right-click the icon and select **Keep in Dock** for future access.

##### 3. From a terminal
1. Launch directly using:  
   ```bash
   $ {SEADAS_HOME}/bin/seadas
   ```
2. (Optional) Add SeaDAS to your PATH for easier launching:  
   ```bash
   export PATH={SEADAS_HOME}/bin:$PATH
   ```
   Then run:  
   ```bash
   $ seadas
   ```
3. (Optional) Or create an alias instead:  
   ```bash
   alias seadas="{SEADAS_HOME}/bin/seadas"
   ```
   Then run:  
   ```bash
   $ seadas
   ```
