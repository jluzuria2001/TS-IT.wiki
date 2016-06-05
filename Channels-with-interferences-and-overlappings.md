Traditionally wireless devices make use of 2.4GHz Industrial Scientific and Medical (ISM) unlicensed band. 

The transmission power of 6LowPAN (IEEE 802.15.4 used in Low Rate Wireless Personnel Area Networks) Wifi, and Bluetooth networks may generate interferences and overlappings because they are sharing the same physical layer and the same frequency band. But the co-existence of these networks is possible if the channels are adequately selected.

The next figure shows that there is no overlapping between 6LoWPAN and WiFi channels. 
![overlapping](https://github.com/jluzuria2001/TS-IT/blob/master/img/overlappingchannels.png) 
> taked from: Co-existence of IEEE 802.15.4 at 2.4 GHz, Application Note, JN-AN-1079 Revision 1.1.

In our testbed we are using the frequency 2425 corresponding to the channel 15 of 6LowPAN.
As we can see in the next image obtained using a spectrum analyzer the frequency 2425 corresponding to the channel 15 is free.

![freq-free](https://github.com/jluzuria2001/TS-IT/blob/master/img/spectrumFree.jpg)

During our experiments we have checked the occupancy of the frequency made by our devices working, as we can see in the next figure.

![freq-bussy](https://github.com/jluzuria2001/TS-IT/blob/master/img/SpectrumBusy.jpg)