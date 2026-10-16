This guide explains how to download, install, and run **SeaDAS 12** using platform-specific installers **without a bundled Java Runtime Environment (JRE)**.

These installers use a **Java 21 or newer** that is already installed on your system. If you don't have one, use the regular installers, which include Java: see [SeaDAS-Download,-Installation-Without-Bundled-JRE-and-Run-Instructions](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-Download,-Installation-and-Run-Instructions).

# 1. System Requirements
**Java Requirement**

Platform | Java needed
-- | --
macOS (Apple Silicon), Linux (x86_64) | Java 21 or newer **JDK**. A JRE is not enough: the Java folder must contain `bin/javac`.
Windows (x86_64) | Java 21 or newer, **JDK or JRE**.

Temurin (https://adoptium.net/) or OpenJDK are recommended.

To verify your Java version:

```
java -version
```

Expected output (any version 21 or newer):

```
openjdk version "21.x.x"
```

# 2. Downloading the Installers

Download the installer for your platform from the [SeaDAS 12.0.0 Download](https://github.com/seadas/seadas-toolbox/wiki/SeaDAS-12.0.0-Download) page (**Download No-JRE** column).

Platform | Installer file
-- | --
macOS (Apple Silicon) | `seadas_12.0.0_mac_aarch64_installer_no_bundled_jre.sh` (no .dmg without JRE)
Linux (x86_64) | `seadas_12.0.0_linux64_installer_no_bundled_jre.sh`
Windows (x86_64) | `seadas_12.0.0_windows64_installer_no_bundled_jre.exe`

⚠️ macOS installers are available only for Apple Silicon (arm64).

# 3. Installing SeaDAS

Below are platform-specific instructions.

## 3.1 macOS (Apple Silicon)

1. Open Terminal and make the installer executable:

   ```bash
   chmod +x seadas_12.0.0_mac_aarch64_installer_no_bundled_jre.sh
   ```

2. Run the installer:

   ```bash
   ./seadas_12.0.0_mac_aarch64_installer_no_bundled_jre.sh
   ```

3. If the installer finds a Java 21+ JDK, it uses it. Otherwise a **JDK Path** panel asks for the JDK folder.

   Typical macOS JDK location:

   ```
   /Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
   ```

4. Proceed with the installation steps until completion.

**If macOS blocks the installer**

Go to **System Settings → Privacy & Security → Allow Anyway**.

## 3.2 Linux (x86_64)

1. Make the installer executable:

   ```bash
   chmod +x seadas_12.0.0_linux64_installer_no_bundled_jre.sh
   ```

2. Run the installer:

   ```bash
   ./seadas_12.0.0_linux64_installer_no_bundled_jre.sh
   ```

3. If the installer finds a Java 21+ JDK, it uses it. Otherwise a **JDK Path** panel asks for the JDK folder.

   Typical Linux JDK locations:

   ```
   /usr/lib/jvm/temurin-21-jdk
   /usr/lib/jvm/java-21-openjdk
   ```

4. Proceed with the installation steps until completion.

## 3.3 Windows (x86_64)

1. Close any running SeaDAS.

2. Double-click the installer:

   `seadas_12.0.0_windows64_installer_no_bundled_jre.exe`

3. After the install folder page, a **Select Java** page asks which Java SeaDAS should use. It is filled in with the first Java 21 or newer found in:

   * the `JAVA_HOME` environment variable
   * the registry entries of the Oracle JDK installer
   * the registry entries of the Eclipse Adoptium (Temurin) JDK or JRE installer

   Check the folder, or click **Browse** and select the Java folder (the one that contains `bin\java.exe`). Then click **Next**.

   Typical Windows Java folder:

   ```
   C:\Program Files\Eclipse Adoptium\jdk-21.0.8.9-hotspot
   ```

4. Complete the installation wizard normally.

**If the selected folder is not Java 21 or newer**

The installer shows:

**No Java 21 or newer was found in "&lt;folder&gt;". Select the folder that contains bin\java.exe of a Java 21 or newer.**

Select a different folder, or install Java 21 (for example Temurin from https://adoptium.net/) and run the installer again.

# 4. Launching SeaDAS

**macOS:**

```bash
{SEADAS_HOME}/bin/seadas
```

**Linux:**

```bash
{SEADAS_HOME}/bin/seadas
```

**Windows:**

* **Start Menu → SeaDAS 12**, or the **SeaDAS 12** desktop icon if you created one
* Or run `{SEADAS_HOME}\bin\seadas64.exe`

On Windows, SeaDAS runs the OCSSW science processors in Docker. See the [SeaDAS 12 on Windows – User Guide](https://github.com/seadas/seadas/wiki/SeaDAS-12-on-Windows-%E2%80%93-User-Guide).

# 5. Troubleshooting

### Installer stops after entering the JDK path (macOS/Linux)

Most common cause: the path is not a Java 21+ JDK. It must be the JDK home folder (the one containing `bin/javac`), not its `bin` folder, and not a JRE.

Verify:

```bash
<your-path>/bin/java -version
<your-path>/bin/javac -version
```

### macOS blocks the installer

Allow it via **System Settings → Privacy & Security → Allow Anyway**.

### SeaDAS should use a different Java after installation

The Java that SeaDAS uses is set by the `jdkhome` line in `{SEADAS_HOME}/etc/seadas.conf` (and `{SEADAS_HOME}/etc/snap.conf`). Edit it to point at another Java 21+ folder, for example:

```
jdkhome="/usr/lib/jvm/temurin-21-jdk"
```

# 6. Summary

* Install **Java 21 or newer** before running the installer: a JDK on macOS/Linux, a JDK or JRE on Windows.

* macOS/Linux installers use a Java 21+ JDK they find, and otherwise ask for the JDK path.

* The Windows installer finds Java 21+ itself and shows it on the **Select Java** page, where you can change it.

* Use `chmod +x` before running `.sh` installers.

* You can change the Java later via `jdkhome` in `etc/seadas.conf` and `etc/snap.conf`.
