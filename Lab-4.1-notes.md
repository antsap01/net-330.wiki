Anthony Saporito 
Net-330 


Deliverable - Notes

How to Console into Switch

To console into a switch we went into device manager and selected USB serial port COM4. Once this was done we went into PuTTY and typed the following configuration changes (go into Connection > Serial to make these changes) 

Serial Line to Connect: COM port from Step 2

Bits per sec    :  9600 

Data bits       :     8 

Parity          :  none 

Stop bits       :     1 

Flow control    :  none

Now under session select the serial option and make the serial line COM4. This should allow you to have access to this switch on a CLI level. 




Enable and config t are the commands that allow you to make confiugartion changes inside the switch you are consoled into to 


Any new Cisco configuration commands you learned (e.g. hostname, trunking, adding vlans…)

To make a vlan an access port we ran the command switchport mode access which allowed us to get inside the switch. After this we ran the command switchport access vlan 100. This command makes this vlan interface an access port.



Adding vlans to the cisco switch:

Enable 

Config t

Interface vlan x

Ip address (plug in ip) (subnet)

Adding 


To change a hostname run the commands

Config t

Hostname (newhostname)

To configure a trunk port on a switch run the commands: 

switch port trunk encapsulation dotq

Switch port trunk 

No shut 

Enabling routing: 

Conifg t

IP route 192.168.11.0 255.255.255.0 198.162.11.0

No shut

This will enable routing on the switch that you are consoled into to 

Any troubleshooting/issues you ran into and how they resolved

One issue we ran into was the issue of an error message saying there were duplicate IP addresses assigned. To fix this we found out that there were IP addresses assigned on switches where they shouldn’t have been assigned to. 

To fix this we ran the commands: 

Config t

Interface g1//

No IP address







NOTES: 

Once routing was enabled the two PCS weren’t able to ping each other. The 
West admin PC was able to ping the default gateway for the west admin as well as the default gateway for the West clinic PC. However; the west clinic PC wasn’t able to ping the default gateway for West admin but it was able to ping its own default gateway. The only thing I can think of that could have gone wrong was that IP routing was configured incorrectly. Because the only issue was that the routing between west admin and west clinic was disrupted somehow. Another issue could have been the fact that we didn’t keep track of what ports were assigned to what and what interfaces were access ports or trunk ports. This would have caused an issue because if something wasn’t configured right due to not keeping track of what we assigned would have caused issues in connections.  


Configuration settings: 

https://docs.google.com/document/d/1KKLepOYadjjiZszDxht2qNGJyiNdko-OI1xfFxvq6uU/edit?usp=sharing 
