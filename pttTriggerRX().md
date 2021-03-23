# void pttTriggerRX()
### Sets the following variables:
*  isTxMode = false;
*  isTxMode_old = false;
*  isRxModeSet = false;
*  isTxModeSet = false;
*  isRxModeSet_old = true; // prevent next debouncePtt call from executing pttTriggerRX, because it was called before..

### Called by:
[debouncePtt()](debouncePtt())
