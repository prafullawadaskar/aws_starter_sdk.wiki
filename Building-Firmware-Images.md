# Build Instructions
The following command builds the entire SDK including all the libraries and sample applications:
```
$ cd aws_starter_sdk
$ make
```

You could compile individual sample application by passing the _APP=_ parameter to make. 
```
$ make APP=sample_apps/hello_world
```

# Firmware Variants
Whenever an application firmware is built, two kinds of artifacts are created
- **hello_world.axf:** This is a firmware image that can directly be loaded into the SRAM of the micro-controller using the _ramload.sh_ program. Since the firmware image is not written to flash, this operation is faster. This is commonly used for iterative development.
- **hello_world.bin:** This is a firmware image that can be flashed on to the starter kit. This is commonly used as the default firmware that gets executed on boot up.


***
Next: [Flashing the Starter Kit] (Flashing the Starter Kit)