These are instructions on how to use [Ostinato](http://Ostinato.org) to generate one-way random network traffic for testing.  

The high level steps we'll be taking

1) collect sample(s) of packets that interests you

2) modify layer 2 & 3 destination addresses

3) use a program to replay the modified sample (many exist beyond the Ostinato we'll demo) 

### Step 1 
Visiting Wireshark's page they provide an ample supply of [traffic captures](https://wiki.wireshark.org/SampleCaptures)

Many captures can be merged into one capture to create your own packet soup. Optionally you may use my prepared [packet soup](https://github.com/WikiSteve/Network-Generator/blob/master/captures/_WikiSteve_packet_soup.pcap) that I've created

### Step 2
The program of choice to modify the L2/L3 destination information is [Bit-Twist's](http://bittwist.sourceforge.net/index.html) bittwiste which is a pcap capture file editor. 


![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/ostinato_file_list_win32.png)