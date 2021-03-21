# void writeRelayRegister(boolean registers[])
### This function do the data conditionning for 74HC595N shift register: 
* fills LSB first tempRegisters[] depending on registers[] 
* STCP_pin is set to LOW
* For each bit SHCP_pin is set LOW ; Sends MSB first tempRegisters[] to DS_pin ; SHCP_pin is set HIGH
* once the 8 bits (or 16 depending on the temRegisters[] size) are sent, set HIGH STCP_pin (latch)

### There is an option depending on isInRelayInvertMode boolean to deal with positive or negative command for relays

### Called by:
* [setupRegisters()](setupRegisters())
* loop()
* [setDisplayAndRelays()](setDisplayAndRelays())
* [setBevDisplayAndRelays()](setBevDisplayAndRelays())
* [pttTriggerTX()](pttTriggerTX())
* [setRxSetup()](setRxSetup())
