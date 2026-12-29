# Network Design

## 1. Project Overview

This project demonstrates a multi-Autonomous System (AS) enterprise-to-ISP network using Border Gateway Protocol (BGP).

The simulated enterprise network (AS65001) connects to two Internet Service Providers (ISPs): Vodacom (AS65002) and TTCL (AS65003).

The network is designed and implemented using Cisco IOSv routers in GNS3. OSPF provides internal routing, while BGP enables routing information exchange between the autonomous systems.

## 2. Network Architecture

The topology consists of three Autonomous Systems:

| Autonomous System | AS Number | Description |
|---|---:|---|
| Enterprise | 65001 | Enterprise internal network |
| Vodacom | 65002 | ISP network |
| TTCL | 65003 | ISP network |

### 2.1 Router Allocation

| Autonomous System | Routers |
|---|---|
| Enterprise AS65001 | R1, R2, R3, R10 |
| Vodacom AS65002 | R4, R5, R6 |
| TTCL AS65003 | R7, R8, R9 |

## 3. Internal Routing Design

OSPF Process 10, Area 0, provides internal routing within each Autonomous System.

- Enterprise AS65001: R1, R2, R3 and R10.
- Vodacom AS65002: R4, R5 and R6.
- TTCL AS65003: R7, R8 and R9.

OSPF provides internal IP reachability between routers and supports connectivity to BGP peers using their configured network paths.

## 4. BGP Design

### 4.1 External BGP (eBGP)

eBGP establishes routing relationships between different Autonomous Systems.

The following inter-AS connections are configured:

| Local Router | Local AS | Neighbor Router | Neighbor AS |
|---|---:|---|---:|
| R1 | 65001 | R4 (Vodacom) | 65002 |
| R3 | 65001 | R7 (TTCL) | 65003 |
| R6 | 65002 | R9 (TTCL) | 65003 |

These connections allow the three autonomous systems to exchange BGP routing information.

### 4.2 Internal BGP (iBGP)

A full-mesh iBGP design is used within the enterprise AS65001.

The participating routers are:

- R1
- R2
- R3
- R10

Each enterprise router establishes iBGP sessions with the other three enterprise routers. This allows BGP routes learned by one enterprise router to be distributed to the other iBGP peers, subject to BGP route advertisement rules.

## 5. BGP Routing Policy Design

The project includes routing policy mechanisms for controlling route advertisement and influencing BGP path selection.

The policy mechanisms covered in the project include:

- Prefix-lists for matching and filtering network prefixes.
- AS-PATH access-lists for matching routes based on their AS_PATH attribute.
- Route-maps for applying routing policies to BGP neighbors.
- LOCAL_PREF for influencing outbound path selection within an autonomous system.
- AS-PATH prepending for influencing how external networks evaluate advertised routes.

The advanced policy implementation, testing, and evidence collection are reserved for the final project stage.

## 6. Test Prefix

The lab uses `203.0.113.0/24` as a documentation and testing prefix for demonstrating BGP route advertisement and path selection.

This prefix belongs to a reserved documentation address range. It is used only within the simulated lab and does not represent a real public Internet route.

## 7. Design Objectives

The network design aims to demonstrate:

1. Internal routing using OSPF.
2. External route exchange using eBGP.
3. Internal BGP communication using iBGP.
4. BGP prefix filtering.
5. Route selection using LOCAL_PREF.
6. AS_PATH manipulation using route-maps and AS-PATH prepending.
7. BGP route verification and troubleshooting.

## 8. Topology Diagram

The network topology diagram is available at:

`topology/bgp-internet-routing-topology.png`
