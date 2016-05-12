We are analyzing the performance of network via increasing number of producer motes while we are observing its effect on the message`s delivery time and if messages losses exist.

![Gateway](https://github.com/jluzuria2001/TS-IT/blob/master/img/scenario2.JPG)

## Description:
During 30 minutes each mote is publishing 1 message per second to the broker using the MQTT-SN protocol.
The content of a message is:
 _mote_id, temperature, message_number, publish_timestamp_.  i.e
`171, 121, 10, 4353` 

Then when the message is received by the mqttsn-gateway is translated to a mqtt-message and automatically forwarded to each subcriber "mqtt-sn-sub" where each message are attached a new _timestamp_ using the clock of the subcriber, and each message is deposit in the bundle protocol by the dtnSend application of IBR-DTN.
`171, 121, 10, 4353 , 1462535253`

Based on the availability of the receiver the bundle protocol delivers its content on the final destination where again a new _timestamp_ is attached to each message.
`171, 121, 10, 4353 , 1462535253, 1462535253`

In this test all the devices are available, there aren't disruption on the network.

## Scenario:
We have or scenario composed by:
 WSN network among the motes
 LAN with RPis running the IBR-DTN demon among them. One of them is subscribed to the mqtt-sn broker with the "--dtn" option .
 LAN with virtual machines instances running the IBR-DTN demon among them. One of them is subscribed to the mqtt-sn broker with the "--dtn" option..
 

![Gateway](https://github.com/jluzuria2001/TS-IT/blob/master/img/netDiagram.png)


## Results:

![Gateway](https://github.com/jluzuria2001/TS-IT/blob/master/img/4pubs.png)

The results as we can see depend on the hardware resources of the devices involved.

With 5 clients publishing at the same time start to appear a degradation in the transmission of messages, where we have cases where some clients are disconnected from the gateway and other where are maintaining all the nodes up to the end of the test but with a significant quantity of message losses. Here is a graph of this case:

![Gateway](https://github.com/jluzuria2001/TS-IT/blob/master/img/5pubs.png)