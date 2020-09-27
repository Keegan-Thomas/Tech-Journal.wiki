# What is DHCP and How to get it 

DHCP (Dynamic Host Configuration Protocol) is an extremely important function of a system as it allows for automatic IP assignments. Rather than require the individual to manually configure each system`s IP.  

Linux installing DHCP to do this a user can use the yum command which would look like sudo yum install dhcp pretty straightforward the issue comes with configuration. 

***
# Configure DHCP 

In order to configure the dhcp you need to be in root or run the command with sudo in order to do this you need a text editor to edit the files I used vi but nano is easier. 

![DHCP config options](https://user-images.githubusercontent.com/70591894/94174007-4c5e9480-fe5a-11ea-9092-85890c07c634.png)

This is where the configuration files are located. 


![DHCP config options](https://user-images.githubusercontent.com/70591894/94175261-10c4ca00-fe5c-11ea-821f-909daa83a527.png)


This is what your configuration should look like for a dhcp you want to subsidize the IPs and gateways for your own settings. if you want to check to see if the dhcp server is working you can start the server with the command systemctl start dhcp.  

![image](https://user-images.githubusercontent.com/70591894/94175776-c263fb00-fe5c-11ea-9ed0-0eb9a83fcae0.png)

This is what the status of a successfully configured dhcp looks like. In order to make the dhcp start with reboot, you need to run the command systemctl enable dhcp. you will need to edit the firewall configuration to see all the options you can run the command firewall-cmd --list-all. To add dhcp to the firewall you need to run the command firewall-cmd --add-service=dhcp --permanent. the --permanent is an important flag to add because if you don't add it will not stay if you reboot it. 

![Firewall settings](https://user-images.githubusercontent.com/70591894/94176958-75812400-fe5e-11ea-90fb-30eb30779fe3.PNG)

What the firewall setting should look like. 

***

# DHCP packet traffic 

You can use Wireshark to see the traffic of dhcp packets. To see these packets you can search by the port numbers 67, and 68. 

![DHCP Wireshark](https://user-images.githubusercontent.com/70591894/94177413-17a10c00-fe5f-11ea-8085-2eb7f584ad3a.png)

similar to the TCP handshake dhcp also has a form of handshake with the communication between the server and computer. You can see this in the capture above ignoring the first packet with the release which allows a new Ip to be assigned with DHCP the standard handshake is Discover, Offer, Request, and ACK. Discover is the initial communication saying "Hey can I have an IP?". While the router will follow up with an offer of an "IP". The computer will then request the IP that is offered then the server will acknowledge the request for the IP and reserve it so it does not assign it to any other computers.
