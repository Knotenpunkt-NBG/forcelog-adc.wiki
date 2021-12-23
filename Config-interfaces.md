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
| Command | Response | Description | Errors |
| ------------- | ------------- | ------------- | ------------- |
| peek | "peek" + Statuscode + Comment | starts the adc measurements as soon as socket mes is connected without waiting for an trigger | 10 |
| strt | "strt" + Statuscode + Comment | starts without waiting for trigger and sends config data at the beginning (MES Port) | 10 |
| stop | "stop" + Statuscode + Comment | stops the sampling | 10 |





### Sockets
| Command | Response | Description |
| ------------- | ------------- | ------------- |
| iptr | \|iptr\|%s\|IP of trigger server set to %s.\n\4 |  |
| poco | \|poco\|%d\|Port of config server set to %d.\n\4 |  |
| pome | \|pome\|%d\|Port of measurement server set to %d.\n\4  |  |
| potr | \|potr\|%d\|Port of trigger server set to %d.\n\4 |  |

### Blink
| Command | Response | Description |
| ------------- | ------------- | ------------- |
| bper | \|bper\|%d\| Blink period set to %d.\n\4 |  |
| bdur | \|bdur\|%d\| Blink duration set to %d.\n\4 |  |
| bbrt | \|bbrt\|%d\| Blink brightness set to %d.\n\4 |  |
| bfrq | \|bfrq\|%d\| Blink frequency set to %s.\n\4 |  |
| benb | \|benb\|%d\| Blink enabled.\n\4 |  |
| bdis | \|bdis\|%d\| Blink disabled.\n\4 |  |
| blnk | \|benb\|%d\| Blinking.\n\4 |  |

### Storage
| Command | Response | Description |
| ------------- | ------------- | ------------- |
| mkfs | \|mkfs\|%d\| SD-Card format finished.\n\4 |  |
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

0 Everything is fine
10 Wrong Mode (sending Stop on a Cell in idle)
