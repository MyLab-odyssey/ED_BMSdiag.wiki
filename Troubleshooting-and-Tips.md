Some tips and tricks to get you up and running...

## CAN controller initialized?
Check wether the CAN controller (MCP 2515) is really initialized by the software. Load the CAN_receive.ino file (from Arduino > libraries > MCP_CAN_lib_15 > examples) and run it.  
When you get the Message "MCP2515 Initialized Successfully!" the controller was found.
If the init fails ("Error Initializing MCP2515...") check if the used Chip Select (CS) of the board is corresponding with the code
```#define CS 10```.

## Wiring correct?
When the CAN controller is working and you do not get CAN messages with the CAN_receive.ino, you have to check the wiring of the ODB2 to CAN shield connections.  
Find testpoints on the shield so you can measure the connection with a continuity test of a multifunction meter. It is a good idea to fit extra headers on the testpoints and check the pinout against the schematic:

Sparkfun CAN shield: [[pictures/Sparkfun_Connectors.jpg]]
CANdiy shield: [[pictures/CANdiy_Connectors1.jpg]] [[pictures/CANdiy_Connectors2.jpg]]
