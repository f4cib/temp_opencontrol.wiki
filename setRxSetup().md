# void setRxSetup()
### This function set the needed relays and display messages for RX
* if a new button has been pressed:
* * call [clearLabels()](clearLabels()) with false
* * call [setLabels()](setLabels()) with (registersRxLed, false)
* if we are not inTxEditMode, then call [writeDisplayRegister()](writeDisplayRegister()) with registersRxLed
* call [myDelay()](myDelay()) with leadout
* call [writeRelayRegister()](writeRelayRegister()) with registersRxRelays

### Called by:
* loop()