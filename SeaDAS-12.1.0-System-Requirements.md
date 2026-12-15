
<img width="16" height="16" alt="icon_16x16" src="https://github.com/user-attachments/assets/5c09fdea-a444-4b83-ac31-59d8567ad5b5" />  SeaDAS 12.1.0 `released December 16, 2026`

SeaDAS 12.1.0 is available for Linux, macOS (Apple Silicon), and Windows 11.
For using the science data processing system (OCSSW) on Windows, see the [SeaDAS 12 on Windows – User Guide](https://github.com/seadas/seadas/wiki/SeaDAS-12-on-Windows-%E2%80%93-User-Guide). For macOS, see [Installing SeaDAS on macOS](https://github.com/seadas/seadas-toolbox/blob/SEADAS-12.1.0-SNAP-14.0.1/docs/MACOS_INSTALL_GUIDE.md). The [SeaDAS source code](https://github.com/seadas/) is publicly available.

<h2 data-start="368" data-end="397">Minimum Suggested Hardware</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

Category | Requirement
-- | --
Platforms | Linux (Intel/AMD), macOS Apple Silicon (M1 or later), Windows 11
Memory | Minimum: 12 GB <br> Recommended: 16 GB+.  
Disk Space | SeaDAS application: ~1 GB   <br>  OCSSW system (all sensors): ~5 GB <br> Additional ~10 GB recommended for data storage 
Display | Minimum 1280×1024 resolution (HD or higher recommended)
</div></div>

## System Requirements:

The core visualization package of SeaDAS is written in Java, and SeaDAS 12 requires Java 21. Installers for Linux, macOS and Windows include Java 21.0.13.1, so no separate Java installation is required. For Linux and Windows, installers without a bundled JRE are also provided for users who prefer to use their own Java 21; use Java 21.0.13.1 or later, because older Java 21 releases have a security flaw (CVE-2026-114938).

**Supported Operating Systems** 

* Linux: Ubuntu 22.04 LTS or newer

* macOS: 12 Monterey or later, Apple Silicon only (the science processors, OCSSW V2026.5, need macOS 26 or later)

* Windows: Windows 11 (64-bit)

**Optional Compilers for OCSSW (Linux/macOS)**

gcc / g++ / gfortran (8 or higher. OCSSW team uses 10)


Program | Version | Notes
-- | -- | --
Java | Java 21 (JDK or JRE), 21.0.13.1 or later | Included in the installers for all platforms. The Linux and Windows non-JRE installers use your own Java 21: a JDK on Linux, a JDK or JRE on Windows.
Bash | 4.x | Required only for OCSSW science processing. Bash 3.x may work but is not officially tested.
Python | 3.8 or above  | Required only for OCSSW science processing. The requests library (2.18+ or newer) must also be installed. On macOS, SeaDAS offers to install both when you install OCSSW.
Homebrew gcc, openssl@3, zstd; XQuartz | any | macOS only, required for OCSSW science processing.


## Earthdata Authentication Requirement:

Earthdata Login is required for downloading mission and ancillary data.
SeaDAS uses Python’s Requests library for authenticated downloads.
A valid .netrc file is required, as described on the [Search and Download Methods page](https://oceancolor.gsfc.nasa.gov/data/download_methods/?tab=download-methods-tab#netrc).