This section of the Wiki gives details on the hardware components and interconnection required to build a Mini-Monitor system.  The block diagram below shows the main components of the Mini-Monitor system.

[[images/system_diagram.png]]

The picture below shows an assembled version of the Mini-Monitor.  Not all components present in the block diagram are present in this particular Mini-Monitor.  In particular, the CV2, which is used to read data from an AERCO boiler is not present, because an AERCO boiler is not present in this building.  Also, the clamp-on ferrite cores, F1 - F5 are not present in picture.  The two power supplies, PS1 and PS2, are outside of the Mini-Monitor enclosure, so are not shown in the picture.  It is also worth noting that the Mini-Monitor in the picture was constructed with a Raspberry Pi model B computer (component CO1), but all recent Mini-Monitors use the preferred model B+ version of the Raspberry Pi.

[[images/mini-monitor_pic.jpg]]

The rest of this document provides additional detail on the components that make up the Mini-Monitor and provides additional hardware assembly detail.  Software configuration issues are documented elsewhere in this Wiki.

## Part CO1, Raspberry Pi B+ Computer

This is a small Linux computer, available from many different sources.  Here is the [[product website|https://www.raspberrypi.org/]].  The Mini-Monitor will work with the orignal model B, but the model B+ has a more stable internal power system, more USB ports, and a more reliable SD card connector.  The software for the Mini-Monitor has **not** been tested on the new model Raspberry Pi 2 model B.  The SD Card image provided for the Mini-Monitor will not work with that model, as the operating system configuration is slightly different.

We have been using a simple plastic case for the Pi, many are available and suitable.  The model B+ Pi takes a micro-SD card, and the Mini-Monitor SD card images are meant to fit on an **8 GB micro-SD Card**.  We have typically used cards made by SanDisk.

## Part CR1, Dovado Tiny Cellular Router

The Mini-Monitor system needs access to the Internet to post the data collected by the system.  There are a number of options possible for Internet access including:

- Direct Ethernet connection to an existing building network that has Internet access.
- Use of a USB WiFi adapter plugged into the Raspberry Pi to access an existing WiFi network.
- Use of a cellular router to provide Internet access through a mobile wireless network, which is the option shown in the diagram and picture above.

More detailed information on Internet access is provided in the [AHFC Building Monitoring System Design Guidelines Report](../../bmon/wiki/reports/monitoring_system_design_guidelines.pdf), Section 3.

The cellular router shown in the diagram and picture above is a Dovado Tiny router.  The router requires the use of a separate USB Cellular Modem, which is described in the next section.  We have purchased the Tiny router through [WirelessGear](https://wirelessgear.com.au/), located in Australia.  The power supply shipped with the router does not fit US power outlets.  We have addressed this by sharing the Raspberry Pi power supply, PS1, with the Tiny (as discussed later); however, an alternative is to buy a suitable US-configured power supply, such as Super Power Supply AC / DC Adapter Cord 5V 2A (2000ma) 3.5mm x 1.35mm Wall Plug, available through [Amazon](http://www.amazon.com/Super-Power-Supply%C2%AE-Certified-3-5x1-35mm/dp/B00DHR641M) or EBay.  Also, [MovingWiFi](http://movingwifi.com/) out of England sells the Dovado Tiny router with a US power supply as an option, but prices have tended to be higher from this source.

For details on configuring the Dovado Tiny router, please see this article: [[Configuring the Dovado Tiny Cellular Router]].

## Part CM1, USB Cell Modem

XYZ