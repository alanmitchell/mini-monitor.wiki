Here is the schematic of the circuit that interfaces the one-wire sensors with the USB port on the Raspberry Pi.

[[images/1wire_schematic.png]]

The circuit can be built in two different ways.  *Option 1* is the circuit currently being used in Mini-Monitor installations.  It utilizes the [[HA7S 1-wire Module|http://www.embeddeddatasystems.com/HA7S--ASCII-TTL-1-Wire-Host-Adapter-SIP_p_23.html]], which is on its last production run.  The correct [[Reader file|Available Sensor Readers]] for this `ha7s.HA7Sreader`.  When this module becomes unavailable, *Option 2* of the circuit can be utilized, although a Reader file has not been finalized for this Option; the `onewire.OneWireReader` using the OWFS one-wire library will be the starting point for this new Reader.

And the Parts list for this circuit is available in this [[Excel Workbook|files/1wire_bom.xlsx]].  A 5 VDC power supply plugs into the circuit to power the one-wire sensors that require power (DS18B20 temperature sensors do not require power; Analysis North Motor Sensors do require power).  Current demands are generally less than 100 mA.  A power supply separate from the Raspberry Pi supply was necessary in many situations due to transients and noise collected on the sensor power line that interfered with the operation of USB peripherals and the Pi.

Bare circuit boards can be ordered from OSH Park at a very affordable price (three boards for $18.20).  Here is a link to the order page:

<p>  <a href="https://oshpark.com/shared_projects/cqbJmohq"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a></p>

Fully assembled units can be purchased from [[Analysis North|http://analysisnorth.com/]].

Here is a picture of the assembled circuit board (Option 1):
[[images/1wire-pcb.jpg]]

Here is a picture of the circuit assembled in the case:
[[images/1wire-assembled.jpg]]
