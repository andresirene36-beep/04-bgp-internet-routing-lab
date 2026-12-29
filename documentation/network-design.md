# Network Design

## 1. Project Overview

This project implements a multi-AS BGP network that simulates an enterprise network connected to two Internet Service Providers (ISPs): Vodacom and TTCL.

The design demonstrates how an enterprise network can exchange routing information with multiple ISPs using BGP.

## 2. Network Architecture

The topology consists of three Autonomous Systems:

| Autonomous System | AS Number | Description |
|---|---:|---|
| Enterprise | 65001 | Enterprise internal network |
| Vodacom | 65002 | ISP network |
| TTCL | 65003 | ISP network |

The network uses OSPF for internal routing and BGP for exchanging routes between autonomous systems.

## 3. Internal Routing Design

OSPF Area 0 is used within each AS to provide internal connectivity between routers.

- Enterprise AS65001: R1, R2, R3 and R10.
- Vodacom AS65002: R4, R5 and R6.
- TTCL AS65003: R7, R8 and R9.

OSPF allows routers within each autonomous system to learn internal network routes.

## 4. BGP Design

### 4.1 External BGP (eBGP)

eBGP is configured between the three autonomous systems.

The following router connections are used:

| Local Router | Local AS | Neighbor Router | Neighbor AS |
|---|---:|---|---:|
| R1 | 65001 | R4 | 65002 |
| R3 | 65001 | R7 | 65003 |
| R6 | 65002 | R9 | 65003 |

These connections allow the autonomous systems to exchange BGP routes.

### 4.2 Internal BGP (iBGP)

A full-mesh iBGP arrangement is configured among the enterprise routers:

- R1
- R2
- R3
- R10

The iBGP sessions allow enterprise routers to exchange BGP routing information within AS65001.

## 5. BGP Routing Policies

The project uses BGP policies to control route advertisement and route selection.

The implemented policy mechanisms include:

- Prefix lists for filtering network prefixes.
- AS-PATH access lists for matching routes based on their AS path.
- Route maps for applying routing policies.
- LOCAL_PREF for influencing route selection within an autonomous system.
- AS-PATH prepending for influencing the preferred incoming path from external networks.

## 6. Design Objectives

The network design aims to demonstrate:

1. Internal routing using OSPF.
2. External route exchange using eBGP.
3. Internal BGP communication using iBGP.
4. BGP route filtering.
5. Route selection using LOCAL_PREF.
6. AS-PATH manipulation using route maps and AS-PATH prepending.

## 7. Topology Diagram

The network topology diagram is available in:

`topology/bgp-internet-routing-topology.png`
