# void debouncePtt()
### This function debounce the standard digitalWrites...
* reads ptt_InPin and invert it and store result in isTxMode
* if isTxMode is true, check if interrupt is not detached then call [pttTriggerTX()](pttTriggerTX())
* if isTxMode is false, check if isRxModeSet_old is set to false, then call [pttTriggerRX()](pttTriggerRX())

### Called by:
* loop()
