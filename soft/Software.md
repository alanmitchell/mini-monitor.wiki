This section of the Wiki explains how to install and configure the Mini-Monitor software on a Raspberry Pi computer.  There are three steps to installing and configuring the Mini-Monitor software.

1. Download, unzip, and install the Image file containing the Mini-Monitor software onto an SD card.
2. Insert the SD card into a PC and edit the Settings file to configure the Mini-Monitor for your application.
3. Boot the Raspberry Pi with the SD card, log on, and upgrade the Mini-Monitor software to the newest release.  Reboot to begin using the newest software.

Each of these three steps is described in more detail in the following sections.

### Download and Install Mini-Monitor SD Card Image

The Raspberry Pi uses an SD card as a solid-state drive for storage of the operating system and all programs and user data.  We have made a complete image of the SD card containing the Raspian Operating System and the entire Mini-Monitor software application.  You can download a Zipped version of this image from the link below.  The file is about 1 GB in size so will take some time to download.

[Mini-Monitor SD Card Image (1GB)](http://analysisnorth.com/mini_monitor/mini_monitor_sd.zip)

First unzip the file to extract a '.img' file, which is the SD card image. Use the [instructions here](https://www.raspberrypi.org/documentation/installation/installing-images/) under the "WRITING AN IMAGE TO THE SD CARD" heading to write the image to an 8 GB micro-SD card, if you are using a Raspberry Pi B+ or a standard 8 GB SD card for the older model B Pi.

### Configure Settings File for your Application

Once you have created the SD card, the next step is to edit the special Mini-Monitor Settings file on the SD card to configure the monitor for your application.  The SD card has a partition that is readable on a Windows PC, Mac, or Linux computer.  On a Windows PC it will show up as a drive labeled "boot".  On that drive, you will find the Mini-Monitor Settings file at this file path:

    <drive letter>:\pi_logger\settings.py

Open this file in a text editor; Windows Notepad will work.  This file is essentially a [Python](https://www.python.org/) code file, but the only types of statements in the file are comments (any text appearing after a "#" symbol) and variable assignment statments, like:

```python
LOGGER_ID = 'test'
```

The rest of this section will explain they key variables that can be altered in this file.  Excerpts from the file will be shown followed by an explanation of setting.

```python
# The unique ID of this particular logger, which will be prepended to
# sensor IDs.
LOGGER_ID = 'test'
```

Each Mini-Monitor needs to be assigned an ID name that is unique across all of the Mini-Monitors that posting data to a particular BMON web site.  It should be kept to 13 characters or less, and only use letters and numbers.  An example is 'Okla511', which was used for a building at 511 Oklahoma Street.  As shown in the example above, the ID string must be enclosed in single or double quotes.

```python
# The intervals for reading sensors and for logging readings
READ_INTERVAL = 5     # seconds between readings
LOG_INTERVAL = 10*60  # seconds between logging data
```

The `READ_INTERVAL` setting controls how often the Mini-Monitor reads the sensors attached to it.  The value is expressed in seconds, and in general it should be a value of 5 seconds or longer.  The `LOG_INTERVAL` expressed in seconds determines how often the sensor readings are summarized and posted to the BMON server.  As you can see in the example above, a math expression can be used, such as `10 * 60`  If `READ_INTERVAL` is set to 5 seconds and the `LOG_INTERVAL` is set to 10*60 or 10 minutes, sensors will be read 120 times before they are posted to the BMON server.  For analog sensors or readings, for example temperature, the 120 readings are averaged together before being posted to the BMON server.  A post is timestamped in middle of the 10 minute interval, since the posted value represents conditions occurring throughout the interval.

For sensor or readings that are state values, such as On/Off or perhaps a Fault Code, every change of state that occurs in the 10 minute interval is posted as a separate reading value.  The last state recorded in the interval is also posted, even if no change occurred in the interval.

### Upgrade Mini-Monitor Software to Newest Release
