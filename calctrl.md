# calctrl

This is a command-line tool to configure and run the external calibrator

## Build instructions
Currently Lucas has no idea why this thing can't be built as a petalinux application. SO, you will have to do a hacky thing and build it in the Vivado SDK.

### 1) In the SDK, create a new c++ linux project named "calctrl"
Just choose the "empty" project template.

### 2) Rename main.cc to calctrl.cpp

### 3) Copy files into SDK src directory
The source files are found in ComPair-tracker-FPGA/src/sdk-apps/calctrl/. So, copy all files over:
```
cp ComPair-tracker-FPGA/src/sdk-apps/calctrl/* ComPair-tracker-FPGA/work/zynq/zynq.sdk/calctrl/src/
```

NOTE: calctrl has not made it into dbe-production branch!!!! At the moment (2/13), you will have to get the source from the master branch!!!!

### 4) Build!
If you run into errors related to macros not being defined, make sure that the include/ from a BSP is included. This is done in C/C++ Build Settings -> Directories.

### 5) scp the elf over
The executable will end up in ComPair-tracker-FGPA/work/zynq/zynq.sdk/calctrl/Debug/calctrl.elf. You can scp it to the silayer.

 
