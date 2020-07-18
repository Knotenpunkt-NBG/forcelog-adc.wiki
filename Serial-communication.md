The load cell wifi and client configuration can be programmed through an serial Interface.

Baudrate: 115200

Bits: 8

Stopbits: 1

Parity: None

Delimiter:\n, \r or \0

To set the Cell into Serial Configuration Mode send the ASCII string "ser".
The cell responds with an "ack" and prints the accepted commands.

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