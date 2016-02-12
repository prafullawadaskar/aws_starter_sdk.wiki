# Introduction and Overview
Welcome to Marvell's AWS IoT Starter Kit to Interface Grove Sensors
This documents is a quick start guide that helps to setup Grove sensors to work with Marvell's AWS IoT Starter Kit to report the sensor data to AWS cloud

## H/W Overview
###[Marvell MW302 IoT Starter Kit Powered by AWS](http://www.amazon.com/Marvell-MW302-IoT-Starter-Powered/dp/B0168DLQHI)
This is the main board Powered by AWS IoT is available for sale globally on Amazon.com. All the sensors need to be interfaced to this board.

![](http://www.marvell.com/microcontrollers/assets/MW302_Kit-sm1.jpg)
### [BASE-SHILD: Base Shield V2](http://www.seeedstudio.com/depot/Base-Shield-V2-p-1378.html)
Since the connector used on the Marvell's IoT Starter Kit Board is different than that of the interface provided on Grove Sensors, this board is used, it offers easy connections to the multiple sensors
![](http://www.seeedstudio.com/depot/bmz_cache/b/b8312e50059ec7b2f092ac35939228d3.image.530x397.jpg)

### [Jumper Wires M/F](https://www.sparkfun.com/products/9385)
You will need these jumper wires to connect signals from MW300 board to the BASE Shield

![](https://cdn.sparkfun.com/r/140-140/assets/parts/9/6/1/2/12794-00.jpg)

### [Grove Environmental Sensors](http://www.seeedstudio.com/wiki/GROVE_System#Environmental_Monitoring)

| S.N. | Grove Sensor | Image | Datasheet | Wiki |
| ---- | --- | --- | --- | --- |
| 1. | [Grove - Barometer Sensor (BMP180)](http://www.seeedstudio.com/depot/Grove-Barometer-Sensor-BMP180-p-1840.html) | ![](http://www.seeedstudio.com/depot/bmz_cache/0/086c36df006cbb637a4b43c1ee5306d7.image.200x150.jpg) | [Datasheet](http://www.seeedstudio.com/wiki/images/7/7e/BMP180.pdf) | [WiKi](http://www.seeedstudio.com/wiki/Grove_-_Barometer_Sensor_(BMP180)) |
| 2. | [Grove - Temp&Humi Sensor](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor) | ![](http://www.seeedstudio.com/wiki/images/thumb/2/2d/Temp_and_Humi_Sensor.jpg/200px-Temp_and_Humi_Sensor.jpg) | Datasheet | WiKi |
| 3. | [Grove - CO2 Sensor](http://www.seeedstudio.com/depot/Grove-CO2-Sensor-p-1863.html) | ![](http://www.seeedstudio.com/depot/bmz_cache/b/b5971e112839f4c413de827fdc420e24.image.200x150.jpg) | Datasheet | WiKi |
| 4. | [Grove - Gas Sensor(MQ9)](http://www.seeedstudio.com/depot/Grove-Gas-SensorMQ9-p-1419.html) | ![](http://www.seeedstudio.com/wiki/images/thumb/d/db/Twig_-_Gas_Sensor%28MQ5%29.jpg/200px-Twig_-_Gas_Sensor%28MQ5%29.jpg) | Datasheet | WiKi |
| 5. | [Grove - Light Sensor](http://www.seeedstudio.com/depot/Grove-Light-Sensor-p-746.html) | ![](http://www.seeedstudio.com/wiki/images/thumb/1/1c/Twig-Light.jpg/200px-Twig-Light.jpg) | Datasheet | WiKi |
| 6. | [Grove - Temperature Sensor V1.2](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor_V1.2) | ![](http://www.seeedstudio.com/wiki/images/thumb/6/6e/Bgtemp1.jpg/200px-Bgtemp1.jpg) | [Datasheet](http://www.seeedstudio.com/wiki/images/a/a1/NCP18WF104F03RC.pdf) | [WiKi](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor_V1.2) |

# Assembling the Hardware
### Connecting Sensors to the Base Shield

| S.N. | Grove Sensor | Socket on the Base Shield |
| ---- | --- | ---|
| 1. | Grove - Barometer Sensor (BMP180) | Connect on any of I2C socket |
| 2. | Grove - Temp&Humi Sensor | Connect on D4 socket |
| 3. | Grove - CO2 Sensor | Connect on UART socket |
| 4. | Grove - Gas Sensor(MQ9) | Connect on A3 socket |
| 5. | Grove - Light Sensor | Connect on A2 socket |
| 6. | Grove - Temperature Sensor | Connect on A0 socket |

Below picture show all the sensors connected to the Base Shield

![](http://s14.postimg.org/516qk5trl/IMG_20160204_192608.jpg)

### Connecting Base Shield to the MW300_RD board

| S.N. | Signal | HD2 Pin on MW300_RD | HD4 Pin on MW300_RD | Connection on the Base Shield |
| ---- | --- | ---| --- | ---|
| 1. | 3.3V |  | 2 | BASE-SHIELD:J17:Pin5(3.3V) |
| 2. | 1WIRE(IO-00) |  | 5 | BASE-SHIELD:J20:Pin5(D4) |
| 3. | GND |  | 6 | BASE-SHIELD:J17:Pin2(GND) | 
| 4. | UART2_RXD(IO-48) |  | 21 | BASE-SHIELD:J20:Pin2(TX) |
| 5. | UART2_TXD(IO-49) |  | 23 | BASE-SHIELD:J20:Pin1(RX) |
| 6. | GPIO47(IO-47) |  | 25 | BASE-SHIELD:J18:Pin4(Analog-3) |
| 7. | GPIO42(IO-42) |  | 27 | BASE-SHIELD:J18:Pin2(Analog-1) |
| 8. | GPIO43(IO-43) |  | 29 | BASE-SHIELD:J18:Pin3(Analog-2) |
| 9. | SDA(IO-04) | 3 |  | BASE-SHIELD:J19:Pin9(SDA) |
| 10. | SCL(IO-05) | 5 |  | BASE-SHIELD:J19:Pin19(SCL) |

**_Please make sure connections are firm and there are no loose contacts_**

Below picture gives brief idea about how to do connections

![](http://s28.postimg.org/5qlzqblnh/IMG_20160204_192707.jpg)

With this your hardware is ready to use, the next step is to prepare a development setup and flash the relevant software on the board.

# Software Build and Run
### Development Setup with the host
1. Connect MW300_RD board to the Linux host using USB-Mini cable to the JTAG-UART USB interface on the MW300_RD board
1. This will power up the board, Please validate LED on BASE Shield (green) glows, if it doesn’t then check the power switch on the Base Shield board is toward 3.3V

### Preparing the Marvell AWS-IoT-Kit Source code with sensor support
git pull it directly from github using below command:

                 git clone https://github.com/prafullawadaskar/aws_starter_sdk.git

### Building Firmware binaries with Grove sensor support
1. Once you git gull the source, switch to the folder

                 cd aws_starter_sdk

1. Clean the project

                 make clean

1. Build the firmware for all sensor support

                 make SEN_OCC=y SEN_CO2=y SEN_GAS=y SEN_PRESSURE=y SEN_LIGHT=y SEN_TEMPR=y

you can customize your build for selecting few of them, for ex: CO2 and Gas Sensors are 5V operated, so let's say if you with to build the firmware only for them then you should use-

                 make SEN_CO2=y SEN_GAS=y

1. As a result of successful build, you will get binaries to flash on the board.

### Flashing firmware binaries on Marvell MW302 IoT Starter Kit
1. download the flash image [aws_starter_sdk-2015_11_04.blob](https://github.com/marvell-iot/aws_starter_sdk/releases/download/2015_12_08/aws_starter_sdk-2015_12_08.blob)

1. Flash it on the board using below process

                ./wmsdk/tools/OpenOCD/flash.py -f aws_starter_sdk-2015_12_08.blob

2. Then flash newly build firmware on the top of it

                ./wmsdk/tools/OpenOCD/flash.py --mcufw ./bin/mw302_rd/aws_starter_demo.bin

3. Reboot or Re-power the board, you will find Orange LED flashing on the board slowly, this indicates board is now ready to use

### Configuring the board for AWS IoT Connectivity
Follow the documentation [here](https://github.com/marvell-iot/aws_starter_sdk/wiki) to setup your AWS account, IOT things and setup the kit to establish connection.

Once the successful connection is established with the AWS IoT Infrastructure, the sensors will start pushing the information to the cloud.

Now you can disconnect your board from the development setup and do the standalone testing.
 
### Executing and testing the results
#### Powering up the board
Power up the MW300_RD board using any of the power supply option provided on the board. The board can be powered using standard USB-Mini connector or 5VC through RCA Jack.

#### Seeing the results on debug console
1. Hook up any serial console (like minicom, or hyperterminal ) to see the debug logs from the board (Serial Port Configuration:115200/8N1).
1. Re-Power up or Reset the board, this will reboot the system and you will see the sensors events being generated and posted to the AWS cloud on your debug console.
1. Please note that scanning a sensor and sending a relevant data to the AWS cloud will be only done if your board is successfully connected to the AWS cloud
1. Using debug console you can see what data is being generated and posted to the AWS cloud

#### Seeing the results on AWS IoT
Please refer **Working with Thing Shadows (Simulating an app)** Section in the [Getting Started Guide](https://github.com/marvell-iot/aws_starter_sdk/wiki/Getting-Started-Guide)

# Software Design and Architecture