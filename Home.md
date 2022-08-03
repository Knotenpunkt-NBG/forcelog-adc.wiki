Welcome to the forcelog-adc wiki!

These devices are designed to interface wheatstone bridge sensors (mainly loadcells to measure forces) with a pc via wifi.

### Specs

Although the devices build to date are not fully characterized a few goals can be defined. Those are marked with an "*".

Accuracy: <1%*

Precision: <1%*

Samplerate: Two modes (10Hz/80Hz) selectable. Can be further decrease to reduce traffic.

Interfaces: 

1. UART: 3V3, No hardware handshake, 115200 baud, see [pinout](https://github.com/knoterich/loadcell-module/wiki/Pinout), used for configuring [wifi settings and debugging](https://github.com/knoterich/loadcell-module/wiki/Serial-communication)

2. Wifi: 2.4Ghz, WPA2, Station mode, used for [general configuration and transmission of the measured data](https://github.com/knoterich/loadcell-module/wiki/WIFI-Communication)

Battery: >=3000mAh

Battery life: >=6h

Charging: integrated linear charge controller with indication, see [pinout](https://github.com/knoterich/loadcell-module/wiki/Pinout)
