To allow quick and easy information about the status of the ADC without the need for a connection the ADC has a RGB LED for displaying various stati.


| Name  | Pattern | Description |
| ------------- | ------------- | ------------- |
| AP available |  | If the ADC cannot connect to an existing AP it opens its own AP so other stations can connect to it |
| Connection received on AP |  | If the ADC is in AP-Mode this indicates a station connecting to the adc |
| Station connecting to AP |  | Indicates one try of connecting to an AP |
| Station connection failed |  | Indicates the try failing |
| Socket connect config failed |  |  |
| Socket connect config success |  |  |
| Socket connect measurement failed |  |  |
| Socket connect measurement success |  |  |
| Bat LOW |  |  |
| Fatal Error |  | Fatal Error that indicates the ADC has to be rebootet |
| Waiting for calWheight |  | When a calibration with a known weight is performed this indicates when the ADC is ready to measure the weight |
| Calibration finished |  | Indicates when Calibration is finished and the weight can be lifted |
| Trig Wait |  | When the wait CMDlet is sent this status indicates the ADC waiting for a trigger |

