# Download the Firmware 

Open the mayhem firmware release page: https://github.com/portapack-mayhem/mayhem-firmware/releases/tag/v2.1.0
Download the firmware zip, i.e., mayhem_v2.1.0_FIRMWARE.zip
![image](https://github.com/user-attachments/assets/d2b87ed9-03fe-4ceb-ae55-c687f83181e7)

Extract it and find the following files,

![image](https://github.com/user-attachments/assets/96f33eda-6998-4bf2-834f-bae1379aa62e)

# Install the Driver

Enter into the 'driver' folder, find 'dpinst.exe', double click it to run the driver installation program.

![image](https://github.com/user-attachments/assets/5756cbc8-dcc4-4c14-abdc-ec09fd358645)


# Flash the DFU Firmware 

If the LEDs of your hackrf is abnormal, you may need to flash the DFU firmware. If you need do this, you can use 'dfu_hackrf_one.bat' to do it.

![image](https://github.com/user-attachments/assets/4fc02e9a-857a-4da9-bfa3-e9bc1028465b)

To do this, you need to let the hackrf go into the DFU mode. Hold the DFU button on the top of the Hackrf when pluging the USB cable between the HackRF and your computer. There will be a single green LED (i.e., the 3v3 led), indicating the device is ready to be flashed.

![image](https://github.com/user-attachments/assets/02e491dd-39f9-4af0-90a4-b9b566dd2089)

![image](https://github.com/user-attachments/assets/f8a5c176-3d57-461a-be6b-a7fad6b70e6b)


Then, double click 'dfu_hackrf_one.bat'.

![image](https://github.com/user-attachments/assets/b5e3bf9c-5ef1-416d-9951-c0e7c45836ab)

![image](https://github.com/user-attachments/assets/042adf81-d458-4d87-86f5-18a4d0990dd3)

![image](https://github.com/user-attachments/assets/330f0fcc-d0a4-4526-90ce-8df61218bce1)

When you see this, please click any key, for example, you can just click 'Enter' key.

![image](https://github.com/user-attachments/assets/772d5411-71c8-466d-969e-2bbff2177def)


Now the LEDs of your HackRF looks like this, These four leds (i.e., USB, RF, 1V8 and 3V3) are on.

![image](https://github.com/user-attachments/assets/e29ac1c8-fcd3-4b45-a06a-cff82fcc303f)


# Flash the Mayhem Firmware

If you purchased hackrf separately, the firmware in hackrf defaults to the firmware used separately by hackrf. At this point, when you install HackRF and Portapack H4M together, after H4M is turned on, although the LED display of HackRF lights up, the screen of H4M is black. This is because the firmware in HackRF is incorrect. You need to update the Mayfem firmware to HackRF.


Double click 'flash_portapack_mayhem.bat'.

![image](https://github.com/user-attachments/assets/76ba7937-e498-4d5a-906c-a6b5805cd857)

![image](https://github.com/user-attachments/assets/c5f93db2-0084-4581-911d-aee033098fa7)

![image](https://github.com/user-attachments/assets/0813d386-4456-4cce-8008-72d1e36f9bb3)

![image](https://github.com/user-attachments/assets/99dd34e0-1de7-4db0-8380-e0f7876da83f)

When you see this, please click any key, for example, you can just click 'Enter' key.


![image](https://github.com/user-attachments/assets/553f6f84-a1ec-4225-aa72-20b0dfbb999d)

![image](https://github.com/user-attachments/assets/0336da51-9f2e-4ca3-acb8-d848fdb0228f)

Now, the mayhem firmware flashing is done. You can install the portapack H4M on the HackRF.