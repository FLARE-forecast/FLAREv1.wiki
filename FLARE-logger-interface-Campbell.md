## Documentation for FLARE-logger-interface-Campbell container

### Overview of container functionality
This container is responsible for retrieving data from a Campbell Scientific data logger. The container is designed to work with data loggers using the FTP protocol with the following interfaces: Ethernet (wired or Wi-Fi) and USB (Ethernet over USB). Support for RS-232 serial port is not provided. For more information on FTP streaming operation for Campbell Scientific data loggers, please refer to https://s.campbellsci.com/documents/us/technical-papers/ftp-streaming.pdf ; for more information on Ethernet over USB, please refer to https://help.campbellsci.com/CR300/Content/shared/Connect/Config_Ethernet_USB.htm?tocpath=_____7

### Data logger setup
* Configuring the Campbell data logger for Ethernet connectivity
* Installing software on Campbell data logger
* Configuring data tables 

### Key software dependences

### Trigger
This container is triggered by a timer

### Inputs and outputs
This container has no inputs; it generates a CSV output with a time series of sensor data readings as an output. New readings are appended to this time series, and updates are pushed to a git repository.

### Error logs

### Configuration file
