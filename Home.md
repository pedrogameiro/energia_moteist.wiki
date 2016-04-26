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
* Studied the Contiky cc2420 driver, and its interface.
* The radio is still not working, but it's getting there.
* The SPI seems to be working, but needs more testing.

##26 - April
* The radio is now working, but the it's lib interface still needs some work, specially regarding the 0413 port.
* Created a new lib for accessing the SPI interface, based on the arduino lib.