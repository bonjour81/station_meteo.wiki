# Welcome to my Station_meteo project !

This project use MQTT (IoT transmission protocol) to get and transmit sensors data to weeWX.
weeWX will take care of the database and report generation.

weeWX and MQTT server ([mosquitto](https://mosquitto.org/)) are setup on an [orange pi](www.orangepi.com) PC PLUS (low cost raspberry pi-like)

Sensors are connected to the orange pi (barometer) or to the wifi network using very low cost ESP8266 boards.


Sensors:

1. [[HDC1080/HDC1010: Outside Temperature Humidity sensor|HDC1080-HDC1010:-Outside-Temperature-Humidity-sensor]]

2. [[MS5611 Barometer|MS5611-Barometer-by-MQTT-on-OrangePi]]  

3. [[Inspeed Vector anemometer|Inspeed Vector anemometer]]  

4. [[Wind direction sensor|Wind direction sensor]]  

5. [[Davis 7852M tipping bucket rain gauge|Davis 7852M tipping bucket rain gauge]]  

## 1.Architecture
![bloc diagram](https://github.com/bonjour81/station_meteo/blob/master/assets/station_meteo.svg)

## 2.Outside Temperature, Humidity, UV and Rain gauge area.
A single ESP8266  manage the 3 measurements
[[Temperature Humidity Rain sensors|Temperature---Humidity---Rain-sensors]]  

## 3.Wind area (speed & direction)

## 4.Links

1. [weeWX](http://www.weewx.com/)
2. [HMC5883 Compass (optionnal for automatic calibration of wind direction ?)](https://github.com/jarzebski/Arduino-HMC5883L/blob/master/HMC5883L_compensation_MPU6050/HMC5883L_compensation_MPU6050.ino)