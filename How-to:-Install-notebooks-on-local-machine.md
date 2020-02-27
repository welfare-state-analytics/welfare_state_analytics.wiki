
### Install Python & Pipenv

First check if you already have a recent version of Python by opening a command prompt and running 'python --version'. If you get an unknown command response, or a Python version less than 3.7.6, then you need to continue with the installation.

Note to MacOS users. You
1. Download Python [Windows](https://www.python.org/ftp/python/3.7.6/python-3.7.6-amd64.exe) or [MacOS](https://www.python.org/)
1. Open download location can double-click on the downloaded program.
1. **Windows only**: Tick the "Add Python to PATH" checkbox, and select "Install Now"
1. Check the installation by opening a **new** terminal window.
  - **Windows**: Run `python --version`
  - **MacOS**: Run `python3 --version`
1. Install `pipenv` in the terminal window:
  - **Windows**: `pip install pipenv'
  - **MacOS**: `pip3 install pipenv`


Note to MacOS users: If 'python --version' return a `2.7` version, then try `python3 --version` instead
### Install Git

Git is the tool used to download the project source code. The code can be downloaded without the git client by visiting the WeStAc Github page, but it is easier to use the client CLI, especially since you can use the client to download updated code without the need of a new install.

1. https://git-scm.com/downloads
1. Download installer for your operating system e.g. [Windows](https://github.com/git-for-windows/git/releases/download/v2.25.1.windows.1/Git-2.25.1-64-bit.exe)
1. Open your download folder (just Accept EULA and press next...)

### Install WeStAc

Use `git`to download the latest source code for WeStAc. First decide where to put the code, it can be any folder on your system where you have read-write access. On Windows, you can for instance create a sub-folder `source` in your `Documents `folder. This folder is called SOURCE in the instruction below.

1. Open a terminal in the SOURCE folder.
1. Run `git clone https://github.com/humlab/welfare_state_analytics.git'
1. Run `cd welfare_state_analytics`
1. Run `pipenv install`



