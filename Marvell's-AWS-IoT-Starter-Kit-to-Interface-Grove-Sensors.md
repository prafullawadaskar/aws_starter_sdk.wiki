# Overview:
Welcome to Marvell's AWS IoT Starter Kit to Interface Grove Sensors
This documents is a quick start guide that helps to setup Grove sensors to work with Marvell's AWS IoT Start Kit to report the sensor data to AWS cloud

# H/W Needed:
1. [Marvell MW302 IoT Starter Kit Powered by AWS](http://www.amazon.com/Marvell-MW302-IoT-Starter-Powered/dp/B0168DLQHI)
This is the main board to which All sensors need to interface
1. [BASE-SHILD: Base Shield V2](http://www.seeedstudio.com/depot/Base-Shield-V2-p-1378.html)
Since the connector used on the Marvell's IoT StartKit Board is different than that of the interface provided on Grove Sensors, this board is used, it offers easy connections to the multiple sensors
1. [SEN_TEMPR: Grove - Temperature Sensor](http://www.seeedstudio.com/wiki/Grove_-_Temperature_Sensor)
1. [SEN_LIGHT: Grove - Light Sensor](http://www.seeedstudio.com/depot/Grove-Light-Sensor-p-746.html)
1. [SEN_PRESSURE: Grove - Barometer Sensor (BMP180)](http://www.seeedstudio.com/depot/Grove-Barometer-Sensor-BMP180-p-1840.html)
1. [SEN_TH: Grove - Temp&Humi Sensor (SKU: 101020011)](http://www.seeedstudio.com/depot/Grove-TempHumi-Sensor-p-745.html)
1. [SEN_CO2: Grove - CO2 Sensor](http://www.seeedstudio.com/depot/Grove-CO2-Sensor-p-1863.html)
1. [SEN_GAS: Grove - Gas Sensor (MQ9)](http://www.seeedstudio.com/depot/Grove-Gas-SensorMQ9-p-1419.html)
 
# Connection Setup:
## Connecting Sensors to the Base Shield:
1. Connect a Sensor SEN_TMPR to the A0 Socket on Base Shield
1. Connect a Sensor SEN_LIGHT to the A2 Socket on Base Shield
1. Connect a Sensor SEN_GAS to the A3 Socket on Base Shield
1. Connect a Sensor SEN_PRESSURE to the any one of I2C Socket on Base Shield
1. Connect a Sensor SEN_TH to the D4 Socket on Base Shield
1. Connect a Sensor SEN_CO2 to the UART Socket on Base Shield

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

## Connecting MW300_RD to the Host:
1. Connect MW300_RD board to the Linux host using USB-Mini cable to the JTAG-UART USB interface on the MW300_RD board
1. This will power up the board, Please validate LED on BASE Shield (green) glows, if it doesn’t then check the power switch on the Base Shield board is toward 3.3V
1. Get the Marvell AWS-IoT-Kit Source code with sensor support from github using below command:
>   git clone https://github.com/prafullawadaskar/aws_starter_sdk.git
1. Building and flashing instruction for AWS-IoT s/s can be found here https://github.com/marvell-iot/aws_starter_sdk/wiki

## Executing and testing the results
1. Once you flashed the new binaries on the board, hook up any serial console (like minicom, or hyperterminal ) to see the debug logs from the board.
1. Reset the board and you will see the sensors events being generated and posted to the AWS cloud.
1. Please note that scanning a sensor and sending a relevant data to the AWS cloud will be only done if your board is successfully connected to the AWS cloud