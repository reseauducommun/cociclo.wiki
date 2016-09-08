Cociclo wiki
============

Components
----------

* Huzzah / Wemos
* Micro USB board
* MQ7 carbon monoxyde (CO) sensor
* DHT11 or DHT22 Temperature and humidity sensor
* PCB (see schematics)

Soldering instructions
-----
[How to put it all together](https://github.com/alx-1/cociclo/blob/master/cociclo_placeCommune/hardware/cociclo_howto_p.pdf)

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

* The device sends in data about CO concentration in the air, temperature and relative humidity. The data is sent to a mysql database and ready to be interpreted for visualisations. At the moment, we are using D3.js for graphs and the project welcomes ideas froms collaborators on how to maintain and enhance the link between our perceived environments and its representation, especially those that builds on a community of 
users.

More work needs focus on correlating the data and come up with a better "air quality" assessment.

To do
-----

* Box (weather-proof)

Images
------
![resistor values and connections](https://github.com/alx-1/cociclo/blob/master/cociclo_placeCommune/hardware/cociclo_plaeCommune_composantes.png)

![DHT11 equivalent to DHT22](https://github.com/alx-1/cociclo/blob/master/cociclo_placeCommune/hardware/DHT11.png)

![connexions du MQ7](https://github.com/alx-1/cociclo/blob/master/cociclo_placeCommune/hardware/sainsmart_MQ7.jpg)



Software
--------
CAD software to read/edit schematics: [Eagle](http://www.cadsoftusa.com/download-eagle/) (freeware version)