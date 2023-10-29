# **Lab 9.1**

The first step is to assign the appropriate IP addresses to the routers as well as assign VLANS to the routers and switches. Make sure the multilayer switch has IP addresses assigned to the VLANS

**Setting up OSPF**

MLS:

router ospf 1

network 172.16.10.0 0.0.0.255 area 1

network 172.16.5.0 0.0.0.255 area 1

network 172.16.6.0 0.0.0.255 area 1


BTW router

router ospf 1 

network 172.16.10.0 0.0.0.255 area 1

network 172.16.0.0 0.0.0.3 area 1 


MTL router 

router ospf 1

network 172.16.0.0 0.0.0.3 area 1

network 172.16.20.0 0.0.0.255 area 1



## **Lab 9.2**

For this lab we will be setting BGP on the routers. To start this we have to make a static route on the BTV router so it can reach the ISP router 

to do this run this command on the BTV router _ip route 0.0.0.0 0.0.0.0 192.168.2.


**setting up BGP**


_**Burlington BTV:**_

router bgp 3033 

bgp log-neighbor-changes

no synchronization 

neighbor 192.168.2.1 remote-as 1010 

redistribute ospf 1

network 172.16.0.1 mask 255.255.255.0

network 172.16.5.0 mask 255.255.255.0

network 172.16.6.0 mask 255.255.255.0


_**Vermont-ISP:**_

router bgp 1010

bgp log-neighbor-changes

no synchronization 

neighbor 192.168.1.2 remote-as 2054

neighbor 172.16.0.1 remote-as 3033

redistribute ospf 1


_**Pacific-ISP:**_ 

router bgp 2054 

bgp log-neighbor-changes

no synchronization 

neighbor 192.168.1.1 remote-as 1010

neighbor 192.168.3.2 remote-as 34908

neighbor 192.168.4.2 remote-as 5132

redistribute ospf 1


_**Partner Company router:**_ 

bgp log-neighbor-changes 

no synchronization 

neighbor 192.168.3.1 remote-as 2054

network 10.15.6.0 mask 255.255.255.0

redistribute ospf 1


_**Customer Company:**_ 

bgp log-neighbor-changes 

no synchronization 

neighbor 192.168.4.1 remote-as 2054 

network 10.200.24.0 mask 255.255.255.0

redistribute ospf 1

