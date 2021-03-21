# void receiving()
### This function is a safety that set PTT pins as it should be if in RX (ie ptt_InPin is not grounded by TRX)
* set ptt_InPin to HIGH
* set ptt_OutPin to LOW
### Called by:
* loop()
