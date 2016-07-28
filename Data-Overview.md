The collected data will presented in section for better readability.

When data is collected normally you get a status message like this "Reading data........". Each dot stands for a successful measurement.

1. **Time and Odometer**

 `Time [hh:mm]: 08:20,   ODO : 19221 km`  
 The current time from the multifunction display and the Odometer reading in *km*.

2.  **General Battery Data**

  `SOC : 100.0 %, realSOC: 96.2 %`  
  Battery State of Charge. *SOC* will display the value of the dashboard gauge. *realSOC* is the internal value of the BMS

   `HV  : 385.8 V, -1.25 A, -0.48 kW`  
   High Voltage readings of the battery. Total voltage, the current and the power.

   `LV  : 13.0 V`  On-board voltage of the 12V-battery and the DC/DC (while car is activated).

3. **Cellvoltages from the BMS**

  `CV mean : 4144 mV, dV = 53 mV`  
  `CV min  : 4113 mV`  
  `CV max  : 4166 mV`

  Cell voltages as mean, minimum and maximum value. `dV` is the delta between min and max.

  `OCVtimer: 1142 s`  
  Time to achive **O**pen **C**ell **V**oltage state of the battery.

4. **Capacity Measurement of the BMS**

  `Last measurement      : 0 day(s)`  
`Measurement estimation: 0.818`  
`Actual estimation     : 0.810`

  The BMS does monitor the capacity of all individual cells during charge. It will show the number of days since the last successful measurement.  
  `0 day(s)` indicate refreshed values. This counters is reset by the BMS itself and can not manually be altered.  
  The quality of the measurement will be estimated. Values >0.8 indicate a reliable result. The quality will be improved by a large ∆SOC - so beginning a charge from 20% to a full 100% will get an estimate of about 0.85 .

  `CAP mean: 18472 As/10, 51.3 Ah`  
  `CAP min : 17881 As/10, 49.7 Ah`  
  `CAP max : 18958 As/10, 52.7 Ah`

  Beside the individual data the BMS will calculate a capacity estimate for a reference temperature of about <nobr>25 *°C*</nobr>. These values do not indicate the real charge!

5. **High Voltage Contactor**

  `HV contactor state ON, low current: 12 s`  
  `cycles left   : 295902`  
  `of max. cycles: 300000`

  The car has a special high voltage, high current contactor to disconnect from the battery system when it is inactive. Here you get the cycles of the contactor left (and the possible count - by design). The ON / OFF / Low Current state is monitored and indicated by a counter in seconds.

  In addition the isolation on the DC circuit will be measured:  
  `DC isolation  : 5730 kOhm, NO FAULT`. A fault will be reported by values under <nobr>1000 *kOhm*</nobr>.

6. **Battery Temperatures**

  `Temperatures Battery-Unit /degC:`  
  `module 1: 29.8, 36.5, 31.3`  
  `module 2: 30.8, 37.8, 31.6`  
  `module 3: 30.2, 35.7, 30.3`  
  `mean : 32.7, min : 29.8, max : 37.9`  
  `coolant : 27.7`

  Monitor the temperature of the battery system. Each Module has three thermal sensors. When the middle sensor is about 8 to <nobr>10 *°C*</nobr> higher as the two on the edge, the module is probably balancing the cells. By design the active cooling system will keep the temperature below <nobr>45 *°C*</nobr>.

7. **Individual Cell Statistics**

  Here you will find the real measurements of the BMS (done during a charge). A good battery will have only one cell with a slightly lower voltage than the maximum value (about <nobr>`dV = 25 mV`</nobr> ). Please also monitor the standard deviation `s`. It will give you an idea about the scattering of the voltages around the mean value. Standard deviation of <nobr>`s < 5 mV`</nobr> are good.

  `CV mean : 3763 mV, dV = 28 mV, s = 4.09 mV`  
  `CV min  : 3748 mV, # 91`  
  `CV max  : 3776 mV, # 66`

  Those statistics will also be calculated for the cell capacities:

  `CAP mean: 19292 As/10, 53.6 Ah`  
  `CAP min : 18584 As/10, 51.6 Ah, # 62`  
  `CAP max : 19801 As/10, 55.0 Ah, # 91`

  **The cell with the minimal capacity will limit the usable energy of the complete battery. The cells are connected in series and the weakest cell will run down first.**

  So <nobr>**51.6 Ah**</nobr> is the minimal capacity of the pack , measured on cell #62.
