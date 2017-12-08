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

# Hardware integration (will be updated)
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

# Software integration via ROS (wired-Ethernet)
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

#

# Acknowledgement
We would like to thank Jaeyoung-Lim from ETH-ASL in providing 3D cad models of NVIDIA Jetson2 housing.