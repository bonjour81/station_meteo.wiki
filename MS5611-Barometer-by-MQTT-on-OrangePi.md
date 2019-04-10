Barometer is using MS5611 for superior accuracy compared to common sensors (BMP280...)

## 1. Technical summary
Interface: I²C  
Voltage range: 1.8-3.6V  
Total Error Band, no autozero, at 25°C, 700..1100 mbar: **±1.5mBar**  

## 2. Important information  
:bangbang: Note the sensor give the absolute pressure measurement at your location.  
Usual pressure used for weather information is normalized at sea level. 
Then, the measurement has to be compensated with altitude to be used for weather information. :bangbang: 

A simple formula is to add 1mbar / 8.36meter then barometer(mbar) = pressure(mbar) + altitude(meter) / 8.36(mbar) 

A simple python script is available here https://github.com/bonjour81/station_meteo/tree/master/sensors/MQTT_Barometer  

This script can be added in crontab for regular measurement.
example:
set the script as executable  
`chmod +x ms5611`  
add this in /etc/crontab :  
`*/5 * *   *   *   your_user_name  /home/username/ms5611`  
You may adapt the path to your system.  

If not already installer, the [pahot-mqtt](https://pypi.org/project/paho-mqtt/) python library will be needed. Install it with:  
`pip install paho-mqtt`  

## 3. Connexion to OrangePi

You can check the connexion with `i2cdetect`  (Use at you own risks:bangbang:)  

```$ sudo i2cdetect 0
WARNING! This program can confuse your I2C bus, cause data loss and worse! 
I will probe file /dev/i2c-0.
I will probe address range 0x03-0x77.
Continue? [Y/n]  
    0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --  
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --  
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --  
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --  
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --  
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- 77
```
@77 is I2C address of the MS5611  

![orangepi_ms5611](http://www.meteosaintsulpice.fr/mqtt/orangepi_ms5611.svg)

## 4. OrangePi 40pin header pinout

![40pin header](http://www.meteosaintsulpice.fr/mqtt/orange-pi-plus-5.png)

## 5. MQTT output

The script will read pressure and temperature from the sensor MS5611.
barometer value is calculated based on pressure and known altitude of the sensor.

The values will be publised on MQTT:
`weewx/barometer`
`weewx/pressure`
`weewx/inTemp`

If needed, you can adapt the topics directly in at the end of the python code.  
Take care that temperature value may higher than expected if your sensor is mounted to close to the orangepi.

## 6. OrangePi & Kernel 4.x

My original setup on OrangePi was using kernel 3.4.xxx from Armbian (ubuntu)  
To use a BLE dongle, I had to upgrade to last kernel (4.4.xxx). The upgrade is easy to do using armbian-config tool.  
After the upgrade I had to modify the `/boot/armbianEnv.txt` by adding `overlay=sun8i-h3-i2c0` to get access to I2C. 
Please do those modification under your full responsability.   

### Links

[MS5611 on TE website](http://www.te.com/usa-en/product-CAT-BLPS0036.html)  
[MS5611 Datasheet](http://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5611-01BA03%7FB%7Fpdf%7FEnglish%7FENG_DS_MS5611-01BA03_B.pdf%7FCAT-BLPS0036)

Libraries:  
https://github.com/gronat/MS5611  
https://github.com/jarzebski/Arduino-MS5611  
https://github.com/ControlEverythingCommunity/MS5611-01BXXX  