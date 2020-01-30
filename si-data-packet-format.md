# Data packet format

This page describes the data packet format for the data emitted by each silicon layer

## Current format:
|number of bytes | content|
|----------------|--------|
| 2 | packet size |
| 1 | header size |
| 2 | packet flags |
| 8 | real-time counter |
| 8 | live-time counter |
| 2 | event type |
| 4 | event counter |
| 1 | number of asics | |
| 2 | asic(0) number of bytes |
| ... | ... |
| 2 | asic(N-1) number of bytes |
| asic(0) number of bytes | asic(0) data|
| ... | ...|
| asic(N-1) number of bytes | asic(N-1) data|

Note that the last two fields are repeated for however many asics are being readout on the given silicon layer.
The packing order is that first the asic data count fields appear, and after all asic data count comes asic data.





## Target format:
### Event-wide data
#### PL-generated data
* Global timer (64 bits). Free-running clock counter
* Lifetime counter (64 bits). Clock counter. Increments while in `IDLE` state
* Event type (16 bits)
* Event counter (32 bits). 
#### PS-generated data
* System time (64 bits)

### Asic data:
* Event ID (32 bits)
* Hold time (16 bits)
* Asic raw data (384 bits)

