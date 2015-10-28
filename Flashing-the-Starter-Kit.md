# Flashing the starter kit

The Starter Kit comes pre-programmed with the aws_starter demo firmware. If you wish to re-program the starter kit with the aws_starter demo, this can be done as follows:

## Programming on Linux

* Open a terminal window and clone Marvell's Starter SDK for AWS IoT Service using the following command
```
$ git clone https://github.com/marvell-iot/aws_starter_sdk.git
```
* The aws_starter demo is available as an image in the [releases](https://github.com/marvell-iot/aws_starter_sdk/releases) section of the repository. Download the latest flash blob to some location, say, _/path/to/flash.blob_.
* Connect the starter kit to your development host using a USB to mini-USB cable
* Perform the following steps for flashing the aws_starter demo:
```
$ cd aws_starter_sdk
$ sudo wmsdk/tools/OpenOCD/flash.sh -f /path/to/flash.blob
```
* Disconnect the starter kit from the PC and you are done.

## Programming on a Mac

### Install OpenOCD
* Install macports from [Macports Site](http://www.macports.org/install.php). If you prefer brew, please refer [below](https://github.com/marvell-iot/aws_starter_sdk/wiki/Flashing-the-Starter-Kit/_edit#installing-openocd-using-brew). Restart your terminal window so that it finds the port utility in its execution path. Then execute following commands in the terminal window
```
$ which port
$ sudo port selfupdate
```
* Install OpenOCD version 0.9.0 for Mac (Make sure the starter kit is still connected to the Mac)
```
$ sudo port install openocd @0.9.0
```

### Fix Driver Conflict
* To use OpenOCD, we have to ensure that Apple's FTDI drivers are available for the USB-serial profile, while OpenOCD continues to use the JTAG interface. This can be done in the following way
```
$ sudo kextunload -p -b com.apple.driver.AppleUSBFTDI
$ sudo kextutil -b com.apple.driver.AppleUSBFTDI -p AppleUSBEFTDI-6010-1
```

### Flashing the image
* Open a terminal window and clone Marvell's Starter SDK for AWS IoT Service using the following command
```
$ git clone https://github.com/marvell-iot/aws_starter_sdk.git
```
* The aws_starter demo is available as an image in the [releases](https://github.com/marvell-iot/aws_starter_sdk/releases) section of the repository. Download the latest flash blob to some location, say, _/path/to/flash.blob_.
* Connect the starter kit to your development host using a USB to mini-USB cable
* Perform the following steps for flashing the aws_starter demo:
```
$ cd aws_starter_sdk
$ sudo wmsdk/tools/OpenOCD/flash.sh -f /path/to/flash.blob
```
* Disconnect the starter kit from the PC and you are done.

### Installing OpenOCD (using brew)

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
