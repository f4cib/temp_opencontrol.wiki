# void setBevDisplayAndRelays(boolean isTx)
### This function:
* call [setRegisterLed()](setRegisterLed()) with isTx input
* call [clearLabels()](clearLabels()) with true or false
* call [setLabels()](setLabels()) with (registersTxLed, true) or (registersBevLed, false)
* call [writeDisplayRegister()](writeDisplayRegister()) with registersTxLed[] or registersBevLed[]
* call [writeRelayRegister()](writeRelayRegister()) with registersTx[] or [writeBevRelayRegister()](writeBevRelayRegister()) with registersBevLed[]

### Called by:
* loop()
* [webServer()](webServer())
