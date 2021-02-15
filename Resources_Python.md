# Python quick start

## Installing

### Mac OS

If you have a MacOS device, the operating system itself comes with `Python 2.X` installed. To check your python version, in the `Terminal` type

``` bash
python --version
# you will see your python version number below
# Python 2.7.16
```

If you expect to code more Python in the future, `Python 3` is recommended because `Python 2` is no longer supported officially. The easiest way to have Python 3 installed is to download it from the [official website](https://www.python.org/downloads/). Once you have the latested version downloaded and installed by following the installer's instruction, in `Terminal`, run

``` bash
python3 --version
# you will see your python version number below, if not you will need to try re-installing it
# Python 3.9.1
```

### Windows

To download and install Python, head to [python.org/downloads](https://www.python.org/downloads/) then download the latest of version for Windows. After opening the Python installer, **it is recommeded to check "Add Python 3.X to PATH"** box before you proceed (It will make your life easier, unless you know what you're doing). Then click "Install Now". When the installation is finished, if you're seeing **"Disable path length limit"**, click it and then click "Yes". Afterwards, open either `Command Prompt` or `PowerShell` and run

``` bash
python --version
# you will see your python version number below, if not you will need to try re-installing it
# Python 3.9.1
```

## To run code

### Mac OS

For Python 2.x, in `Terminal`, run

``` bash
cd Path/to/the/file
python filename.py
```

For Python 3.x,

``` bash
cd Path/to/the/file
python3 filename.py
```

### Windows

In either `Command Prompt` or `PowerShell`, run

``` bash
cd Path/to/the/file
python filename.py
# notice that the command is "python" instead of "python3" 
```

## Package manager (PIP)

`PIP` or `PIP3`, the Python package manager (similar to a library manager) is already installed if you are using `Python 2 >=2.7.9` or `Python 3 >=3.4` downloaded from python.org on a Mac. For Windows, the installer installs it by default as well unless you customized the installtion. With `pip` or `pip3`, you can manage(install/uninstall/update) packages that are needed for your python projects. Leveraging `objects` and `functions` from additional pacakges/libraries/modules can be very useful for you to code less but achieve more.

### Mac OS

>If you're on `python 2.x`, use `pip`. If you're on `python 3.x`, use `pip3` instead.

``` bash
pip --version
# pip 19.3.1 from /Library/Python/2.7/site-packages/pip-19.3.1-py2.7.egg/pip (python 2.7)
```

``` bash
pip3 --version
# pip 20.3.3 from /usr/local/lib/python3.9/site-packages/pip (python 3.9)
```

### Windows

``` bash
pip --version
# pip 20.3.3 from c:\Users\yourusrname\AppData\Local\Programs\Python\Python391\lib\site-packages\pip (python 3.9)
```

### Install packages

If you are starting off from an **existing** Python project, at the top of the `filename.py`, you might see

``` python
import requests
```

Whenever you see `import packagename`, it implies that the code is using an external `module` called "packagename". If you fail to run your python code and prompted that you are missing a package, you will need to install the corresponding package with `pip` or `pip3`. The error message says

``` bash
ModuleNotFoundError: No module named 'requests'
```

To install the missing package, run

``` bash
pip install requests
```

or

``` bash
pip3 install requests
```

Then you can run your python code again without a problem.

## Trouble shooting

Sometimes, you might run into issues when you're trying to install packages that require higher system permission. They might be related to internet security, system modification, or hardware access like microphone or camera.

For example, if you're installing `requests` with `pip`,

``` bash
ERROR: Could not install packages due to an EnvironmentError: [Errno 13] Permission denied: '/Library/Python/2.7/site-packages/requests-2.25.1.dist-info'
Consider using the `--user` option or check the permissions.
```

To solve this, run

``` bash
pip install requests --user
# using --user option allows you to install the package specifically to your current system user account, but not the machine (all users)
```

alternatively, run

``` bash
sudo pip install requests
# not recommended
# sudo mean granting "Super User" permission to the installation, if the what you're executing is malicious (possibly a virus), your computer is at risk.
```

## Best Practice - Virtual Environment (optional)

As you might have already noticed, you are dealing with many different verions of python and packages throughout the entire process. When you are installing python or packages on your terminal, there will be only one copy of a specific version on your computer. That said, all the python code you run, with whatever user login, refers to the same version of python or package.

What if you want to keep a separate coding environment that has a specific version of python or package installed, which **will not interfere** with what you have already installed on your machine.

Usually, developers maintain a `virtual environment` that has a specific version of python and package installed in that specific `virtual environment` independant from the main computer system, to ensure the stability of the project, especially when the project is incorporating a sheer amount of modules. Treat `virtual environment` as "a separate OS running in an OS (operating system)". In other words, the chance to run into problems will be lowered even when the python project is being ran on another device, since the `virtual environment` is discrete and replicable.

If you’re on Python 3, run

``` bash
pip install virtualenv
```

After `cd` to your working directory, you will create the virtual environment, which is named to be `env` by running the below

``` bash
# Python 2:
virtualenv env

# Python 3:
python3 -m venv env

# of course you can rename "env" to be something else
```

Once the virtual environment is being created, activate the environment by

``` bash
source env/bin/activate
# then you will see the below result on your terminal
(env) $
```

From now on, whatever you install or run lives in this `virtual environemnt` which is named `env`. Again, this environment completely discrete from what you installed on your main system, so whatever mistakes you made here will not mess with your main system. So you are free to install, upgrade, downgrade to fit your project programming need.

When you're done, to quit the `virtual environment`, run 

``` bash
deactivate
# then you will see the below result on your terminal, notice (env) is gone
$
```

After deactivating the virtual environment, your operations, including installing of packages, will be tied to your MacOS.

## Author
by [Jason Tse](https://github.com/jasontsemf/), Graduate Assistant - IMA_OkRobotReboot_2021, 02/14/2021