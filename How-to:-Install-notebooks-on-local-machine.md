
### Install Python

First check if you already have a recent version of Python by opening a command prompt and running `python --version` (possibly `python3 --version` on MacOS). If you get an unknown command response, or a Python version less than 3.7.6, then you need to proceed with the Python installation.

1. Download Python for [Windows](https://www.python.org/ftp/python/3.7.6/python-3.7.6-amd64.exe) or [MacOS](https://www.python.org/)
1. If the program is not automatically executed, then you need to open download folder and execute/install on the downloaded file.
1. Windows only: Tick the "Add Python to PATH" checkbox, and select "Install Now"
1. Check the installation by running `python --version` (`python3 --version` for MacOS) in a **new** terminal window.

### Install Pipenv

Run `pip install pipenv` (`pip3 install pipenv` for MacOS) in the terminal window:

### Install Git

Git is the tool used to download the project source code. The code can be downloaded without the git client by visiting the WeStAc Github page, but it is easier to use the client CLI, especially since you can use the client to download updated versions of the source code without the need of a new installation.

Download and run the `git` installer (use default settings) for your platform from [this link](https://git-scm.com/downloads).

### Install Node and npm

#### MacOS
You can download and install (double-click) the [MacOS package](https://nodejs.org/dist/v12.16.1/node-v12.16.1.pkg) from the nodejs.org web site.

#### Windows
Simply download and run the [Windows installer](https://nodejs.org/dist/v12.16.1/node-v12.16.1-x64.msi) from the nodejs.org web site.

### Install WeStAc

Use `git`to download the latest source code for WeStAc. First decide where to put the code, it can be any folder on your system where you have read-write access. On Windows, you can for instance create a sub-folder `source` in your `Documents` folder. This folder is called `source` in the instruction below.

Open a terminal and change directory to folder `source` and run the following commands:

```bash
cd "your-source-folder"
git clone https://github.com/humlab/welfare_state_analytics.git
cd welfare_state_analytics
pipenv install
jupyter labextension install @jupyter-widgets/jupyterlab-manager jupyterlab_bokeh
jupyter lab build
```
### Run WeStAc in Jupyter Lab

1. Open a terminal (command prompt)
1. Go to the `welfare_state_analytics` folder:
   * MacOS: `cd ~/Documents/source/welfare_state_analytics`
   * Windows: `cd %HOMEPATH%\Documents\source\welfare_state_analytics`
1. Run `pipenv shell`
1. Run `jupyter lab .`
