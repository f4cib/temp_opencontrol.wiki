# void setBevSetup()
### This function set the needed relays and display messages for Beverage
* if a new Beverage button has been pressed:
* * call [clearLabels()](clearLabels()) with false
* * call [setLabels()](setLabels()) with (registersBevLed, false)
* if we are not inTxEditMode, then call [writeDisplayRegister()](writeDisplayRegister()) with registersBevLed
* call [myDelay()](myDelay()) with leadout
* call [writeBevRelayRegister()](writeBevRelayRegister()) with registersBev

### Called by:
* loop()