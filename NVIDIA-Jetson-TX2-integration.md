In this page, we can find information on

* [Parts list](#parts-list)

* [Hardware Integration](#hardware-integration)

* [Multi-device network setup](#multi-device-network-setup)

We hope our framework helps you and please consider to [cite us](https://github.com/ethz-asl/mav_dji_ros_interface/wiki/Introduction#publications) in your work!

# Parts list
This page documents the parts required to integrate NVIDIA Jetson Tx2 on the VI-drone.
The part ID below counts from [part lists](https://github.com/ethz-asl/mav_dji_ros_interface/wiki/Parts-List) to avoid possible confusions.

| ID        | Name                          | Qty  | Description           | Where to buy  | Price (USD/item) |
| --------- |:------------------------------| ----:|:----------------------| :-----| -----:|
| 26         | NVIDIA Jetson Tx2 module       |    1 | Tx2<sup>1</sup> | [webpage](http://www.siliconhighwaydirect.co.uk/product-p/900-83310-0001-000.htm) | 533.32 |
| 27         | Orbitty Carrier Board       |    1 |Extention board(1 USB 3.0 port) <sup>1</sup> | [webpage](http://www.siliconhighwaydirect.co.uk/product-p/asg003.htm) | 185.64 |
| 28         | Active heatsink       |    1 | Heatsink with a fan <sup>1</sup> | [webpage](http://www.siliconhighwaydirect.co.uk/Cooler-Master-DCV-01672-N2-GP-p/dcv-01672-n2-gp.htm) | 27.46 |
| 29         | 64B MicroSD       |    1 | Class 10, 80MB/s, for external storage  | [webpage](goo.gl/3Eiczz) | 22.99 |
| 30         | Tx2 housing case      |    1 | 3D printable using PLA(2 parts)  | [.STL1](http://a360.co/2AiARZb) / [.STL2](http://a360.co/2zxGilM) | -- |
| 31         | Plastic supporter       |    4 | Hex Spacer M3 X 10 | [webpage](add link here) | xx |
| 32         | Threaded inserts       |    2 | M3 X 3 Knurl Nuts  | [webpage](https://www.aliexpress.com/item/100pcs-lot-M3-L-D-4-Through-hole-brass-insert-nut-knurled-nuts-for-injection-moulding/32806163767.html?spm=2114.search0302.3.1.thYc3s&ws_ab_test=searchweb0_0,searchweb201602_0_10073_10152_10151_10557_10539_10055_10154_10594_10134_10596_10177_10056_10155_10059_10312_10314_10534_10313_10533_10060_10084_100031_10083_10107_10307_10341_10065_10142_10340_10068_10343_10541_10342_10562_10345_10103_10102_10344,searchweb201603_0,ppcSwitch_0&algo_pvid=3d079e3a-07c2-48a7-807f-f3d4d800eaf3&algo_expid=3d079e3a-07c2-48a7-807f-f3d4d800eaf3-0) | xx |
| 33         | WiFi antenna socket       |    2 | RP-SMA to UFL WiFi cable  | [webpage](https://goo.gl/29mCii) | 6.67 |
| 34         | Screws       |    4 | Socket Head Cap M3 X 6 Bolt |  | N/A |
| 35         | Screws       |    2 | Socket Head Cap M3 X 6 Bolt|  | N/A |

<sup>1</sup> Note that the price excludes VAT that varies depending on countries.

# Hardware integration
![Tx2 housing parts](http://drive.google.com/uc?export=view&id=1cu-BM8nL-KhDgBD-WaKJ-poyTP_1b7IP)
The housing parts in the description can be printed. The parts above was printed by an Ultimaker 2+ with PLA.
![Bottom threaded inserts](http://drive.google.com/uc?export=view&id=10xzWFO08Ovj06MvYwfWQ1LjKCjjvIo8U)
push the knurl nuts into the assembly holes with a soldering iron.
![Plastic supports for Tx2](http://drive.google.com/uc?export=view&id=1Wn0lvmAgcfKX2ul2oWyb9eBTesYJsrkD)
Assemble the hex spacers to the Jetson TX2/Carrier board assembly. The design is based on the Orbitty Carrierboard provided by Connection Tech.Inc
![WiFi antenna sockets mount](http://drive.google.com/uc?export=view&id=1K_MucOqwPk6XK9Vzi9HmklCgzOmdDbcV)
Assemble the SMA connectors to the housing. 
![Zoom in view](http://drive.google.com/uc?export=view&id=1EF3epbElvbEMOgVpTCBRV3T-EKc7A9WU)
Fasten the SMA connectors using washers
![Tx2 antenna terminal mount](https://drive.google.com/open?id=1Mj4RTqNbBMbWlPT5K839u8sHV3fwelTt)
![Mounting on M100](http://drive.google.com/uc?export=view&id=1iq2x0XXpVjhWo4HtjuMmO4erk77MF6ht)
Use the 3D printed fastener to fix the Jetson assembly to the quadrotor
![Tx2 power consumption](http://drive.google.com/uc?export=view&id=1ADvzgBY3l2ZwJnPDWFbEJX-taD2DF3Ix)

# Multi-device network setup
This tutorial records the basic way to setup the multi-device ROS network, which allows you to control all nodes with the node-manager from the host laptop.
![](http://drive.google.com/uc?export=view&id=1Ozy9qJEN3KhAxdxavX18g7oygWaC5YlJ)
As shown in the above figure, the network should be configured:
* there is a router (e.g. router in the Vicon room) sharing wifi/ethernet with the whole
system;
* the host laptop (Device (1)) is connected via wifi or ethernet cable;
* the UP board (Device (2)) is connected via wifi, which is based on its network interface
wlan0;
* the Jetson TX2 board (Device (3)) is connected to the UP board (2)'s eth0 interface via
Ethernet cable (LAN);


To use the node-manager on the host laptop (1) controlling all nodes from all the three
devices, full access to bi-directional connection between each two devices is required. Since
the LAN network and the Router's network are in separated domains, a bi-directional gateway
should be setup on the UP board (2). More exactly, it's the bi-directional connection between
the two interfaces eth0 and wlan0. And for a stable network configuration, the whole network
is configured with static IPs.

# On the host laptop (1)
On the host computer, simply setup the hostname and connect to the router via either wifi or
ethernet cable.

Then set up the IPV4 method to manual with static IP and netmasks. Go to [Edit Connections]
under your network-manager, and choose the connection "flynet-an". Then open the window
for editing the connection information. Under the tab [IPV4 Settings], make the following
changes (DNS server can be set to your router IP if you want to access the websites like
www.google.com):

![](http://drive.google.com/uc?export=view&id=1qfjyX_J8jQj8y6QayVH53KAnHIKqQgBi)
Add one more static route path for your Device (3) with the IP address in the other network
domain, which allows you to find the Device (3) via the intermediate Device (2). In the terminal,
you may do this with the following command:
```
$ sudo ip route add 10.42.0.97 via 10.10.10.126 dev wlan0
```
"10.42.0.97" is the IP address (LAN domain) of the eth0 interface of Device (3), while
"10.10.10.126" is the IP address of the wlan1 interface of Device (2), which may serve as a
Ubuntu router. "wlan0" is the network interface of your Host laptop (1).

![](http://drive.google.com/uc?export=view&id=1GUQXCcQz_fNDMArysOSyVWWBIcDkP8nj)

Add the multicasting to your route table for using node_manager. In the terminal, input the
following command (wlan0 should be adjusted to the network interface you will be using on
your host computer):
```
$ sudo route add -net 224.0.0.0 netmask 240.0.0.0 wlan0
```
After the configuration, your route table should be as the following figures.
Check your route table with the following commands in the terminal:
```
$ route -n
```
![](http://drive.google.com/uc?export=view&id=1t39UusRpcPmEVKJ_2M9WIBmXYlzsfYdc)

# On the Up board(2), or Intel Nuc
![](http://drive.google.com/uc?export=view&id=1Ku91gtMXvW-yh5DxddteSzExVrcpC7eY)

On the UP Device (2), you may want to use one ethernet interface eth0 and one wifi interface
wlan1! wlan1 is used to connect to the router network, while eth0 shares the wifi via a LAN
network {ethernet cable with Device (3)}. Basically, you may follow the links below on how to
setup such a sharing network and configure the gateway between wlan1 and eth0 interfaces.

[Useful link1](https://askubuntu.com/questions/359856/share-wireless-internet-connection-throughethernet)

[Useful link2](https://help.ubuntu.com/community/Internet/ConnectionSharing)

There are several important things to be noted.
1. Enable the net.ipv4.ip_forward by setting the corresponding parameter to 1 in the system
configuration file /etc/sysctl.conf.
```
$ sudo vi /etc/sysctl.conf
```
Set the line to
```
net.ipv4.ip_forward=1
```
Apply the change without rebooting your machine:
```
$ sudo sysctl -p
```
2. Remove all the entries with "Reject" in the iptable chain FORWARD to remove the icmp
firewall:
```
$ sudo iptables -L --line-number
```
![](http://drive.google.com/uc?export=view&id=1Y0ZulX8EoX7EC4HwUV_w2SAvgblq87W7)
```
$ sudo iptables -D FORWARD 5
$ sudo iptables -D FORWARD 4
```
Check your iptables with the following commands in the terminal:
```
$ sudo iptables -L
```

![](http://drive.google.com/uc?export=view&id=1E7_ffSYhh3O6Cu7_DouH89OADnaYS93H)
3. Save your modified iptable to a iptable rule file .rules or .save.
```
$ sudo iptables-save > /etc/iptables/rules.v4
```
4. Load the saved iptable before you want to use it:
```
$ sudo iptables-restore < /etc/iptables/rules.v4
```
You may try with other tools to manage your iptables.

5. (Question: which interface should be used?) Add the multicasting to your route table for
using node_manager as you do for Device (1). In the terminal, input the following
command:
```
$ sudo route add -net 224.0.0.0 netmask 240.0.0.0 eth0
```
Check your route table with the following commands in the terminal:
```
$ route -n
```
![](http://drive.google.com/uc?export=view&id=1ozwA_llKgyBv8WCWGQvloGkJpjndys14)

# On the Jetson TX2 Device(3)
Here just a LAN network connection should be connected via your eth0 interface.
![](http://drive.google.com/uc?export=view&id=10krGA1CvBd9CjeBUY0HE8KYb3CvSEkPF)
Add the multicasting to your route table for using node_manager as you did for previous two
devices. In the terminal, input the following command:
```
$ sudo route add -net 224.0.0.0 netmask 240.0.0.0 eth0
```
Check your route table with the following commands in the terminal:
```
$ route -n
```
![](http://drive.google.com/uc?export=view&id=1WEx8wFfP85n2p2dj63Vh7UHEqS8OOZa7)

# Verifying the successful configuration
After configuring all the devices, you may check the iptables or route tables on all the devices
to see if they are just as you expected!

On each device, try to ping other two devices. If all the pinging operations are successful, then
congratulations! Your ROS network should be ready!

# Save your iptable {on UP board Device (2)} and load it by default on startup, (still not working)
Method 1:
Adding the commands to the file /etc/rc.local.
```
$ sudo vim /etc/rc.local
```
Just edit the file and put some stuff like below.
```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.
# iptbles configuration for internet connection sharing
iptables-restore < /etc/iptables/rules.v4
# Enable multicasting on the network interface
# (for node manager and should be added on every device)
route add -net 224.0.0.0 netmask 240.0.0.0 dev wlan0
exit 0
```
Method 2:
1. save your iptable to a local file
```
$ sudo iptables-save > /etc/iptables.rules
```
2. In the file /etc/network/if-pre-up.d/iptables, write:
```
#!/bin/sh
iptables-restore < /etc/iptables.rules
exit 0
```
3. Then, in the file /etc/network/if-post-down.d/iptables, write:
```
#!/bin/sh
iptables-save -c > /etc/iptables.rules
if [ -f /etc/iptables.rules ]; then
iptables-restore < /etc/iptables.rules
fi
exit 0
```
4. Finally, give executable permission to the scripts:
```
$ sudo chmod +x /etc/network/if-post-down.d/iptables
$ sudo chmod +x /etc/network/if-pre-up.d/iptables
```

# How to setup the devices' hostnames and add them in the router admin tools
1. To change your hostname temporarily and it will work until you reboot the machine: In terminal / command console, run the command:
```
$ sudo hostname NEW_NAME_HERE
```
2. To permanently change your device's hostname, you may edit in the files “/etc/hostname”
and “/etc/hosts”. Open terminal and run command (or use whatever text editor with sudo):
```
$ sudo gedit /etc/hostname /etc/hosts
```
When the files open, set the new hostname:
* /etc/hostname is a simple one-line file, change the name to the hostname you want.
* /etc/hosts maps IP addresses to host names, change the name in the second line and make it SAME to the name in /etc/hostname.

Without restarting your machine/re-login, just run the command below to restart
hostname service to apply changes (otherwise just reboot your machine):
```
$ systemctl restart systemd-logind.service
```
P.S. Add the corresponding IP addresses and hostnames of other devices in your network in
the file /etc/hosts, in case that your router doesn't broadcast the hostnames.

![](http://drive.google.com/uc?export=view&id=1UeSJu9-lXeja3Ae4HbJdjcXd1mabH1cT)

# Acknowledgement
We would like to thank Jaeyoung-Lim from ETH-ASL in providing 3D cad models of NVIDIA Jetson2 housing and Qixuan Zhang for testing/documenting Multi-device network setup.