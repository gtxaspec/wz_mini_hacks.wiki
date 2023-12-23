wz_mini currently **ONLY** supports the following devices:

Camera | Model | wz_mini Support?
-- | -- | --
Wyze Cam V2 | WYZEC1-JZ | OK
Wyze Cam Pan | WYZECP1_JEF | OK
Wyze Cam V3 | WYZE_CAKP2JFUS |OK
Wyze Cam Pan v2 | HL_PAN2 | OK [2]
Wyze Cam Floodlight | WYZE_CAKP2JFUS | OK [1] 
Wyze Cam Pan v3 | HL_PAN3 | Not Supported [3]
Wyze Doorbell V1 | WYZEDB3 | Not Supported [4]
Wyze Doorbell V2 | HL_DB2 | Not Supported [5]

[1] Floodlight control supported in upcoming release  
[2] Vertical Tilt only works at speed 9  
[3] HL_PAN3 has secure boot enabled on the CPU/SOC.  Currently, this can not be disabled without replacing the chip.  
[4] WYZEDB3 requires hardware access to the flash chip via an EEPROM programmer.  
[5] HL_DB2: We don't have any hardware to test on!  