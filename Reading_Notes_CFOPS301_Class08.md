VirtualBox has many different network settings that can be configured depending on your desired configuration. Some methods of networking may not be suitable for use for example if you are running Kali Linux and experimenting with Viruses. Such a mode may include bridged connection because this may allow the Malware being tested to transfer over to the host machine. Other modes that block communication from the host machine or host connections are preferred to keep the environment sandboxed. Perhaps creating a virtual network using PFsense may add a bit of extra security but regardless allowing direct bridging or other methods that allow communication with the host or local network unprotected should not be used.

Some of the network configuration types that VirtualBox allow are:

NAT
NAT NETWORK
BRIDGED
INTERNAL
GENERIC
HOST-ONLY
NOT ATTACHED