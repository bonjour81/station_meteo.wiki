The rain sensor is davis 7852 tipping bucket gauge.

It will be connected to a NXP PCF8583 pulse counter (with backup battery).
The ESP will check periodically the counted pulses. Each pulse is 0.2mm of rain.  

NXP PCF8583 is an RTC that can be used as event counter instead

As tipping bucket switch is done by ILS, if connected to an hardware counter, a debouncer circuit is necessary (no SW debouncer possible)

![Davis 7852](http://www.davis-meteo.com/images/7852.jpg)



### Links:
[PCF8583 datasheet](www.nxp.com/documents/data_sheet/PCF8583.pdf)  
[How to use PCF8583 as event counter](http://tinkerman.cat/counting-events-with-arduino-and-pcf8583/)  
[Arduino library from Xose Pérez](https://bitbucket.org/xoseperez/pcf8583/src)   
[Howto Hardware debouncer for tipping bucket signal](http://www.wetter-garching.de/howto.html)