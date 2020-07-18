The load cell wifi and client configuration can be programmed through an serial Interface.

Baudrate: 115200

Bits: 8

Stopbits: 1

Parity: None

Delimiter:\n

To set the Cell into Serial Configuration Mode send the ASCII string "ser".
The cell responds with an "ack" and prints the accepted commands.

| Command | Response | Description |
| ------------- | ------------- | ------------- |
| sid | ack + "Enter SSID" | Asks for the SSID (WPA2) and once entered acknowledges |
| pas | ack + "Enter Passphrase" | Asks for the passphrase and once entered acknowledges |
| sip | ack + "Enter Server IP" | Asks for the Servers IP and once entered acknowledges |
| por | ack + "Enter Server Port | Asks for the server port and once entered acknowledges |
| sav | ack | Saves all the made config in nonvolatile memory |
| srt | ack | Either starts or restarts with the config |