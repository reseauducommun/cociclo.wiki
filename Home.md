Cociclo wiki
============

Components
----------

* Wemos D1 mini
* Plantower PMS3003 particle sensor
* MQ7 carbon monoxyde (CO) sensor
* Electret Microphone Amplifier - MAX4466 with Adjustable Gain(https://cdn-shop.adafruit.com/datasheets/MAX4465-MAX4469.pdf)
* Electret Microphone - 20Hz-20KHz Omnidirectional(https://cdn-shop.adafruit.com/datasheets/CMA-4544PF-W.pdf)
* DHT11 or DHT22 Temperature and humidity sensor
* Dotstar (SK9822 RGB LED)
* PCB (see schematics)

Software
--------

* IDE : Arduino 1.8.8

* Libraries : ESP8266 1.0.0, ESP8266WebServer 1.0.0, ESP8266WiFi 1.0.0, ESP8266HTTPClient 1.0.0, DNSServer 1.1.0, WiFiManager 0.12.0, ArduinoJson 5.1.1, DHT_sensor_library 1.3.4, SoftwareSerial 1.0, Adafruit_DotStar 1.0.4, SPI 1.0, Adafruit_Sensor 1.0.2 

Note : Use WiFiManager version 0.12.0, latest version as of writing, 0.14.0 doesn't compile.

CAD software to read/edit schematics: [Eagle](http://www.cadsoftusa.com/download-eagle/) (freeware version)

Reference 
-----
* Code for the PMS 3003(https://www.dfrobot.com/wiki/index.php/PM2.5_laser_dust_sensor_SKU:SEN0177)
(thank you authors：Zuyang @ HUST)
* PMS 3003 Datasheet(https://airu.coe.utah.edu/wp-content/uploads/sites/62/2017/01/PMS3003-PM-Sensor.pdf)
*** pinouts were reversed on the cable that comes with some units, and the laser lifetime is 5000 hrs ! *** Thank you(https://www.youtube.com/watch?v=WK1QmZmqabY&t=601s)
* Calibration(https://airu.coe.utah.edu/sensors/)


Soldering instructions
-----
* Connections to the PMS3003...the board makes it easier (https://github.com/reseauducommun/cociclo/blob/master/cociclo_03/hardware/PMS3003_connections.png)
*[How to put it all together](still to come)

WiFI configuration
-----
[The instructions for configuring the wifi ESP8266 chip the cocíclo runs on]
French version : 
(https://github.com/alx-1/cociclo/blob/master/cociclo_placeCommune/software/cociclo_point_acces_p.pdf)
English version : 
(https://github.com/reseauducommun/cociclo/blob/master/cociclo_transpiksel_eastern_bloc/cociclo_point_acces_EN.pdf)

Usage
-----

Can be used in a fixed place to gather data that will fluctuate through time, and can be used in a mobile fashion to gather data that will fluctuate through position.

Ideas
-----

* The device sends in data about Particle and CO concentrations in the air, temperature and relative humidity. The data is sent to a mysql database and ready to be interpreted for visualisations. At the moment, we are using D3.js for graphs and the project welcomes ideas from collaborators on how to maintain and enhance the link between our perceived environments and its representation, especially those that builds on a community of users.

More work needs focus on correlating the data and come up with a better "air quality" assessment.

To do
-----

* Box (weather-proof)

Images
------
![Board](https://github.com/reseauducommun/cociclo/blob/master/cociclo_03/images/cociclo_0_3.jpg)

![BRD](https://github.com/reseauducommun/cociclo/blob/master/cociclo_03/images/eagle_board_capture.png)

![DHT11 equivalent to DHT22](https://github.com/alx-1/cociclo/blob/master/cociclo_placeCommune/hardware/DHT11.png)

![connexions du MQ7](https://github.com/alx-1/cociclo/blob/master/cociclo_placeCommune/hardware/sainsmart_MQ7.jpg)


