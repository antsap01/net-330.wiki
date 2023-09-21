Anthony Saporito 
NET-330


**## Lab prep: **

To start, place a server on to the Distribution Layer of the packet tracer model. 

Once this is done configure fast ethernet 0/3 to be an access port for VLAN 1. However; VLAN 1 isn't on by default so to turn this on run these commands on the CLI of the East-Core-Switch-01

Config t
Interface vlan 1
No shut 
Exit

![image](https://github.com/antsap01/net-330/assets/113813026/cc48d802-a7d9-4eea-9cea-2f3a7afa3483)



Once this is done VLAN 1 should be up and running

After VLAN one is one you have to assign the default gateway of the MGMT01 server on VLAN 1. To do this run these commands: 

IP routing 
Interface vlan 1
IP address 10.9.10.1 255.255.255.0
Exit 

![image](https://github.com/antsap01/net-330/assets/113813026/942f2826-37c4-4aa2-95bd-850feaa0c7d5)


Once this is configured connect the Server and the East-core-switch-01 one with a straight through cable. If this works the server should be able to ping any device on the network 

**## Actual lab (3.2)**

How to create pools
To create pools go into the server and click on services and select DHCP. Enable it (turn service on) and make the configuration changes based on the vlan port you are assigning the DHCP addresses too. Screenshot below for example:




![image](https://github.com/antsap01/net-330/assets/113813026/6df152f7-d4d1-4fb6-af98-177826843eb6)




Assigning ip helper addresses
To assign the IP helper addresses we have to go into the command line of the East-Core-switch and type these commands
          Interface vlan # (add vlan number here)
          Ip helper 10.9.10.2
          Exit
          Repeat for each vlan interface 


![image](https://github.com/antsap01/net-330/assets/113813026/24623b32-1651-464f-b3c8-7e18d5f584e9)




Any issues you encountered
No issues were encountered with this lab. Just make sure you assign the right IP addresses when configuring the DHCP server 



