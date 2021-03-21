# void setDisplayAndRelays(boolean isTx)
### This function:
* call [setRegisterLed()](setRegisterLed()) with isTx input
* call [clearLabels()](clearLabels())
* call [setLabels()](setLabels())
* call [writeDisplayRegister()](writeDisplayRegister())
* call [writeRelayRegister()](writeRelayRegister())

### Called by: