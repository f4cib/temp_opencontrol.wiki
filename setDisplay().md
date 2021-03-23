# void setDisplay(boolean regArry[], byte row)
### Used to display which antenna (either Tx or Rx) is used on HW LCD
* regArry is a temp boolean array which will point out on rxDisplayArray or txDisplayArray depending on row value
* byte row is used to know if we're in Rx row == 0 or in Tx row == 1

### Called by: 
* [setLabels()](setLabels()) with (boolean regArry[], boolean mode) where regArry is propagated to setDisplay() and mode acts like row


