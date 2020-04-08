# L0 Data Fields and Definitions

Definitions: 
* "digital threshold" : Zero-suppression threshold

File attributes: 
* `n_asic` : number of ASICs in the dataset. Should be 12 unless we're doing something weird. 
* `n_packet` : number of data frames in the dataset. 
* `config` : ASIC configuration **not yet implemented** 

The hdf5 files generated from the raw binary files are organized with the ASICs in 'groups' and each ASIC has the following fields: 

* `channel_status` : `1` if there is a digital trigger on the channel, `0` if none. 
* `chip_data_bits` : `1` if there are ADC values in the ASIC above the digital threshold. 
* `cm_data` : Data from the common mode (think of it as an average of all channels). 
* `cm_status` : 
* data
* dummy_data
* dummy_status
* event_id
* event_number
* `live_time` : 64-bit counter corresponding to when the ASIC is not in `IDLE` mode. 
* `running_time` : 64-bit free-running counter corresponding to how long the system has been running. 
* `seu_bits` : `1` if an SEU occurred 
* start_bits : `1` always if the ASIC provided ANY data.
* stop_bits : `1` always if the ASIC provided ANY data. 
* `trigger_bits` : 
* trigger_status
