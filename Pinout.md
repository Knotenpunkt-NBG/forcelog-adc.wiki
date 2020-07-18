The loadcell uses Lumberg connectors for various functionality.


### 8-pin
| Pin  | Function | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| 1 | GND | Power OUT | Ground connection of the circuit |
| 2 | VCC | Power IN 4.5-5V | Used for charging the cell. |
| 3 | TX | Data OUT 3.3V | Directly connected to RX of the ESP. Connect to TX of the serial converter |
| 4 | RX | Data IN 3.3V | Directly connected to Tx of the ESP. Connect to Rx of the serial converter |
| 5 | RTS | Data IN 3.3V | Directly connected to Reset line of the ESP. Used for programming and debugging |
| 6 | DTR | Data IN 3.3V | Directly connected to GPIO0. Used for programming and debugging |
| 7 | chrg_going | Data OUT 3.3V | Indicates charging. Active LOW |
| 8 | chrg_fin | Data OUT 3.3V | Indicates finished charging. Active LOW |

### 5-pin
| Pin  | Function | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| 1 | GND | Power IN | Ground connection of the circuit |
| 2 | VCC | Power OUT 3v3 | For powering external circuits |
| 3 | VRAW | Power OUT 7v5 | For powering external circuits |
| 4 | TRIG | Data Input Active High (3v3) | Triggers the ADC to start recording if in wait mode |
| 5 | SYNC | Data Output (3v3) | Can light an led or trigger external Circuitry for syncing multiple ADCs |

### 4-pin
| Pin  | Function | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| 1 | GND | Power IN | Ground connection of the circuit |
| 2 | VCC | Power OUT 5V | For powering external circuits |
| 3 | V+ | Analog In | Positive Output of the Wheatstone Bridge |
| 4 | V- | Analog In | Negative Output of the Wheatstone Bridge |