# How to Set Up a Dev Environment on Windows 10 and Windows Server
_How to install and use various open-source and other tools on Windows, particularly for data analytics environments ._

## Step-by-step guide
**_On Windows 10 Machines Only (including Parallels & Hyper-V VMs)_**

1. In _Settings -\> Accounts -\> Access Work or School_ connect to the the company Office 365 AD. Create an administrative user with your email-based Azure AD username and do all your installations under that account. That allows for not having to login again for most Microsoft applications.
2. [Download][1] and install 1Password for Windows. Setup for your user account.
3. Download and install Office 365 after logging into the [Office portal][2]. Make sure to sync One Drive and any Sharepoint or Groups you want access to. Since your machine is connected to Azure AD for the most part you won’t have to enter your password when accessing your Office 365 account in various apps.

**_ On both Windows 10 and Azure VM Windows Server machines: _**

> **Windows Server**
> When wanting to install packages for every user on a Windows Server machine, issue these commands in the server administrator account. Alternatively when logged into a different administrator account, be sure to open a PowerShell Administrator window. Some tools, e.g. Github for Windows, still only install locally, so install individually for each user.

1. Install [Chocolatey][3] package manager. Then install a few useful packages in PowerShell administrator:
	```
	choco update chocolatey # make sure you have latest version
	choco install consolez
	choco install firacode # Nice code font for VS Code and IntelliJ
	```
2. Install the latest version of [Git Credential Manager][4] (GCM) from Github . Besides GCM this installs Git for Windows and all related tools, including a bash shell. Be careful if you want to modify the default choices. We suggest working with the bash shell and not PowerShell for consistency. Set up Windows for using Git and Github following the instructions [here][5].
3. Now that Git and the Bash Shell are installed, you can add them as alternative tabs for ConsoleZ. Go to **Edit-\> Tabs** and create a tab for each alternative. Here are a list of paths for each of the different types of shells:

Shell | Windows Path
---|---
PowerShell | C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
PowerShell Admin | C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe (check administrator option under **Run as**
Bash | C:\Program Files\Git\bin\bash.exe (be sure to add your home path as the **Startup Directory**)
Git CMD | C:\Program Files\Git\git-cmd.exe
CMD | C:\Windows\System32\cmd.exe

4. Go to **Settings** and search for _Turn Windows Features On and Off_. Check the _Windows Subsytem for Linux_ and hit **OK**. Restart Windows. Then go to the Windows store and download the Ubuntu application. Once its downloaded, start it up and do the initial set up. Once you’ve defined a username and password you can set it up like any other Ubuntu Linux machine.
5. [Install VS Code][6] and set it up following the instructions [here][7].
6. Install Azure CLI 2.0. There are two alternative ways of doing this. We recommend the first since then you can be sure you 
	1. Using Python Pip:
		```
		pip install --pre azure # install python azure sdk NB: this is still considered "pre-release"
		pip install azure-cli # install azure cli 2.0 (npt as user!)
		```
	2. Using an [MSI][8]
7. Install [Azure PowerShell][9] cmdlets.
8. [Download][10] and Install Visual Studio (one of the commercial editions if you have Bizspark or a paid MSDN subscription). In the installation setup, check the _Azure Development, Python Development, Data Storage and Processing, Data Science and Analytical Applications and .Net Core Cross Platform Development _ options. Make sure the Anaconda Python 64-bit is checked in the right-panel with the detailed options. You can choose whatever else you are interested in, but it takes a long time to download and install and uses up a great deal of disk space. These options will install R and a dev version of MS SQL Server. 
9. [Download][11] and install R Studio.
10. [Download][12] and Install the Azul Zulu version of OpenJDK Java.
11. Download and install the latest version of `wget 64-bit`. Move it to the directory `C:\\Program Files\\Git\\mingw64\\bin\\` after you install git, so it can be called directly from `git-bash`.
12. In Bash, run the following commands so you can have a shared directory for data files you can use in both WSL and Windows:
	```
	sudo mkdir /mnt/c/Data
	sudo chown <WLS user>:<WLS user> /mnt/c/Data
	```


## Related Links

Link | Description
---|---
[Anaconda Python][13] | Anaconda Python Doco
[Chocolatey][14] | Chocolatey Windows Package Manager
[GCM][15] | Git Credential Manager for Windows
[ConsoleZ][16] | Improved Windows Console
[VS Code][17] | Visual Studio Code Doco
[Azure CLI 2.0][18] | Azure CLI 2.0 Doco
[Azure PowerShell][19] | Azure PowerShell Overview links






[1]:	https://1password.com/downloads/
[2]:	http://portal.office.com/
[3]:	https://chocolatey.org/install#install-with-powershellexe
[4]:	https://github.com/Microsoft/Git-Credential-Manager-for-Windows
[5]:	https://github.com/FourMInfo/DevOps-Space/wiki/Git-and-Github
[6]:	https://code.visualstudio.com/download
[7]:	https://github.com/FourMInfo/DevOps-Space/wiki/VSCode
[8]:	https://aka.ms/InstallAzureCliWindows
[9]:	http://aka.ms/webpi-azps
[10]:	https://my.visualstudio.com/
[11]:	https://www.rstudio.com/products/rstudio/download/#download
[12]:	https://www.azul.com/downloads/zulu/zulu-windows/
[13]:	https://docs.continuum.io/anaconda/
[14]:	https://chocolatey.org/
[15]:	https://github.com/Microsoft/Git-Credential-Manager-for-Windows
[16]:	https://github.com/cbucher/console
[17]:	https://code.visualstudio.com/docs
[18]:	https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest
[19]:	https://azure.github.io/projects/clis/