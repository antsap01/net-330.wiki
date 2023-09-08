When accessing a Cisco switch/router some useful commands that can be used to navigate different modes on the router are: 

config t: This allows you to make configuration changes (t stands for terminal) do this before making configuration changes 

Once you create vlans you can add them to interfaces using: _Interface range FastEthernet 0/x-y_ (this  allows you to configure more than one port at a time) after this run these commands to assign the VLAN to the interface you choose:

_switchport mode access _

_switchport access vlan_ (add VLAN number here i.e. 100 or 110)

the _ip routing_ command will turn on routing for multilayered switches 

if you want to add a VLAN port to an IP address run the command _interace VLAN (insert VLAN port #)_ and this will allow you to make configuration changes on  that VLAN number

after this run IP address (insert the IP address and the subnet mask) and this will set that IP address for the VLAN you are configuring)

To add a trunk port type the interface you want the trunk port to be on, for example for interface fa0/1 run _int fa0/1_. after this run _switchhport trunk encapsulation dot1q_ then _switch mode trunk_

This will enable trunking on the interface you have chosen 


