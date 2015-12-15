This wiki page documents how to setup your development host. If Eclipse is your preferred IDE, please check out the instructions here.


# Step 1 : Install dependencies

## Linux
The SDK needs 'binutils' package to run the SDK tools. Please run the following command to install the package:
```
$ sudo yum install binutils (for fedora)
$ sudo apt-get install binutils (for ubuntu)
```
Additionally, 64-bit Linux distributions require '32-bit libc' package to run 32-bit host tools. Please run the following command to install the package:
```
$ sudo yum install glibc.i686 (for fedora)
$ sudo apt-get install libc6:i386 (for ubuntu)
```
## Mac OS X
OS X releases Yosemite and El Capitan can be used to develop with the SDK.

##### Installing OpenOCD (using ports)
* Install macports from [Macports Site](http://www.macports.org/install.php). If you prefer brew, please refer to the end of this page for the instructions. Restart your terminal window so that it finds the port utility in its execution path. Then execute following commands in the terminal window
```
$ which port
$ sudo port selfupdate
```
* Install OpenOCD version 0.9.0 for Mac (Make sure the starter kit is still connected to the Mac)
```
$ sudo port install openocd @0.9.0
```

##### Installing OpenOCD (using brew)
You may skip this section, if you have already installed OpenOCD using the ports tool above.

* Install brew
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
* Install OpenOCD version 0.9.0 for Mac (Make sure the starter kit is still connected to the Mac)
```
$ brew info openocd
$ brew install openocd
```

## Windows
* Install the following GnuWin32 packages from http://gnuwin32.sourceforge.net/packages.html:
 * coreutils
 * make
 * which

  Add GnuWin32 installation path to the system path.
* Install Python 2.7 for Windows from https://www.python.org/. Make sure python is added to the system path during installation.


# Step 2 - Set up USB

## Linux
No special commands required.

## Mac OS X: Fix Driver Conflict

* Check the usbserial ports using the following command
```
$ ls -l  /dev/tty.usbserial*
crw-rw-rw-  1 root  wheel   18,   6 Nov 17 09:53 /dev/tty.usbserial-142A
crw-rw-rw-  1 root  wheel   18,   8 Nov 17 09:53 /dev/tty.usbserial-142B
```
* To use OpenOCD, we have to ensure that Apple's FTDI drivers are available for the USB-serial profile, while OpenOCD continues to use the JTAG interface. This can be done in the following way
```
$ sudo kextunload -p -b com.apple.driver.AppleUSBFTDI
$ sudo kextutil -b com.apple.driver.AppleUSBFTDI -p AppleUSBEFTDI-6010-1
```
* To verify that the unload has worked, rerun the ```ls``` command. You should now see only one ```usbserial``` device
```
$ ls -l  /dev/tty.usbserial*
crw-rw-rw-  1 root  wheel   18,  10 Nov 17 09:56 /dev/tty.usbserial-142B
```

## Windows: Install WinUSB
* Download WinUSB driver installer from http://zadig.akeo.ie/.
* Connect the starter kit to the PC, let default Windows driver install first. After this,
   * Launch Zadig WinUSB driver installer
   * Click on options->List all Devices
   * Select Dual RS232 (Interface 0) in the dropdown list
   * Select the driver WinUSB for this device
   * Install the driver


# Step 3 : Get the SDK

## For all platforms
Download the latest Marvell's Starter SDK for AWS IoT Service from https://github.com/marvell-iot/aws_starter_sdk/archive/master.zip

## Additional steps only for Windows
* Get OpenOCD 0.9.0 for Windows from http://www.freddiechopin.info/en/download/category/4-openocd
* Unzip the OpenOCD tarball and copy the contents of bin/ folder (for 32-bit Windows machines) or bin-x64/ folder (for 64-bit Windows machines) to _aws_starter_sdk/wmsdk/tools/OpenOCD/Windows_ folder.
````
copy \path\to\OpenOCD-0.9.0\bin\* \path\to\aws_starter_sdk\wmsdk\tools\OpenOCD\Windows
OR
copy \path\to\OpenOCD-0.9.0\bin-x64\* \path\to\aws_starter_sdk\wmsdk\tools\OpenOCD\Windows
````

# Step 4 : Serial console
## Linux
* Once the Starter Kit is connected to your Linux host, two new ttyUSB devices will be detected. This can be verified as follows:
```
$ dmesg | grep ttyUSB
[7337563.575701] usb 3-4: FTDI USB Serial Device converter now attached to ttyUSB0
[7337563.576290] usb 3-4: FTDI USB Serial Device converter now attached to ttyUSB1
```
The second of these devices, in this case the ttyUSB1, is the device for the serial console.
* We will use the _minicom_ program for accessing the serial console.
* For initial configuration of minicom, execute the program in setup mode as (minicom -s).
* Go to Serial Port Setup
* Perform the following settings:
```
    | A -    Serial Device      : /dev/ttyUSB1
    | B – Lockfile Location     : /var/lock
    | C -   Callin Program      :
    | D -  Callout Program      :
    | E -    Bps/Par/Bits       : 115200 8N1
    | F – Hardware Flow Control : No
    | G – Software Flow Control : No
```
where Serial Device is the second of the ttyUSB device that was detected on your system.
* Save the settings as default, and then relaunch minicom with the '-s' parameter.
* One pressing reset button on the starter kit, you should start seeing console messages that are generated by the firmware.

## Mac OS X
- Once the above settings are done, and the board is plugged in to your development host, a virtual USB device will be created for you. Please lookup the name of this device. The device will be of the form /dev/tty.usbserial-XXXX.
- Install any application that can read serial console (e.g. minicom) as:
```
$ sudo port install minicom
```
- Execute minicom in setup mode (minicom –s)
- Go to Serial Port Setup
- Perform the following settings:
```
    | A -    Serial Device      : /dev/tty.usbserial-XXXX
    | B – Lockfile Location     : /var/lock
    | C -   Callin Program      :
    | D -  Callout Program      :
    | E -    Bps/Par/Bits       : 115200 8N1
    | F – Hardware Flow Control : No
    | G – Software Flow Control : No
```
You can save these settings in minicom for future use. The minicom window will now show messages from the serial console.

## Windows
Once the appropriate drivers are installed and the development board is connected to your Windows host, virtual COM port devices are added to your systems. Depending upon your Windows configuration, you may see one or two COM ports. These can be verified as follows:
- Right click on My Computer and go to Properties
- Hardware --> Device Manager
- Under "Ports (COM & LPT), you may find the entries of the form "USB Serial Port (COMx)"

This can be used to access the serial console of the development board.

The serial port can be accessed using any serial communication application like HyperTerminal or Putty. Please perform the following settings for your serial console application:
```
Device: "USB Serial Port (COMx)"
Bits per Second: 115200
Data Bits: 8
Parity: N
Stop Bits: 1
Flow Control: None
```
If two COM ports are listed on your system, please select the second of the COM ports for the serial console.
