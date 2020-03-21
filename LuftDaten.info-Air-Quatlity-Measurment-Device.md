### Measurement Data

Below you will find the 24-hour measurements of the sensor (currently still located inside). The plots are taken directly from the [madavi.de](https://www.madavi.de) website. A future goal is to have this directly through the API.

![image](https://www.madavi.de/sensor/images/sensor-esp8266-2634858-dht-1-day.png)
![image](https://www.madavi.de/sensor/images/sensor-esp8266-2634858-dht-25-day.png)
![image](https://www.madavi.de/sensor/images/sensor-esp8266-2634858-sds011-1-day.png)
![image](https://www.madavi.de/sensor/images/sensor-esp8266-2634858-sds011-25-day.png)

### Setup Procedure

- For the CH341 V3 unit the MacOS driver can be downloaded here: 
[http://www.wch.cn/downloads/file/178.html](http://www.wch.cn/downloads/file/178.html)

- Next, download the flasher tool via [https://firmware.sensor.community/airrohr/flashing-tool/airRohr-firmware-flasher-0.3.0-MacOS.dmg](https://firmware.sensor.community/airrohr/flashing-tool/airRohr-firmware-flasher-0.3.0-MacOS.dmg). Simply a little app to flash and install the firmware on the control unit.

- Now hook it up to a 5V adapter. After a few minutes, you should see the device in your list of WiFi networks. The network name is a combination of the chipset number and a 7-digit ID. **Note this ID for later use**. (Current ID: 2634858)

- Once found, connect to the device with your computer and open the following page: [http://192.168.4.1/]( http://192.168.4.1/) (sometimes it opens automatically). You will now see a menu where you can set your local network name and PW. The device will use this network to send that measurement data to a central server.

- Install the sensor in the desired location (in WiFi range), check your measurements via: [http://www.madavi.de/sensor/graph.php](http://www.madavi.de/sensor/graph.php). To see your own devices, you have to look for the device ID as mentioned above. 


**Note:** once installed, the device will run for a few minutes continuously. Don't worry, after a little while this will stop and the device will measure only every x minutes.


### My Sensor

##### Measurements:

- [Temperature/Humidity](http://www.madavi.de/sensor/graph.php?sensor=esp8266-2634858-dht#l_floating)
- [Particle Measurements](http://www.madavi.de/sensor/graph.php?sensor=esp8266-2634858-sds011#l_floating)
- [Map Location](https://maps.sensor.community/#14/50.7702/6.0205)
- [json for API (my temperature/humidity sensor, figure out how to use)](http://data.sensor.community/airrohr/v1/sensor/43876/)
- [json for API (my particle sensor, figure out how to use)](http://data.sensor.community/airrohr/v1/sensor/43875/)
- [json for API (last 5 mins of all devices)](http://api.luftdaten.info/static/v1/data.json)
- [Latest data in bbox](http://data.sensor.community/airrohr/v1/filter/box=50.7767,6.0055,50.7570,6.0479)

##### FAQ API

Info on using APIs, directly copied from Luftdaten.info:

> We leveren sensorgegevens als JSON-bestanden die iedere minuut worden bijgewerkt.
> Alle sensorwaarden van de afgelopen 5 minuten: http://api.luftdaten.info/static/v1/data.json
> Waarden van de afgelopen 5 minuten een bepaal de sensor: http://api.luftdaten.info/v1/sensor/sensorid/
>
> Voor FHEM is er een module waarmee de gegevens van de sensoren kunnen worden ingelezen :
>
> https://fhem.de/commandref_DE.html#LuftdatenInfo
>
> De meetwaarden de sensor kunnen als JSON worden opgehaald via het adres http://{ip-des-sensors}/data.json of http://feinstaubsensor-{nodemcu-id}.local. Het IP adres is de IP van de sensor in het lokale netwerk heeft gekregen. Dit is niet  het IP adres 192.168.4.1 dat voor de initiële configuratie gebruikt wordt. De 2e variant zou normaal gesproken onder Linux en MacOS moeten werken. Voor Windows moet mogelijk nog extra software geïnstalleerd zijn. Zie het punt ‘Toegang tot de sensor’.