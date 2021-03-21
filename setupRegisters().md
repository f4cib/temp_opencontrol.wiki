# void setupRegisters()
### This function
* call [writeDisplayRegister()](writeDisplayRegister()) with registersRxLed
* call [writeRelayRegister()](  writeRelayRegister()) with registersRxRelays
* call [writeDisplayRegister()](writeDisplayRegister()) with registersTxLed
* call [writeRelayRegister()](writeRelayRegister() with registersTxRelays

### Called by:
* setup()