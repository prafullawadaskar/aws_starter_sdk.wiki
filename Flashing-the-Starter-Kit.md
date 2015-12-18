# Flashing the starter kit

The Starter Kit comes pre-programmed with the aws_starter demo firmware. If you wish to re-program the starter kit with the aws_starter demo, this can be done as follows:

* Open a terminal window and clone Marvell's Starter SDK for AWS IoT Service using the following command
```
$ git clone https://github.com/marvell-iot/aws_starter_sdk.git
```
* The aws_starter demo is available as an image in the [_releases_](https://github.com/marvell-iot/aws_starter_sdk/releases) section of the repository. Download this flash blob to some location, say, _/path/to/flash.blob_.
* Connect the starter kit to your development host using a USB to mini-USB cable
* Perform the following steps for flashing the aws_starter demo:
```
$ cd aws_starter_sdk
$ sudo wmsdk/tools/OpenOCD/flash.py -f /path/to/flash.blob
$ sudo wmsdk/tools/OpenOCD/flash.py -r
```
* The aws_starter demo blob consists of application firmware and other components like bootloader, Wi-Fi firmware etc.
* When application developer needs to flash the new or modified application, he can directly flash application firmware using following steps:
```
$ cd aws_starter_sdk
$ sudo wmsdk/tools/OpenOCD/flash.py --mcufw /path/to/<application name>.bin
$ sudo wmsdk/tools/OpenOCD/flash.py -r
```
* Also, one can directly load application firmware into the SRAM of the micro-controller using following steps:
```
$ cd aws_starter_sdk
$ sudo wmsdk/tools/OpenOCD/ramload.py /path/to/<application name>.axf
```