![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/lab_1_gns3_screenshot.png)

GNS3 [lab 1 file](https://github.com/WikiSteve/Network-Generator/blob/master/labs/lab1.zip)
configuration files for [R1](https://github.com/WikiSteve/Network-Generator/blob/master/labs/lab1-R1) [R2](https://github.com/WikiSteve/Network-Generator/blob/master/labs/lab1-R2) [QoS settings from lab9](https://github.com/WikiSteve/Network-Generator/blob/master/labs/lab1-qos), just policies and classes but not attached to any interface.

After attaching fa0/1 to an interface on your machine a static route is needed to get to R2

	#Create tap device
	ip tuntap add name tap0 mode tap

	#assign ip to bring it up
	ifconfig tap0 192.168.2.2/24

	# add route to R2’s loopback
	ip route add 192.168.20.0/24 via 192.168.2.1 dev tap0

The windows process is something similar, create a loopback device and a set a static route which is something like route add something something.  

In the lab I am pinging from R1 to R2's loopback at 192.168.20.1 while running Ostinato. Before enabling qos all pings were failing. To reproduce this lab with using ping the in bottom interface fa0/1 going to the host PC cannot be marking packets.    

Setting the ToS bits in a ping packet

http://robert.penz.name/654/howto-to-quick-test-a-dscp-based-qos-system/

It worked! 
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/dscp_pings.png)

	Networks

	WAN
	192.168.0.0/24
	
	Network generator
	192.168.1.0/24
	
	Pinging host 
	192.168.2.0/24
	
	R1 test network
	192.168.10.0/24
	192.168.10.1
	
	R2 test network
	192.168.20.0/24
	host 192.168.20.1