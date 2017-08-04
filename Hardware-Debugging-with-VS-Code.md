# Hardware Debugging with VS Code

This guide describes how to debug the CC2538-OpenMote with Visual Studio Code. You also need a j-link JTAG adapter as a debug connection between your computer and the mote. This guide was tested with Ubuntu 16.04.

## Install

You need to install the j-link software. Go to [this page](https://www.segger.com/downloads/jlink), find the ` J-Link Software and Documentation Pack` panel, expand `Click for downloads` and download the appropriate version. After installing, you should be able to run:
```
JLinkGDBServer
```
It will fail with:
```
Shutting down...
Could not connect to J-Link.
Please check power, connection and settings.
```
which is fine, because nothing is connected yet.

## VS Code config
If you work in your own repo, copy the whole `.vscode` folder into your project root. It should at least contain `launch.json` and `tasks.json`. Open `launch.json` and find the `Debug gdb` section. Modify `executable` and `autorun` to point to the binary that you will debug. Keep the `.elf` extension. `${fileBasenameNoExtension}` will be replaced with the file that is currently open when you start debugging. You can also hardcode a filename here. 
In case you don't need all the login configs, you can delete as many as you want. 
Install the following VS Code plugins by clicking the `Extensions` button in the left sidebar:
- `C/C++` by Microsoft
- `Native Debug` by webfreak

Restart VS Code, or just reload the window (`View > Command Palette...` type `Reload Window`).

## Prepare Contiki
To make Contiki debuggable, we need to change some settings. We need to disable the watchdog to prevent it from restarting Contiki when we stopped at a breakpoint. Furthermore, we need to compile the whole system with -O0 to not mess up the binary <-> line mapping. Finally we need to set `LPM_CONF_ENABLE 0`. 
To get all those modification, copy the following files from this repo:
- `platform/openmote-cc2538/contiki-conf.h` -> watchdog and lpm config
- `cpu/cc2538/Makefile.cc2538` -> compiler optimizations

Go to your project's project-conf and set `#define DEBUG_CONF`, also set `DEBUG_CONF=1` in your project's Makefile. Somehow both of that is neccessary. (???)

## Compile
Go to your project directory and run `make clean`. This is neccessary to remove all binaries that were compiled without -O0. Afterwards just run `make`. 
If you copied the `tasks.json` file, you also have some predefined build tasks for building and uploading. To run them from VS Code, goto `View > Command Palette...`, type `tasks` and select `Run Tasks`. In the following list select `build`. It will run `make` in folder of the currently opened file. 

## Upload
Upload your binary to the mote. This can also be done with the configured tasks. I.e. `upload-0` will upload the binary of the currently opened file to `/dev/ttyUSB0`.

## Start the GDB Server
Connect the JTAG adapter to your computer and the mote. Open a console and run the following command:
```
JLinkGDBServer -select USB -device CC2538SF53 -if JTAG -speed 1000 -strict -nogui
```
If it ends with:
```
Shutting down...
Could not connect to target.
Please check power, connection and settings.
```
you might have connected the JTAG to the mote in the wrong way. 
It should stop with:
```
Waiting for GDB connection...
```

## Start debugging
Go back to VS Code, select the debug icon in the left sidebar (`Ctrl+Shift+D`). In the dropdown, select `Debug gdb`, which is the config that we defined in `launch.json`. Click the green play button to start debugging. VS Code will connect to the GDB Server, restart the mote and stop in `main` in `platform/openmote-cc2538/contiki-main.c`.

## Gotchas
- You can only set breakpoints if the debugger is paused, e.g. before debugging, or when you paused on a previously set breakpoint. You cannot set breakpoints while the code is running.
- Breakpoints will be marked as `unverified`, once the program started and become gray. However, this is not an issue. 
- Inspecting large arrays doesn't work very well.
- Following pointers also does not work. 
- Restarting the mote will break the code mapping, you need to re-upload the code afterwards.

## Something's wrong?
If you will not end up in main when starting debugging and you see `paused on exception` in the left sidebar, stop debugging by clicking the red icon in the debug controls, disconnect and reconnect the USB debugger, restart the GDB Server (it will stop when you disconnect the USB Debugger, keep that in mind.. ;) ) and restart debugging. If it still doesn't work, repeat the previous steps and also re-upload the code to the mote. If it still doesn't work, you might have missed something from the Preparing Contiki section. 
The steps from above are normally the ones that help, if something is not working. ;)
