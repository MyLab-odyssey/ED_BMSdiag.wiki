The Battery Management System is monitoring the health of the battery pack. It measures the voltages and uses shunt resistors for passive balancing of the individual cells.

The system consists of a central **B**attery **C**ontrol **U**nit (BCU), which will also control the main contactor, with precharge- and interlock-circuit. For thermal management it will measure the coolant temperature and evaluate the cell temps as well. The BCU also monitors the current flow of the battery while driving or charging.

Every module (á 31 cells) has it's own supervisory circuit (CSE = **C**ell **S**upervisory **E**lectronics), reading the temperatures and controlling the shunt resistors. BCU and CSE are connected by a CAN-Bus.

<p align="left">
<img  src="pictures/BMS_Schematic.jpg" width="1024"/>
<p/>

[**source:** Diploma Thesis INSA Strasbourg, page 17.](http://eprints2.insa-strasbourg.fr/1243/1/GE5E-2012-ACQUAVIVA-Thesis.pdf)
