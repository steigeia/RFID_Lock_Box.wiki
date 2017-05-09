# Arduino UNO
One of the most important parts of this project is the micro controller. I used an Arduino UNO so the code and RFID chip should be comparable with all Arduino boards but the Data Logging shield will only work on boards with similar I2C and SPI pin layouts.

Arduino Uno Pin Layout:

![](https://github.com/steigeia/RFID_UNID_LOGGER/blob/master/wiki%20files/uno.png)

Information on what the pin labels mean can be found [here](http://www.gammon.com.au/uno).

# RC522 MIFARE Module & RFID Cards

![rfid](https://github.com/steigeia/RFID_UNID_LOGGER/blob/master/wiki%20files/rfid.png)

[Documentation and Library](http://www.addicore.com/RFID-AddiKit-p/126.htm)

I used a RC522 MIFARE Module from Addikit because it is fairly cheap and comes with 5 RFID cards and 3 Fobs. the chip is compatible with I2C, UART, and SPI but the one I have used bought only has pin labels for SPI as seen in the close up of the chip.

![rfid pins](https://github.com/steigeia/RFID_UNID_LOGGER/blob/master/wiki%20files/rfid%20pins.png)

There are 2 downsides to using this chip. The library from the Addicore website linked above is not easy to use/learn and the example code did not utilize the library correctly. The other downside is that you need to sodder the header pins into the module but it does come with both angled and straight header pins.

# Data Logging Shield

![](https://github.com/steigeia/RFID_UNID_LOGGER/blob/master/wiki%20files/data%20log%20shield.png)

The specific data logging shield came from [Anycubic](https://www.amazon.com/gp/product/B014PFXKNO/ref=oh_aui_detailpage_o00_s01?ie=UTF8&psc=1) which consists of a Real Time Clock and SD card slot. No documentation came with the shield but the shields functionality and layout matches this [documentation for an Adafruit Data Logger Shield](https://learn.adafruit.com/adafruit-data-logger-shield/overview) which goes over how to use both the Real Time Clock and SD Card slot. The Realtime Clock uses I2C to communicate and the SD Card slot uses SPI with digital pin 10 being the slave select. The largest down side of this shield is that it seems to be a knockoff version of the older version of an Adafruit Data Logger Shield seen in the documentation. The poor quality is apparent when sometimes the SD card slot just doesn't work right for no reason and starts working later on with no changes made. 



