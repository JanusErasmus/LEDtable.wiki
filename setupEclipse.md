# Setup eclipse
Follow the following steps to setup Eclipse
## Windows
  * Install [Eclipse](http://www.eclipse.org/downloads "Eclipse Downloads") (at least  v4.6, Neon)
  * Install [Cygwin](https://cygwin.com/install.html "Cygwin installation documentation") 
  * Install [gcc-arm-none-eabi](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads "ARM Developer Toolchain") Developer Toolchain (at least 5.4 2016q2)
  
## Linux
  * Install [Eclipse](http://www.eclipse.org/downloads "Eclipse Downloads") (at least  v4.6, Neon)
  * Install [gcc-arm-none-eabi](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads "ARM Developer Toolchain") Developer Toolchain (at least 5.4 2016q2)
  
# Configure Projects
For the cloned project to build the projects, the PATH has to be configured.
  * Configure PATH to include the folder where you installed the arm-none-eabi Toolchain.
  * Setup PATH in Eclipse for each project. 
    * Select the project
	* Open the Project Propertied. ``` Project -> Properties ```
	* Set the PATH environment variable. ``` C/C++ Build ->	Environment ```
  * Setup PATH on your Operating System 
  
**NOTE:** In Windows the location of ```cygwin/bin``` has to be included in the PATH

# Flashing the Nucleo
To flash the binary to the Nucleo, ST-Link Utility is needed.
## Windows
Install the STM32 ST-Link Utility
Use the GUI to program the Nucleo
## Linux
Clone and follow the steps of the [Open source version of the STMicroelectronics Stlink Tools](https://github.com/texane/stlink.git) to install st-flas utility  
Create a script that will take the binary name as the first argment:  
I.e.
```
#!/bin/bash
st-flash write $1 0x8000000
```