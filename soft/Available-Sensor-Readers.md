This document summarizes the Sensor Reader classes that are currently available for the Mini-Monitor.  Each of these classes knows how to read data from a particular type of device.  As described on the main [[Software]] page, a Reader is enabled in the `READERS` variable found in the Mini-Monitor settings file.

Each section below describes a Reader and lists the sensor information that is returned by the Reader.  For each sensor read by the Reader, the following information is returned:

**Sensor ID**:  This is a string ID that identifies the particular sensor being read.

**Value**:  This is the current numeric sensor reading.

**Reading Type**:  This indicates the type of value being read by the sensor, with the following three possibilities:

- **VALUE**: An analog value that varies continuously across a range of possible values.  For this Reading Type, the Mini-Monitor will average all of the sensor values that are read during a logging period and post that average value to the BMON web database.
- **STATE**: STATE values are discrete values that indicate that the sensor is in a particular mode or state.  Examples include On/Off switch values, or alarm states for a particular device.  During one logging period, the Mini-Monitor will Post a reading to BMON for every time the sensor state value changed.  In addition, the Mini-Monitor will always post the last state value read during the logging period.
- **COUNTER**: A sensor having a Reading Type of COUNTER is a one that accumulates a count of some quantity, e.g. energy used or gallons of flow.  For COUNTER sensors, the Mini-Monitor will post the last counter value read during a logging period.

Here are the currently available Sensor Readers:

### 1-Wire Sensor Reader

**Class Name:** `ha7s.HA7Sreader` (named after the Embedded Data Systems HA7S hardware module used to read the 1-Wire sensors).

This reader reads the temperature (1-Wire family code 28, e.g. DS18B20 sensors) and switch sensors (1-Wire family code 12, e.g. DS2406+ sensors) present on a 1-Wire sensor network.  The Mini-Monitor hardware components associated with Reader are the CV3 and PS2 components described on the [[Hardware]] page.  The Reader returns the current sensor readings for all of the compatible 1-Wire sensors on the network.  The table below shows the information returned for each compatible type of 1-Wire sensor: 

| Sensor Type | Sensor ID | Value | Reading Type |
|-------------|-----------|-------|------------|
| Family 28 Temperature Sensors | Unique 1-Wire ID of the Sensor, e.g. `28.EFED4C050000` | Temperature in degrees F | VALUE |
| Family 12 Switch/State Sensors | Unique 1-Wire ID of the Sensor, e.g. `12.FDF4A0000000` | The state of Channel A of the Sensor: 1 for High Voltage, 0 for Low Voltage. | STATE |

