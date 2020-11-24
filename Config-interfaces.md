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