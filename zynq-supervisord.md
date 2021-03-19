# Supervisord on the Zynq
We are going to use the supervisord tool to manage long-running processes. This will be a tutorial on installation, configuration, and usage.

## Install
Once you have this repo cloned, change into the `src/petalinux/apps` directory, and run:
```
make supervisord
```
This command will end with "==== Supervisord install complete ====" printed.

## Configuration
The install process should setup a configuration to run the `silayer_server` persistently. The configuration file is found on the zynq at `/etc/supervisor/supervisord.conf`. The source for this config file within the repo is found at `src/petalinux/apps/build-scripts/resources/etc/supervisor/supervisord.conf`

## Usage