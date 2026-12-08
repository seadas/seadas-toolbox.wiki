Instructions for the download, installation, and run of **SeaDAS 12.1.0**.  
These instructions are platform specific.  
For instructions on subsequent installation of the OCSSW science processors click [here.](https://www.earthdata.nasa.gov/data/tools/seadas/build-seadas-science-processing-code)

The installers below include Java (Java 21.0.13.1), so no separate Java installation is needed. If you prefer to use your own Java, see [SeaDAS Download, Installation and Run Instructions Without Bundled JRE](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-and-Run-Instructions-Without-Bundled-JRE).

---

### Generic Notation

* `{version}` = the SeaDAS Platform version number.  
  * Example: `12.1.0`
* `{SEADAS_HOME}` = the full directory path where SeaDAS is installed (Windows and Linux).  
  * Example: `/home/jdoe/SeaDAS`

---
### For Windows Users

SeaDAS 12 supports Windows 11 (64-bit).

#### To download SeaDAS
1. Download the latest Windows installer file  
   `seadas_{version}_windows64_installer.exe`  
   from the [SeaDAS 12.1.0 Download](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.1.0-Download) page.  
   * Example: `seadas_12.1.0_windows64_installer.exe`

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
   from the [SeaDAS 12.1.0 Download](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.1.0-Download) page.  
   * Example: `seadas_12.1.0_linux64_installer.sh`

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
   * Example: `$ ./seadas_12.1.0_linux64_installer.sh`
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

**Note:** SeaDAS for macOS is available only for Apple silicon Macs (M1 or later), running macOS 12 Monterey or later. Intel Macs are not supported.

#### To download SeaDAS

1. Download the macOS disk image `seadas_{version}_mac_aarch64_installer.dmg` from the [SeaDAS 12.1.0 Download](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.1.0-Download) page.  
   * Example: `seadas_12.1.0_mac_aarch64_installer.dmg`

The .dmg is signed by NASA and notarized by Apple, so macOS opens it without security workarounds. The `.sh` installers of earlier versions are no longer provided.

#### To install SeaDAS

1. Double-click the `.dmg` file. A window opens with **Install SeaDAS**.
2. Double-click **Install SeaDAS**. When macOS asks whether to open an app downloaded from the Internet, click **Open**.
3. Accept the license, then choose where to install SeaDAS.app:
   * **For all users**: in `/Applications`. macOS may ask for an administrator password.
   * **Only for me**: in the `Applications` folder of your home folder. No password needed.
4. Click **Next**. Copying takes a minute or two. When the last page says SeaDAS is installed, click **Done** and eject the disk image.

An older SeaDAS.app in the same Applications folder is replaced. If you have an older SeaDAS in the `SeaDAS` folder of your home folder, the installer offers to remove its program files; your OCSSW folder and settings are kept.

#### To run SeaDAS

1. Search for **SeaDAS** in Spotlight, or open **SeaDAS.app** in the Applications folder you installed it in. It can take a few minutes after installing to show up in Spotlight; until then, open it from Finder.
2. To keep it in the Dock, right-click its Dock icon while it runs and choose **Options → Keep in Dock**.
3. From a terminal:  
   ```bash
   $ open -a SeaDAS
   ```

If you run SeaDAS's launcher script directly in a terminal, Java may print `OpenJDK 64-Bit Server VM warning: Options -Xverify:none and -noverify were deprecated in JDK 13 ...`. It is harmless.

#### To change memory or other settings

SeaDAS.app is signed, so the settings file inside it (`SeaDAS.app/Contents/app/etc/seadas.conf`) is read-only. Put your changes in `~/.seadas/etc/seadas.conf` instead: SeaDAS reads it after its own, and a line in it replaces the line of the same name. To change the memory limit (12 GB by default):

1. Quit SeaDAS with ⌘Q. Closing its window doesn't quit it, and opening it again then just brings back the running SeaDAS with its old settings.
2. In a terminal, copy the `default_options` line into your settings file (use `~/Applications/SeaDAS.app` if you chose **Only for me**). If the file already has a `default_options` line, skip this step and edit that line.
   ```bash
   $ mkdir -p ~/.seadas/etc
   $ grep '^default_options' /Applications/SeaDAS.app/Contents/app/etc/seadas.conf >> ~/.seadas/etc/seadas.conf
   ```
3. Open `~/.seadas/etc/seadas.conf` in a text editor and change only `-J-Xmx12G` in that line, for example to `-J-Xmx24G`. Keep the rest of the line: it replaces the whole original line.
4. Start SeaDAS. In **SeaDAS-Toolbox > Software & System Info**, the **Memory** line shows the limit in use, in MiB (24G is 24576 MiB). (The **VM Configuration** line always names the file inside SeaDAS.app, even when your file is used.)

After you install a new SeaDAS version, delete the `default_options` line and copy it again.

For details, including the science processors (OCSSW) and Earthdata Login, see [Installing SeaDAS on macOS](https://github.com/seadas/seadas-toolbox/blob/SEADAS-12.1.0-SNAP-14.0.1/docs/MACOS_INSTALL_GUIDE.md).
