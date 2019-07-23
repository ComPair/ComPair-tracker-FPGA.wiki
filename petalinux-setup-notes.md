# Petalinux Setup

These are some rough notes on how to compile and boot (peta)linux from an SD card on the Trenz SoC. Note that I am running this in Ubuntu 18.04.

## Install petalinux
These notes are based on installing and running petalinux 2018.3. Installing simply consists of downloading the petalinux-v2018.3-final-installer.run file from xilinx, and executing that file. This unpacked files and directories to the location the installer was run for me, although there may have been a choice to install to a specific location. Petalinux does not seem to require Vivado or any other Xilinx tools, although Vivado outputs are required to build.

## Fix directory structure (ubuntu 18.04)
This could be only a linux or ubuntu thing, but after installing, petalinux-config did not work, and the complaint was related to not finding bitbake. If you experience this error, it may be fixed with the following hack: if petalinux was installed to `PETALINUX_ROOT`, then:
```
$ ln -s $PETALINUX_ROOT/components/yocto/source $PETALINUX_ROOT/components/yocto/source/arm`
```

## Create petalinux project
From within the petalinux install directory, run `source settings.sh`. Then
`petalinux-create --type project --template zynq --name <PROJECT-NAME>`

## Configure petalinux
### Hardware
After exporting hardware from vivado, zynq.sdk/ will be created somewhere under the work directory. Now configure petalinux to use that hardware:
```
petalinux-config --get-hw-description=<PATH-TO-zynq.sdk-DIRECTORY>
```

### 

