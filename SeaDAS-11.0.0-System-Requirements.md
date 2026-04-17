
<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" />  SeaDAS 11.0.0 `released April 13, 2026`

SeaDAS 11 is available for Linux, macOS (AArch64), and Windows 11.
For using the science data processing system (OCSSW) on Windows, please refer to the [SeaDAS-OCSSW Client Server](https://seadas.gsfc.nasa.gov/client_server/) configuration page. The [SeaDAS source code](https://github.com/seadas/) is publicly available.

<h2 data-start="368" data-end="397">Minimum Suggested Hardware</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

Category | Requirement
-- | --
Platforms | Linux (Intel/AMD), macOS Apple Silicon (AArch64 only), Windows 11
Memory | Minimum: 8 GB • <br> Recommended: 16 GB+.  
Disk Space | SeaDAS application: ~1 GB   <br>  OCSSW system (all sensors): ~5 GB <br> Additional ~10 GB recommended for data storage 
Display | Minimum 1280×1024 resolution (HD or higher recommended)
</div></div>

## System Requirements:

The core visualization package of SeaDAS is written in Java, and SeaDAS 11 requires Java 21. Installers for Linux, macOS (AArch64), and Windows include a bundled JRE 21, so no separate Java installation is required. Installers without a bundled JRE are also provided for users who prefer to use their own system-installed Java 21.

**Supported Operating Systems** 

* Linux: Ubuntu 22.04 LTS or newer

* macOS: AArch64 (Apple Silicon)

* Windows: Windows 11 (64-bit)

**Optional Compilers for OCSSW (Linux/macOS)**

gcc / g++ / gfortran (8 or higher. OCSSW team uses 10)


Program | Version | Notes
-- | -- | --
Java | Java 21 (JDK or JRE) | SeaDAS 10 requires Java 21. JRE-bundled installers are provided for all platforms; users may also use the non-JRE installers with their own system Java 21 installation.
Bash | 4.x | Required only for OCSSW science processing. Bash 3.x may work but is not officially tested.
Python | 3.8 or above  | Required only for OCSSW science processing. The requests library (2.18+ or newer) must also be installed.


## Earthdata Authentication Requirement:

Earthdata Login is required for downloading mission and ancillary data.
SeaDAS uses Python’s Requests library for authenticated downloads.
A valid .netrc file is required, as described on the [Search and Download Methods page](https://oceancolor.gsfc.nasa.gov/data/download_methods/?tab=download-methods-tab#netrc).