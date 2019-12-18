# Data packet format

This page describes the data packet format for the data emitted by each silicon layer

## Current format:
XXX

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

