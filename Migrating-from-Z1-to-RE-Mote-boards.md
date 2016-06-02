## Why?
Because using the Z1 mote type we are limited by the restricted ROM memory. So we are going to use Re-Mote devices.

The main difference among these devices will be that the RE-Mote have more ROM/RAM available,

| Device        | ROM (KB)      | RAM (KB)  |
| ------------- |:-------------:| ---------:|
| z1            | 92            |   8       |
| RE-Mote       | 512           |   32      |


Thats mean that RE-Mote can support a larger routing table and enabled resources.

## The scenario
A photo of our scenario using the Re-Mote devices:

![scenario3](https://github.com/jluzuria2001/TS-IT/blob/master/img/scenario3.png)

## Preliminary Results
![scenario3](https://github.com/jluzuria2001/TS-IT/blob/master/img/tB-1pub6subs.png)
![scenario3](https://github.com/jluzuria2001/TS-IT/blob/master/img/tB-6pub1sub.png)

Using the same configuration in the BR and in the motes, and of course using different communication channels.
Looks like z1 one have less packet losses that zoul, anyway we are going to execute the test again changing our BR in the Re-Mote scenario.