## getDeviceName([deviceNumber]);

This function returns a CHAR[7] string containing the device Name. The values are as follows:

<table>
 <th>Device</th>
 <th>Device Name</th>
 <tr>
  <td>INA219</td>
  <td>INA219</td>
 </tr>
 <tr>
  <td>INA220</td>
  <td>INA219</td>
 </tr>
 <tr>
  <td>INA220-Q1</td>
  <td>INA219</td>
 </tr>
 <tr>
  <td>INA226</td>
  <td>INA226</td>
 </tr>
 <tr>
  <td>INA230</td>
  <td>INA230</td>
 </tr>
 <tr>
  <td>INA231</td>
  <td>INA231</td>
 </tr>

 <tr>
  <td>INA233</td>
  <td>INA233</td>
 </tr>
 <tr>
  <td>INA250</td>
  <td>INA250</td>
 </tr>

 <tr>
  <td>INA253</td>
  <td>INA253</td>
 </tr>
 <tr>
  <td>INA260</td>
  <td>INA260</td>
 </tr>
<table>

***

### Example:

    INA_Class INA(); // Instantiate the class
    void setup() {
      uint8_t deviceCount = INA.begin(10,100000); // 10 Amp Maximum bus with a shunt resistor of 0.1 Ohm
      Serial.print("Found ");
      Serial.print(deviceCount); 
      Serial.println(" INA2xx devices");
      for (uint8_t i=0;i<deviceCount;i++) {
         Serial.print("Device ");
         Serial.print(i);
         Serial.print(" is a \"");
         Serial.print(INA.getDeviceName(i));
         Serial.println("\"");
      } // of for-next all devices     
    } // of setup
    void loop() {
      // code Comes here
    } // of main loop
