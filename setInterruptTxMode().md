# void setInterruptTxMode()
### Interruptions for Tx:
* lock any other interruption
* sets isInterruptDetached = true;
* calls [pttTriggerTX()](pttTriggerTX())
* calls [triggerPttWorkflow()](triggerPttWorkflow())

### Called by:
*  attachInterrupt(0, setInterruptTxMode, FALLING);
