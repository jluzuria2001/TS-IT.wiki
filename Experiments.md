# Pings between the RPi and the nodes:

In the middle of a transmission of mqtt-sn messages on the network

from RPi to Border-Router (1 hop)


    `---  ping statistics ---
    2641 packets transmitted, 2641 received, 0% packet loss, time 2643981ms
    rtt min/avg/max/mdev = 19.961/20.393/28.182/0.390 ms`


from RPi to z1-Mote (mqtt-sn producer) (2 hops)

    `--- ping statistics ---
    2367 packets transmitted, 2356 received, 0% packet loss, time 2370709ms
    rtt min/avg/max/mdev = 41.095/42.090/222.113/5.652 ms`


![Gateway](https://github.com/jluzuria2001/TS-IT/blob/master/img/RTT.png)
