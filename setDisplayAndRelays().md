# void setDisplayAndRelays(boolean isTx)
### This function:
* call [setRegisterLed()](setRegisterLed()) with isTx input
* call [clearLabels()](clearLabels()) with true or false
* call [setLabels()](setLabels()) with (registersTxLed, true) or (registersRxLed, false)
* call [writeDisplayRegister()](writeDisplayRegister()) with registersTxLed[] or registersRxLed[]
* call [writeRelayRegister()](writeRelayRegister()) with registersTxRelays[] or registersRxRelays[]

### Called by:
* loop()
* [webServer()](webServer())