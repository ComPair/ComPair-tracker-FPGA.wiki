# Low Level Hardware Interface Documentation
## ADCs
Each FEE has two ADCs. ADC1 monitors voltages and currents of the FEE. ADC2 monitors temperatures as well as the bias voltage and current.

*FEE Side A ADC1
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage0_raw
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage1_raw
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage2_raw
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage3_raw
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage4_raw
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage5_raw
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage6_raw
  * /sys/bus/spi/devices/spi1.0/iio\:device0/in_voltage7_raw

FEE Side B ADC1




## EEPROM

The EEPROM devices can be accessed as if they are files. The DBE EEPROM can be accessed after booting, but the AFE EEPROMs must have their drivers loaded once the AFE has been powered up, using the code

`echo -n "spi1.2" > /sys/bus/spi/drivers/at25/bind`

`echo -n "spi2.2" > /sys/bus/spi/drivers/at25/bind`

The `~/scripts/afe_enable.sh` script automatically re-loads these after turning on the front end boards.

### EEPROM detailslocations:
* DBE EEPROM
  * Location = `/sys/bus/i2c/devices/0-0050/eeprom`
  * Size = 256 Bytes
  * Part = M24C02-FDW6TP
  * Bus = IIC0 , Address x50
* FEE Side A EEPROM
  * Location = `/sys/bus/spi/devices/spi1.2/eeprom`
  * Size = 125k Bytes
  * Part = M95M01-RDW6TP
  * Bus = SPI 1.2
* FEE Side B EEPROM `/sys/bus/spi/devices/spi1.2/eeprom`

### Writing to EEPROM:
Note: If data is too large, will write up to size of memory and then report error on stderr

`cp ~/eeprom.bin /sys/bus/i2c/devices/0-0050/eeprom`

or

`echo "Some Test Data" > /sys/bus/i2c/devices/0-0050/eeprom`

### Reading from EEPROM:

`cp /sys/bus/i2c/devices/0-0050/eeprom ~/eeprom.bin`

or

`hexdump /sys/bus/i2c/devices/0-0050/eeprom -Cv`



