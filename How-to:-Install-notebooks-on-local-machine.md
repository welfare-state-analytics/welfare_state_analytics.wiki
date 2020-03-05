Note to MacOS users! Please replace any occurrence of the commands `python` and `pip` with `python3` and `pip3` in the instructions below.

### Install Python

First check if you already have a recent version of Python by opening a command prompt and running `python --version`. If you get an unknown command response, or a Python version less than 3.7.6, then you need to proceed with the Python installation.

Download and execute the Python installer for [Windows](https://www.python.org/ftp/python/3.7.6/python-3.7.6-amd64.exe) or [MacOS](https://www.python.org/). If the installer isn't executed automatically, then you need to double-click the downloaded file. Just follow the instructions using default settings. Note! On Windows you tick the "Add Python to PATH" checkbox.

You can check the installation by running `python --version` in a **new** terminal window.

### Install Git

Git is the tool used to download the project source code. The code can be downloaded without the git client by visiting the WeStAc Github page, but it is easier to use the client CLI, especially since you can use the client to download updated versions of the source code without the need of a new installation.

Download and run the `git` installer (use default settings) for your platform from [this link](https://git-scm.com/downloads).

### Additional MacOS Installs

Install XCode by running `xcode-select --install` in a terminal. Also install required certificates by running (i.e. double-click) the `Install Certificates.command` program found in your `Applications/Python 3.7` folder. 

### Install Node

#### MacOS
You can download and install (double-click) the [MacOS package](https://nodejs.org/dist/v12.16.1/node-v12.16.1.pkg) from the nodejs.org web site.

#### Windows
Simply download and run the [Windows installer](https://nodejs.org/dist/v12.16.1/node-v12.16.1-x64.msi) from the nodejs.org web site.

### Install WeStAc

First you need to decide where to put the WeStAc source code, it can be any folder on your system where you have read-write access. On Windows, you can for instance create a sub-folder `source` in your `Documents` folder. To install WeStAc you should open a command terminal, change directory to the selected folder and run the following commands:

```bash
cd "your-source-folder"
git clone https://github.com/humlab/welfare_state_analytics.git
cd welfare_state_analytics
pip install pipenv
pipenv install
jupyter labextension install @jupyter-widgets/jupyterlab-manager jupyterlab_bokeh beakerx-jupyterlab
jupyter lab build
```

If install fails you can try this:
```bash
pipenv shell
pip install numpy
```

On MacOS you also need to the Appnope package:
```bash
pip install appnope
````
### Run WeStAc in Jupyter Lab

Open a terminal and run the following commands:
```bash
cd "your-source-folder"/welfare_state_analytics
pipenv shell
jupyter lab .
```
### Fancy Looking Tables
To get `beakerx`'s feature-rich tables you must have Java installed on your system. You can run `java -version` to find out if you already have `java` installed on your system. You can for instance download AOpenJDK from https://adoptopenjdk.net/installation.html. [MacOS](https://adoptopenjdk.net/installation.html#x64_mac-jre) or [Windows](https://adoptopenjdk.net/installation.html#x64_win-jre).