
### Install Python

First check if you already have a recent version of Python by opening a command prompt and running `python --version` (possibly `python3 --version` on MacOS). If you get an unknown command response, or a Python version less than 3.7.6, then you need to proceed with the Python installation.

1. Download Python for [Windows](https://www.python.org/ftp/python/3.7.6/python-3.7.6-amd64.exe) or [MacOS](https://www.python.org/)
1. If the program is not automatically executed, then you need to open download folder and execute/install on the downloaded file.
1. **Windows only**: Tick the "Add Python to PATH" checkbox, and select "Install Now"
1. Check the installation by opening a **new** terminal window.
   - - **Windows**: `python --version`
   - - **MacOS**: `python3 --version`

### Install Pipenv

Install `pipenv` in the terminal window:
  - **Windows**: `pip install pipenv`
  - **MacOS**: `pip3 install pipenv`

### Install Git

Git is the tool used to download the project source code. The code can be downloaded without the git client by visiting the WeStAc Github page, but it is easier to use the client CLI, especially since you can use the client to download updated code without the need of a new install.

1. https://git-scm.com/downloads
1. Download installer for your operating system e.g. [Windows](https://github.com/git-for-windows/git/releases/download/v2.25.1.windows.1/Git-2.25.1-64-bit.exe)
1. Open your download folder (just Accept EULA and press next...)

### Install Node and npm

#### MacOS
You can download and install (double-click) the [MacOS package](https://nodejs.org/dist/v12.16.1/node-v12.16.1.pkg) from the nodejs.org web site.

#### Windows
Simply download and run the [Windows installer](https://nodejs.org/dist/v12.16.1/node-v12.16.1-x64.msi) from the nodejs.org web site.

### Install WeStAc

Use `git`to download the latest source code for WeStAc. First decide where to put the code, it can be any folder on your system where you have read-write access. On Windows, you can for instance create a sub-folder `source` in your `Documents `folder. This folder is called `source` in the instruction below.

1. Open a terminal and change directory (`cd` command) to folder `source`:
1. Run `git clone https://github.com/humlab/welfare_state_analytics.git'
1. Run `cd welfare_state_analytics`
1. Run `pipenv install`
1. Run 'jupyter lab build`

### Run WeStAc in Jupyter Lab

1. Open a terminal (command prompt)
1. Go to the `welfare_state_analytics` folder:
  - **MacOS**: `cd ~/Documents/source/welfare_state_analytics`
  - **Windows**: `cd %HOMEPATH%\Documents\source\welfare_state_analytics`
1. Run `pipenv shell`
1. Run 'jupyter lab .`

### Archived instructions:
On MacOS, you can as an alternative you can install Node using `HomeBrew`.
1. Install `HomeBrew`:
```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
2. Install `Node`:
```sh
brew install node
