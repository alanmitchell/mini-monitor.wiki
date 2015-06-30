Here is the schematic of the circuit that interfaces the one-wire sensors with the USB port on the Raspberry Pi.  Analysis North hopes to complete a small production run of these circuits by Fall 2015.

[[images/onewire_schematic.jpg]]

And the Parts list is:

* **FTDI Cable**: FTDI USB to TTL 5V Cable, [Sparkfun DEV-09718](https://www.sparkfun.com/products/9718)

* **U1**:  [Embedded Data Systems HA7S Module](http://www.embeddeddatasystems.com/HA7S--ASCII-TTL-1-Wire-Host-Adapter-SIP_p_23.html), ASCII TTL to 1-Wire Host Adapter SIP

* **J1**: 2.1mm x 5.5mm Barrel Jack, [Sparkfun PRT-10811](https://www.sparkfun.com/products/10811).  A 5 VDC power supply plugs into this jack to power the one-wire sensors that require power (DS18B20 temperature sensors do not require power; Analysis North Motor Sensors do require power).  Current demands are less than 100 mA.  A power supply separate from the Raspberry Pi supply was necessary in many situations due to transients and noise collected on the sensor power line that interfered with the operation of USB peripherals and the Pi.

* **J2**: RJ45 jack mounted on a breakout board for easier incorporation into the stripboard.  The Sparkfun [RJ45 Jack PRT-00643 and RJ45 Breakout Board BOB-00716](https://www.sparkfun.com/products/716) are used here.

* **D1**: TVS Diode, 5VM, 7.5VC, 1.5KE, Vishay ICTE5-E3/54GICT, from [Digi-Key](http://www.digikey.com/product-detail/en/ICTE5-E3%2F54/ICTE5-E3%2F54GICT-ND/2880325).  This component absorbs transients on the line powering the 1-wire sensors.

Here is a picture of the stripboard version of this circuit:
[[images/onewire_stripboard.jpg]]

