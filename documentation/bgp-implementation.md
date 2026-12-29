# BGP Implementation

## 1. Introduction

This document describes the implementation of Border Gateway Protocol (BGP) in the BGP Internet Routing Lab.

The implementation uses three Autonomous Systems:

- AS65001 – Enterprise
- AS65002 – Vodacom
- AS65003 – TTCL

OSPF is used for internal routing, while BGP is used for inter-AS routing.

## 2. Internal Routing – OSPF

OSPF Process 10, Area 0, provides internal connectivity within each Autonomous System.

The participating routers are:

- Enterprise: R1, R2, R3 and R10.
- Vodacom: R4, R5 and R6.
- TTCL: R7, R8 and R9.

OSPF provides internal IP reachability between routers and supports connectivity to BGP peers.

R5 and R8 operate as OSPF transit routers and do not participate in BGP.

## 3. External BGP – eBGP

eBGP sessions establish routing communication between different Autonomous Systems.

The configured eBGP neighbor relationships are:

| Local Router | Local AS | Neighbor IP | Remote AS |
|---|---:|---|---:|
| R1 | 65001 | 10.0.0.42 | 65002 |
| R3 | 65001 | 10.0.0.46 | 65003 |
| R6 | 65002 | 10.0.0.50 | 65003 |

All three eBGP neighbor relationships reached the Established state during verification.

However, the R6–R9 session currently exchanges zero prefixes. The session is established at the neighbor level, but no BGP route exchange occurs over this connection.

The Enterprise-to-Vodacom and Enterprise-to-TTCL peerings successfully exchanged routing information during the baseline tests.

## 4. Internal BGP – iBGP

A full-mesh iBGP design is configured among the enterprise routers:

- R1
- R2
- R3
- R10

The routers use their enterprise LAN interface addresses as iBGP neighbor addresses.

The update-source configuration uses the corresponding LAN interfaces.

This allows BGP routes learned by one enterprise router to be shared with the other enterprise routers, subject to standard BGP advertisement rules.

## 5. BGP Routing Policy Scope

The project covers routing policy mechanisms used to control route advertisement and influence BGP path selection.

The advanced policy mechanisms include:

- Prefix-lists for matching and filtering network prefixes.
- AS-PATH access-lists for matching routes based on their AS_PATH attribute.
- Route-maps for applying routing policies to BGP neighbors.
- LOCAL_PREF for influencing outbound path selection within an autonomous system.
- AS-PATH prepending for influencing route selection in external autonomous systems.

The complete advanced policy implementation, verification and evidence collection remain part of the final project stage.

## 6. Preliminary BGP Path Selection Tests

Initial lab tests have been performed to explore BGP path selection and route manipulation.

### 6.1 LOCAL_PREF

LOCAL_PREF influences outbound path selection within an autonomous system.

A higher LOCAL_PREF value makes a route more preferred among eligible BGP paths.

An initial test assigned LOCAL_PREF 200 to the Vodacom path, while the TTCL path retained LOCAL_PREF 100.

The observed results showed that the Vodacom path was selected as the preferred path during the initial test.

Further revalidation is planned during the advanced policy stage.

### 6.2 AS-PATH Prepending

AS-PATH prepending is used to influence how external networks evaluate advertised routes by adding additional occurrences of an AS number to the AS_PATH attribute.

The Enterprise prefix `192.168.10.0/24` was inspected on R7 using:

```text
show ip bgp 192.168.10.0
```

The observed AS_PATH was:

```text
65001
```

The expected prepended AS_PATH:

```text
65001 65001 65001
```

was not observed during this verification.

Therefore, AS-PATH prepending is not considered fully verified in the current evidence set.

Further investigation and revalidation are required during the advanced policy stage.

## 7. Configuration Security

Sensitive configuration information, such as BGP authentication keys where applicable, should not be exposed in public configuration files.

Public configuration examples use placeholders instead of actual secrets.

## 8. Verification

BGP operation was inspected using commands such as:

```text
show ip bgp summary
show ip bgp
show ip bgp neighbors
show ip route bgp
show ip bgp neighbors <neighbor-ip> advertised-routes
```

OSPF operation was inspected using:

```text
show ip ospf neighbor
```

These commands help verify BGP neighbor relationships, learned routes, advertised routes, OSPF adjacencies and routing-table installation.

Detailed verification results are recorded in `test-results.md`, while selected raw command outputs are stored in the `evidence/` directory.
