Find useful information about the CAN-Bus and tools

1\. **The CAN-Shield**  
Most microcontrollers needs a special CAN-Controller and CAN-Transceiver for CAN-Bus communication. When you use an Arduino UNO you need a CAN-Bus shield for this purpose.
Other microcontrollers like Teensy or Particle Photon include the CAN-Controller. Then you will only need a additional CAN-Transceiver for the bus connection.

A very common CAN-Controller is the **MicroChip MCP2515. This one is used in the ED BMSdiag project.** On some CAN-Shields the MCP2551 transceiver is used. Modern designs will use a ESD hardened type: MCP2561 or MCP2562.

2\. **Using the CAN-Controller**  
The MCP2515 CAN-Controller uses a SPI-Bus for communication with the microcontroller (MCU). Four signal lines are used as follows:

|Signal|Purpose|
|------|-------|
|SCLK|Serial Clock|
|MOSI|Master Out Slave In: data from MCU to device|
|MISO|Master In Slave Out: data from device to MCU|
|CS|Chip Select: select active device|

>Sometimes CS is called Slave Select (SS).
Find addidtional information about the [SPI-Bus @Wikipedia](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus).

3\. **Chip Select (CS)**  
The ED BMSdiag software will use a CS signal on the Arduino UNO on pin 10 as default. **If you use a CAN-Shield with another CS pin for the MCP2515, please change the default definition in the `ED_BMSdiag.h` file to the correct CS pin:**  
```
#define CS     10  //!< chip select pin of MCP2515 CAN-Controller
```

4\. **What CAN-Shield should I buy?**

|Shield / Vendor|GPIO voltage| CS Pin |ESD protection|Termination|Remark|
|---------------|:--------:|:------:|:------------:|:---------:|------|
|[Sparkfun v1.3](https://www.sparkfun.com/products/13262)|5V|10|ESD diode|active|w/o included headers|
|[CANdiy v2.0](http://www.watterott.com/de/Arduino-CANdiy-Shield)|**5V or 3.3V**|10|in transceiver|jumper|headers to be soldered|
|[Seeedstudio v1.2](http://wiki.seeed.cc/Platform/Arduino/CAN_BUS_Shield/)|5V|**9**|-|switch|headers fitted|
|[Aptotec v1.2](https://www.amazon.de/gp/product/B00XQ4HGH2)|5V|10?|-|switch|headers fitted|
 >Recommended is a shield with a ESD diode or with a modern transceiver!
