---
tags: 📝️/🌱️
aliases: 
  - 
cssclass: 
---

#### [[F21 Reseaux locaux part 2 Notes]]

---

# [[2021-10-01]]

## chap 8 

![[Pasted image 20211001093038.png]]
- ttl value

ipv6 
![[Pasted image 20211001093309.png]]


### flowlabel:
- new field for IPv6
- payload field: size of the paquet 
- next heaer (protocol layer in ipv4)
- hop limit (ttl in ipv4)
- 

- Ipv6: source fe80: is a local address (not multi cast)
- destination ff02: monocast

why is there a local and global ipv6
#### Unicast

Unicast IPv6 addresses are similar to unicast IPv4 addresses. These are meant to configure on one interface so that you can send and receive IPv6 packets. There are a number of different unicast address types that we’ll discuss here.
Global Unicast

##### The global unicast IPv6 addresses 
- are similar to IPv4 public addresses. These addresses can be used on the Internet. The big difference with IPv4 however, is that IPv6 has so much address space that we can use global unicast addresses on any device in the network.
Unique Local

##### Unique local addresses 
work like the IPv4 private addresses. You can use these addresses on your own network if you don’t intend to connect to the Internet or if you plan to use IPv6 NAT. The advantage of unique local addresses is that you don’t need to register at an authority to get some address space. The FC00::/7 prefix is reserved for unique local addresses, however when you implement this you have to set the L-bit to 1 which means that the first two digits will be FD. Here’s an example:

IPv6 Site Local Address
![[020 School/Fall 2021/F21 Reseaux locaux/--uploads/Pasted image 20211001094430.png]]

Let’s discuss all the fields of the unique local address. The first 7 bits indicate that we have a unique local address. 1111 110 in binary is FC in hexadecimal. However, the L bit (8th bit) has to be set to 1 so we end up with 1111 1101 which is FD in hexadecimal.

The global ID (40 bits) is something you can make up. Normally an ISP would choose a prefix but now it’s up to you to think of something. What’s left is 16 bits that we can use for different subnets. This gives us a 64-bit prefix, what’s left is 64 bits for the interface ID.

Let’s work on an example…let’s say that we have a LAN and we want to use unique local IPv6 addresses and we require 10 subnets:

- The prefix starts with FD.
- We have 40 bits for the global ID, each hexadecimal character represents 4 bits so we can pick 10 hexadecimal characters. Let’s use AB:1234:5678 as the global ID.
- Our first subnet will start with 0000.

Here’s what we’ll end up with:


- ![[020 School/Fall 2021/F21 Reseaux locaux/--uploads/Pasted image 20211001094618.png]]

FDAB:1234:5678:0000::/64 will be our first subnet. The other subnets could look like this:

- FDAB:1234:5678:0000::/64
- FDAB:1234:5678:0001::/64
- FDAB:1234:5678:0002::/64
- FDAB:1234:5678:0003::/64
- FDAB:1234:5678:0004::/64
- FDAB:1234:5678:0005::/64
- And so on…

If you are just messing around with IPv6 then you could use a simple global ID like 00:0000:0000 which is nice because you can shorten it to ::. For production networks, it’s better to pick something that is truly unique. When you want to connect multiple sites that use unique local addresses then you want to make sure you don’t have overlapping global IDs.

### Command
`netsstat-r`: gives you tous les tables de routage de ton ordi

![[020 School/Fall 2021/F21 Reseaux locaux/--uploads/Pasted image 20211001094745.png]]

`for /L %z in (1,1,254) do ping 10.4.128.%z`
- do a loop with command /L
- (1,1,254) means (1 jump, start 1, end 254)
- z is a variable assigned


- Routage:
`ip route [adresse du reseae] [masque du reseau] [ip du prochain saut]`
routage static (manuel)

/30: 4 addresses disponibles et 2 utilisables (double check why)


routing:

C: directly connected routes/ reseau
L: interface connected /30 (check)
O: remote connected
S+: statistically connected network


---
Tags: 

Reference:

Related:
- 