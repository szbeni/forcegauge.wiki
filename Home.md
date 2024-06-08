Welcome to the forcegauge wiki!

The forcegauge device has a small 128x64 pixel OLED screen, 3 push buttons and a micro usb charging port.

# Android app
## Google play store
https://play.google.com/store/apps/details?id=com.github.szbeni.forcegauge

## To-do Documentation

# Generic info about the device
* To switch on the device long press the middle button. Use the left and right button to navigate between screens.

## Main screen
The main screen is displaying the actual force and the minimum and maximum values which has occured since the last reset.

Buttons:
* Middle long press: Switch device off
* Middle short press: Reset min 
* Right button long press: zero the device's offer. At switch on the device might not be showing zero force, this can be used to set it to zero.

## Settings screen
Can switch on/off connectivity settings and the buzzer. Firmware version number.

* Buzzer: O/X - Device is making sounds during Tabata and button presses.
* Wifi Ap: The device comes up as a WiFi Device
* Smart Config: allowed Esp32's special protocol (Android app: https://play.google.com/store/apps/details?id=com.khoazero123.iot_esptouch_demo) to setup WiFi on the device. 
* Bluetooth: When enable WIFI is disable and the device can be connected to Tindeq Progressor compatible apps. Device needs switch off and on when this option is changed.

Buttons:
* Middle short press: select next menu entry
* Left/right short press: active or deactivate the selected setting when it is active. Otherwise navigate to the next/previous screen.


## WiFi Info
Information about WiFi status.

* First line is the WiFi access point or hotspot name this device is advertising itself and other devices can connect to it. Note: if a device is connected to the forcegauge hotspot it won't have internet connection address, best to use it when there is no other options. In the () is the number of connected devices.
* Second line is the IP address of the hotspot. There is a webserver running on the device and it can be reached via this IP.
* Third line is the WiFi network name where this device is connected to.
* The IP address on the WiFi network where this device is connected to.

Buttons:
* Middle short press: select WiFi network type.
* Left/right button: disable/enable connection for current WiFi type.

## Tabata screen
This screen has the preprogrammed workout counters (tabatas).
After selecting a tabata one can set a target force. When the target force is set other than zero the counter only starts counting when the target force has been reached.

Buttons:
* Middle short press: select Tabata.
* Right short press: start the Tabata.



# Connection to device
The easiest way is to connect to the device is to enable it's WiFi acces point/hotspot feature and connect to it. However the downside of this method is that the connected device may loose it's internet connection (depends on the device) as it will try to use the forcegauge as an internet source.

The best way is to configure an already existing WiFi network where the forcegauge can connect to. This can be a home/work WiFi or we can simple use our phone's hotspot tethering feature. To do this first enable the WiFi ap(access point). Connect to it and a popup screen should come up where we can click to the WiFi Setup or Configure menupoint. There we can set the WiFi hotspot name and password (maximum 3 different networks can be configured) where the device will be trying to connect to. (If there is no popup screen after connection just go to http://192.168.4.1).

Once the WiFi name & password are configured we can disconnect our device from the forcegauge and can disable it's WiFi ap (access point) feature (won't use any extra battery). Once a WiFi networks is configured the forcegauge will tha  automatically tries to connect to them if they are available.

We can see if the device is connected to some network under the WiFi info on it's screen. Once the forcegauge is connected you will see it under the WiFi info screen.
If our phone/computer is connected to the same network as our forcegauge we can simply use our forcegauge via the app or via a web browser with the following address: http://xxx.xxx.xxx.xxx where xxx.xxx.xxx.xxx is the IP address of the device, which is displayed on the WiFi Info screen (For example: http://192.168.1.102).

# Web app
Todo