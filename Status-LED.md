To allow quick and easy information about the status of the ADC without the need for a connection the ADC has a RGB LED for displaying various stati.
All the patterns are separated by a 0,5s break.


| Name  | Pattern | Description |
| ------------- | ------------- | ------------- |
| AP_AVAIL |  | If the ADC cannot connect to an existing AP it opens its own AP so other stations can connect to it |
| AP_CONN_RECV |  | If the ADC is in AP-Mode this indicates a station connecting to the adc |
| STA_CONN_TRY |  | Indicates one try of connecting to an AP |
| STA_CONN_FAIL |  | Indicates the try failing |
| SOCK_CONF_FAIL |  | If a connection to the configuration socket failed |
| SOCK_CONF_OK |  | If the ADC connected successfully to the configuration socket |
| SOCK_MES_FAIL |  | If a connection to the measurement socket failed |
| SOCK_MES_OK |  | If the ADC connected successfully to the measurement socket |
| BAT_LOW |  | Indicates a low battery (below 20%) all functions are still running normal |
| BAT_CRIT |  | Indicates a critical battery level (below 10%) all Wifi functions are disabled |
| ERROR_FATAL |  | Fatal Error that indicates the ADC has to be rebootet |
| WAIT_CALWEIGHT |  | When a calibration with a known weight is performed this indicates when the ADC is ready to measure the weight |
| FIN_CALWEIGHT |  | Indicates when Calibration is finished and the weight can be lifted |
| WAIT_TRIG |  | When the wait CMDlet is sent this status indicates the ADC waiting for a trigger |

