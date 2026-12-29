# BGP Implementation

## 1. Introduction

This document describes the implementation of Border Gateway Protocol (BGP) in the BGP Internet Routing Lab.

The implementation uses three Autonomous Systems:

- AS65001 – Enterprise
- AS65002 – Vodacom
- AS65003 – TTCL

OSPF is used for internal routing, while BGP is used for inter-AS routing.

## 2. Internal Routing – OSPF

OSPF Area 0 provides internal connectivity within each Autonomous System.

The participating routers are:

- Enterprise: R1, R2, R3 and R10.
- Vodacom: R4, R5 and R6.
- TTCL: R7, R8 and R9.

This provides internal route reachability required for the network design.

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

This allows BGP routes learned by one enterprise router to be shared with the other enterprise routers.

## 5. BGP Route Filtering

Prefix lists and AS-PATH access lists are used to control routing information.

Prefix lists match specific network prefixes, while AS-PATH access lists identify routes based on the autonomous systems contained in their AS_PATH attribute.

Route maps apply the required filtering and routing policies.

## 6. BGP Path Selection and Manipulation

### 6.1 LOCAL_PREF

LOCAL_PREF is used to influence outbound path selection within an autonomous system.

A higher LOCAL_PREF value makes a route more preferred among eligible BGP paths.

### 6.2 AS-PATH Prepending

AS-PATH prepending is used to influence how external networks select routes.

In this lab, the enterprise route advertisement toward TTCL is configured with additional occurrences of AS65001 in the AS_PATH.

The observed AS_PATH values were:

- Vodacom: `65001`
- TTCL: `65001 65001 65001`

This demonstrates how AS-PATH prepending can make a route appear less attractive to an external AS.

## 7. Configuration Security

Sensitive configuration information, such as BGP authentication keys where applicable, should not be exposed in public configuration files.

Public configuration examples should use placeholders instead of actual secrets.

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
