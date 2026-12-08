# OSI Model and the 7 Layers

OSI (Open Systems Interconnection) is a way to describe how data travels and moves across a network, by splitting the job into seven layers. Each layer has one task and talks only to the layer above and below it.

The protocols, like HTTP, TCP, IP and Ethernet, are the actual rules, and each one belongs to a layer of the model.

OSI is a seven-layer reference model for networking. TCP/IP is the practical model used on the Internet.

## Way to remember the OSI layers

**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

- Layer 7 - Application
- Layer 6 - Presentation
- Layer 5 - Session
- Layer 4 - Transport
- Layer 3 - Network
- Layer 2 - Data link
- Layer 1 - Physical

## The 7 layers

Each layer has its function.

| # | Layer | Function | Devices | Data unit |
|---|-------|----------|---------|-----------|
| 7 | Application | The layer closest to what we see on the screen. Anytime we are interacting with an application, this is the layer the program uses. It is the protocol the program uses to talk over the network, like HTTP, SMTP, DNS, POP3. It is the layer where your programs and your network communicate. | No devices related | Data (message) |
| 6 | Presentation | TLS (the successor of SSL) encryption and decryption. The presentation layer prepares the data so that both sides understand it. It handles the format of the data, encoding, compression and encryption. Two computers can store data in different ways. This layer converts the data to a common format. Encryption and decryption hide the data from anyone in the middle and show the data normally to the receiver. | No devices associated | Data |
| 5 | Session | Provides communication management from point A to point B (anything related to start, stop or restart the session can be associated to that layer). The session layer opens, manages and closes a conversation (a session) between two programs. It keeps track of "who is talking to whom, and in which state". | No devices are related | Data |
| 4 | Transport | It is more like the number of the apartment (the port) - from one program to another. The transport layer delivers data from one program to another program, between two computers. It uses ports to know which program should receive the data. Here there are 2 principal protocols: <br>**TCP** is reliable. It opens a connection first, numbers the pieces of data, checks if everything arrived, and resends what was lost. It is slower but it is safer. <br>**UDP** is fast, and that's it, it's not reliable. It just sends the data with no connection and no confirmation. If something was lost it is not resent. | Firewall | TCP (segment), UDP (datagram) |
| 3 | Network | It is like the address of the building - this is the layer that routers use to determine how to forward traffic. It is the IP (Internet Protocol) layer. It is used to communicate between devices. It delivers packets between different networks using IP addresses. | Routers | Packet |
| 2 | Data link | DATA LINK CONTROL (DLC) layer - MAC address layer. It is the layer connected to the network card and the MAC address. This is how things communicate in this layer, like LAN or by cable, same network. | Switch, bridge | Frame |
| 1 | Physical | It is the layer that moves the actual bits as electrical signals, light or radio waves. It connects everything by cables or by physical ways. | The ethernet cable, the fiber, the wifi radio, cables, connectors, hub, repeater | Bits |

## Layer 4 disclaimer: the TCP three-way handshake

Before sending data, TCP opens a connection in three steps:

1. The client sends SYN ("I want to talk")
2. The server answers SYN-ACK ("Ok, I am ready")
3. The client sends ACK ("Okay, let's start")

Layer 4 delivers data between programs using ports.

Many attackers abuse the first step of the handshake: they send lots of SYN requests and never finish the connection (a **SYN flood**). If you see many SYNs without the final ACK, it may be an attack, but check first, because it can also be normal traffic.
