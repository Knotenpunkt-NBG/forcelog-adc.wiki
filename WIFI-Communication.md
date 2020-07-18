The main communication is done through TCP/IP.

All commands are to be sent in three to four character long ASCII strings with '\n', '\r' or '\0' as an delimiter.
***
### tare

The "tare" command tares the cell and sets its momentary output to zero. Once the tare is complete and ack is sent.

*** 
### rcal

The "rcal" command puts the cell in a calibration mode acknowledged with an ack. After the mode is entered the cell expects an float in ASCII format (e.g. "1234.9876") with an period (".") as decimal designator for the known placed weight. This float does not inherit any units so to get the preferred units just use them as the calibration weight. When the internal calibration factor is calculated it is saved in non-volatile memory and the cell answers with an ack and the calculated calibration factor.

***
### vcal

The "vcal" command overwrites the calibration factor stored inside the cell. After the cell receives vcal it responds with an ack and expects an string with maximum length of 50 characters (including '.' and '\0'). After the calibration factor is received the cell responds with an ack and stores it in non-volatile memory.

***

### strt

The "strt" command starts the collection of measurements and sends them through the designated port

***

### wait

The "wait" command 

***

### blnk
Forces a single blink to identify the cell in a setup with multiple cells.

