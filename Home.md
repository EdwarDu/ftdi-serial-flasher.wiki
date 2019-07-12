This repo contains a simple tool to reflash the serial number in the EEPROM attached to FTDI devices, **mainly** for fixing the Pynq-Z2 boards' issue of same dummy serial number.

!Works only on Linux (tested on Ubuntu only)

# Things you need
* libftdi, already in the lib folder, or you can get and build yourself from https://www.intra2net.com/en/developer/libftdi/index.php
* libusb-dev
* cmake

# To build
`mkdir build && cd build && cmake .. && make`

# To run
`./ftdi_serial_flasher -v VID -p PID -D eeprom_dump_filename` 

**DUMP AN ORIGINAL EEPROM CONTENT AS BACKUP BEFORE YOU FLASH**

`./ftdi_serial_flasher -v VID -p PID -n new_serial_number` 

**SERIAL NUMBER IS LIMITED TO 8 CHARs**

This will load EEPROM from device and modify the serial number and write back. If you need load EEPROM from a file (e.g. previous backup) use `-f eeprom_load_filename` option, the program will still read EEPROM from device and decode to stdout, but the content from the file will be loaded and modified with new serial number to be written to the device.

# WARNING
Be careful with multiple devices attached at the same time. Same operations will be performed to each and every one of them.


