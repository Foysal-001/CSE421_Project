# Meghkona Tea Estate – Enterprise Network Design

## Project Overview

This project was developed as part of the CSE421 Computer Networks course. The objective is to design, configure and verify a complete enterprise network for Meghkona Tea Estate, a fictional company operating across Sylhet and Chattogram, using Cisco Packet Tracer.

The network connects six organizational units and provides centralized network services, dynamic IP addressing, inter-network communication, web access, cross-domain email communication and automatic WAN failover.

## Project Information

- **Course:** CSE421 – Computer Networks
- **Group:** 1602
- **Simulation Tool:** Cisco Packet Tracer
- **Base Network:** 48.79.0.0/16

## Network Units

| Unit | Abbreviation | Location | Required Hosts |
|---|---|---|---:|
| Estate Head Office | EHO | Sylhet | 380 |
| Leaf Processing Factory | LPF | Sylhet | 290 |
| Chattogram Auction House | CAH | Chattogram | 150 |
| Quality Tasting Lab | QTL | Sylhet | 100 |
| Nursery and Research Station | NRS | Sylhet | 52 |
| Export Warehouse | EXW | Chattogram | 30 |

## Network Features

- Variable Length Subnet Masking (VLSM)
- RIPv2 dynamic routing
- Recursive and directly attached static routing
- Floating static routes with administrative distance 207
- Server-based and router-based DHCP
- DHCP relay and router DHCP client configuration
- Centralized DNS service
- HTTP web server
- SMTP and POP3 email services
- Cross-domain email communication
- Automatic WAN failover and recovery
- Packet-level analysis using Simulation Mode

## VLSM Addressing Plan

| Network | Network Address | Subnet Mask |
|---|---|---|
| EHO LAN | 48.79.0.0/23 | 255.255.254.0 |
| LPF LAN | 48.79.2.0/23 | 255.255.254.0 |
| CAH LAN | 48.79.4.0/24 | 255.255.255.0 |
| QTL LAN | 48.79.5.0/25 | 255.255.255.128 |
| NRS LAN | 48.79.5.128/26 | 255.255.255.192 |
| EXW LAN | 48.79.5.192/27 | 255.255.255.224 |
| Estate Backbone | 48.79.5.224/29 | 255.255.255.248 |
| EHO–CAH Leased Line | 48.79.5.232/30 | 255.255.255.252 |
| EHO–CAH Radio Link | 48.79.5.236/30 | 255.255.255.252 |
| CAH–EXW | 48.79.5.240/30 | 255.255.255.252 |
| LPF–NRS | 48.79.5.244/30 | 255.255.255.252 |
| QTL–NRS | 48.79.5.248/30 | 255.255.255.252 |

## Network Services

| Service | IP Address | Location |
|---|---|---|
| DNS Server | 48.79.0.2 | EHO |
| DHCP Server | 48.79.0.3 | EHO |
| Estate Mail Server | 48.79.0.4 | EHO |
| Auction Web Server | 48.79.4.2 | CAH |
| Export Mail Server | 48.79.5.194 | EXW |

### Configured Domains

- `www.meghkona-auction.tea`
- `mail.estate.tea`
- `mail.export.tea`
- `estate.tea`
- `export.tea`

## Routing Design

RIPv2 is implemented on the EHO, LPF, QTL and NRS routers with automatic summarization disabled. CAH and EXW use static routing.

EHO acts as the connecting router between the Sylhet dynamic routing domain and the Chattogram static routing network.

The primary WAN connection between EHO and CAH is a serial leased line. A secondary GigabitEthernet radio link provides backup connectivity through floating static routes.

If the primary leased line fails, traffic automatically switches to the backup link. Once the primary connection is restored, traffic returns to the leased line.

## Testing and Verification

The network was tested using Cisco Packet Tracer to verify the following:

- End-to-end network connectivity using ICMP.
- Dynamic IP address allocation through DHCP.
- DNS resolution and auction portal accessibility.
- Email communication between both domains.
- Routing table entries and route selection.
- Primary WAN link failure and backup route activation.
- Primary WAN link restoration.
- Packet forwarding using Simulation Mode.

## How to Run

1. Install Cisco Packet Tracer.
2. Download the Packet Tracer `.pkt` file from this repository.
3. Open the file using Cisco Packet Tracer.
4. Allow the network to initialize.
5. Use the PC command prompt to perform ping and tracert tests.
6. Open the web browser on any PC and visit `http://www.meghkona-auction.tea`.
7. Use Simulation Mode to observe packet transmission and protocol behavior.

## Repository Contents

- Cisco Packet Tracer network file
- Project report
- VLSM addressing table and tree diagram
- Network configuration documentation
- Testing and verification screenshots

## Learning Outcomes

This project demonstrates practical knowledge of enterprise network design, IP subnetting, routing protocols, DHCP, DNS, application-layer services, network redundancy and troubleshooting.

## Conclusion

The Meghkona Tea Estate network integrates six organizational units into a centralized enterprise network. The implementation provides IP connectivity, automated address allocation, web and email services, and redundant WAN connectivity.

## Contributors

Group 1602 – CSE421 Computer Networks

## Disclaimer

This project was developed for academic and educational purposes. Meghkona Tea Estate is a fictional organization, and the network is implemented in a simulated environment using Cisco Packet Tracer.
