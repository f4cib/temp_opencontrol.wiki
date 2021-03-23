# void setLabels(boolean regArry[], boolean mode)
## This function will update row byte to 0 or 1 based on mode, then it propagates regArry[] & row to setDisplay function.
* regArry[] is an array
* mode is a boolean faslse (ie. 0) we're in inRxEditMode, true (ie. 1) we're in inTxEditMode

### Called by:
* [setDisplayAndRelays()](setDisplayAndRelays()) with (registersRxLed, false) & (registersTxLed, true) as inputs
* [setBevDisplayAndRelays()](setBevDisplayAndRelays()) with (registersBevLed, false) & (registersTxLed, true) as inputs
* [triggerPttWorkflow()](triggerPttWorkflow()) with (registersTxLed, true) as input
* [setRxSetup()](setRxSetup()) with (registersRxLed, false) as input
* [setBevSetup()](setBevSetup()) with (registersBevLed, false) as input
* [setupRegisters()](setupRegisters()) with (registersTxLed, true) as input
* [setupLCD()](setupLCD()) with (registersRxLed, false) as input (the previous call in setRegisters() should be here too... (ToDo))

