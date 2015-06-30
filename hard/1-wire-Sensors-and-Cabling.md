The diagram below shows the basic design of a 1-Wire sensor network used with the Mini-Monitor system.

[[images/1_wire_cabling.png]]

CAT-5 or CAT-6 patch cord cables are used to connect the Mini-Monitor to the first sensor, connect the first sensor to the second sensor, etc.  At each sensor node an RJ45 Y splitter is used split the trunk cable off to the sensor.  Here is a picture of one node, showing the Green trunking cables and a 1-wire temperature sensor connected at the node.  The cabling from the splitter to the sensor should be kept relatively short, less than 10 feet.  Trunk runs can be as long as needed to reach the next sensor.

[[images/1_wire_junction.jpg]]

Selection of the RJ45 splitters is very important.  A number of models were tried that had very poor reliability.  We discovered that the models that reliably worked have the RJ45 clips oriented the same way on the input and output sides of the splitter.  The picture below shows a good splitter, and the clip for the cable on the left is pointed up, and the clips for the two cables on the right are also pointed up.

[[images/correct_splitter.jpg]]

Sources where we found good splitters were:

- [iButtonLink T-Box splitter](http://www.ibuttonlink.com/products/t-box)
- Some splitters on Amazon.  From the picture, [this model](http://www.amazon.com/RJ45-Ethernet-Splitter-Connector-Adapter/dp/B00W46L54S/) appears to be correct.  Return them if the clips are not placed on the same side.

### 1-Wire Temperature Sensors

XYZ

### 1-Wire Analysis North Motor Sensors

ABC
