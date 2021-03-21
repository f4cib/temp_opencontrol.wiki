# void setupLCD()
### This function:
* initialize HW LCD
* call [displayWelcomeText()](displayWelcomeText())
* call [displayVersion()](displayVersion())
* call [displayGreetings()](displayGreetings())
* call [displayMain()](displayMain())
* call [setLabels()](setLabels()) with (registersRxLed, false)
### Called by:
* setup()