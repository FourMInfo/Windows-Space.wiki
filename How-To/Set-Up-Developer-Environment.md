# How to Set Up a Dev Environment on Windows 10 and Windows Server
_How to install and use various open-source and other tools on Windows, particularly for data analytics environments ._

## Step-by-step guide
**_On Windows 10 Machines Only (including Parallels & Hyper-V VMs)_**

1. In _Settings -\> Accounts -\> Access Work or School_ connect to the the company Office 365 AD. Create an administrative user with your email-based Azure AD username and do all your installations under that account. That allows for not having to login again for most Microsoft applications.
2. [Download][1] and install 1Password for Windows. Setup for your user account.
3. Download and install Office 365 after logging into the [Office portal][2]. Make sure to sync One Drive and any Sharepoint or Groups you want access to. Since your machine is connected to Azure AD for the most part you won’t have to enter your password when accessing your Office 365 account in various apps.

**_On both Windows 10 and Azure VM Windows Server machines:_**

> **Windows Server**
> 
> When wanting to install packages for every user on a Windows Server machine, issue these commands in the server administrator account (your AD accounts shouldn’t be set as administrator). Some tools, e.g. _Github for Windows, _ still only install locally, so install individually for each user.

1. Install [Chocolatey][3] package manager. Then install a few useful packages in _PowerShell_ administrator:
	```
	choco update chocolatey # make sure you have latest version
	choco install consolez
	choco install firacode # Nice code font for VS Code and IntelliJ
	```
2. Install the latest version of [Git Credential Manager][4] (GCM) from _Github_ . Besides GCM this installs _Git for Windows_ and all related tools, including a bash shell. Be careful if you want to modify the default choices. We suggest working with the _bash_ shell and not _PowerShell_ for consistency. Set up Windows for using _git_ and _Github_ following the instructions [here][5].
3. Now that _git_ and the _bash_ shell are installed, you can add them as alternative tabs for _ConsoleZ_. Go to **Edit-\> Tabs** and create a tab for each alternative. Here are a list of paths for each of the different types of shells:

Shell | Windows Path
---|---
PowerShell | C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
PowerShell Admin | C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe (check administrator option under **Run as**
Bash | C:\Program Files\Git\bin\bash.exe (be sure to add your home path as the **Startup Directory**)
Git CMD | C:\Program Files\Git\git-cmd.exe
CMD | C:\Windows\System32\cmd.exe

4. Go to **Settings** and search for _Turn Windows Features On and Off_. Check the _Windows Subsytem for Linux_ and hit **OK**. Restart Windows. Then go to the Windows store and download the Ubuntu application. Once its downloaded, start it up and do the initial set up. Once you’ve defined a username and password you can set it up like any other Ubuntu Linux machine.
5. [Install VS Code][6] and set it up following the instructions [here][7].
6. Install _Azure CLI 2.0_. There are two alternative ways of doing this. We recommend the first since then you can be sure you 
	1. Using _Python pip_:
		```
		pip install --pre azure # install python azure sdk NB: this is still considered "pre-release"
		pip install azure-cli # install azure cli 2.0 (npt as user!)
		```
	2. Using an [MSI][8]
7. Install [Azure PowerShell][9] cmdlets.
8. Download and install the latest version of _Anaconda Python_. It includes _Jupyter_ Notebook (although you can also use Azure Notebook instead). Start up _cmd.exe_ console (NB: it does not work in _PowerShell_) to do the _Conda_ test drive and initial set up below. You can also do this stuff in the gui _Conda_ navigator :
	```
	conda info   # check versionconda update conda # update to latest version
	conda update --help # test the help functionality
	conda update --all # update all packages
	conda create --name mydev # create your first environment as a test
	activate mydev # activate the environment you just created
	conda list # show current list of packages
	deactivate # go back to root. Pip gets installed in root anyway
	pip install --pre azure # install python azure sdk NB: this is still considered "pre-release"
	pip install azure-cli # install azure cli 2.0 (npt as user!)
	conda list # even though you install with pip you should still see all the azure libraries
	```
9. [Download][10] and install _Visual Studio_ (one of the commercial editions if you have Bizspark or a paid MSDN subscription). In the installation setup, check the _Azure Development, Python Development, Data Storage and Processing, Data Science and Analytical Applications and .Net Core Cross Platform Development_ options. Make sure the _Anaconda Python 64-bit_ is checked in the right-panel with the detailed options. You can choose whatever else you are interested in, but it takes a long time to download and install and uses up a great deal of disk space. These options will install _Microsoft R Client_ and a dev version of _MS SQL Server_. 
10. The “traditional” R developer tool chain is based on _C_, _make_ and other ancient _Unix_ tools. It's a pain to install and in any case it is [currently in flux][11]. Microsoft is moving _R_  development and deployment in a totally new direction. Their [Machine Learning Services][12] is part of _SQL Server 2017_ and can be either integrated with _SQL Server _or used as a standalone Machine Learning server.  They manages R packages in a completely different way and with them it’s best to use _Visual Studio_ or _Code_  to develop and deploy _R_. For that reason, we don’t recommend using _RStudio_ on Windows anymore. If you need to, we recommend doing traditional _R_ package development on Mac or Linux. 
11. [Download][13] and Install the Azul Zulu version of OpenJDK Java.
12. Download and install the latest version of `wget 64-bit`. Move it to the directory `C:\Program Files\Git\mingw64\bin`, so it can be called directly from `git-bash`.
13. In the _bash_ shell, run the following commands so you can have a shared directory for data files you can use in both WSL and Windows:
	```
	sudo mkdir /mnt/c/Data
	sudo chown <WLS user>:<WLS user> /mnt/c/Data
	```
14. Download the [latest version][14] of the _TeX Live_ installer. Open a PowerShell window in Administrator mode. Go to your _Download_ directory and run the installer. Leave the defaults checked to ensure it installs it for everyone on the server. Full details on _TeX Live_ can be found [here][15].

## Related Links

Link | Description
---|---
[Anaconda Python][16] | Anaconda Python Doco
[Chocolatey][17] | Chocolatey Windows Package Manager
[GCM][18] | Git Credential Manager for Windows
[ConsoleZ][19] | Improved Windows Console
[VS Code][20] | Visual Studio Code Doco
[Azure CLI 2.0][21] | Azure CLI 2.0 Doco
[Azure PowerShell][22] | Azure PowerShell Overview links
[Machine Learning Services][23] | Machine Learning Services Doco
[Zulu][24] | Azul Zulu Open Source Site
[TeX Live][25] | TeX Live Doco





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
[11]:	https://github.com/rwinlib/r-base#readme
[12]:	https://docs.microsoft.com/en-us/sql/advanced-analytics/r/r-services
[13]:	https://www.azul.com/downloads/zulu/zulu-windows/
[14]:	http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe
[15]:	https://www.tug.org/texlive/windows.html
[16]:	https://docs.continuum.io/anaconda/
[17]:	https://chocolatey.org/
[18]:	https://github.com/Microsoft/Git-Credential-Manager-for-Windows
[19]:	https://github.com/cbucher/console
[20]:	https://code.visualstudio.com/docs
[21]:	https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest
[22]:	https://azure.github.io/projects/clis/
[23]:	https://docs.microsoft.com/en-us/sql/advanced-analytics/r/r-services
[24]:	http://zulu.org/
[25]:	https://www.tug.org/texlive/windows.html