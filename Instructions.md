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

Syntax
bittwiste -I BITTORRENT.pcap -O newMacBITTORRENT.pcap  -T ip -d IP_ADDR

bittwiste -I newMacBITTORRENT.pcap -O newIPBITTORRENT.pcap  -T eth -d MAC_ADDR

I've also written a [short bash script](https://github.com/WikiSteve/Network-Generator/blob/master/converting.sh) that will use the above syntax to modify all cap and pcap files in the current directory. 

The files should come with the following default destination information
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/before_packet_change.png)

Changing MAC to the vlan's MAC and a random destination IP
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/converting_script.png)

Confirm changes
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/after_packet_change.png)

### Step 3
There are two methods Ostinato can be ran. The client and server may be ran on the same machine or be segmented into hosts acting as drones.  When the management GUI is loaded a local server is started drone.exe. If you get a packet.dll error see [required software](https://github.com/WikiSteve/Network-Generator/wiki/Required-software)

![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/ostinato_file_list_win32.png)

Add port group, which really is the drone. By default if all dependencies are met for the drone it will automatically connect to 127.0.0.1.
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/add_port_group.png)

Add stream
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/add_stream.png)

Uncheck intelligent import. 
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/add_stream_uncheck_intelligent_import.png)

Scroll to the bottom and change goto from next to goto first, this causes the stream to loop rather than end after one iteration. Click apply, if using a drone wait till the [following text](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/loading_drone.mp4) stops.
Optionally: On the avg bps set your desired speed, in this case we've gone Tim Allen style and set the speed to max which is 0. 
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/stream_change_goto_and_speed.png)

Highlight the desired port and click play.  In the screenshot we've selected port group 1, port 0.
![](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/highlight_port_select_start.png)


Output from NBAR.
![NBAR's deep packet inspection output](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/nbar_page1.png)
![NBAR's deep packet inspection output](https://github.com/WikiSteve/Network-Generator/blob/master/screenshots/nbar_page2.png)