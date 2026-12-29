# BGP Internet Routing Lab

## Project Overview

This project demonstrates the design, implementation, and verification of an enterprise-to-ISP network using Border Gateway Protocol (BGP).

The lab simulates an enterprise network connected to two Internet Service Providers (ISPs), demonstrating how BGP enables communication between different Autonomous Systems (AS), exchanges routing information, and applies routing policies.

The network was implemented using Cisco IOSv routers and VPCS hosts in GNS3.

## Project Objectives

- Implement eBGP peering between different Autonomous Systems.
- Configure iBGP full-mesh peering within the enterprise network.
- Use OSPF for internal routing within each Autonomous System.
- Exchange enterprise and ISP network prefixes using BGP.
- Implement BGP route filtering using prefix-lists and AS-PATH access-lists.
- Apply LOCAL_PREF to influence outbound traffic path selection.
- Implement AS-PATH Prepending to influence inbound traffic path selection.
- Verify BGP operation and troubleshoot routing issues.

## Network Architecture

The lab consists of three Autonomous Systems:

| Autonomous System | Network Role | Routers |
|---|---|---|
| AS65001 | Enterprise Network | R1, R2, R3, R10 |
| AS65002 | Vodacom ISP | R4, R5, R6 |
| AS65003 | TTCL ISP | R7, R8, R9 |

### Inter-AS Connections

- Enterprise R1 connects to Vodacom R4.
- Enterprise R3 connects to TTCL R7.
- Vodacom R6 connects to TTCL R9.

Each Autonomous System uses OSPF Area 0 for internal routing, while BGP handles routing information exchange between Autonomous Systems.

## Technologies and Protocols

- Cisco IOSv
- GNS3
- Border Gateway Protocol (BGP)
- External BGP (eBGP)
- Internal BGP (iBGP)
- Open Shortest Path First (OSPF)
- IPv4 addressing and subnetting
- BGP route filtering
- Route-maps and prefix-lists
- LOCAL_PREF
- AS-PATH Prepending

## BGP Implementation

### 1. eBGP Configuration

Established BGP peering between:

- AS65001 and AS65002
- AS65001 and AS65003
- AS65002 and AS65003

### 2. iBGP Configuration

Configured full-mesh iBGP peering between enterprise routers R1, R2, R3, and R10 within AS65001.

### 3. Prefix-list Filtering

Implemented inbound prefix filtering to control which network prefixes are accepted from a BGP neighbor.

### 4. AS-PATH Filtering

Used AS-PATH access-lists and route-maps to filter routes based on the Autonomous System numbers contained in their AS_PATH attribute.

### 5. LOCAL_PREF

Configured LOCAL_PREF to influence the enterprise network's outbound path selection.

A higher LOCAL_PREF value was used to make the Vodacom path more preferred for the test prefix.

### 6. AS-PATH Prepending

Configured AS-PATH Prepending on the enterprise-to-TTCL advertisements.

The test demonstrated:

- Vodacom received AS_PATH: `65001`
- TTCL received AS_PATH: `65001 65001 65001`

This demonstrated how AS-PATH Prepending can influence external networks' inbound path selection decisions.

## Verification and Testing

The following commands were used to verify BGP operation and routing information:

```bash
show ip bgp summary
show ip bgp
show ip route
show ip route bgp
show ip bgp neighbors
show ip bgp neighbors <neighbor-ip> advertised-routes
show ip bgp <prefix>
```

Connectivity was also tested between enterprise and ISP LAN networks using ICMP ping.

## Project Structure

```text
04-bgp-internet-routing-lab/
├── topology/
├── configurations/
├── documentation/
├── evidence/
└── README.md
```

## Future Enhancements

- Implement and test MED using an additional connection between the enterprise and an ISP.
- Expand BGP policy testing across the ISP networks.
- Add further routing security and troubleshooting scenarios.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding communication between Autonomous Systems.
- Configuring and verifying eBGP and iBGP.
- Understanding BGP path attributes and route selection.
- Applying routing policies using prefix-lists, AS-PATH access-lists, and route-maps.
- Influencing traffic flow using LOCAL_PREF and AS-PATH Prepending.
- Troubleshooting BGP routing and route propagation.

## Lab Environment

- Network Simulator: GNS3
- Router Platform: Cisco IOSv
- End Devices: VPCS
- Routing Protocols: OSPF and BGP

