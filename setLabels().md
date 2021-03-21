# void setLabels(boolean regArry[], boolean mode)
## This function will update row byte to 0 or 1 based on mode, then it propagates regArry[] & row to setDisplay function.
* regArry[] is an array
* mode is a boolean faslse (ie. 0) we're in inRxEditMode, true (ie. 1) we're in inTxEditMode

### Called by:
* void setDisplayAndRelays(boolean isTx) with (registersRxLed, false) & (registersTxLed, true) as inputs
* void setBevDisplayAndRelays(boolean isTx) with (registersBevLed, false) & (registersTxLed, true) as inputs
* void triggerPttWorkflow() with (registersTxLed, true) as input
* void setRxSetup() with (registersRxLed, false) as input
* void setBevSetup() with (registersBevLed, false) as input
* void setupRegisters() with (registersTxLed, true) as input
* void setupLCD() with (registersRxLed, false) as input (the previous call in setRegisters() should be here too... (ToDo))

