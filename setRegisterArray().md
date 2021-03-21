# void setRegisterArray(byte button, boolean regArrLED[], boolean regArr[])
### This function sets regArrLED[] & regArr[] depending on button
If inTxEditMode is false:
* call [toggleRegisterArray()](toggleRegisterArray()) with regArr to 0
* call [toggleRegisterArray()](toggleRegisterArray()) with regArrLED to 0
* if regArrLED[button -1] is set to 1, set it to 0 (should never be the case as it has been toggled to 0 previously)
* if regArrLED[button -1] is set to 0, set it to 1
### This ensure to have only one LED ON per function (Rx;Tx;Beverage)
* set RegArr depending on button based on the following matrix:
* * //F6KNB matrix: (button is  n+1)
* * // 0 Antennes Tx#1 de la matrice de commutation (gérée via le décodeur de bande) (S3:OFF ; S4:OFF ; S5:OFF ; S6:OFF ; S7:OFF ; S8:OFF)
* * // 1 Antenne Tx#2 40M 2 éléments (rotor) (S3:OFF ; S4:ON ; S5:OFF ; S6:OFF ; S7:OFF ; S8:OFF)
* * // 2 Antenne Tx#2 20M Afrique (S3:OFF ; S4:ON ; S5:ON ; S6:OFF ; S7:OFF ; S8:OFF)
* * // 3 Antenne Tx#2 80M dipôle (S3:OFF ; S4:ON ; S5:ON ; S6:ON ; S7:OFF ; S8:OFF)
* * // 4 Antenne Tx#2 40M-6M verticale R8 (S3:OFF ; S4:ON ; S5:ON ; S6:ON ; S7 ON ; S8:OFF)
* * // 5 Antenne Tx#2 30M-10M quad (S3:OFF ; S4:ON ; S5:ON ; S6:ON ; S7:ON ; S8:ON)
* * // 6 Antenne Beverage (S3:ON ; S4:OFF ; S5:OFF ; S6:OFF ; S7:OFF ; S8:OFF) **not available in inTxEditMode** 

### Called by:
* loop()
 