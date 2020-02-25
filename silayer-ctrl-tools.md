# Tools for controlling stuff on the Silicon

## vatactrl
This is a command-line tool to execute asic-specific tasks. [[ More detals here | vatactrl ]]

## calctrl
This is a command-line tool to do stuff with the external calibrator. [[ More details here | calctrl ]]

## dacctrl
This is a command-line tool to control the DAC121S101's. [[ More details here | dacctrl ]]

## silayer_server
This is a server that listens for commands over tcp, and has all functionality of `vatactrl`, `calctrl`, and `dacctrl` (soon... last one has not been rolled in yet). Plus, it streams data. [[ More details here | silayer-server ]]