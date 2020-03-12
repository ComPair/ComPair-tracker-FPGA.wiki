# Organization of the zynq's `$HOME` directory

```
/root/home/
|- local/       : Location for non-zynq specific stuff. Standard linux local layout
   |- bin/
   |- include/
   |- lib/
   |- 
|- zynq/
   |- bin/ : our custom executables
      |- calctrl
      |- dacctrl
      |- vatactrl
      |- silayer_server
   |- include/ : our own headers and xilinx-built headers
      |- bsp/ : location of headers from bsp
      |- *ctrl.hpp
   |- lib/
      |- libsictrl.a
   |- etc/ : configuration files stored here
```