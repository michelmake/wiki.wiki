

## Uploading the Firmware

### Installing Arduino Software 

- For the CH341 V3 unit the MacOS driver can be downloaded here: 
[http://www.wch.cn/downloads/file/178.html](http://www.wch.cn/downloads/file/178.html)

- Next, download the flasher tool via [https://firmware.sensor.community/airrohr/flashing-tool/airRohr-firmware-flasher-0.3.0-MacOS.dmg](https://firmware.sensor.community/airrohr/flashing-tool/airRohr-firmware-flasher-0.3.0-MacOS.dmg). Simply a little app to flash and install the firmware on the control unit.

- Now hook it up to a 5V adapter. After a few minutes, you should see the device in your list of WiFi networks. Network name is a combination of the chipset number and a 7-digit ID. **Note this ID for later use**. 

- Once found, connect to the device with your computer and open the following page: [http://192.168.4.1/]( http://192.168.4.1/) (sometimes it opens automatically). You will now see a menu where you can set your local network name and PW. The device will use this network to send that measurement data to a central server.

- Install the sensor in the desired location (in WiFi range), check your measurements via: [http://www.madavi.de/sensor/graph.php](http://www.madavi.de/sensor/graph.php). To see your own devices, you have to look for the device ID as mentioned above. 


**Note:** once installed, the device will run for a few minutes continuously. Don't worry, after a little while this will stop and the device will measure only every x minutes.
