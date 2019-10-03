# Notes on our VATA AXI peripheral

## AXI registers
The peripheral is setup with 32 x 32 bit wide registers, 
How the AXI registers are allocated:
* register 0: control register
* register 1: hold time (lowest 16 bits)
* register 2: cal dac value (lowest 12 bits)
* registers 3 - 19: configuration

## The Control Register
Upon writing to the 0th register, some action will happen depending on what is written.
* Writing 0: set the ASIC configuation register
* Writing 1: read out the current ASIC configuation register to BRAM
* Writing 2: set the calibration DAC value
* Writing 3: trigger the calibration pulse
* Writing 4 (or anything else): indicates read data is done.