This document summarizes the Sensor Reader classes that are currently available for the Mini-Monitor.  Each of these classes knows how to read data from a particular type of device.  As described on the main [[Software]] page, a Reader is enabled in the `READERS` variable found in the Mini-Monitor settings file.

Each section below describes a Reader and lists the values that are read by the Reader.

### 1-Wire Sensor Reader

**Class Name:** `ha7s.HA7Sreader` (named after the hardware module used to read the 1-Wire sensors).

This reader reads the temperature (1-Wire family code 28) and switch sensors (1-Wire family code 12) present on a 1-Wire sensor network.  The Mini-Monitor hardware components associated with Reader are the CV3 and PS2 components described on the [[Hardware]] page.  The Sensor ID and Values returned by this reader are simply:

| Sensor Type | Sensor ID | Value |
|-------------|-----------|-------|
| Family 28 Temperature Sensors | Unique 1-Wire ID of the Sensor, e.g. `28.EFED4C050000` | The average temperature in degrees F over the logging period. |
| Family 12 Switch/State Sensors | Unique 1-Wire ID of the Sensor, e.g. `12.FDF4A0000000` | The state of Channel A of the Sensor: 1 for High Voltage, 0 for Low Voltage.  Every change of state of the sensor during the logging interval is reported. |

