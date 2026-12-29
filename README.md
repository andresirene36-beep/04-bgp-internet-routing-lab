# BGP Internet Routing Lab

## 1. Project Overview

This project demonstrates the design, implementation, and verification of an enterprise-to-ISP network using Border Gateway Protocol (BGP).

The lab simulates an enterprise network connected to two Internet Service Providers (ISPs), Vodacom and TTCL. It demonstrates communication between multiple Autonomous Systems (AS), internal routing, external BGP peering, and the application of routing policies.

The network was designed and implemented using Cisco IOSv routers and VPCS hosts in GNS3.

## 2. Project Objectives

- Design a multi-AS enterprise-to-ISP network topology.
- Configure eBGP peering between different Autonomous Systems.
- Implement iBGP full-mesh peering within the enterprise network.
- Use OSPF for internal routing within each Autonomous System.
- Exchange enterprise and ISP network prefixes using BGP.
- Understand BGP path attributes and route selection.
- Implement route filtering using prefix-lists and AS-PATH access-lists.
- Apply LOCAL_PREF to influence outbound traffic path selection.
- Use AS-PATH Prepending to influence inbound traffic path selection.
- Verify BGP operation and troubleshoot routing issues.

## 3. Network Architecture

The lab consists of three Autonomous Systems:

| Autonomous System | Network Role | Routers |
|---|---|---|
| AS65001 | Enterprise Network | R1, R2, R3, R10 |
| AS65002 | Vodacom ISP | R4, R5, R6 |
| AS65003 | TTCL ISP | R7, R8, R9 |

### 3.1 Inter-AS Connections

The following eBGP connections are used:

| Local Router | Local AS | Remote Router | Remote AS |
|---|---:|---|---:|
| R1 | 65001 | R4 (Vodacom) | 65002 |
| R3 | 65001 | R7 (TTCL) | 65003 |
| R6 | 65002 | R9 (TTCL) | 65003 |

### 3.2 Internal Routing

Each Autonomous System uses OSPF Process 10, Area 0, for internal routing.

The enterprise network uses a full-mesh iBGP design between R1, R2, R3, and R10.

BGP is responsible for exchanging routing information between Autonomous Systems, while OSPF provides internal reachability.

### 3.3 Test Prefix

The lab uses `203.0.113.0/24` as a documentation and testing prefix to demonstrate BGP route advertisement and path selection.

This is a reserved documentation address range and does not represent a real public Internet prefix.

## 4. Technologies and Protocols

- Cisco IOSv
- GNS3
- Virtual PC Simulator (VPCS)
- Border Gateway Protocol (BGP)
- External BGP (eBGP)
- Internal BGP (iBGP)
- Open Shortest Path First (OSPF)
- IPv4 addressing and subnetting
- Prefix-lists
- AS-PATH access-lists
- Route-maps
- LOCAL_PREF
- AS-PATH Prepending

## 5. BGP Implementation Scope

The project covers the following BGP technologies and routing policies.

### 5.1 eBGP

Describes the eBGP relationships configured between the three Autonomous Systems:

- AS65001 and AS65002
- AS65001 and AS65003
- AS65002 and AS65003

### 5.2 iBGP

Implements full-mesh iBGP peering between enterprise routers R1, R2, R3, and R10 within AS65001.

### 5.3 Prefix-list Filtering

Controls which IPv4 network prefixes are accepted or advertised through BGP neighbors.

### 5.4 AS-PATH Filtering

Uses AS-PATH access-lists and route-maps to identify and filter routes based on the Autonomous System numbers contained in their AS_PATH attribute.

### 5.5 LOCAL_PREF

Demonstrates how LOCAL_PREF influences outbound traffic path selection within an Autonomous System.

A higher LOCAL_PREF value makes a route more preferred within the AS.

### 5.6 AS-PATH Prepending

Demonstrates how an AS can prepend its own AS number to advertised routes to influence how external networks select an inbound path.

### 5.7 Advanced Policy Verification

The advanced routing policies will be implemented, tested, documented, and captured as evidence in the final project stage.

## 6. Verification and Testing

The following Cisco IOS commands are used to inspect routing information and verify BGP operation:

```cisco
show ip bgp summary
show ip bgp
show ip route
show ip route bgp
show ip bgp neighbors
show ip bgp neighbors <neighbor-ip> advertised-routes
show ip bgp <prefix>
show ip ospf neighbor
```

Connectivity is also verified using ICMP ping between relevant network segments.

Detailed test results and policy demonstrations are maintained in the documentation and evidence directories.

## 7. Repository Structure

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
├── topology/
│   └── bgp-internet-routing-topology.png
├── evidence/
└── README.md
```

## 8. Learning Outcomes

This project provides practical experience in:

- Designing multi-AS enterprise and ISP network architectures.
- Configuring and verifying eBGP and iBGP.
- Understanding BGP path attributes and route selection.
- Implementing internal routing using OSPF.
- Applying routing policies using prefix-lists, AS-PATH access-lists, and route-maps.
- Influencing outbound and inbound traffic paths.
- Troubleshooting BGP routing and route propagation.
- Documenting network configurations, tests, and implementation results.

## 9. Future Enhancements

- Extend BGP policy scenarios and routing experiments.
- Explore Multi-Exit Discriminator (MED) using an additional connection.
- Expand route filtering and routing security scenarios.
- Investigate additional BGP troubleshooting techniques.

## 10. Lab Environment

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

**Focus:** Enterprise and ISP Routing, eBGP, iBGP, and BGP Policy Control
