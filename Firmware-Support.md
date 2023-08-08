The following firmware versions are supported:

Camera | Model | Supported Firmware version | Notes
-- | -- | -- | --
Wyze Cam V2 | WYZEC1-JZ | Latest firmware OK | [3]
Wyze Cam V3 | WYZE_CAKP2JFUS | any up to 4.36.9.139 | [1]
Wyze Cam Floodlight | WYZE_CAKP2JFUS | any up to 4.36.9.139 | [1]
Wyze Cam Pan | WYZECP1_JEF | Latest firmware OK | [3]
Wyze Cam Pan v2 | HL_PAN2 | any up to 4.49.1.47
Wyze Cam Pan v3 | HL_PAN3 | N/A
Doorbell Camera | WYZEDB3 | Latest firmware OK | [2]

[1] Firmware versions beyond 4.36.9.139 support rooting the device (ex. root shell, sshd).  No `libcallback` functions, e.g. rtsp video streaming, any `cmd` functions, etc. are supported on newer versions.  

[2] Needs to be installed manually, requires opening camera and using eeprom flasher, details coming soon.

[3] Any version beyond 4.9.8.1002/4.10.8.1002 will work without audio via rtsp streaming. Pending fixes #347