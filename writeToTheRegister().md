# void writeToTheRegister(boolean regiA[], String theString)
### This function:
* parses each character (0 or 1) of theString and converts it to boolean and writes it to regiA[]
* writes it in the same time to registersDisplay[]
### Writes to both of the registers directly - Remember: If you are calling the webserver you have to take care about urself about button-switching logic and restrictions (ie. not switching Tx antenna on Beverage !)
### Called by:
* [webServer()](webServer()) with (registersTx, myString)
* [webServer()](webServer()) with (registersRx, myString)
* [webServer()](webServer()) with (registersBev, myString)