The Forcelog ADC has multiple ways of either connecting to an existing wifi network if multiple ADCs are to be used or can host its own access point if only one device is in use.

The ADC chooses its mode on its own during boot depending on some conditions.

***
### Boot Sequence

Power up -> sending "ack\n" over UART and waiting one second for a response -> Trying to connect to the stored AP three times (takes up to 10 seconds) -> ADC opens AP with SSID:forcelogadc_<MAC> and PASS:testitest




