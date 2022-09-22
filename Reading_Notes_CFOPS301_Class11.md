One public IP address is required to access the Internet, but we can utilize a private IP address in our private network instead.
Multiple devices should be able to access the Internet using a single public address thanks to NAT.
A private IP address must be converted to a public IP address in order to accomplish this.
In order to give local hosts access to the Internet, Network Address Translation (NAT) converts one or more local IP addresses into one or more global IP addresses and vice versa.
NAT often uses a router or firewall to function.
Working Network Address Translation (NAT) The border router, which typically has one interface on the local network, is set up for NAT.
One interface on the global (outside) network and one on the internal (inside) network.
Types of Network Address Translation (NAT) Three methods exist for configuring NAT: One-to-one mapping between local and global addresses is achieved by static NAT, which maps a single unregistered (Private) IP address with a legally registered (Public) IP address.
Dynamic NAT: In this kind of NAT, a pool of publicly available IP addresses is used to translate an unregistered IP address into a registered (Public) IP address.
The packet will be dropped if the pool's IP address is not free since only a predetermined number of private IP addresses can be converted to public addresses.
Port Address Translation (PAT), commonly referred to as NAT overload, is this. This allows for the conversion of numerous local (private) IP addresses to a single registered IP address. To identify the traffic, or which traffic comes from which IP address, port numbers are employed. Since thousands of individuals can connect to the Internet using just one genuine global (public) IP address, this is the method that is most usually utilized.