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
```
* Disconnect the starter kit from the PC and you can proceed to the next section.