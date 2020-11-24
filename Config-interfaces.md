The ADC has two interfaces for configuration.

## Serial Interface

Baudrate: 115200

Bits: 8

Stopbits: 1

Parity: None

Delimiter:\n, \r or \0

## Wifi Interface

The main communication is realised through TCP/IP.

The config tcp port (default:4243) is bidirectional and used to configure all the necessary parameters inside the cell.

The measurement tcp port (default:4242) is unidirectional from the adc to the server.

The trigger udp port (default:4244) is unidirectional from the server to the adc and only accessable through broadcast.

All commands are to be sent in three to four character long ASCII strings with '\n', '\r' or '\0' as an delimiter.

***

## Commands
### Wifi
| Command | Response | Description |
| ------------- | ------------- | ------------- |
| ssid | ack + "Enter SSID" | Asks for the SSID (WPA2) and once entered acknowledges |
| pass | ack + "Enter Passphrase" | Asks for the passphrase and once entered acknowledges |
| svip | ack + "Enter Server IP" | Asks for the Servers IP and once entered acknowledges |
| pmes | ack + "Enter Server Port | Asks for the measurement server port and once entered acknowledges |
| pcon | ack + "Enter Server Port | Asks for the config server port and once entered acknowledges |
| save | ack | Saves all the made config to non volatile memory |
| load | ack | Loads all config from non volatile memory |
| strt | ack | Either starts or restarts with the config |

### Sockets
| Command | Response | Description |
| ------------- | ------------- | ------------- |
| ipco | \|ipco\|%s\|IP of config server set to %s.\n\4 |  |
| ipme | \|ipme\|%s\|IP of measurement server set to %s.\n\4 |  |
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
| bper | \|bper\|%d\| Blink period set to %s.\n\4 |  |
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

