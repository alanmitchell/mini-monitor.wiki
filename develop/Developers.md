This section of the Wiki is aimed at developers who wish to better understand and perhaps modify the Mini-Monitor software.  The code is thoroughly commented, but the documents described below are meant to provide higher level documentation for the application.  It is recommended that the [[Software Introduction|Software]] document be read as a prerequisite to this document.

Mini-Monitor is a Python 2 application and is currently running with Python 2.7.3 on the Raspberry Pi running a Raspbian Debian Linux distribution, 3.12.28+ #709.  On the Raspberry Pi, the Python code for the application is found in the `pi` user's directory space in the folder `/home/pi/pi_logger`.  References to file paths in the following text will all be relative to that directory.

### Main Script to start Mini-Monitor

The main script that runs to start the Mini-Monitor is the `pi_logger.py` script.  This script is the first place to start to understand the software.  In this script, a `LoggerController` object is created to orchestrate the process of acquiring sensor readings and summarizing those readings before delivering them to the `HttpPoster` object which posts them to the Internet.

The main `pi_logger.py` script is started by the standard `rc.local` script that the Raspberry Pi runs at the end of its boot up process.  In order to include the `rc.local` script in the Mini-Monitor source code, a symlink is created from the standard `/etc/rc.local` file to an `rc.local` file located in the Mini-Monitor software folder at `system_files/rc.local`.  It is valuable to look at this file for other details on the Mini-Monitor start-up process.

### Reader Files

The Mini-Monitor is designed so that is easy to mix different sensor types and data sources in the data acquisition process.  As described in the "Configure Settings File for your Application" section of the [[Software]] document, the user selects which Reader classes to include in their particular data acquisition application.  Each Reader class knows how to gather data from a particular data source, e.g. a 1-wire sensor network or a particular boiler type.  The `READERS` setting holds that list of classes.  You can see that the list items for the `READERS` setting are in the format of `<file>.<class name>`.  All of these files are located in the `readers` directory of the application.

Each specific Reader class inherits from `readers/base_reader.Reader`.  The specific Reader class only needs to implement a `read()` method.  The requirements for that `read()` method are described in the `base_reader.Reader` base class.  Basically, the `read()` method returns a list of sensor readings.

A number of equipment manuals are available that relate to the existing Reader classes.  These are listed and are accessible from the [[Relevant Manuals]] page.

So, to add a new type of data source to the Mini-Monitor software, you only need to write a new Reader class and put that class in the `readers` directory.  Then, add the class to the `READERS` variable found in the Settings file, described in the next section.

### Settings File

In the [[Software]] document, the Settings file was described in detail.  This file controls the types of data sources the deployed Mini-Monitor will collect data from and controls a number of other data collection parameters.  The Settings file that is used by the deployed Mini-Monitor is found at `/boot/pi_logger/settings.py`.  This file is not in source control because it contains a secret Store Key for the BMON system receiving the data, and it as setting specific to the particular application being deployed.  There is a sample Settings file that is kept in source control and is present at `system_files/settings_template.py`.

If you add a new Reader class to the Mini-Monitor software, you should add the `<file>.<class>` name to the `READERS` variable in both the sample Settings file and the operational Settings file for the Mini-Monitors you have deployed that need to use the new Reader.

### Cron Tasks

The Mini-Monitor system has a Cron job that runs every 15 minutes and executes the `scripts/cron_15m.py` script.  This script performs a number of health checks on the Mini-Monitor, records some some summary information in the application log file, and performs a few other tasks that should run in a process independent of the main Mini-Monitor software.