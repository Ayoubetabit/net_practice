*This project has been created as part of the 42 curriculum by atabit.*

# NetPractice

## Description

NetPractice is a practical networking project from the 42 curriculum designed to introduce the fundamentals of computer networks through ten progressively challenging exercises.

The objective is to restore communication between devices in simulated network topologies by configuring IPv4 addresses, subnet masks, gateways and routing tables while respecting the constraints of each level.

Beyond completing the exercises, the project focuses on understanding how data travels between hosts, how networks are divided into subnets, and how routing decisions allow separate networks to communicate.

## Instructions

### Launching the training interface

No compilation is required. The project uses a browser-based network simulator.

1. Download the training archive attached to the NetPractice project page on the 42 Intra.
2. Extract the archive and open a terminal in the extracted directory.
3. Launch the training interface:

```bash
bash run.sh
```

If the script does not work, start a local web server manually from the extracted directory:

```bash
python3 -m http.server 49242
```

Open [http://localhost:49242](http://localhost:49242) in your browser.

### Completing and exporting the levels

1. Select the **Training** tab and enter your 42 Intra login to generate your personal configurations.
2. Read the communication objectives displayed at the top of each level.
3. Modify the editable IP addresses, subnet masks and routing entries as needed.
4. Click **Check again** to validate the configuration. Use the logs at the bottom of the interface to diagnose errors.
5. Once all objectives are satisfied, click **Get my config** to export the configuration before proceeding to the next level.
6. Repeat the process for all ten levels.

### Submission and evaluation

The Git repository must contain **10 exported configuration files, one per level, directly at the repository root**, together with this `README.md`. Preserve the exported filenames and verify that every configuration was generated using your Intra login.

During peer evaluation, three random levels must be solved within a limited time. External tools are prohibited, except for a simple calculator such as `bc`. The Evaluation tab can be used to practice with random configurations beforehand.

## Networking Concepts

### 01 — The journey of a packet

A network is more than a collection of connected devices. Each device has a role in delivering data to its destination.

```text
         Network A                           Network B
      192.168.1.0/24                      192.168.2.0/24

  Host A ---- Switch A ---- Router ---- Switch B ---- Host B
    .10                     .1 | .1                    .20
                               |
                    Connects two networks
```

| Component | Responsibility |
| :--- | :--- |
| Host | Sends and receives data. |
| Switch | Forwards Ethernet frames within a local Layer 2 network using MAC addresses. |
| Router | Forwards IP packets between different networks using a routing table. |
| Default gateway | The next-hop router used when no more specific route matches a destination. |

### 02 — TCP/IP: delivery and communication

IP provides logical addressing and best-effort packet delivery across networks. TCP provides a reliable, ordered byte stream between applications, using mechanisms such as acknowledgments and retransmissions.

```text
Application data
       |
       v
TCP segment       [ TCP header | Data ]
       |
       v
IP packet         [ IP header | TCP segment ]
       |
       v
Ethernet frame    [ Ethernet header | IP packet | FCS ]
       |
       v
Bits transmitted over the physical medium
```

This process is called **encapsulation**. NetPractice primarily focuses on IP addressing and routing rather than TCP connection behavior.

### 03 — IPv4: identifying networks and hosts

An IPv4 address consists of 32 bits, represented as four octets. The subnet mask determines which bits identify the network and which identify a host within it.

```text
IP address : 192.168.20.193
Subnet mask: 255.255.255.192 (/26)

Last octet:
IP address : 11 | 000001
Subnet mask: 11 | 000000
             ^^   ^^^^^^
          Network   Host
```

Applying a bitwise AND between the address and its mask produces the network address: `192.168.20.192`.

### 04 — Subnetting: dividing the address space

Subnetting divides a larger network into smaller logical networks. CIDR notation expresses the number of network bits in an address.

| CIDR | Subnet mask | Block size | Usable hosts |
| :--- | :--- | ---: | ---: |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

For conventional subnets, the first address identifies the network and the last is the broadcast address. Neither is assigned to a host. `/31` point-to-point links and `/32` single-address prefixes are special cases.

**A practical approach to avoiding overlapping subnets**

Consider the following allocation inside `151.93.27.0/24`:

```text
.0                .128      .192        .252 .255
 |-----------------|---------|------------|---|
 |   /25 occupied  |   /26   |    FREE    |/30|
 |     0 - 127     | 128-191 |  192-251   |   |
```

The address `151.93.27.131/26` belongs to the entire block `.128–.191`, not a block starting at `.131`.

A new network requiring two usable host addresses can occupy `151.93.27.192/30`:

| Address | Role |
| :--- | :--- |
| 151.93.27.192 | Network address |
| 151.93.27.193 | First host |
| 151.93.27.194 | Second host |
| 151.93.27.195 | Broadcast address |

For prefixes from `/24` to `/30`, the block size can be calculated as `256 - last octet of the mask`. Subnet boundaries are multiples of that block size. This makes it possible to identify occupied ranges without converting every address to binary.

### 05 — Routing: choosing the next hop

A routing table associates destination prefixes with outgoing interfaces or next-hop addresses.

| Destination | Next hop |
| :--- | :--- |
| 192.168.1.0/24 | Directly connected |
| 10.20.0.0/16 | Router B |
| 10.20.5.0/24 | Router C |
| 0.0.0.0/0 | Default gateway |

For a packet destined for `10.20.5.10`, the `/24` route is preferred over the `/16` route because it is more specific. This mechanism is called **Longest Prefix Match**.

A default route (`0.0.0.0/0`) matches any IPv4 destination when no more specific route is available. Successful communication also requires a valid return path.

### 06 — ARP and local delivery

ARP (Address Resolution Protocol) resolves a local IPv4 address into a MAC address on an Ethernet network.

When sending to a directly connected destination, a host resolves the destination's MAC address. When sending to a remote network through a gateway, it resolves the gateway's MAC address instead. The destination IP remains that of the remote host in ordinary routing without NAT.

Switches learn source MAC addresses and use their MAC address tables to forward frames. A conventional Layer 2 switch does not need an IP routing table to perform this task.

### 07 — The OSI model: seven layers of communication

| Layer | Name | Role / examples |
| ---: | :--- | :--- |
| 7 | Application | Network services and protocols such as HTTP and DNS |
| 6 | Presentation | Data representation, encoding and encryption |
| 5 | Session | Session establishment and management |
| 4 | Transport | End-to-end communication, TCP and UDP |
| 3 | Network | Logical addressing and routing, IP and routers |
| 2 | Data Link | Local frame delivery, Ethernet, MAC addresses and switches |
| 1 | Physical | Transmission of bits through physical media |

The OSI model provides a conceptual framework for understanding network communication. NetPractice mainly exercises Layer 3 concepts, supported by an understanding of Layer 2.

### 08 — Troubleshooting methodology

The approach developed while practicing the levels is to separate addressing problems from routing problems:

1. Identify the local networks and their connected interfaces.
2. Identify fixed addresses, masks and routing constraints.
3. Calculate the occupied subnet ranges and prevent overlaps between distinct subnets.
4. Allocate valid host addresses and compatible masks.
5. Configure gateways and routes to remote networks.
6. Trace both the forward and return paths, then use the simulator logs to locate remaining errors.

## Resources

### Documentation and articles

| Resource | Concepts studied |
| :--- | :--- |
| [Cloudflare Learning Center](https://www.cloudflare.com/fr-fr/learning) | TCP/IP, IPv4 addressing, networking protocols and the OSI model. |
| [AWS — What is the OSI Model?](https://aws.amazon.com/what-is/osi-model/) | The seven OSI layers and their responsibilities in network communication. |
| [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) | Practical experiments with hosts, subnet masks, switches, routers, default gateways, routing tables, ARP and ICMP. |
| NetPractice subject (version 6.3) | Project requirements, training interface, configuration exports and evaluation rules. |

### Use of Artificial Intelligence

ChatGPT was used as a learning assistant throughout the project, particularly to understand IPv4 addressing, CIDR notation, subnet masks, subnet boundaries, default gateways, routers, switches, routing tables and the relationship between the TCP/IP and OSI models.

It was also used to work through subnetting examples, identify overlapping address ranges, clarify networking behavior observed in Packet Tracer, and develop a systematic approach to troubleshooting network configurations.

AI additionally assisted with drafting and organizing this README, including its technical explanations, tables and illustrative diagrams. The diagrams and addresses in the documentation are learning examples, not exported level configurations.
