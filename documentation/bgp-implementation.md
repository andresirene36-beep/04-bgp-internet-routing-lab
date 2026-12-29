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

## 3. External BGP – eBGP

eBGP sessions establish routing communication between different Autonomous Systems.

The configured eBGP neighbor relationships are:

| Local Router | Local AS | Neighbor IP | Remote AS |
|---|---:|---|---:|
| R1 | 65001 | 10.0.0.42 | 65002 |
| R3 | 65001 | 10.0.0.46 | 65003 |
| R6 | 65002 | 10.0.0.50 | 65003 |

These sessions allow the Enterprise, Vodacom and TTCL networks to exchange BGP routes.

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

The planned policy mechanisms include:

- Prefix-lists for matching and filtering network prefixes.
- AS-PATH access lists for matching routes based on their AS_PATH attribute.
- Route-maps for applying routing policies to BGP neighbors.
- LOCAL_PREF for influencing outbound path selection within an autonomous system.
- AS-PATH prepending for influencing route selection in external autonomous systems.

The complete advanced policy implementation, verification and evidence collection are reserved for the final project stage.

## 6. Preliminary BGP Path Selection Tests

Initial lab tests have been performed to explore BGP path selection and route manipulation. These tests will be reviewed and documented with final evidence during the advanced policy stage.

### 6.1 LOCAL_PREF

LOCAL_PREF influences outbound path selection within an autonomous system.

A higher LOCAL_PREF value makes a route more preferred among eligible BGP paths.

An initial test using LOCAL_PREF demonstrated how an enterprise router can prefer a route learned through a selected ISP.

### 6.2 AS-PATH Prepending

AS-PATH prepending influences how external networks evaluate advertised routes.

An initial test applied AS-PATH prepending to the enterprise route advertisement toward TTCL.

The observed AS_PATH values were:

- Vodacom: `65001`
- TTCL: `65001 65001 65001`

This demonstrated how additional occurrences of an AS number can make an advertised route appear less attractive to an external AS.

These results will be revalidated during the final policy implementation and evidence collection stage.

## 7. Configuration Security

Sensitive configuration information, such as BGP authentication keys where applicable, should not be exposed in public configuration files.

Public configuration examples use placeholders instead of actual secrets.

## 8. Verification

BGP operation can be inspected using commands such as:

```text
show ip bgp summary
show ip bgp
show ip bgp neighbors
show ip route bgp
show ip bgp neighbors <neighbor-ip> advertised-routes
```

These commands help verify BGP neighbor relationships, learned routes, advertised routes and routing-table installation.
