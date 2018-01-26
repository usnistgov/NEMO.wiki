This guide covers how to install NEMO on your **Microsoft Windows personal computer**, and what tools are most useful for testing and development. Once installed, you can safely try out new features and settings for NEMO, and gain insight into NEMO's internal operation with a debugger. Best practices and helpful tips are also discussed.

It can take up to 4 hours to completely work through this guide. Make sure you're comfortable, and preferably can't be interrupted.

# Upfront requirements

**You will need Administrator access to your computer to proceed.**

**You will need a GitHub account to proceed.** You can create an account at [https://github.com/](https://github.com/).

Three software programs are necessary to run NEMO on your personal computer:
* The Python programming language
* Git version control
* PyCharm Integrated Development Environment

If you already have this software installed then proceed to step # to download, configure, and run NEMO.

# Step 1: install Python 3.6+
Open your web browser and navigate to [https://www.python.org/](https://www.python.org/). Find `Download` from the site's menubar, and download the latest version of Python 3.

![Python.org](https://github.com/usnistgov/NEMO/blob/master/documentation/python.org.png)

Run the installer. The following tweaks are recommended when installing Python, and this guide will assume you follow these recommendations:
* Click "Customize installation"
* Under Optional Features
  * Check the following boxes
    * Documentation
    * pip
    * Python test suite
  * Uncheck the following boxes
    * tcl/tk and IDLE
    * py launcher
    * for all users (requires elevation)
  * Change the install location to `C:\Python36`
* Under Advanced Options
  * Check the following boxes
    * Precompile standard library
    * Install for all users
  * Uncheck all other boxes for Advanced Options

![Customize installation](https://github.com/usnistgov/NEMO/blob/master/documentation/install_python_1.png)

![Configure appropriate checkboxes](https://github.com/usnistgov/NEMO/blob/master/documentation/install_python_2.png)

![Change install location](https://github.com/usnistgov/NEMO/blob/master/documentation/install_python_3.png)

Complete the installation process. **Python is now installed.**

# Install PyCharm IDE (Professional Edition)
The PyCharm Integrated Development Environment (IDE) is a fantastic tool for Python development. You can configure runtime settings for NEMO, debug the program, and much more. There are two versions of PyCharm: community edition which is free, and professional edition which is not. This guide assumes you download and use the professional edition. If you plan to do any serious work with Python then you will want the professional edition. The professional edition comes with a 30 day evaluation period, so you do not need to purchase it immediately.

Run the installer. This guide recommends associating `.py` files with PyCharm, so that when you open a `.py` file, it opens it in the PyCharm editor rather than running the code. Also check "Download and install JRE x86 by JetBrains", which will help ensure PyCharm runs correctly. Other than those tweaks, proceed with the defaults for the PyCharm installation.

![Install PyCharm](https://github.com/usnistgov/NEMO/blob/master/documentation/pycharm_setup.png)

**PyCharm is now installed.**

# Run PyCharm

Search for "PyCharm" in the Windows Start Menu and start it.

You may be prompted with a Windows Security Alert. Click "Allow access". This allows PyCharm to access the network.

![Windows Security Alert](https://github.com/usnistgov/NEMO/blob/master/documentation/windows_security_alert.png)

There are a number of introductory screens for PyCharm, such as selecting a visual style. Select your preferences and proceed.