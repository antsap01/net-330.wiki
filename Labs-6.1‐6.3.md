Anthony Saporito 
NET-330 


LAB 6.1 entry: 

Configuring router R1. To start this run these commands on the CLI of the R1 router

![image](https://github.com/antsap01/net-330/assets/113813026/c962bfd3-5ddc-4f82-b510-8c0fa971f21d)


Once this is done go into the CLI of router 0 (R0) and run commands similar to the ones above. 


![image](https://github.com/antsap01/net-330/assets/113813026/0c61807b-792b-4197-9184-4c0fd268163e)



Next setup IP routes on both routers that look like this: 


![image](https://github.com/antsap01/net-330/assets/113813026/f7fe8d4c-4849-4991-b2b8-83b27047c63b)


Once this is done run these commands in the CLI of R1


![image](https://github.com/antsap01/net-330/assets/113813026/5ded7910-9c3f-4ff9-b305-86c5d6f0987f)




Lab 6.2

Router 1: fastethernet 0/0 192.168.0.1 255.255.255.0 and serial 0/0/0 30.0.0.1 255.0.0.0


![image](https://github.com/antsap01/net-330/assets/113813026/aa5f8621-622a-451f-b372-713219d9885a)



Router 2: fastethernet 0/0 20.0.0.1 255.0.0.0 and Serial 0/0/0 30.0.0.2 255.0.0.0


![image](https://github.com/antsap01/net-330/assets/113813026/20411485-e840-4377-ba46-495688b8b29e)


After this setup routing between R1 and R2


![image](https://github.com/antsap01/net-330/assets/113813026/c61b1a71-d0c6-41fe-89b8-81065daba227)



Once this is done we have to define the inside and outside interfaces; 



![image](https://github.com/antsap01/net-330/assets/113813026/ec28f906-6fba-46c7-bbe4-8bddc49c21a8)



Once this is done we have to set up PAT on router 1. We can do this by doing these commands shown in the screenshot below: 


![image](https://github.com/antsap01/net-330/assets/113813026/8321f4cd-3f41-4a9f-9893-d2b9fed7f476)


LAB 6.3


Set up the IP pool on CC border router to allow NAT from inside the network: 


![image](https://github.com/antsap01/net-330/assets/113813026/849711cd-d002-4a0f-bb76-41da861e462c)


After this is set we have to set the inside and outside interfaces. To do this run these commands: 

Interface fastEthernet 0/0
Ip nat inside
Exit

Interface fastEthernet 0/1
Ip nat outside 
Exit

This will set the outside and inside interfaces which will allow you to ping the BT server from a PC









