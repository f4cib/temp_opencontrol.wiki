# void writeBevRelayRegister(boolean registers[])
### This function send registers[] to PCF8574 for Beverage relays 
* fills MSB first tempRegisters[] with registers[] (not necessary as it nos used later in the function)
* writes MSB first registers[] on I2C bus
### Called by:
* [setBevDisplayAndRelays()](setBevDisplayAndRelays())
* [setBevSetup()](setBevSetup())
