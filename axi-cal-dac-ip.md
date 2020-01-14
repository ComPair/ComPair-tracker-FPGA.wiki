# Notes on the AXI Calibration DAC IP

## AXI registers
The peripheral is set up with 8x32-bit registers that are all used as *write* registers. 

### Write register
For initiating calibration pulses:
* register 0: set to 0x1 to initiate pulse sending. Needs to be set back to zero when done (this will need a fix once the ability to send multiple pulses has been implemented). 
* register 1: set to the pulse width in AXI clock cycles. 
* register 2: set the VATA trigger out delay. Can be no longer than the pulse width set by register 1. 
* register 3: set to the number of pulses to generate. Note that this functionality is not yet implemented. _Note to Sean: Maybe implement this in the AXI_s00 instantiation rather than the core hdl itself?_

For controlling the calibration DAC:
* register 4: set to 0x1 to transmit SPI data to the DAC after setting the pulse height value. A rising edge is required to initiate transfer, so make sure you set it back to zero when done. 
* register 5: First 12 bits (0xFFF) set the calibration DAC height. 

Currently unused:
* register 6
* register 7
### Read register
N/A