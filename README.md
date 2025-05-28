# Deep In Net

## Purpose of the project
This project will be divided in 8 exercises where we will introduce you to the Cisco Packet Tracer, a valuable networking tool. Additionally, as a cloud and DevOps student, you will gain insight into key networking concepts as follows:

- Discovering and dealing with networking devices, this is fundamental in order to understand how networks are built and maintained.

- Understanding and using important services and protocols, this is also critical as they provide the framework for communication and data transfer between devices on a network.

- The OSI Model is a conceptual framework that describes the different layers of network communication and is an essential concept to master when learning about computer networks.

- Discover some important networking commands in Linux, knowing them is valuable, as Linux is a widely used operating system in networking and server environments. These commands are used to configure and troubleshoot network settings and interfaces, making them essential tools for network administrators and engineers.

## Network
A computer network is a collection of devices (PCs, routers, switches, servers, etc.) that communicate with each other to exchange data.

### Basic components of a network
For a network to work, certain key elements are required:

1.  Devices (Hosts): PCs, servers, telephones
2. Transmission media: Cables (Ethernet), Wi-Fi
3. Network equipment:

    + Switch (allows devices on a LAN to communicate).
    + Router (connects a LAN to other networks, such as the Internet)
    + Modem (allows access to the Internet via an ISP (FAI))

4. Communication protocol: Language used for data exchange (ex: TCP/IP)

### Types of network
Networks can be classified according to their size and scope:

- PAN (Personal Area Network) Very small, centred on an individual Bluetooth, shared between telephone and PC
- LAN (Local Area Network) Local network, covers a small area Corporate network, home
- MAN (Metropolitan Area Network) Between LAN and WAN, covers a city University or underground network
- WAN (Wide Area Network) Covers a large geographical area Internet, network between cities

## What is an IP address?
An IP (Internet Protocol) address is a unique identifier that enables a device (PC, telephone, server, etc.)
to be recognised in a network and to communicate with others.
### Types of IP address
There are two main versions of IP addresses:
Version Format Example
- IPv4 32 bits, 4 numbers (0-255) separated by dots . ex: 192.168.1.10
- IPv6 128 bits, hexadecimal, separated by : . ex: 2001:0db8:85a3::8a2e:0370:7334
### Class
Historically, each IP address belongs to a class that corresponds to an IP address range. There are 5 different classes: A, B, C, D and E. Depending on the class, the IP addresses in the range have a specific use, which may differ from one class to another.

+ Class A from IP address 0.0.0.0 to 126.255.255.255 | Very large networks
+ Class B from IP address 128.0.0.0 to 191.255.255.255 | Medium networks
+ Class C from IP address 192.0.0.0 to 223.255.255.255 | Small networks
+ Class D from IP address 224.0.0.0 to 239.255.255.255 | Multicast
+ Class E from IP address 240.0.0.0 to 255.255.255.255 | Experimental
#### 🚨 Exceptions:

    127.x.x.x is reserved for local tests (127.0.0.1 = loopback)
    0.0.0.0 represents an undetermined address
### Public vs. private addresses
    There are two types of IP address, depending on how they are used:
    Public, accessible from the Internet, ex. 🌍 8.8.8.8 (Google DNS)
    Private, not accessible from the Internet, ex: 🏠 (Used in LAN) 192.168.1.10

- Private IP addresses (not routable on the Internet) :

    + Class A: 10.0.0.0 - 10.255.255.255
    + Class B: 172.16.0.0 - 172.31.255.255
    + Class C: 192.168.0.0 - 192.168.255.255
    + reserved private address routable on the internet: 100.64.0.0 - 100.127.255.255. (FAI RSX NAT)

- CIDR (Classless Inter-Domain Routing) is a more flexible IP addressing method that replaces the old system based on classes A, B and C.

## OSI Model 
    The OSI (Open Systems Interconnection) model is a conceptual standard that describes how data is transmitted between two devices across a network. It is divided into 7 layers, each with a specific role.
### Service and Protocol
1. Service

    A network service is a function or capability provided by a particular layer of the OSI model (or another network model) to meet the needs of adjacent layers. Each layer provides specific services to the layer above it while using the services of the layer below. These services may include features such as reliable transmission, routing, encapsulation or data translation.
2. Protocol

    A protocol is a set of rules and conventions that enable devices to communicate with each other.

### Layers

1. Application (7)

    The application layer is the point of contact between users or applications and the network. It provides the services needed to enable applications to make efficient use of network resources.
    
    #### Services:
    + Provides an interface between user applications and the network.
    + Manages user-oriented services such as :
        - Access to remote files (FTP).
        - (Email, Chat, VoIP).
    ##### Examples of services:
        SMTP: Sending e-mails.
        HTTP/HTTPS: Access to web pages.
        DNS: Domain name resolution.


    #### Protocols and their details :
    + HTTP/HTTPS (HyperText Transfer Protocol / Secure)
    Used to transfer data on the web (pages, images, videos).
    + HTTPS adds a layer of security through encryption (SSL/TLS).
    + SMTP (Simple Mail Transfer Protocol)
    Manages the sending of e-mails to mail servers.
    + IMAP/POP3 (Internet Message Access Protocol / Post Office Protocol)
    - IMAP: Allows you to read e-mails from several devices without downloading them.
    - POP3: Downloads e-mails for offline use.
    + DNS (Domain Name System)
    Resolves domain names (e.g. www.google.com) into IP addresses.
    + FTP/SFTP (File Transfer Protocol / Secure FTP)
    Transfers files between systems.
    SFTP adds encryption for greater security.



2. Presentation (6)

    The presentation layer takes care of translating, encrypting, reformatting and compressing data.
    It acts as a translator between the data formats used by applications (layer 7) and the formats required for network transport.

    #### Services:
    Encodes, converts and encrypts data to ensure correct interpretation.
    Compresses or decompresses data to optimise its transfer.
    ##### Examples of services:
        Conversion of file formats (e.g. translation between ASCII and EBCDIC).
        Encryption (SSL/TLS to secure communications).

    #### Protocols and their details :
    - SSL/TLS (Secure Sockets Layer / Transport Layer Security)
    Ensures the security and encryption of network communications (e.g. HTTPS).
    - ASCII/EBCDIC (American Standard Code for Information Interchange)
    Encodes text to ensure data compatibility.
    - MPEG/MP3/MP4
    Compresses multimedia data (audio and video).
    - JPEG/PNG
    Image compression protocols to optimise image transfer.

3. Session (5)    
    This layer establishes, maintains and terminates exchange sessions.

    #### Services:
    - Manages communication sessions between two systems, including:
    - Establishing a session.
    - Keeping the session active.
    - Ending a session cleanly.
    - Synchronising exchanges (e.g. resuming after an interruption).
    ##### Examples of services :
        NetBIOS: Network connections for Windows.
        RPC: Execution of remote procedures.

    #### Protocols and their details :

    - NetBIOS (Network Basic Input/Output System)
    Enables communication between applications on local networks.
    - RPC (Remote Procedure Call)
    Allows an application to execute a procedure located on another machine.
    - SOCKS
    Manages the passage of network flows through a proxy.

4. Transport (4)

    This layer chooses the best way to send information.

    #### Services:
    Provides reliable data transmission with :
    - Flow control (to avoid overload).
    - Error management (retransmissions if necessary).
    - Fragmentation of messages into segments for transport.
    ##### Examples of services:
        TCP: Reliable transport with acknowledgement.
        UDP: Fast transport with no guarantee of delivery.
        SCTP : Combination of reliability and speed.

    #### Protocols and their details :
    - TCP (Transmission Control Protocol)
    Ensures reliable communication by segmenting data, verifying delivery and requesting retransmission in the event of loss.
    - UDP (User Datagram Protocol)
    Faster than TCP, but does not guarantee reliability or packet order. Used for real-time flows (e.g. video, VoIP).
    - SCTP (Stream Control Transmission Protocol)
    Combines the advantages of TCP (reliability) and UDP (efficiency for real-time flows).
5. Network (3)

    This layer is responsible for addressing and routing packets between network nodes.

    #### Services:
    - Routing packets between networks so that they reach their destination.
    - Provision of logical addresses to identify hosts (IP addresses).
    - Breaking up packets if necessary (fragmentation).
    ##### Examples of services:
        IP: Addressing and routing of packets.
        ICMP: Error reporting and diagnostics.
        BGP/OSPF: Routing protocols.

    #### Protocols and their details :
    - IP (Internet Protocol)
    Provides logical addressing to identify hosts (IPv4 and IPv6).
    - ICMP (Internet Control Message Protocol)
    Diagnoses network problems (e.g. ping).
    - ARP (Address Resolution Protocol)
    Translates an IP address into a MAC address.
    - RIP/OSPF/BGP
        
        Routing protocols :
        + RIP: Distance-based routing (number of hops).
        + OSPF: Routing based on path cost.
        + BGP: Routing between large networks (Internet).


6. Data Link (2)

    This layer defines data transmission over a physical link.

    #### Services:
    - Reliable transfer of data over a physical link between two nodes.
    - Encapsulation of frames for transmission.
    - Management of physical addresses (MAC addresses).
    - Detection and correction of errors at frame level.
    ##### Examples of services:
        Ethernet: Communication in a local network.
        ARP: Resolution of IP address to MAC address.
        PPP: Point-to-point transmission.

    #### Protocols and their details :
    - Ethernet
    Defines the format of frames and their transmission in a local network.
    - PPP (Point-to-Point Protocol)
    Provides a direct connection between two nodes.
    - MAC (Media Access Control)
    Manages physical addresses (MAC addresses) and media access.
    - LLC (Logical Link Control)
    Provides logical control of data links.

7. Physical (1)

    This layer corresponds to the physical connection on the network for the transmission and reception of bits.

    #### Services:
    - Transfer of data in the form of electrical, optical or radio signals.
    - Definition of the physical characteristics of cables, connectors and equipment.
    - Synchronisation of clocks between transmitter and receiver.
    ##### Examples of services:
        Conversion of bits into physical signals (modulation).
        Transmission over media such as Ethernet (wired) or Wi-Fi (wireless).

    #### Protocols and their details :
    - RS-232/RS-485
    Communication protocols for interfacing peripherals (serial cables).
    - Ethernet (physical layer)
    Defines specifications for cables, connectors and electrical signals.
    - Wi-Fi (IEEE 802.11)
    Wireless communication for local networks.
    - Bluetooth
    Wireless transmission for short-distance communications.


## Exercise 1

### requirements
    you need to have cisco packet tracer installed on your machine

- on packet tracer create a new ex01.pkt file
- create for each network two computers that you can find on [end Devices] connect them with a Copper Cross-Over cable in [connections].
- for each network, after having determined the ip address of the machines, click on a machine :
    - then Desktop , IP Configuration :
        - In Static mode, enter the IPV4 Address and Subnet Mask.
    - close and continue on Command Prompt to check the configuration:
        - Type ipconfig to display the ip address and pc information.


### Knowledge:
- An RJ45 cable is a network cable used to transmit data between devices such as computers, routers, switches and modems.
- Straight-through cable is used to connect a PC to a switch or router (same wire order at both ends) VS Crossover cable is used to connect two PCs directly without a switch (the wires are reversed at one end).



## Exercise 2

- Perform the IP addressing calculation, place pcs from [End Devices] and assign them static IPs as in exercise 1.
- Place a hub and a switch in [Network Devices] then [Switches] that you will connect to a set of PCs with straight cables in [Connections] then Copper-Straight-Through .

### Knowledge:

- What is a hub?
A hub is a basic network device that retransmits received data to all connected devices. It does not filter traffic.
- What is a switch?
A switch is a more intelligent device than a hub. It learns which MAC addresses are connected to its ports and sends the data only to the recipient.
- Difference hub vs switch : 
A hub is stupid: it sends everything to everyone indiscriminately.
A switch is intelligent: it filters and sends only to the right device.
-  the OSI model layer that the switch and hub operate on
The hub understands nothing about the data, it blindly transmits → layer 1(physical).
The switch makes decisions based on MAC addresses → layer 2(data link).

## Exercise 3
- choose a switch 2950 from [Network Devices] -> [Switches].
- choose 4 servers in the [End Devices] and connect them to the switch via straight-through cables ([Connections] -> Copper-Straight-Through) and give them static ip addresses
- choose pcs and also connect them with straight cables to the switch
- DHCP server :
    - As the configuration with a static ip has already been done, click on the server -> Services -> DHCP .
    - set the service to On
    - fill in the Pool Name, your default Gateway , the dns server with your DNS address and indicate a start address , the netmask and finally the number of machines for which you will provide addresses before pressing Add.

- HTTPS server :
    - click on the HTTPS server -> Services -> HTTP
    - disable http and enable https
    - you can edit the index file on the same page by clicking on (edit).

- FTP server :
    - on this server, go to Services -> FTP (don't forget that these services must be on on the server in question but off on the others).
    - create a user and password and give it RWDNL rights ( read , write , delete , rename , list)
    - you can test by accessing the Command prompt on a PC and entering the command ‘ftp 192.168.1.100’, you will be asked to enter your login details.

- DNS server :
    - All you need to do is go to Services -> DNS and register the name and type of your record, depending on the type, you will have several options.

### knowledge:

- server :

    A server is a computer or software that provides services, resources, or data to other devices,
    known as clients, within a network. It operates based on the client-server model, 
    where clients request specific services, and the server processes these requests and responds accordingly.
    A server is essential in networking as it ensures seamless communication, resource sharing, and data management between connected devices. 

- DHCP :

    DHCP (Dynamic Host Configuration Protocol) is a network protocol that automatically assigns IP addresses and other network 
    parameters to connected devices. It eliminates the need to manually configure each device and makes it easier to manage 
    IP addresses in a network.
    - How does DHCP work?
        There are four main stages in the process:
        + DHCP Discover :
        The client device sends a broadcast request to search for a DHCP server.
        + DHCP Offer :
        The DHCP server responds with an offer of an available IP address and its network parameters.
        + DHCP Request :
        The client sends a request to confirm that it accepts the proposed address.
        + Acknowledge (DHCP Acknowledgment) :
        The server registers the allocation and sends a confirmation to the client. The device can then use the IP address provided.

- Define DNS and its role in network communication:

    DNS (Domain Name System) is a name resolution system that converts human-readable domain names (e.g. www.example.com) into computer-readable IP addresses (e.g. 192.168.1.1 for IPv4 or 2001:db8::1 for IPv6).

        DNS is the Internet directory, translating domain names into IP addresses.
        It facilitates access to network resources and optimises browsing.
        It plays a key role in the performance, security and organisation of Internet services.

- purpose of HTTP and how it is used in networking :

        HyperText Transfer Protocol (HTTP) is a communications protocol used to transfer resources (web pages, images, videos, etc.) between a client (e.g. web browser) and a web server on the Internet or a local network.
        HTTP operates on port 80 by default and follows a client-server model, where the client sends a request and the server responds with the requested data.

- explain https and how it is different from http :

        HTTPS (HyperText Transfer Protocol Secure) is a secure version of HTTP that encrypts exchanges between a client (browser) and a web server using the SSL/TLS protocol.
        It operates on port 443 instead of the port 80 used by HTTP.

- understand the purpose of FTP and how it operates in network comunication :

        FTP (File Transfer Protocol) is a file transfer protocol used to send, receive and manage files between a client and a server on a network. It works on the client-server model and uses two channels for communication:
    - Command channel (port 21) → used for authentication and sending commands.
    - Data channel (port 20 in active mode) → used to transfer files.
    - How does FTP work?
        + Connecting to the FTP server → The client connects by providing a login and password (or in anonymous mode).
        + Sending commands → The client sends FTP commands to the server (e.g. LIST, PUT, GET).
        + File transfer → Files are sent via the data channel.

            There are two connection modes:
            - Active Mode → The client opens a port and the server initiates the connection to send the files.
            - Passive Mode → The server opens a port and the client connects to retrieve the files (useful behind a firewall).

- define TCP and UDP and differentiate between them :
    - TCP (Transmission Control Protocol) is a connection-oriented protocol that guarantees the integrity and order of data transmitted over a network, ensuring reliable transfer by establishing a connection between the sender and receiver before sending data.
    -  UDP (User Datagram Protocol) is a connectionless protocol designed for rapid transfer, with no guarantee of delivery or error correction.
    
            ✔ TCP is reliable but slow → ideal for applications requiring error-free transmission.
            ✔ UDP is fast but unreliable → used for real-time applications where speed is a priority.

- osi model layout of tcp and udp operate : transport layer

- define a port in networking and its function :

        A network port is a numerical identifier used to differentiate between services 
        and applications that communicate via a computer network. 
        It enables several services to operate simultaneously on the same machine by correctly 
        directing incoming and outgoing traffic.

- identify the port and osi model layer for each protocol used :

    - HTTP 80 Application (7), Transport (4 - TCP)
    - HTTPS 443 Application (7), Transport (4 - TCP)
    - FTP 20, 21 Application (7), Transport (4 - TCP)
    - DHCP 67 (server), 68 (client) Application (7), Transport (4 - UDP)
    - DNS 53 Application (7), Transport (4 - UDP/TCP)
    - TCP No fixed port Transport (4)
    - UDP No fixed port Transport (4)
    - SSH 22 Application (7), Transport (4 - TCP)
    - TELNET 23 Application (7), Transport (4 - TCP)
    - SMTP 25 Application (7), Transport (4 - TCP)
    - POP3 110 Application (7), Transport (4 - TCP)
    - IMAP 143 Application (7), Transport (4 - TCP)

- understand the different types of DNS records

    The DNS (Domain Name System) works by means of DNS records, which store and distribute information about domain names. Here are the main types of DNS records and their role:
    - A (Address Record):Associates a domain name with an IPv4 address.
    - AAAA (IPv6 Address Record): Similar to the A record, but for IPv6 addresses.
    - CNAME (Canonical Name Record): Used to create an alias that points to another domain name.
    - MX (Mail Exchange Record): Indicates the mail server that should receive emails from a domain.
    - TXT (Text Record): Stores free text, often used for authentication and security (SPF, DKIM, etc.).
    - PTR (Pointer Record): Used for reverse DNS resolution (converting an IP into a domain name).
    - NS (Name Server Record): Specifies the DNS servers responsible for a domain.
    - SOA (Start of Authority Record): Provides essential information about the DNS zone, such as the primary server and administrative contact.
    - SRV (Service Record): Indicates the address and port of a specific service (e.g. VoIP, LDAP).
    - CAA (Certification Authority Authorization): Controls which certification authorities can issue SSL certificates for a domain.




## Exercise 4

- set up this network and allocate the respective ip addresses with the first usable address on the network as the default gateway for each, in static mode.
- access the router:
    - enable -> configure terminal (or conf t) -> interface FastEthernet0/0 -> ip address 192.168.1.1 255.255.255.252 & no shutdown ( same for the other interface FastEthernet0/1 )

### knowledge:

- what is a router and his role :

        A router is a piece of network equipment that routes data packets between different networks according to their IP addresses. It plays a central role in communication between local networks (LAN) and the Internet (WAN).

- differentiate between the switch and the router :

        A switch connects multiple devices to create a network, a router connects multiple switches, and their respective networks, to form an even larger network.

- Identify the OSI model layer where a router operates: transport layer

- understand the term "default gateway" :

        The default gateway is the path used to pass information when the device doesn't know where the destination is. More directly, a default gateway is a router that connects your host to remote network segments. It's the exit point for all the packets in your network that have destinations outside your network


## Exercise 5
- place pcs to which you will give static ip addresses, connect them with switches (as shown in the photo) with straight cables. 
- connect these switches to a router and configure the router by allocating the ips addresses (default gateway for your pcs) from the gigaethernet interfaces in the same way as for the fastethernet interfaces in exercise 4.
## Exercise 6
- The only thing new here is the Serial DCE cable linking the two routers
- configure the fastEthernet and serial interfaces as in exercise 4, using the "ip address" command for each router.
- in config mode, create a static routing table with : Router(config)# ip route 'Network address to reach' 'MASK' 'IP of the next router to send traffic to', on both routers.

### Knowledge
- What is a routing table and explain its role in routing network traffic : 

        A routing table is a database stored in a router or computer that contains information about possible paths for routing  network traffic to different destinations. It is used to guide data packets from one network to another according to the best available routes.

## Exercise 7
- configure the ip addresses of the interfaces connected to each router

- create a routing table using the rip protocol on each router with :

- in config mode: "router rip","network 'Network concerned'"

## Exercise 8
- Reproduce the network as shown in the image and refer to the instructions in the previous exercises to find the location of the elements if necessary. Connect the routers with DCE serial cables.

- configure the ip addresses of the interfaces connected to each router

- create a routing table using the rip protocol on each router with :

- in config mode: "router rip","network 'Network concerned'"

## Bonus

- place the pcs you are going to configure statically and connect them to a switch which will be connected to a router.
- Repeat the following commands to create your vlans ==> [Voir le document](ccna.txt)

        The use of VLANs (Virtual Local Area Networks) enables a physical network to be segmented into several logical networks. Each VLAN acts as a separate sub-network and requires a router or Layer 3 Switch to communicate between them.






#### for later use, if you are on linux you can use this command to launch a specific .pkt file on packet tracer: 
```bash
 packettracer {pwd}/ex01.pkt
```
### Sources 
+ follow all the videos for a good network foundation : https://www.youtube.com/watch?v=26jazyc7VNk&list=PLP0aqyZ5GFdlb7MtCHYNZwUlGhY1BkMS_&index=6
+ IP calcul : https://www.youtube.com/watch?v=cF6o2Uq_gWg&t=257s
+ IP addresses for beginners :  https://www.it-connect.fr/les-adresses-ip-pour-les-debutants/
+ Network devices : https://www.youtube.com/watch?v=bj-Yfakjllc&list=PLIFyRwBY_4bRLmKfP1KnZA6rZbRHtxmXi
+ Devops : https://blog.stephane-robert.info/docs/devops/ & 
https://www.linuxlearninghub.com/