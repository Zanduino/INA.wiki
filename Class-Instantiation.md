## INA();

The INA class instantiation has no parameters and does not actually perform any Actions apart from instantiating the class. The [begin()](https://github.com/SV-Zanshin/INA/wiki/begin()) function call does all of the heavy lifting and initialization. This split is done since some of the initialization functionality might not have been defined at the point in time that the INA class is instantiated, this is due to the way that the Arduino IDE works and there is no control of that from the programmer's side.

***

### Example:
    INA_Class INA(); // instantiate the class
    /* Program code follows */
    INA.begin(1,100000); // +/- 1 Amp and a .1 Ohm resistor (.1 * 1000 * 1000 )
    /* Program code follows */
