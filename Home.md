# Welcome to my Station_meteo project !

This is a home made weather station based on MQTT (IoT transmission protocol) using ESP8266, ESP32 hardware, various sensors and a [WeeWX](http://weewx.com/) to take care of the database and report generation.

[WeeWX](http://weewx.com/) and MQTT server ([mosquitto](https://mosquitto.org/)) are setup on an [Orange Pi](http://www.orangepi.com) PC PLUS (low cost raspberry pi-like)

Sensors are connected directly to the orange pi (barometer) or to the wifi network using very low cost ESP8266 boards.

## 1. Core architecture
![bloc diagram](https://github.com/bonjour81/station_meteo/blob/master/assets/station_meteo.svg)

## 2.Wifi sensors

### 2.1 Outside Temperature, Humidity, UV and Rain gauge.
A single ESP8266  manage the 4 measurements
![bloc diagram](https://github.com/bonjour81/station_meteo/blob/master/assets/station_meteo2.svg)

[[Check the dedicated wiki page for more details|Temperature---Humidity---Rain-sensors]]  

### 2.2 Wind (speed & direction)

The wind speed sensor is based on a [[Inspeed Vector anemometer|Inspeed Vector anemometer]].  
The [[Wind direction sensor|Wind direction sensor]] is custom made.

## 3. Sensors manages by OrangePi

### 3.1 Barometer / in Temp

The barometer is built with a [[MS5611|MS5611-Barometer-by-MQTT-on-OrangePi]] directly connected to the OrangePi
![bloc diagram](https://github.com/bonjour81/station_meteo/blob/master/assets/station_meteo3.svg)  
[[Check the dedicated wiki page for more details|MS5611-Barometer-by-MQTT-on-OrangePi]]   

### 3.2 Xiaomi inside Temperature/Humidity sensor

With a bluetooth BLE USB dongle, it is possible also to use a Xiaomi T/H sensor
![THsensor](https://github.com/bonjour81/station_meteo/blob/master/assets/THsensor.png)

## 4. Direct links
Sensors:

1. [[HDC1080/HDC1010: Outside Temperature Humidity sensor|HDC1080-HDC1010:-Outside-Temperature-Humidity-sensor]]

2. [[Davis 7852M tipping bucket rain gauge|Davis 7852M tipping bucket rain gauge]]  


## 4.Links

1. [HMC5883 Compass (optionnal for automatic calibration of wind direction ?)](https://github.com/jarzebski/Arduino-HMC5883L/blob/master/HMC5883L_compensation_MPU6050/HMC5883L_compensation_MPU6050.ino)