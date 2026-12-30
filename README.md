# BGP Internet Routing Lab

## 1. Project Overview

This project demonstrates the design, implementation, and verification of an enterprise-to-ISP network using Border Gateway Protocol (BGP).

The lab simulates an enterprise network connected to two Internet Service Providers (ISPs), Vodacom and TTCL. It demonstrates communication between multiple Autonomous Systems (AS), internal routing, external BGP peering, BGP route propagation, and path selection.

The network was designed and implemented using Cisco IOSv routers and VPCS hosts in GNS3.

## 2. Project Objectives

- Design a multi-AS enterprise-to-ISP network topology.
- Configure eBGP peering between different Autonomous Systems.
- Implement iBGP full-mesh peering within the enterprise network.
- Use OSPF for internal routing within each Autonomous System.
- Exchange enterprise and ISP network prefixes using BGP.
- Understand BGP path attributes and route selection.
- Implement and verify LOCAL_PREF policy.
- Implement and verify prefix-list filtering.
- Implement and verify AS-PATH filtering.
- Configure and verify route-map policies.
- Test end-to-end connectivity across the participating Autonomous Systems.

## 3. Network Architecture

The lab consists of three Autonomous Systems:

| Autonomous System | Network Role | Routers |
|---|---|---|
| AS65001 | Enterprise Network | R1, R2, R3, R10 |
| AS65002 | Vodacom ISP | R4, R5, R6 |
| AS65003 | TTCL ISP | R7, R8, R9 |

### 3.1 Inter-AS Connections

The following eBGP peerings are configured:

| Local Router | Local AS | Remote Router | Remote AS |
|---|---:|---|---:|
| R1 | 65001 | R4 (Vodacom) | 65002 |
| R3 | 65001 | R7 (TTCL) | 65003 |
| R6 | 65002 | R9 (TTCL) | 65003 |

All three eBGP neighbor relationships reached the Established state during verification.

The R6–R9 eBGP session is Established but currently exchanges zero prefixes. This is documented as a lab limitation.

### 3.2 Internal Routing

Each Autonomous System uses OSPF Process 10, Area 0, for internal routing.

The enterprise network uses a full-mesh iBGP design between R1, R2, R3, and R10.

R5 and R8 operate as internal OSPF transit routers and do not run BGP.

BGP handles inter-AS routing, while OSPF provides internal reachability within the participating Autonomous Systems.

### 3.3 Test Prefix

The lab uses `203.0.113.0/24` as a documentation and testing prefix to demonstrate BGP route advertisement and path selection.

This address range is reserved for documentation and does not represent a real public Internet prefix.

## 4. Technologies and Protocols

- Cisco IOSv
- GNS3
- Virtual PC Simulator (VPCS)
- Border Gateway Protocol (BGP)
- External BGP (eBGP)
- Internal BGP (iBGP)
- Open Shortest Path First (OSPF)
- IPv4 addressing and subnetting
- BGP path attributes
- LOCAL_PREF
- AS-PATH
- Prefix-lists
- AS-PATH access-lists
- Route-maps

## 5. BGP Implementation and Policy Verification

### 5.1 eBGP

Configured external BGP peerings between:

- Enterprise AS65001 and Vodacom AS65002.
- Enterprise AS65001 and TTCL AS65003.
- Vodacom AS65002 and TTCL AS65003.

All three sessions reached Established during verification. The R6–R9 session exchanges zero prefixes and remains a documented limitation.

### 5.2 iBGP

Implemented full-mesh iBGP peering between enterprise routers R1, R2, R3, and R10 within AS65001.

The sessions were verified using BGP neighbor and routing information commands.

### 5.3 OSPF Internal Routing

Configured OSPF Process 10, Area 0, to provide internal routing within the three Autonomous Systems.

R5 and R8 provide OSPF transit functionality without participating in BGP.

### 5.4 LOCAL_PREF

Implemented and verified LOCAL_PREF-based path selection.

The Vodacom path was assigned LOCAL_PREF 200, while the TTCL path retained the default LOCAL_PREF of 100.

The comparison was verified on R3, where the Vodacom path was selected as the best path.

### 5.5 Prefix-list Filtering

Implemented and verified inbound prefix-list filtering on R1 for routes received from Vodacom.

The initial policy denied `172.16.10.0/24`, demonstrating how prefix-lists can filter incoming BGP routes.

During final end-to-end connectivity testing, the deny rule was replaced with a permit rule so that R1 could learn the Vodacom LAN route.

The final operational prefix-list permits the required Vodacom LAN prefix.

### 5.6 AS-PATH Filtering

Implemented and verified AS-PATH filtering using an AS-PATH access-list and the `BLOCK-TTCL` route-map.

The policy successfully demonstrated filtering of a TTCL-originated LAN prefix.

During final connectivity testing, the inbound route-map was detached from the R1–R3 iBGP neighbor because it prevented the required TTCL LAN route from reaching R1.

The filtering demonstration remains documented, but the route-map is not applied inbound to that neighbor in the final operational configuration.

### 5.7 AS-PATH Prepending

AS-PATH prepending was considered during the project but excluded from the final implementation scope.

No successful AS-PATH prepending implementation or verification is claimed.

## 6. End-to-End Connectivity Verification

End-to-end IPv4 connectivity was tested using six VPCS hosts across the three Autonomous Systems.

### 6.1 Test Host Addressing

| PC | Autonomous System | IP Address | Default Gateway |
|---|---|---|---|
| PC1 | Enterprise AS65001 | 192.168.10.2/24 | 192.168.10.1 |
| PC2 | Enterprise AS65001 | 192.168.20.2/24 | 192.168.20.1 |
| PC3 | Enterprise AS65001 | 192.168.30.2/24 | 192.168.30.1 |
| PC4 | Enterprise AS65001 | 192.168.40.2/24 | 192.168.40.1 |
| PC5 | Vodacom AS65002 | 172.16.10.2/24 | 172.16.10.1 |
| PC6 | TTCL AS65003 | 172.17.10.2/24 | 172.17.10.1 |

### 6.2 Connectivity Test Results

The following ICMP tests were performed using the VPCS `ping` command.

| # | Source | Destination | Packets Received | Result |
|---:|---|---|---:|---|
| 1 | PC1 | PC2 | 5/5 | PASS |
| 2 | PC1 | PC3 | 5/5 | PASS |
| 3 | PC1 | PC4 | 5/5 | PASS |
| 4 | PC1 | PC5 | 5/5 | PASS |
| 5 | PC1 | PC6 | 5/5 | PASS |
| 6 | PC6 | PC1 | 5/5 | PASS |
| 7 | PC5 | PC1 | 5/5 | PASS |
| 8 | PC5 | PC4 | 5/5 | PASS |
| 9 | PC6 | PC4 | 5/5 | PASS |
| 10 | PC5 | PC6 | 5/5 | PASS |
| 11 | PC6 | PC5 | 5/5 | PASS |

### 6.3 Overall Results

- Total connectivity tests: 11
- Successful tests: 11
- Failed tests: 0
- ICMP requests sent: 55
- ICMP replies received: 55
- Packet loss: 0%

The tests verified connectivity between:

- Enterprise LANs.
- Enterprise and Vodacom LANs.
- Enterprise and TTCL LANs.
- The tested Vodacom and TTCL LAN endpoints.

All 11 tested connectivity paths passed after the final inbound policy adjustments.

## 7. Verification Commands

The following Cisco IOS commands were used to inspect routing information and verify network operation:

```cisco
show ip bgp summary
show ip bgp
show ip route
show ip route bgp
show ip bgp neighbors
show ip bgp neighbors <neighbor-ip> advertised-routes
show ip bgp <prefix>
show ip ospf neighbor
show ip prefix-list
show route-map
```

VPCS connectivity was tested using:

```text
show ip
ping <destination-ip>
```

Detailed test results and command outputs are maintained in the `documentation/` and `evidence/` directories.

## 8. Repository Structure

```text
04-bgp-internet-routing-lab/
├── configurations/
│   ├── R1.cfg
│   ├── R2.cfg
│   ├── R3.cfg
│   ├── R4.cfg
│   ├── R5.cfg
│   ├── R6.cfg
│   ├── R7.cfg
│   ├── R8.cfg
│   ├── R9.cfg
│   └── R10.cfg
├── documentation/
│   ├── bgp-implementation.md
│   ├── ip-addressing-plan.md
│   ├── network-design.md
│   └── test-results.md
├── evidence/
│   ├── final-connectivity-tests.txt
│   ├── R1-bgp-summary.txt
│   ├── R1-bgp-table.txt
│   ├── R1-bgp-routing-table.txt
│   ├── R2-bgp-summary.txt
│   ├── R2-bgp-table.txt
│   ├── R2-bgp-routing-table.txt
│   ├── R3-bgp-summary.txt
│   ├── R3-bgp-table.txt
│   ├── R3-bgp-routing-table.txt
│   ├── R4-bgp-summary.txt
│   ├── R4-bgp-table.txt
│   ├── R4-bgp-routing-table.txt
│   ├── R7-bgp-summary.txt
│   ├── R7-bgp-table.txt
│   ├── R7-bgp-routing-table.txt
│   ├── R10-bgp-summary.txt
│   ├── R10-bgp-table.txt
│   └── R10-bgp-routing-table.txt
├── topology/
│   └── bgp-internet-routing-topology.png
└── README.md
```

The final-connectivity-tests.txt file records the 11 completed end-to-end connectivity tests.

## 9. Learning Outcomes

This project provided practical experience in:

- Designing multi-AS enterprise and ISP network architectures.
- Configuring and verifying eBGP and iBGP.
- Understanding BGP path attributes and route selection.
- Implementing internal routing using OSPF.
- Investigating BGP route propagation and advertisement behavior.
- Applying and troubleshooting prefix-list filtering.
- Applying and troubleshooting AS-PATH filtering.
- Using route-maps to influence BGP routing policy.
- Understanding LOCAL_PREF-based path selection.
- Troubleshooting end-to-end routing and connectivity.
- Analyzing routing tables and BGP command outputs.
- Documenting network configurations, tests, and implementation results.

## 10. Known Limitations and Scope

- The R6–R9 eBGP session is Established but exchanges zero prefixes.
- The initial prefix-list and AS-PATH filtering demonstrations were adjusted in the final operational configuration to permit the LAN routes required for end-to-end connectivity.
- AS-PATH prepending was excluded from the final project scope.
- The `203.0.113.0/24` prefix is used only for lab documentation and testing.

These limitations are documented in `documentation/test-results.md`.

## 11. Lab Environment

| Component | Platform |
|---|---|
| Network Simulator | GNS3 |
| Router Platform | Cisco IOSv |
| End Devices | VPCS |
| Internal Routing | OSPF |
| Inter-AS Routing | BGP |
| Operating Environment | Linux Mint |

---

**Project:** BGP Internet Routing Lab

**Focus:** Enterprise and ISP Routing, eBGP, iBGP, OSPF, BGP Policy Implementation, and End-to-End Connectivity Verification
