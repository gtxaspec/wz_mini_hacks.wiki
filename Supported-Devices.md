wz_mini currently **ONLY** supports the following devices:

Camera | Device ID | Model | wz_mini Support?
-- | -- | -- | --
Wyze Cam V2 | WYZEC1-JZ | WYZEC2 | OK
Wyze Cam Pan | WYZECP1_JEF | WYZECP1 | OK
Wyze Cam V3 | WYZE_CAKP2JFUS | WYZEC3 |OK
Wyze Cam Pan v2 | HL_PAN2 | WYZECP2 | OK [2]
Wyze Cam Floodlight | WYZE_CAKP2JFUS | WYZECFL | OK [1] 
Wyze Cam Pan v3 | HL_PAN3 | WYZECPAN3 | Not Supported [3]
Wyze Doorbell V1 | WYZEDB3 | WVDB1 | Not Supported [4]
Wyze Doorbell V2 | HL_DB2 | WVDWDV2 | Not Supported [3]

[1] Floodlight control supported in upcoming release  
[2] Vertical Tilt only works at speed 9  
[3] Device has secure boot enabled on the CPU/SOC.  Currently, this can not be disabled without replacing the chip.  
[4] WYZEDB3 requires hardware access to the flash chip via an EEPROM programmer.  