# Overview:
Welcome to Marvell's AWS IoT Starter Kit to Interface Grove Sensors
This documents is a quick start guide that helps to setup Grove sensors to work with Marvell's AWS IoT Starter Kit to report the sensor data to AWS cloud

# H/W Needed:
1. [Marvell MW302 IoT Starter Kit Powered by AWS](http://www.amazon.com/Marvell-MW302-IoT-Starter-Powered/dp/B0168DLQHI)
This is the main board to which all sensors need to be interfaced![](http://www.marvell.com/microcontrollers/assets/MW302_Kit-sm1.jpg)
1. [BASE-SHILD: Base Shield V2](http://www.seeedstudio.com/depot/Base-Shield-V2-p-1378.html)
Since the connector used on the Marvell's IoT Starter Kit Board is different than that of the interface provided on Grove Sensors, this board is used, it offers easy connections to the multiple sensors
![](http://www.seeedstudio.com/depot/bmz_cache/b/b8312e50059ec7b2f092ac35939228d3.image.530x397.jpg)
1. [SEN_TEMPR: Grove - Temperature Sensor](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor)
![](http://www.seeedstudio.com/wiki/images/thumb/5/5f/Grove_Temperature_Sensor_View.jpg/400px-Grove_Temperature_Sensor_View.jpg)
1. [SEN_LIGHT: Grove - Light Sensor](http://www.seeedstudio.com/depot/Grove-Light-Sensor-p-746.html)
![](http://www.seeedstudio.com/depot/bmz_cache/5/50c9335f5cd4e14991d9c4d91b133f3d.image.530x397.jpg)
1. [SEN_PRESSURE: Grove - Barometer Sensor (BMP180)](http://www.seeedstudio.com/depot/Grove-Barometer-Sensor-BMP180-p-1840.html)
![](http://www.seeedstudio.com/depot/bmz_cache/0/086c36df006cbb637a4b43c1ee5306d7.image.530x397.jpg)
1. [SEN_TH: Grove - Temp&Humi Sensor (SKU: 101020011)](http://www.seeedstudio.com/depot/Grove-TempHumi-Sensor-p-745.html)
![](http://www.seeedstudio.com/depot/bmz_cache/d/d745a935d51fa933d46a8afa5a332482.image.530x397.jpg)
1. [SEN_CO2: Grove - CO2 Sensor](http://www.seeedstudio.com/depot/Grove-CO2-Sensor-p-1863.html)
![](http://www.seeedstudio.com/wiki/images/thumb/b/b2/Grove_CO2_Sensor.jpg/400px-Grove_CO2_Sensor.jpg)
1. [SEN_GAS: Grove - Gas Sensor (MQ9)](http://www.seeedstudio.com/depot/Grove-Gas-SensorMQ9-p-1419.html)
![](http://www.seeedstudio.com/depot/bmz_cache/9/9002cd3872e317a8b360e3b9dd97abf0.image.530x397.jpg)
 
# Connection Setup:
## Connecting Sensors to the Base Shield:
1. Connect a Sensor SEN_TMPR to the A0 Socket on Base Shield
1. Connect a Sensor SEN_LIGHT to the A2 Socket on Base Shield
1. Connect a Sensor SEN_GAS to the A3 Socket on Base Shield
1. Connect a Sensor SEN_PRESSURE to the any one of I2C Socket on Base Shield
1. Connect a Sensor SEN_TH to the D4 Socket on Base Shield
1. Connect a Sensor SEN_CO2 to the UART Socket on Base Shield

![](http://s14.postimg.org/516qk5trl/IMG_20160204_192608.jpg)

## Connecting Base Shield to the MW300_RD board:
1. Connect a 3.3V from MW300_RD:HD4:Pin2 to BASE-SHIELD:J17:Pin5(3.3V)
1. Connect a GND from MW300_RD:HD4:Pin6 to BASE-SHIELD:J17:Pin2(GND)
1. Connect a GPIO42(IO-42) from MW300_RD:HD4:Pin27 to BASE-SHIELD:J18:Pin2(Analog-1)
1. Connect a GPIO43(IO-43) from MW300_RD:HD4:Pin29 to BASE-SHIELD:J18:Pin3(Analog-2)
1. Connect a GPIO47(IO-47) from MW300_RD:HD4:Pin25 to BASE-SHIELD:J18:Pin4(Analog-3)
1. Connect a SDA(IO-04) from MW300_RD:HD2:Pin3 to BASE-SHIELD:J19:Pin9(SDA)
1. Connect a SCL(IO-05) from MW300_RD:HD2:Pin5 to BASE-SHIELD:J19:Pin10(SCL)
1. Connect a UART2_TXD(IO-49) from MW300_RD:HD4:Pin23 to BASE-SHIELD:J20:Pin1(RX)
1. Connect a UART2_RXD(IO-48) from MW300_RD:HD4:Pin21 to BASE-SHIELD:J20:Pin2(TX)
1. Connect a 1WIRE(IO-00) from MW300_RD:HD4:Pin5 to BASE-SHIELD:J20:Pin5(D4)
1. Please make sure connections are firm and there are no loose contacts

![](http://s28.postimg.org/5qlzqblnh/IMG_20160204_192707.jpg)

## Connecting MW300_RD to the Host:
1. Connect MW300_RD board to the Linux host using USB-Mini cable to the JTAG-UART USB interface on the MW300_RD board
1. This will power up the board, Please validate LED on BASE Shield (green) glows, if it doesn’t then check the power switch on the Base Shield board is toward 3.3V

# Preparing the Marvell AWS-IoT-Kit Source code with sensor support
git pull it directly from github using below command:

                 git clone https://github.com/prafullawadaskar/aws_starter_sdk.git

# Building Firmware binaries with Grove sensor support
1. Once you git gull the source, switch to the folder

                 cd aws_starter_sdk

1. Clean the project

                 make clean

1. Build the firmware for all sensor support

                 make SEN_OCC=y SEN_CO2=y SEN_GAS=y SEN_PRESSURE=y SEN_LIGHT=y SEN_TEMPR=y

you can customize your build for selecting few of them, for ex: CO2 and Gas Sensors are 5V operated, so let's say if you with to build the firmware only for them then you should use-

                 make SEN_CO2=y SEN_GAS=y

1. As a result of successful build, you will get binaries to flash on the board.

# Flashing firmware binaries on Marvell MW302 IoT Starter Kit
1. download the flash image [aws_starter_sdk-2015_11_04.blob](https://github.com/marvell-iot/aws_starter_sdk/releases/download/2015_12_08/aws_starter_sdk-2015_12_08.blob)

1. Flash it on the board using below process

                ./wmsdk/tools/OpenOCD/flash.py -f aws_starter_sdk-2015_12_08.blob

2. Then flash newly build firmware on the top of it

                ./wmsdk/tools/OpenOCD/flash.py --mcufw ./bin/mw302_rd/aws_starter_demo.bin

3. Reboot or Re-power the board, you will find Orange LED flashing on the board slowly, this indicates board is now ready to use

## Configuring the board for AWS IoT Connectivity
Follow the documentation [here](https://github.com/marvell-iot/aws_starter_sdk/wiki) to setup your AWS account, IOT things and Setting up the kit to establish connection.

Once the successful connection is established with the AWS IoT Infrastructure, the sensors will start pushing the information to the cloud.

## Executing and testing the results
1. Once you flashed the new binaries on the board, hook up any serial console (like minicom, or hyperterminal ) to see the debug logs from the board (Serial Port Configuration:115200/8N1).
1. Reset the board and you will see the sensors events being generated and posted to the AWS cloud on your debug console.
1. Please note that scanning a sensor and sending a relevant data to the AWS cloud will be only done if your board is successfully connected to the AWS cloud