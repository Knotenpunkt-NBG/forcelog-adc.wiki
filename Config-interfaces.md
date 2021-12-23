The ADC has two interfaces for configuration.

## Serial Interface

Baudrate: 115200

Bits: 8

Stopbits: 1

Parity: None

## Wifi Interface

The main communication is realised through TCP/IP.

The config tcp port (default:4243) is bidirectional and used to configure all the necessary parameters inside the cell.

The measurement tcp port (default:4242) is unidirectional from the adc to the server.

The trigger udp port (default:4244) is unidirectional from the server to the adc and only accessable through broadcast.

All commands are to be sent in three to four character long ASCII strings with '\n', '\r' or '\0' as an delimiter.
Broadcast Port (default: 4241)

***

## Message Format

Delimiter:\n, \r or \0

Response Format: Every response is encased between \1 and \4, every field inside the response is encased between \2 and \3

Example: From Controller "strt\0" Response from Cell "\1| \2strt\3 | \20\3 | \t\t\2Started recording.\3\n\4"

## Commands
### Wifi
| Command | Response | Description |
| ------------- | ------------- | ------------- |
| ssid | ack + "Enter SSID" | Asks for the SSID (WPA2) and once entered acknowledges |
| pass | ack + "Enter Passphrase" | Asks for the passphrase and once entered acknowledges |
| save | ack | Saves all the made WiFi config to non volatile memory |
| load | ack | Loads all WiFi config from non volatile memory |
| strt | ack | Either starts or restarts WiFi with the config |

### Control
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| peek | "peek" + Statuscode(int32) + Comment | starts the adc measurements as soon as socket mes is connected without waiting for an trigger | CODE_OK, 10 |
| strt | "strt" + Statuscode(int32) + Comment | starts without waiting for trigger and sends config data at the beginning (MES Port) | CODE_OK, 10 |
| stop | "stop" + Statuscode(int32) + Comment | stops the sampling | CODE_OK, 10 |
| wait | "wait" + Statuscode(int32) + Comment | starts the adc in an fast to trigger status until trigger (udp or pin) is received | CODE_OK, 10 |

### Sockets
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| hspc | "hspc" + Statuscode(int32) + Port(uint32_t) + Comment | Sets IP for config in hotspot mode. | CODE_OK, 10 |
| hspm | "hspm" + Statuscode(int32) + Port(uint32_t) + Comment | Sets IP for measurement in hotspot mode. | CODE_OK, 10 |
| hspt | "hspt" + Statuscode(int32) + Port(uint32_t) + Comment | Sets IP for trigger in hotspot. | CODE_OK, 10 |
| hspc | "stpc" + Statuscode(int32) + Port(uint32_t) + Comment | Sets IP for config in station mode. | CODE_OK, 10 |
| hspm | "stpm" + Statuscode(int32) + Port(uint32_t) + Comment | Sets IP for measurement in station mode. | CODE_OK, 10 |
| hspt | "stpt" + Statuscode(int32) + Port(uint32_t) + Comment | Sets IP for trigger in station mode. | CODE_OK, 10 |


### Blink
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| bper | "bper" + Statuscode(int32) + Period(uint32_t) + Comment | Sets Blink Period. | CODE_OK, 10, 21 |
| bdur | "bdur" + Statuscode(int32) + Duration(uint32_t) + Comment | Sets Blink duration. | CODE_OK, 10, 21 |
| bbrt | "bbrt" + Statuscode(int32) + Brightness(uint32_t) + Comment | Sets Blink brightness (0-1023). | CODE_OK, 10, 21, 22 |
| bfrq | "bfrq" + Statuscode(int32) + Frequency(uint32_t) + Comment | Sets Blink Frequency (1-78125Hz). | CODE_OK, 10, 21, 22 |
| benb | "benb" + Statuscode(int32) + Comment | Enables blinking during recording. | CODE_OK, 10 |
| bdis | "bdis" + Statuscode(int32) + Comment | Disables blinking during recording. | CODE_OK, 10 |
| blnk | "blnk" + Statuscode(int32) + Comment | Blinks a single time. | CODE_OK, 10 |

### Storage
| Command | Response | Description | Codes |
| ------------- | ------------- | ------------- | ------------- |
| mkfs | "mkfs" + Statuscode(int32) + Comment | Formats the SD card and writes a initial config. | CODE_OK, 10 |
| ldad | "ldad" + Statuscode(int32) + Configname + Comment | Loads ADC config from SD card. | CODE_OK, 10, 21 |
| ldad | "ldad" + Statuscode(int32) + Configname + Comment | Loads ADC config from SD card. | CODE_OK, 10, 21, ERR_FILENOTFOUND |


| ldad | \|ldad\|%s\| ADC config %s loaded.\n\4 |  |
| ldwi | \|ldwi\|%s\| Wifi config %s loaded.\n\4 |  |
| ldtc | \|ldtc\|%s\| Configuration socket config %s loaded.\n\4 |  |
| ldtm | \|ldtm\|%s\| Measurement socket config %s loaded.\n\4 |  |
| ldbl | \|ldbl\|%s\| Blink config %s loaded.\n\4 |  |
| ldlc | \|ldlc\|%s\| Loadcell config %s loaded.\n\4 |  |
| | | |
| svad | \|svad\|%s\| ADC config %s saved.\n\4 |  |
| svwi | \|svwi\|%s\| Wifi config %s saved.\n\4 |  |
| svtc | \|svtc\|%s\| Configuration socket config %s saved.\n\4 |  |
| svtm | \|svtm\|%s\| Measurement socket config %s saved.\n\4 |  |
| svbl | \|svbl\|%s\| Blink config %s saved.\n\4 |  |
| svlc | \|svlc\|%s\| Wifi config %s saved.\n\4 |  |
| | | |


### ADC

## Status Codes

0 CODE_OK Everything is fine

10 CODE_WRONGMODE Wrong Mode (sending Stop on a Cell in idle)

21 ERR_MOREINFO Cell requests additional input to complete the command (cancel with \n)

22 ERR_VALUEOUTOFRANGE Transmittet value is out of expected range.

23 ERR_FILENOTFOUND The requested file was not found on the SD card.