
The [ESP32](https://www.amazon.ca/Development-Wireless-Module-Bluetooth-Arduino/dp/B07HG5XHLB/ref=sr_1_7?crid=2TVCRO81CV0D4&keywords=esp32+development+board&qid=1580566571&sprefix=esp32%2Caps%2C367&sr=8-7) ModbusAdapter will access data from your classic over the serial Modbus RTU interface and make it available to a Modbus TCP master over WIFI. 

# Flashing the ESP32 ModbusAdapter

<p align="center">
<img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/ESP32-pinout-mapping.png width=500>
</p>

Connect your ESP32 device to a USB port on your PC.

Download firmware.bin and flasher.exe from https://github.com/ClassicDIY/ModbusAdapter/releases

run flasher.exe

Press the !Flash button to start the flashing process.   
<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/Flasher.PNG>    
</p>

Press the 'Boot' button on your ESP32 device to initiate the flashing process (this may not be required on some dev boards).
<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/BeginFlash.PNG>    
</p>
<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/FlashProgress.PNG>    
</p>
<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/FlashLog.PNG>    
</p>

Reset your ESP32 device once Flashing is successful.

<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/FlashDone.PNG>    
</p>

Press Setup WIFI and enter your wifi SSID and password

<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/WifiConfig.PNG>    
</p>

The flasher tool will launch your default browser with the ModbusAdapter home page.

<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/ConfigPage.PNG>    
</p>

Click on 'configure page' and sign in using Username: admin and Password: ModbusAdapter

<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/ConfigLogin.PNG>    
</p>

Set the AP password (can re-use ModbusAdapter)

Enter your classic's IP, port and Name (this is the name you will use in the Android App)

Enter your MQTT broker, port, user, password and root topic (this information is available from your dioty.co account)

<p align="center">
    <img src=https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/SetupPage.PNG>    
</p>

Hit Apply and reset your device. 

# Prograqmming the ESP32 ModbusAdapter
<p>
Once you download extract the ZIP file for this project
the code for the ESP32 implementation is available in the ModbusAdapter-master\Code\ESP32 folder.
</p>

This project uses Visual Studio CODE with the PlatformIO extension.
Here is a video tutorial for the VSCode & PlatformIO setup;
[PlatformIO for ESP32 Tutorial](https://www.youtube.com/watch?v=0poh_2rBq7E)

Once setup with the PlatformIO extension, use File->Open Folder to open the project selecting the ModbusAdapter-master\Code\ESP32 folder.

The Log level can be set in the platform.ini file by setting APP_LOG_LEVEL to one of the following;

* #define ARDUHAL_LOG_LEVEL_NONE       (0)
* #define ARDUHAL_LOG_LEVEL_ERROR      (1)
* #define ARDUHAL_LOG_LEVEL_WARN       (2)
* #define ARDUHAL_LOG_LEVEL_INFO       (3)
* #define ARDUHAL_LOG_LEVEL_DEBUG      (4)
* #define ARDUHAL_LOG_LEVEL_VERBOSE    (5)





