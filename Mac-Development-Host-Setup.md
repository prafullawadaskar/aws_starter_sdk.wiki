OS X releases Yosemite and El Capitan can be used to develop with the SDK.

## Installing OpenOCD (using ports)
* Install macports from [Macports Site](http://www.macports.org/install.php). If you prefer brew, please refer to the end of this page for the instructions. Restart your terminal window so that it finds the port utility in its execution path. Then execute following commands in the terminal window
```
$ which port
$ sudo port selfupdate
```
* Install OpenOCD version 0.9.0 for Mac (Make sure the starter kit is still connected to the Mac)
```
$ sudo port install openocd @0.9.0
```

## Fix Driver Conflict
* To use OpenOCD, we have to ensure that Apple's FTDI drivers are available for the USB-serial profile, while OpenOCD continues to use the JTAG interface. This can be done in the following way
```
$ sudo kextunload -p -b com.apple.driver.AppleUSBFTDI
$ sudo kextutil -b com.apple.driver.AppleUSBFTDI -p AppleUSBEFTDI-6010-1
```


## Installing OpenOCD (using brew)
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