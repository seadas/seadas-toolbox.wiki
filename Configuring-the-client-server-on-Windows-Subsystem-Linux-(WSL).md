##   Install WSL
1. To install WSL, Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 are required.
2. Open a PowerShell window by executing the "Windows PowerShell" app.  If it is not already installed on your machine, you can install it by following the instructions at https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.2.
3. Once in a PowerShell window, run the following command to install WSL:
     
       wsl --install -d Ubuntu-20.04

       During installation, the system will prompt you for a username and password. 
       Please keep them in mind as you will need them later to configure your system as a super user.

4. The WSL is now in your system. When you type "WSL" into the search bar, it will appear in the Administration Window. When you execute the "WSL" app, it will open a "WSL" window.
5. Your home directory is located at **`/mnt/c/Users/$YOUR_USER_NAME`**

## Set up Java

Using the default version that comes with the Ubuntu operating system is the simplest approach to install Java on Ubuntu 20.04.

To begin, use the following command to update the software repository:

`$ sudo apt update `

Following that, you should check to see if Java is installed or not. Execute the following command:

`$ java -version`

Java is not installed on your Ubuntu 20.04 system, according to the following output:

`Command 'java' not found, but can be installed with:`


`sudo apt install openjdk-11-jre-headless  # version 11.0.13+8-0ubuntu1~20.04, or`

`sudo apt install default-jre              # version 2:1.11-72`

`sudo apt install openjdk-13-jre-headless  # version 13.0.7+5-0ubuntu1~20.04`

`sudo apt install openjdk-16-jre-headless  # version 16.0.1+9-1~20.04`

`sudo apt install openjdk-17-jre-headless  # version 17.0.1+12-1~20.04`

`sudo apt install openjdk-8-jre-headless   # version 8u312-b07-0ubuntu1~20.04`

 

`$ sudo apt-get install openjdk-8-jdk`
 
The OCSSW server has been tested with OpenJDK Java versions 8, 10, and 16, and it should work with future releases as well.  
