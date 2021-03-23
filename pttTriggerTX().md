# void pttTriggerTX()
### This function:
* sets isTxMode = true;
*  if isTxMode != isTxMode_old (not already Txing) and not inTxEditMode, sets relay by calling [writeRelayRegister()](writeRelayRegister()) with (registersTx)
* sets isTxMode_old = isTxMode

### Called by:
* [setInterruptTxMode()](setInterruptTxMode())
* [debouncePtt()](debouncePtt())
