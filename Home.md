#RS Log book

##4 - April
* Installed TI energia and the msp430 development enviroment.
* Refactored previous code.
* Read the TI energia docs about their build process, third party hardware support and lib development.
* Studied the msp430 and cc2420 manuals.
* Created a new energia hardware for the 0437 version of the moteIST.
* Created a new Lib "radio" to allow access to the moteist Zigbee.
* Started adapting the radio lib to be independent from the moteIST version.

##18 - April
* Installed the Energia environment in CComposer, allowing the use of much better development and debug tools
* Installed the IT RF Studio, for sniffing the zigbee transmissions.
* Studied the Contiky cc2420 driver, and it's interface.
* The radio is still not working, but it's getting there.
* The SPI seems to be working, but needs more testing.

##26 - April
* The radio is now working, but the lib's interface still needs some work, specially regarding the 0413 port.
* Created a new lib for accessing the SPI interface, based on the arduino lib.

##2 - May
* SPI lib is now working fully, but only has a standalone. There is some kind of collision between the lib and the rest of the energia framework.
* The radio TX is working. RX still needs some more attention.

##16 - May
* The SPI lib is now complete. A forked SPI lib is no longer required, one can now use the standard, energia SPI lib, that is used with the other TI boards. 0413 still needs to be tested.   
##23 - May 
* The radio now works, both RX and TX. Started cleaning up the library API. The API will be similar to the one provided in the contiki cc2420 driver. A more complex, but more flexible SPI lib, ported from the contikiOS, was added to the project. 