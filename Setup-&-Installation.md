**If you are interested in RTSP features, ensure you are on a supported firmware release before proceeding:**  
  
[Wiki - Firmware Support](https://github.com/gtxaspec/wz_mini_hacks/wiki/Firmware-Support)

## Setup Cam V3/Pan V2

1. git clone the repo or download the repo zip
2. perform a fresh format on your micro-sd card, using fat-32 ( this is a hard requirement, the bootloader does not support ex-fat or ext, and thus will not load wz_mini ), DOS partition map type, volume name does not matter, **a GPT partition table will NOT work.**
3. copy all the files inside of SD_ROOT to your micro sd card
4. __SSH is enabled, but is secured using public key authentication for security.  Edit the file ```wz_mini/etc/ssh/authorized_keys``` and enter your public key here.  If you need a simple guide, [how to use public key authentication](https://averagelinuxuser.com/how-to-use-public-key-authentication/)__

## Installation Cam V3/Pan V2

1. Turn off the camera
2. Insert the micro sd memory card into the cameraInstallation & Setup
3. Turn on the camera
4. The camera will proceed to boot, then you may connect via the IP address of your device using SSH, port 22.  The username is root.  It may take a few minutes for the device to finish booting and connect to Wi-Fi, then launch the SSH server.  Be patient.
5. You may also login via the serial console, password is WYom2020

## Setup Cam V2 / Pan V1

1. `git clone` the repo or download the repo zip and unzip
2. Open a terminal and `cd` into the `v2_install` folder
3. Ensure you have u-boot build tools installed
   - Debian: `sudo apt install u-boot-tools`
4. Perform a fresh format on your microSD card, using FAT32 filesystem
   - This is a hard requirement, the bootloader does not support exFAT or ext, and thus will not load wz_mini
   - DOS partition map type and volume name does not matter, **a GPT partition table will NOT work.**
5. Run `compile_image.sh` using linux, wait for the script to finish.
   - PANv1: Run `compile_image.sh pan` using linux, wait for the script to finish.
   - In the event that the script complains about missing wget URL, you will have to manually download the [latest/relevant firmware from Wyze](https://support.wyze.com/hc/en-us/articles/360024852172-Release-Notes-Firmware) and rename "demo.zip" in the `v2_install` folder
6. After the script completes, copy all the files inside of SD_ROOT to your micro sd card
7. Copy the generated `demo.bin` to root of your microSD card
8. __SSH is enabled, but is secured using public key authentication for security.  Edit the file ```wz_mini/etc/ssh/authorized_keys``` and enter your public key here.  If you need a simple guide, [how to use public key authentication](https://averagelinuxuser.com/how-to-use-public-key-authentication/)__

## Installation V2 / Pan V1

1. Insert the micro sd memory card into the camera
2. Hold down reset button while powering unit on.  This is the standard manual firmware restore procedure.
3. Wait for camera to flash the latest modified firmware, and reboot, do not remove the micro sd card.
4. The camera will proceed to boot, then you may connect via the IP address of your device using SSH, port 22.  The username is root.  It may take a few minutes for the device to finish booting and connect to Wi-Fi, then launch the SSH server.  **Be patient.**  *You should hear audio prompts from the camera once it has booted successfully.*
5. If you have a car, you will now need to convert the camera to the car firmware.  Use the car app to do this.  After the conversion is complete, wz_mini remains active.
5. You may also login via the serial console, password is WYom2020

## Removal
1.  Delete the files you copied to the memory card, or remove the memory card all together.  The next time you boot the camera, you will return to stock firmware.

## WYZEDB3

Installation requires eeprom flasher.  details coming soon.
