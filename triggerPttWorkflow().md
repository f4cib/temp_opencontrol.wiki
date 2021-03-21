# void triggerPttWorkflow()
### This function:
* delay PTT by calling [myDelay()](myDelay()) then set to HIGH ptt_OutPin

### Called by:
* [debouncePtt()](debouncePtt())
* [setInterruptTxMode()](setInterruptTxMode())