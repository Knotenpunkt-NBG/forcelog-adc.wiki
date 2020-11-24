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
| ipco | \|ipco\|%s\|IP of config server set to %s\4 |  |
| ipme |  |  |
| iptr |  |  |
| poco |  |  |
| pome |  |  |
| potr |  |  |

### Blink

### Storage

### ADC

