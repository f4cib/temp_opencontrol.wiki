# void setRegisterLed(boolean isTx)
### This function:
* calls [verifyButtons()](verifyButtons()) with (registersTx, 8) and store result in checkOne (it should be always 1)
* stores registersTx[i] in registersTxLed[i] or registersRx[i] in registersRxLed[i] depending on isTx

### Called by:
* [setDisplayAndRelays()](setDisplayAndRelays())
* [setBevDisplayAndRelays()](setBevDisplayAndRelays())
