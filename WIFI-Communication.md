The main communication is done through TCP/IP.
All commands and the measurements are sent in ASCII strings with '\n' as an delimiter.
***
### tar

The "tar" command tares the cell and sets its momentary output to zero. Once the tare is complete and ack is sent.

*** 
### cal

The "cal" command puts the cell in a calibration mode acknowledged with an ack. After the mode is entered the cell expects an float in ASCII format (e.g. "1234.9876") with an period (".") as decimal designator for the known placed weight. This float does not inherit any units so to get the preferred units just use them as the calibration weight. When the internal calibration factor is calculated it is saved in non-volatile memory and the cell answers with an ack and the calculated calibration factor.

***
### dec
The "dec" command sets the number of transferred decimals. Default are two.

***
### set
Sets the calibration factor to one. This is needed for the full calibration process to null the cell before recalibration. Once the cell is set an ack is sent.

***
### blk
Forces a single blink to identify the cell in a setup with multiple cells.

***
### pig
Enables the automatic blinking routine for syncing the cell with video. The cell responds with an ack and blinks periodically (duration and period set by fpn and dpn, default:20ms on every 1000ms)

***
### fpn
Enters the setup mode to set the period between two blinks when pig is set. Responds with an ack and expects an integer in ASCII (e.g. "5000"). The unit is milliseconds. Once the period is set an ack is sent.

***
### dpn
Enters the setup mode to set the duration of the blink in milliseconds. Responds with an ack and expects an integer in ASCII (e.g. "100" for 100 milliseconds). Once the duration is set an ack is sent.

***
### fsm
Enters the setup mode to set the time between two samples (units: Microseconds). The actual maximum samplerate is limited to either 10Hz (100000 us) or 80 Hz (12500 us) but this setting can further reduce it. A mode switch is not implemented yet and the maximum sample rate is always 80 Hz. Responds with an ack and expects an integer and responds with an ack.

***
### nsm
Enters the setup mode to set the number of samples do be averaged before sending the data. With this a simple smoothing can be realized. Responds with an ack and expects an integer.

***
### zer
Sets the internal timer to zero to synchronize different cells with each other.

***
### poe
Enables the periodic sending of data with a period of fsm. The data arrives in the format "#:mes:(time in ms after last zer):(measured data with applied factor from cal):". Responds with an ack.

***
### pod
Disables the periodic sending of data and responds with an ack.