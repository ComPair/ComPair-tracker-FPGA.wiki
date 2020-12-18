# Low Level Hardware Interface Documentation

## EEPROM
The EEPROM devices can be accessed as if they are files. The DBE EEPROM can be accessed after booting, but the AFE EEPROMs must have their drivers loaded once the AFE has been powered up. The afe_enable.sh script automatically re-loads these after turning on the front end boards.

### EEPROM file locations:
* DBE EEPROM `/sys/bus/i2c/devices/0-0050/eeprom`
* AFE Side A EEPROM `/sys/bus/spi/devices/spi1.2/eeprom`
* AFE Side B EEPROM `/sys/bus/spi/devices/spi1.2/eeprom`
