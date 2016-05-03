Welcome to the TS-IT wiki!

## Hardware Part:

Our scenario consist of: 

![Gateway](https://github.com/jluzuria2001/TS-IT/blob/master/img/scenario1.png)


## Software Part:

Clone the repository on the home folder of your user with the name "mqtools".

Lunching the scripts:

1. installconti (install contiki)

1.1     Flash the devices with the corresponding firmware.

`make border-router.upload MOTES=/dev/ttyUSB0

make example.upload MOTES=/dev/ttyUSB1`

1.2     launch the tunnel with the adequate IPv6 address as a PREFIX 

2. mqttsnlunchbroker (lunch mqttbroker)
![mqtt-broker](https://github.com/jluzuria2001/TS-IT/blob/master/img/lunch-broker.png)

3. mqttsnlunchgateway (lunch the java gateway)
![Gateway](https://github.com/jluzuria2001/TS-IT/blob/master/img/lunch-Gateway.png)

4. mqtest1 (lunch a subscriber)

5. mqtest2 (lunch a publisher)

   on the subs you will receive this message:

   `A message publish using mqtt-sn`
