# syncctrl

This is a command-line tool to manage signals that are synchronous across all asic's.
It does this by communicating with the `sync_vata_distn` IP.

Building can be done by running `make ctrl` while in the ComPair-tracker-FPGA/src/petalinux/apps/ directory.
(this command builds and installs all *ctrl command line tools, not just syncctrl)

```
Usage: syncctrl [OPTIONS]
  OPTIONS:
    --counter-reset  : Reset the global counter.
    --get-counter    : Print the current counter value to stdout.
    --force-trigger  : Force trigger all ASIC's simultaneously.
    --get-global-ena : Print '1' if the global_ena is on, otherwise '0'                     
    --global-ena-on  : Turn the global_ena on.                                                 
    --global-ena-off : Turn the global_ena off.
```



```
