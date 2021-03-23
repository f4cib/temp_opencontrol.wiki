# void myDelay(int x)
### This function adds a x milliseconds when called
Arduino native delay() function must not be called inside interruptions, so this function exists
### Called by:
* [triggerPttWorkflow()](triggerPttWorkflow()) with leadIn
* [setRxSetup()](setRxSetup()) with leadOut
* [setBevSetup()](setBevSetup()) with leadOut
* [setInterruptTxMode()](setInterruptTxMode()) with leadIn
