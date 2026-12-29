# BGP Internet Routing Lab

## 1. Project Overview

This project demonstrates the design, implementation, and verification of an enterprise-to-ISP network using Border Gateway Protocol (BGP).

The lab simulates an enterprise network connected to two Internet Service Providers (ISPs), Vodacom and TTCL. It demonstrates communication between multiple Autonomous Systems (AS), internal routing, external BGP peering, and BGP route selection.

The network was designed and implemented using Cisco IOSv routers and VPCS hosts in GNS3.

## 2. Project Objectives

- Design a multi-AS enterprise-to-ISP network topology.
- Configure eBGP peering between different Autonomous Systems.
- Implement iBGP full-mesh peering within the enterprise network.
- Use OSPF for internal routing within each Autonomous System.
- Exchange enterprise and ISP network prefixes using BGP.
- Understand BGP path attributes and route selection.
- Investigate LOCAL_PREF and AS-PATH manipulation.
- Study prefix filtering, AS-PATH filtering, and route-map policies.
- Verify BGP operation and troubleshoot routing issues.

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

All three eBGP neighbor relationships reached the Established state during verification. However, the R6–R9 session currently exchanges zero prefixes.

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

## 5. BGP Implementation Scope

### 5.1 eBGP

Configured external BGP peerings between:

- Enterprise AS65001 and Vodacom AS65002.
- Enterprise AS65001 and TTCL AS65003.
- Vodacom AS65002 and TTCL AS65003.

The R6–R9 peering is Established but currently has no prefix exchange.

### 5.2 iBGP

Implemented full-mesh iBGP peering between enterprise routers R1, R2, R3, and R10 within AS65001.

### 5.3 OSPF Internal Routing

Configured OSPF to provide internal routing within the three Autonomous Systems.

R5 and R8 provide OSPF transit functionality without participating in BGP.

### 5.4 LOCAL_PREF

An initial LOCAL_PREF test was performed within Enterprise AS65001.

The Vodacom path was assigned LOCAL_PREF 200, while the TTCL path retained LOCAL_PREF 100. The higher LOCAL_PREF path was preferred during the observed tests.

Further revalidation is planned during the advanced policy stage.

### 5.5 AS-PATH Prepending

AS-PATH prepending was investigated as a method of influencing inbound route selection.

The expected prepended AS_PATH has not yet been confirmed by the current evidence. Further investigation and verification remain pending.

### 5.6 Advanced Routing Policies

The following activities remain part of the advanced policy stage:

- Prefix-list filtering.
- AS-PATH filtering.
- Route-map policy implementation and verification.
- Further LOCAL_PREF testing.
- AS-PATH prepending verification.
- Additional route advertisement and filtering tests.

## 6. Verification and Testing

The following Cisco IOS commands were used to inspect routing information and verify BGP operation:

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

The baseline verification covered:

- BGP neighbor establishment.
- BGP route reception and propagation.
- BGP table inspection.
- Routing table verification.
- Initial LOCAL_PREF route selection.
- OSPF neighbor relationships.
- Investigation of the R6–R9 zero-prefix condition.
- Investigation of AS-PATH prepending.

Detailed test results and raw command outputs are maintained in the `documentation/` and `evidence/` directories.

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
├── evidence/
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

## 8. Learning Outcomes

This project provides practical experience in:

- Designing multi-AS enterprise and ISP network architectures.
- Configuring and verifying eBGP and iBGP.
- Understanding BGP path attributes and route selection.
- Implementing internal routing using OSPF.
- Investigating BGP route propagation and advertisement behavior.
- Applying and troubleshooting BGP routing policies.
- Analyzing routing tables and BGP command outputs.
- Documenting network configurations, tests, and implementation results.

## 9. Future Enhancements

- Complete prefix-list filtering implementation and verification.
- Complete AS-PATH filtering implementation and verification.
- Revalidate LOCAL_PREF policy behavior.
- Investigate and verify AS-PATH prepending.
- Investigate route advertisement on the R6–R9 peering.
- Perform final end-to-end connectivity tests.
- Expand BGP routing security and troubleshooting scenarios.
- Explore Multi-Exit Discriminator (MED) using an additional connection.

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

**Focus:** Enterprise and ISP Routing, eBGP, iBGP, OSPF, and BGP Policy Investigation
