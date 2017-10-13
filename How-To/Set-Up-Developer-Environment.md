# How to Set Up a Dev Environment on Windows 10 and Windows Server
_How to install and use various open-source and other tools on Windows, particularly for data analytics environments ._

## Step-by-step guide
**_First Steps_**
1. Before you do anything, install Google _Chrome_. While _Edge_ is not an awful browser, it doesn’t come on Windows Server, and _Chrome_ is just easier to use for most of your browsing needs. You can also sync it across platforms.
2. Make _Chrome_ your default browser.
3. Everywhere below where it says _download_, it almost always means open the link in the Chrome browser and download from the given web page.

**_On both Windows 10 and Azure VM Windows Server machines:_**

> **Note on Windows Server**
> 
> Windows Server machines are best used for serving ––particularly R, either standalone or via SQL Server 2017––not developing directly. But adding the following tools on Windows Server machines makes it easy to do the occasional light development/testing/debugging you might prefer to do when on the server itself. Still you should think carefully if you really need these tools on a particular server. In any case only install them on development and test servers, **_never_** on production servers. On production servers, the less you have installed, the better both for performance and security.
> When wanting to install packages for every user on a Windows Server machine, issue these commands in the server administrator account (your AD accounts shouldn’t be set as administrator). Some tools, e.g. _Github for Windows,_ still only install locally, so install individually for each user. Also, when using [DevTest Labs on Azure][1](which is a great option, particularly since, as noted, we are talking about development and test servers), the _artifacts_ option allows you to install many of the packages listed below when configuring a new server. So skip the install step and go straight to the configuration instructions.

1. Install [Chocolatey][2] package manager. Then install a few useful packages in _PowerShell_ administrator:
	```
	choco update chocolatey # make sure you have latest version
	choco install consolez
	choco install firacode # Nice code font for VS Code and IntelliJ
	```
2. Install the latest version of [Git Credential Manager][3] (GCM) from _Github_ . Besides GCM this installs _Git for Windows_ and all related tools, including a bash shell. Be careful if you want to modify the default choices. We suggest working with the _bash_ shell and not _PowerShell_ for consistency. Set up Windows for using _git_ and _Github_ following the instructions [here][4].
3. Now that _git_ and the _bash_ shell are installed, you can add them as alternative tabs for _ConsoleZ_. Go to **Edit-\> Tabs** and create a tab for each alternative. Here are a list of paths for each of the different types of shells:

Shell | Windows Path
---|---
PowerShell | C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
PowerShell Admin | C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe (check administrator option under **Run as**
Bash | C:\Program Files\Git\bin\bash.exe (be sure to add your home path as the **Startup Directory**)
Git CMD | C:\Program Files\Git\git-cmd.exe
CMD | C:\Windows\System32\cmd.exe

4. [Install VS Code][5] and set it up following the instructions [here][6].
5. Install _Azure CLI 2.0_. There are two alternative ways of doing this. We recommend the first since then you can be sure you 
	1. Using _Python pip_:
		```
		pip install --pre azure # install python azure sdk NB: this is still considered "pre-release"
		pip install azure-cli # install azure cli 2.0 (npt as user!)
		```
	2. Using an [MSI][7]
6. Install [Azure PowerShell][8] cmdlets.
7. Download and install the latest version of `wget 64-bit`. Move it to the directory `C:\Program Files\Git\mingw64\bin`, so it can be called directly from `git-bash`.

**_On Windows 10 Machines Only (including Parallels & Hyper-V VMs)_**

1. In _Settings -\> Accounts -\> Access Work or School_ connect to the the company Office 365 AD. Create an administrative user with your email-based Azure AD username and do all your installations under that account. That allows for not having to login again for most Microsoft applications.
2. [Download][9] and install 1Password for Windows. Setup for your user account.
3. Download and install Office 365 after logging into the [Office portal][10]. Make sure to sync One Drive and any Sharepoint or Groups you want access to. Since your machine is connected to Azure AD for the most part you won’t have to enter your password when accessing your Office 365 account in various apps.
4. Go to **Settings** and search for _Turn Windows Features On and Off_. Check the _Windows Subsytem for Linux_ and hit **OK**. Restart Windows. Then go to the Windows store and download the _Ubuntu_ application. Once its downloaded, start it up and do the initial set up. Once you’ve defined a username and password you can set it up like any other Ubuntu Linux machine.
5. Download and install the latest version of _Anaconda Python_. It includes _Jupyter Notebook_ (although you can also use Azure Notebook instead). Start up _cmd.exe_ console (NB: it does not work in _PowerShell_) to do the _Conda_ test drive and initial set up below. You can also do this stuff in the gui _Conda_ navigator :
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
6. [Download][11] and Install the _Azul Zulu_ version of OpenJDK Java.
7. [Download][12] and install _Visual Studio_ (one of the commercial editions if you have Bizspark or a paid MSDN subscription). In the installation setup, check the _Azure Development, Python Development, Data Storage and Processing, Data Science and Analytical Applications and .Net Core Cross Platform Development_ options. Make sure the _Anaconda Python 64-bit_ is checked in the right-panel with the detailed options. You can choose whatever else you are interested in, but it takes a long time to download and install and uses up a great deal of disk space. These options will install _Microsoft R Client_ and a dev version of _MS SQL Server_. 
8. The “traditional” R developer tool chain is based on _C_, _make_ and other ancient _Unix_ tools. It's a pain to install and in any case it is [currently in flux][13]. Microsoft is moving _R_  development and deployment in a totally new direction. Their [Machine Learning Services][14] is part of _SQL Server 2017_ and can be either integrated with _SQL Server _or used as a standalone Machine Learning server.  They manages R packages in a completely different way and with them it’s best to use _Visual Studio_ or _Code_  to develop and deploy _R_. For that reason, we don’t recommend using _RStudio_ on Windows anymore. If you need to, we recommend doing traditional _R_ package development on Mac or Linux.
9. In the _bash_ shell, run the following commands so you can have a shared directory for data files you can use in both WSL and Windows:
	```
	sudo mkdir /mnt/c/Data
	sudo chown <WSL user>:<WLS user> /mnt/c/Data
	```
10. Download the [latest version][15] of the _TeX Live_ installer. Open a PowerShell window in Administrator mode. Go to your \_Download\_ directory and run the installer. Leave the defaults checked to ensure it installs it for everyone on the server. Full details on _TeX Live_ can be found [here][16].
11. Add the _R_ kernel to _Jupyter_. In Visual Studio, open the _R Interactive_ window and enter the following commands:
	```
	install.packages(c('repr', 'IRdisplay', 'evaluate', 'crayon', 'pbdZMQ', 'devtools', 'uuid', 'digest'))
	devtools::install_github('IRkernel/IRkernel')
	IRkernel::installspec(user = FALSE)
12. If you need them, it’s best to install _sbt_ and _Ammonite_ in WSL Linux. You can open a WSL bash shell in _Visual Code_ even from the Windows side, so you can do any Scala development in the WSL box.
13. Create an Azure Machine Learning experimental and model management account and install the Azure Machine Learning Workbench following the instructions [here][17].  Link it up with your Visual Studio Code following instructions [here][18].

## Related Links

Link | Description
---|---
[DevTest Labs][19] | Azure DevTest Labs Doco
[Anaconda Python][20] | Anaconda Python Doco
[Chocolatey][21] | Chocolatey Windows Package Manager
[GCM][22] | Git Credential Manager for Windows
[ConsoleZ][23] | Improved Windows Console
[VS Code][24] | Visual Studio Code Doco
[Azure CLI 2.0][25] | Azure CLI 2.0 Doco
[Azure PowerShell][26] | Azure PowerShell Overview links
[Machine Learning Services][27] | Microsoft Machine Learning Services Doco
[Zulu][28] | Azul Zulu Open Source Site
[TeX Live][29] | TeX Live Doco
[Azure Machine Learning][30] | Azure Machine Learning Doco





[1]:	https://docs.microsoft.com/en-us/azure/devtest-lab/
[2]:	https://chocolatey.org/install#install-with-powershellexe
[3]:	https://github.com/Microsoft/Git-Credential-Manager-for-Windows
[4]:	https://github.com/FourMInfo/DevOps-Space/wiki/Git-and-Github
[5]:	https://code.visualstudio.com/download
[6]:	https://github.com/FourMInfo/DevOps-Space/wiki/VSCode
[7]:	https://aka.ms/InstallAzureCliWindows
[8]:	http://aka.ms/webpi-azps
[9]:	https://1password.com/downloads/
[10]:	http://portal.office.com/
[11]:	https://www.azul.com/downloads/zulu/zulu-windows/
[12]:	https://my.visualstudio.com/
[13]:	https://github.com/rwinlib/r-base#readme
[14]:	https://docs.microsoft.com/en-us/sql/advanced-analytics/r/r-services
[15]:	http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe
[16]:	https://www.tug.org/texlive/windows.html
[17]:	https://docs.microsoft.com/en-us/azure/machine-learning/preview/quickstart-installation
[18]:	https://docs.microsoft.com/en-us/azure/machine-learning/preview/how-to-configure-your-ide
[19]:	https://docs.microsoft.com/en-us/azure/devtest-lab/
[20]:	https://docs.continuum.io/anaconda/
[21]:	https://chocolatey.org/
[22]:	https://github.com/Microsoft/Git-Credential-Manager-for-Windows
[23]:	https://github.com/cbucher/console
[24]:	https://code.visualstudio.com/docs
[25]:	https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest
[26]:	https://azure.github.io/projects/clis/
[27]:	https://docs.microsoft.com/en-us/sql/advanced-analytics/r/r-services
[28]:	http://zulu.org/
[29]:	https://www.tug.org/texlive/windows.html
[30]:	https://docs.microsoft.com/en-us/azure/machine-learning/preview/