The main communication is realised through TCP/IP.

The config tcp port (default:4243) is bidirectional and used to configure all the necessary parameters inside the cell.

The measurement tcp port (default:4242) is unidirectional from the adc to the server.

The trigger udp port (default:4244) is unidirectional from the server to the adc and only accessable through broadcast.

All commands are to be sent in three to four character long ASCII strings with '\n', '\r' or '\0' as an delimiter.

***
### man
Prints a manual with all available commands and their description.

***
### info
Prints basic information about the adc and the momentary parameters.


Firmware:

Mac:xx:xx:xx:xx:xx:xx

Module:hx711

calFactor:x.x

mesPeriod:x us

blkPeriod: x ms

blkDuration: x ms

blkBrightness: x

blkFreqency: x Hz



***
### tare

The "tare" command tares the cell and sets its momentary output to zero. Once the tare is complete and ack is sent.

*** 
### rcal

The "rcal" command puts the cell in a calibration mode acknowledged with an ack. After the mode is entered the cell expects an float in ASCII format (e.g. "1234.9876") with an period (".") as decimal designator for the known placed weight. This float does not inherit any units so to get the preferred units just use them as the calibration weight. When the internal calibration factor is calculated it is saved in volatile memory and the cell answers with an ack and the calculated calibration factor.

***
### vcal

The "vcal" command overwrites the calibration factor stored inside the cell. After the cell receives vcal it responds with an ack and expects an string with maximum length of 50 characters (including '.' and '\0'). After the calibration factor is received the cell responds with an ack and stores it in non-volatile memory.

***

### strt

The "strt" command starts the collection of measurements and sends them through the designated port (default:4242) in the format :mes:"time in us":"measuerement":\n.

***

### wait

The "wait" command puts the sending of measurements on hold and responds with an ack until on of three conditions are met.
1. An strt command is received
2. An strt is received on the udp socket (default port:4444)
3. An high (3v3-5V) is received on the trigger pin

***

### mper
Puts the cell in the setup mode to set the period of measurements. Responds with an ack and waits for an integer string containing the number of microseconds between two measurements. If the period is valid the period is saved to volatile memory, an ack is sent and the setup mode clears. If the samplerate is too high the response is "inv" and the cell stays inside the setup mode until a valid value is given.

***

### blnk
Forces a single blink to identify the cell in a setup with multiple cells.

***

### bper
Puts the cell in the setup mode to set the period of syncing blinks (default:10000ms). Responds with an ack and waits for an integer string containing the number of milliseconds between two blinks. If the period is valid the period is saved to volatile memory, an ack is sent and the setup mode clears. If the period is lower than the duration of a single blink the response is "inv" and the cell stays inside the setup mode until a valid value is given.

***

### bdur
Puts the cell in the setup mode to set the duration of syncing blinks (default:1000ms). Responds with an ack and waits for an integer string containing the number of milliseconds between start and stop of a single blink. If the duration is valid the value is saved to volatile memory, an ack is sent and the setup mode clears. If the duration is longer than the period between two blinks the response is "inv" and the cell stays inside the setup mode until a valid value is given.

***

### bbrt
Puts the cell in the setup mode to set the brightness of syncing blinks (default:1023). Responds with an ack and waits for an integer string containing an integeger between 0 and 1023. If the value is valid the value is saved to volatile memory, an ack is sent and the setup mode clears. If the value is outside the range the response is "inv" and the cell stays inside the setup mode until a valid value is given.

***

### bfrq
Puts the cell in the setup mode to set the PWM frequency of syncing blinks (default:10kHz). Responds with an ack and waits for an integer string containing an integer with the frequency (1-78125Hz) for the blink. If the frequency is withing the range and higher than the duration of the blink the value is saved to volatile memory, an ack is sent and the setup mode clears. If the the frequency is invalid the response is "inv" and the cell stays inside the setup mode until a valid value is given.

***

### benb
Enables the syncing blinks. With every blink a tcp message is sent over the measurment port (default:4242) with the following format: :blk:time_of_blink_in_us:\n. Responds with an ack.

***

### bdis
Disables the syncing blinks and stops the messages for them. Responds with an ack.

***

### zero
Sets the internal timer to zero. Responds with an ack.

***

### save
Saves all the parameters to non volatile storage. Once finished an ack is sent.

***

### load
Loads all parameters from non volatile storage and overwrites set parameters. Once finished an ack is sent.