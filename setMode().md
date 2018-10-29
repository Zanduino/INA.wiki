## setMode(ModeValue[,deviceNumber]);

The device specified in the optional parameter "deviceNumber" is set to the specified mode; if the parameter is not specifed then all INA2xx devices located are set to the specified mode. The Mode names shown below in uppercase can be used directly in programs as they are defined as constants.

The INA2xx devices have various operating modes.  The two main modes are "continuous" (the default) and "triggered". In continuous mode the devices performs measurements in the background and then places the results in the appropriate registers, then goes off and repeats the process. This means that new values are continually written to the registers without user interaction. The triggered mode will only perform measurements when explicitly triggered by the user.  Both of these modes have sub-modes which let conversions be limited to either the shunt measurements or the bus measurements or to both. The list of possible modes is as follows:
<table>
 <th>Mode Value<br>(Binary)</th>
 <th>Mode Description</th>
 <th>Program Constant</th>
 <tr>
  <td>000</td>
  <td>Power Down mode with minimal energy consumption. No measurements are taken until the device is powered up with either a reset or explicitly writing a different mode to the configuration register</td>
  <td>INA_MODE_POWER_DOWN</td>
 </tr>
 <tr>
  <td>001</td>
  <td>Triggered Shunt mode. When triggered, perform a single shunt voltage conversion only</td>
  <td>INA_MODE_TRIGGERED_SHUNT</td>
 </tr>
 <tr>
  <td>010</td>
  <td>Triggered Bus mode. When triggered, perform a single bus voltage conversion only</td>
  <td>INA_MODE_TRIGGERED_BUS</td>
 </tr>
 <tr>
  <td>011</td>
  <td>Trigger mode. When triggered, perform a single shunt and bus voltage conversion</td>
  <td>INA_MODE_TRIGGERED_BOTH</td>
 </tr>
  <td>000</td>
  <td>Power Down mode with minimal energy consumption. No measurements are taken until the device is powered up with either a reset or explicitly writing a different mode to the configuration register</td>
  <td>INA_MODE_POWER_DOWN</td>
 </tr>
 <tr>
   <td>100</td>
   <td>Power down mode with ADC turned off</td>
   <td>INA_MODE_POWER_DOWN</td>
 </tr>
 <tr>
  <td>101</td>
  <td>Continuous shunt mode. Automatically perform shunt voltage measurements</td>
  <td>INA_MODE_CONTINUOUS_SHUNT</td>
 </tr>
 <tr>
  <td>110</td>
  <td>Continuous bus mode. Automatically perform bus voltage measurements</td>
  <td>INA_MODE_CONTINUOUS_BUS</td>
 </tr>
 <tr>
  <td>111</td>
  <td><u>Continuous mode</u> (default startup value). Automatically perform bus and shunt measurements</td>
  <td>INA_MODE_CONTINUOUS_BOTH</td>
 </tr>
<table>

***

### Example:

    INA_Class INA(); // Instantiate the class
    void setup() {
      INA.begin(10,100000); // 10A max with a 0.1 Ohm shunt resistor
      INA.setMode(INA_MODE_CONTINUOUS_BUS); // only compute bus values for all devices
    } // of setup
    void loop() {
      uint16_t BusMillivolts = INA.getBusMillivolts();
      Serial.print("Bus voltage is ");
      Serial.print((float)BusMillivolts/1000,3);
      Serial.print(" Volts\n");
      delay(5000); // wait 5 seconds before next measurement        
    } // of main loop
