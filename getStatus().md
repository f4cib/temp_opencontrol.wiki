# void getStatus(EthernetClient client)
### this function handle client response by building the HTTP string
* call [convertArrayToString()](convertArrayToString()) to convert registersTx, registersRx & registersBev to string
* concatenate string to build HHTP string
### Called by:
* [webServer()](webServer())