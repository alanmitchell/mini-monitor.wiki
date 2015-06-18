* Log onto the router as indicated in the Dovado Quick Wizard Guide that came with the router.
* The Wizard will pop up.  Complete the selections, with the following notes.
  - On the WLAN (Wireless LAN) page, Disable the Wireless LAN.
  - On the Internet Page, if you are using the GCI cellular network, type in `web.gci` as the Access Point Name; leave the PIN Code blank.
  - The Router will restart.
* Log back into the router with the new password.
* Go to the [Dovado Firmware Page](http://www.dovado.com/en/support/firmware) and determine the latest firmware version for the router.  On the Home page of the Router setup, the firmware installed on the router is listed.  If this is not the most recent, go to the Upgrade menu choice on the sidebar and go through the upgrade process for the router.  This is not essential if the installed firmware on the router is **at least version 7.3.4**.
* Select `Internet` from the sidebar and `Connection Tracker` from the top menu bar.  Check the box to Enable the Connection Tracker.  The Connection Tracker periodically checks the Internet connection and takes remedial action to restore it, if necessary.  Cycling power to the cell modem USB port is used as a last resort.  It is very important to enable this feature.
  - For `IP Address 1` type in `8.8.8.8` (a Google DNS server)
  - For `IP Address 2` type in `4.2.2.2` (a Level-3 DNS server)
  - For the `Interval` type in `15` minutes
  - For `Failure Handling` select `Redial and Restart`
  - Click the `Save Settings` button
* Select `Modem` from the sidebar and `Modem Settings` from the top bar.  Verify that the Access Point Name setting from the wizard is shown. If not, uncheck `My service does not require APN` and fill in the Access Point Name.  Click the `Save Settings` button.
* Select `Restart` from the sidebar and click the `Restart` button.
* Note that the router will often take 2 to 3 minutes to connect to the Internet (solid light on modem) even though the web interface to the router is available within about one minute.
* The Setup process is complete.