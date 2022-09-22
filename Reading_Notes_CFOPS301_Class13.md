Port mirroring, also known as SPAN or roaming analysis, is a network traffic monitoring method that forwards a copy of every incoming and/or outgoing packet from one or more switch ports or VLANs to The other port is where the analysis unit is attached . Port mirroring can be managed locally or remotely. To configure port mirroring, the administrator must select one or more ports from which all packets will be copied (source ports) and another port or ports (destination ports) from which copies of packets will be sent.

Administrators can include all packets in port mirroring or only send/receive packets. If both sent and received packets are included, packets from the first monitored port to the second monitored port will be copied twice to the destination port. This will have an impact on the measurements and performance provided by the analyzer eg retransmission rate, response time. APS captures and evaluates data without affecting raw traffic.

Port mirroring is the most common solution for capturing traffic because it is inexpensive, provides flexibility in how much traffic is captured at a time, and can be configured remotely. Note that port mirroring can have some disadvantages, such as:

When active, it consumes a lot of CPU resources
There is a risk that some packets will not be received e.g. media errors
In case of switch-level traffic congestion, port mirroring will probably reduce traffic (since the SPAN process has no priority)
In some cases, a passive TAP or Ethernet repeater "hub" may be a better solution for long-term monitoring.

Advantages of port mirroring

Low cost *this feature is built into most switches*
Remote configuration via IP or console port
The only way to capture traffic within a switch
A great way to capture traffic on multiple ports simultaneously

Disadvantages of port mirroring

Not enough to make full use of a full-duplex link *packets may be dropped*
Filter out physical errors
Impact on Switch CPU
Frame time can be changed *affects response time analysis*
SPAN has a lower priority than port-to-port data transfer

How to capture network traffic: Network TAP

A network TAP "Terminal Access Point" is a hardware device that passively captures network traffic. It is often used to monitor traffic between two network points. If the network between these two points consists of physical cables, a network TAP may be the best way to capture traffic.

A network TAP has at least three ports: port A, port B, and a monitoring port. To place the faucet between point A and B, replace the network cable between point A and B with a pair of cables, one to the TAP A port and the other to the TAP B port. TAP sends all traffic between two network points so that they are still connected to each other. The TAP also repeats traffic to its monitoring port, allowing analytics devices to listen.

Network TAP is commonly used in monitoring and acquisition devices such as APS. TAPs can also be used in security applications because they are non-intrusive, undetectable on the network, can handle full duplex and non-split networks, and typically send traffic even if the tap stops working or loses power.

Advantages of TAP:

No risk of package loss
Monitor all packets (including hardware errors (MAC and media))
Provides comprehensive visibility, including congestion

Disadvantages of TAP:

The device may need to analyze two listening interfaces on the device
expensive
Invisible traffic inside the switch
Not suitable for observing narrow traffic areas