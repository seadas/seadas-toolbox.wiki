##   Install WSL
1. To install WSL, Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 are required.
2. Open a PowerShell window by executing the "Windows PowerShell" app.  If it is not already installed on your machine, you can install it by following the instructions at https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.2.
3. Once in a PowerShell window, run the following command to install WSL:
     
       wsl --install -d Ubuntu-16.04

       During installation, the system will prompt you for a username and password. 
       Please keep them in mind as you will need them later to configure your system as a super user.

4. The WSL is now in your system. When you type "WSL" into the search bar, it will appear in the Administration Window. When you execute the "WSL" app, it will open a "WSL" window.
5. Your home directory is located at **`/mnt/c/Users/$YOUR_USER_NAME`**

## Set up Java
Run the following commands to install Java:

`$ sudo add-apt-repository ppa:webupd8team/java`

`$ sudo apt update `

`$ sudo apt-get install openjdk-##-jdk`


 `Please replace ## with the Java version number, for example, 8 ` 
  `The OCSSW server has been tested with OpenJDK Java versions 8, 10, and 16, and it `
   `should work with future releases as well. ` 
