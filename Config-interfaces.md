The ADC has two interfaces for configuration.

# Serial Interface

Baudrate: 115200

Bits: 8

Stopbits: 1

Parity: None

# Wifi Interface

The main communication is realised through TCP/IP.

The config tcp port (default:4243) is bidirectional and used to configure all the necessary parameters inside the cell.

The measurement tcp port (default:4242) is unidirectional from the adc to the server.

The trigger udp port (default:4244) is unidirectional from the server to the adc and only accessable through broadcast.

All commands are to be sent in three to four character long ASCII strings with '\n', '\r' or '\0' as an delimiter.
Broadcast Port (default: 4241)

***

# Message Format

Delimiter:\n, \r or \0

Response Format: Every response is encased between \1 and \4, every field inside the response is encased between \2 and \3

Example: From Controller "strt\0" Response from Cell "_\1_| _\2_strt_\3_ | _\2_0_\3_ | \t\t_\2_Started recording._\3_\n_\4_"

# Commands
## Wifi

### SSID
Sets the SSID to connect to in station mode.
| Sender | Message | Socket | Codes |
| ------------- | ------------- | ------------- | ------------- |
| Host -> ADC | ssid | Config | OK, WRONGMODe|

**ShortForm:**`ssid:testnetz`
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| ssid | "ssid" + Statuscode(int32) + Comment | Enters the SSID for the accesspoint to connect to in station mode. | OK, WRONGMODE, MOREINFO |
| pass | "pass" + Statuscode(int32) + Comment | Enters the password for the accesspoint to connect to in station mode. | OK, WRONGMODE, MOREINFO |
| apss | "apss" + Statuscode(int32) + Comment | Enters the SSID for the hotspot in hotspot mode. | OK, WRONGMODE, MOREINFO |
| appa | "appa" + Statuscode(int32) + Comment | Enters the password for the hotspot in hotspot mode. | OK, WRONGMODE, MOREINFO |
| cowi | "cowi" + Statuscode(int32) + Comment | Connects to the accesspoint last entered without scanning for signal strength | OK, WRONGMODE, MOREINFO |

### Control
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| peek | "peek" + Statuscode(int32) + Comment | starts the adc measurements as soon as socket mes is connected without waiting for an trigger | OK, WRONGMODE |
| strt | "strt" + Statuscode(int32) + Comment | starts without waiting for trigger and sends config data at the beginning (MES Port) | OK, WRONGMODE |
| stop | "stop" + Statuscode(int32) + Comment | stops the sampling or waiting for trigger | OK, WRONGMODE |
| wait | "wait" + Statuscode(int32) + Comment | starts the adc in an fast to trigger status until trigger (udp or pin) is received | OK, WRONGMODE |

### Sockets
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| hspc | "hspc" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for config in hotspot mode. | OK, WRONGMODE, MOREINFO |
| hspm | "hspm" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for measurement in hotspot mode. | OK, WRONGMODE, MOREINFO |
| hspt | "hspt" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for trigger in hotspot. | OK, WRONGMODE, MOREINFO |
| hsbr | "hsbr" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for broadcast in hotspot. | OK, WRONGMODE, MOREINFO |
| stpc | "stpc" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for config in station mode. | OK, WRONGMODE, MOREINFO |
| stpm | "stpm" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for measurement in station mode. | OK, WRONGMODE, MOREINFO |
| stpt | "stpt" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for trigger in station mode. | OK, WRONGMODE, MOREINFO |
| stbr | "stbr" + Statuscode(int32) + Port(uint32_t) + Comment | Sets port for broadcast in station mode. | OK, WRONGMODE, MOREINFO |


### Blink
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| bper | "bper" + Statuscode(int32) + Period(uint32_t) + Comment | Sets Blink Period. | OK, WRONGMODE, MOREINFO |
| bdur | "bdur" + Statuscode(int32) + Duration(uint32_t) + Comment | Sets Blink duration. | OK, WRONGMODE, MOREINFO |
| bbrt | "bbrt" + Statuscode(int32) + Brightness(uint32_t) + Comment | Sets Blink brightness (0-1023). | OK, WRONGMODE, MOREINFO, VALUEOUTOFRANGE |
| bfrq | "bfrq" + Statuscode(int32) + Frequency(uint32_t) + Comment | Sets Blink Frequency (1-78125Hz). | OK, WRONGMODE, MOREINFO, VALUEOUTOFRANGE |
| benb | "benb" + Statuscode(int32) + Comment | Enables blinking during recording. | OK, WRONGMODE |
| bdis | "bdis" + Statuscode(int32) + Comment | Disables blinking during recording. | OK, WRONGMODE |
| blnk | "blnk" + Statuscode(int32) + Comment | Blinks a single time. | OK, WRONGMODE |

### Storage
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| mkfs | "mkfs" + Statuscode(int32) + Comment | Formats the SD card and writes a initial config. | OK, WRONGMODE |
| ldad | "ldad" + Statuscode(int32) + Configname + Comment | Loads ADC config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| ldst | "ldst" + Statuscode(int32) + Configname + Comment | Loads station config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| ldtc | "ldtc" + Statuscode(int32) + Configname + Comment | Loads config socket config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| ldtm | "ldtm" + Statuscode(int32) + Configname + Comment | Loads measurement socket from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| ldbl | "ldbl" + Statuscode(int32) + Configname + Comment | Loads blink config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| ldlc | "ldlc" + Statuscode(int32) + Configname + Comment | Loads loadcell config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| ldss | "ldss" + Statuscode(int32) + Configname + Comment | Searches for available access points and loads the one with the strongest signal an known SSID. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| | | |
| svad | "svad" + Statuscode(int32) + Configname + Comment | Saves ADC config to SD card. | OK, WRONGMODE, MOREINFO |
| svst | "svst" + Statuscode(int32) + Configname + Comment | Saves station config to SD card. | OK, WRONGMODE, MOREINFO |
| svtc | "svtc" + Statuscode(int32) + Configname + Comment | Saves config socket config to SD card. | OK, WRONGMODE, MOREINFO |
| svtm | "svtm" + Statuscode(int32) + Configname + Comment | Saves measurement socket config to SD card. | OK, WRONGMODE, MOREINFO |
| svbl | "svbl" + Statuscode(int32) + Configname + Comment | Saves blink config to SD card. | OK, WRONGMODE, MOREINFO |
| svlc | "svlc" + Statuscode(int32) + Configname + Comment | Saves loadcell config to SD card. | OK, WRONGMODE, MOREINFO |
| | | |
| list | "list" + Statuscode(int32) + ListOfFiles | Lists all filenames | OK, WRONGMODE |
| lsad | "lsad" + Statuscode(int32) + ListOfFiles | Lists all ADC filenames | OK, WRONGMODE |
| lsst | "lsst" + Statuscode(int32) + ListOfFiles | Lists all accesspoint filenames | OK, WRONGMODE |
| lsbl | "lsbl" + Statuscode(int32) + ListOfFiles | Lists all blink filenames | OK, WRONGMODE |
| lslc | "lslc" + Statuscode(int32) + ListOfFiles | Lists all loadcell filenames | OK, WRONGMODE |
| | | |
| rmst | "rmst" + Statuscode(int32) + Configname + Comment | Deletes station config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| rmlc | "rmlc" + Statuscode(int32) + Configname + Comment | Deletes loadcell config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| rmbl | "rmbl" + Statuscode(int32) + Configname + Comment | Deletes blink config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| rmad | "rmad" + Statuscode(int32) + Configname + Comment | Deletes ADC config from SD card. | OK, WRONGMODE, MOREINFO, FILENOTFOUND |
| cllc | "cllc" + Statuscode(int32) + Configname + Comment | Deletes loadcell config of the one present from SD card and clears its EEPROM. | OK, WRONGMODE, FILENOTFOUND |

### ADC
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| cali | "cali" + Statuscode(int32) + CalibrationValue(double) + Comment | Calibrates the loadcell with the entered weight. | OK, WRONGMODE, MOREINFO |
| vcal | "vcal" + Statuscode(int32) + CalibrationValue(double) + Comment | Sets a calibration value. | OK, WRONGMODE, MOREINFO |
| tare | "tare" + Statuscode(int32) + TareValue(uint32) + Comment | Tares the loadcell. | OK, WRONGMODE |
| trzr | "trzr" + Statuscode(int32) + TareZeroValue(uint32) + Comment | Tares the loadcell in its non loaded state. | OK, WRONGMODE |
| mper | "mper" + Statuscode(int32) + TareZeroValue(uint32) + Comment | Sets the measurement perios (range depends on module). | OK, WRONGMODE, MOREINFO |
| nmdc | "nmdc" + Statuscode(int32) + Comment | Sets the number of decimals. | OK, WRONGMODE, MOREINFO |
| unit | "unit" + Statuscode(int32) + Comment | Sets the unit of measurement. | OK, WRONGMODE, MOREINFO |

### Battery Monitor
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| bath | "bath" + Statuscode(int32) + Comment | Calibrates the battery monitor with the entered high voltage. | OK, WRONGMODE, MOREINFO |
| batl | "batl" + Statuscode(int32) + Comment | Calibrates the battery monitor with the entered low voltage. | OK, WRONGMODE, MOREINFO |

## Status Codes

0 OK Everything is fine

10 WRONGMODE Wrong Mode (sending Stop on a Cell in idle)

21 MOREINFO Cell requests additional input to complete the command (cancel with \n)

22 VALUEOUTOFRANGE Sent value is out of expected range.

23 FILENOTFOUND The requested file was not found on the SD card.