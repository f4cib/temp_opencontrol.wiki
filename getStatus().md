# void getStatus(EthernetClient client)
### This function handle client response by building the HTTP string
* call [convertArrayToString()](convertArrayToString()) to convert registersTx, registersRx & registersBev to string
* concatenate string to build HTTP string
### Called by:
* [webServer()](webServer())