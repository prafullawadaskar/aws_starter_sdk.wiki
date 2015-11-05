## Installing Packages
* Install the following GnuWin32 packages from http://gnuwin32.sourceforge.net/packages.html:
 * coreutils
 * make
 * which

  Add GnuWin32 installation path to the system path.
* Install Python 2.7 for Windows from https://www.python.org/. Make sure python is added to the system path during installation.

## Getting OpenOCD
* Clone Marvell's Starter SDK for AWS IoT Service from https://github.com/marvell-iot/aws_starter_sdk.git
* Get OpenOCD 0.9.0 for Windows from http://www.freddiechopin.info/en/download/category/4-openocd
* Unzip the OpenOCD tarball and copy the contents of bin/ folder (for 32-bit Windows machines) or bin-x64/ folder (for 64-bit Windows machines) to _aws_starter_sdk/wmsdk/tools/OpenOCD/Windows_ folder.
````
copy \path\to\OpenOCD-0.9.0\bin\* \path\to\aws_starter_sdk\wmsdk\tools\OpenOCD\Windows
OR
copy \path\to\OpenOCD-0.9.0\bin-x64\* \path\to\aws_starter_sdk\wmsdk\tools\OpenOCD\Windows
````
## Installing WinUSB Driver
* Download WinUSB driver installer from http://zadig.akeo.ie/.
* Connect the starter kit to the PC, let default Windows driver install first. After this,
   * Launch Zadig WinUSB driver installer
   * Click on options->List all Devices 
   * Select Dual RS232 (Interface 0) in the dropdown list
   * Select the driver WinUSB for this device
   * Install the driver