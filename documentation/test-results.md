# BGP Lab – Test Results

## 1. Introduction

This document records the verification tests performed in the BGP Internet Routing Lab.

The tests cover:

- BGP neighbor establishment.
- BGP route exchange and prefix advertisements.
- BGP table verification.
- Routing table verification.
- LOCAL_PREF route selection.
- AS-PATH manipulation and filtering.
- OSPF operation within the participating Autonomous Systems.

The lab uses three Autonomous Systems:

- Enterprise – AS65001
- Vodacom – AS65002
- TTCL – AS65003

## 2. BGP Neighbor Verification

The following command was used to verify BGP neighbor relationships:

    show ip bgp summary

The verification confirmed the following BGP sessions:

| Router | Neighbor | Session Type | Status |
|---|---|---|---|
| R1 | R4 | eBGP | Established |
| R1 | R2 | iBGP | Established |
| R1 | R3 | iBGP | Established |
| R1 | R10 | iBGP | Established |
| R2 | R1 | iBGP | Established |
| R2 | R3 | iBGP | Established |
| R2 | R10 | iBGP | Established |
| R3 | R7 | eBGP | Established |
| R3 | R1 | iBGP | Established |
| R3 | R2 | iBGP | Established |
| R3 | R10 | iBGP | Established |
| R4 | R1 | eBGP | Established |
| R6 | R9 | eBGP | Established |
| R7 | R3 | eBGP | Established |
| R9 | R6 | eBGP | Established |
| R10 | R1 | iBGP | Established |
| R10 | R2 | iBGP | Established |
| R10 | R3 | iBGP | Established |

The Enterprise iBGP full-mesh relationships were successfully established.

The Enterprise-to-Vodacom and Enterprise-to-TTCL eBGP sessions were also established.

## 3. BGP Route Verification

The following command was used to inspect the BGP routing information:

    show ip bgp

The verification confirmed that:

- R1 learned the TTCL LAN prefix and the test prefix.
- R2 learned the TTCL LAN prefix and the test prefix through iBGP.
- R3 received routes from its Enterprise iBGP peers and the TTCL eBGP peer.
- R4 received Enterprise and TTCL prefixes from R1.
- R7 received Enterprise prefixes from R3.
- R10 received Enterprise and TTCL routing information through iBGP.

### 3.1 Multiple Path Verification

The test prefix `203.0.113.0/24` was used to demonstrate multiple BGP paths.

At R3, two paths were observed:

| Path | Next Hop | AS_PATH | LOCAL_PREF |
|---|---|---|---|
| Vodacom | 192.168.10.1 | 65002 | 200 |
| TTCL | 10.0.0.46 | 65003 | 100 |

The Vodacom path was selected as the best path because it had the higher LOCAL_PREF value.

At R7, the local TTCL path was selected as the best path for the same test prefix. An alternative path through R3 was also present.

## 4. Routing Table Verification

The following command was used to inspect BGP routes installed in the main IP routing table:

    show ip route bgp

The verification confirmed the following routes:

| Router | BGP Prefixes Observed in Routing Table |
|---|---|
| R1 | 172.17.10.0/24, 203.0.113.0/24 |
| R2 | 172.17.10.0/24, 203.0.113.0/24 |
| R3 | 172.17.10.0/24, 203.0.113.0/24 |
| R4 | 172.17.10.0/24, 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24 |
| R7 | 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24 |
| R10 | 172.17.10.0/24, 203.0.113.0/24 |

The Enterprise routers showed iBGP-learned routes with an administrative distance of 200, while eBGP-learned routes appeared with an administrative distance of 20.

## 5. Vodacom–TTCL eBGP Peering

The eBGP session between R6 (AS65002) and R9 (AS65003) was verified.

The session status was Established. However, the session showed zero prefixes received.

Further investigation confirmed:

- R6 had no entries in its BGP table.
- R9 had no entries in its BGP table.
- R9 advertised zero prefixes to R6.
- R9 had OSPF-learned internal TTCL routes.
- R9's BGP configuration contained the neighbor statement but no network advertisement statements.

Therefore, the eBGP session was operational at the neighbor level, but no BGP route exchange occurred over this connection.

No additional route redistribution or prefix advertisement was configured for this peering.

## 6. OSPF Transit Router Verification

R5 and R8 were designed as internal OSPF transit routers. They do not run BGP.

The following commands were used:

    show ip bgp summary
    show ip ospf neighbor

### R5

BGP was not active on R5, as expected.

OSPF neighbor verification showed FULL adjacencies with:

- R4 – Router ID 4.4.4.4
- R6 – Router ID 6.6.6.6

### R8

BGP was not active on R8, as expected.

OSPF neighbor verification showed FULL adjacencies with:

- R7 – Router ID 7.7.7.7
- R9 – Router ID 9.9.9.9

These results confirmed the OSPF transit relationships within Vodacom and TTCL.

## 7. LOCAL_PREF Test

An initial LOCAL_PREF test was performed to influence route preference within Enterprise AS65001.

The Vodacom path was assigned LOCAL_PREF 200, while the TTCL path retained LOCAL_PREF 100.

The observed results demonstrated that the route with the higher LOCAL_PREF was preferred.

The Vodacom path was selected as the best path at R1 and was propagated through the Enterprise iBGP network.

These results will be revalidated during the final advanced policy stage.

## 8. AS-PATH Prepending Test

AS-PATH prepending was included in the initial BGP policy testing to influence external route selection.

The Enterprise prefix `192.168.10.0/24` was inspected on R7 using:

    show ip bgp 192.168.10.0

The verification showed the following AS_PATH:

    65001

The expected prepended AS_PATH:

    65001 65001 65001

was not observed during this verification.

Therefore, AS-PATH prepending is not considered fully verified in the current evidence set.

Further investigation and revalidation are required during the final advanced policy stage.

## 9. Advertised Routes Verification

The following command was used to inspect routes advertised to a BGP neighbor:

    show ip bgp neighbors <neighbor-ip> advertised-routes

This command was used to verify outbound prefix advertisements.

During the R6–R9 investigation, R9 reported zero advertised prefixes toward R6.

## 10. iBGP Route Advertisement Investigation

During testing, a route learned by R3 through an iBGP peer was not advertised by R3 to another iBGP peer.

This behavior is consistent with the standard iBGP split-horizon rule, which prevents a route learned from one iBGP neighbor from being advertised to another iBGP neighbor.

This observation helped explain the route advertisement behavior within the Enterprise AS.

## 11. Prefix-list Filtering Verification

Inbound prefix-list filtering was implemented on R1 for routes received from Vodacom AS65002.

The following prefix-list was configured:

    ip prefix-list VODA-IN seq 15 deny 172.16.10.0/24
    ip prefix-list VODA-IN seq 20 permit 0.0.0.0/0 le 32

The prefix-list was attached to the `PREFER-VODA` route-map:

    route-map PREFER-VODA permit 10
     match ip address prefix-list VODA-IN
     set local-preference 200

The route-map was applied inbound on the R1–R4 eBGP session.

Verification results:

| Test | Expected Result | Observed Result |
|---|---|---|
| R4 advertised routes | 2 prefixes | 2 prefixes |
| R1 received routes | 1 permitted prefix | 1 prefix |
| 172.16.10.0/24 | Denied | Not received |
| 203.0.113.0/24 | Permitted | Received |
| LOCAL_PREF | 200 | 200 |

A soft inbound BGP refresh was performed after applying the policy.

The results confirmed that R1 accepted `203.0.113.0/24` with LOCAL_PREF 200 and did not receive `172.16.10.0/24`.

Evidence is stored in:

    evidence/prefix-list-filtering.txt

Result: Inbound prefix-list filtering successfully verified.

## 12. AS-PATH Filtering Verification

AS-PATH filtering was implemented on R1 to reject routes containing TTCL AS65003 in their AS_PATH when received from the Enterprise iBGP neighbor R3.

The existing AS-PATH access-list was:

    ip as-path access-list 10 permit _65003_

The `BLOCK-TTCL` route-map was configured with two sequences:

    route-map BLOCK-TTCL deny 10
     match as-path 10
    route-map BLOCK-TTCL permit 20

The route-map was applied inbound to the R1–R3 iBGP neighbor:

    neighbor 192.168.30.1 route-map BLOCK-TTCL in

After applying the policy, a soft inbound BGP refresh was performed.

Before filtering, R1 received the following two prefixes from R3:

| Prefix | AS_PATH | Initial Result |
|---|---|---|
| 172.17.10.0/24 | 65003 | Received |
| 192.168.30.0 | Empty | Received |

After filtering, the received-routes verification showed only:

| Prefix | AS_PATH | Result |
|---|---|---|
| 192.168.30.0 | Empty | Permitted |
| 172.17.10.0/24 | 65003 | Denied |

The subsequent BGP table verification confirmed that:

- `172.17.10.0/24` was no longer present in R1's BGP table.
- `203.0.113.0/24` from Vodacom remained present with LOCAL_PREF 200.
- The local Enterprise prefix and other displayed Enterprise routes remained present.

The BGP session with R3 remained operational.

Evidence is stored in:

    evidence/as-path-filtering.txt

Result: Inbound AS-PATH filtering successfully verified on R1.

## 13. LOCAL_PREF Verification

LOCAL_PREF route selection was revalidated using the `203.0.113.0/24` prefix on R3.

R1 applied the `PREFER-VODA` inbound route-map to the Vodacom eBGP neighbor. The route-map assigns LOCAL_PREF 200 to permitted Vodacom routes.

R3 received the Vodacom route from R1 through iBGP with LOCAL_PREF 200. R3 also had an alternative path for the same prefix from TTCL AS65003 with the default LOCAL_PREF of 100.

The detailed BGP path verification on R3 showed:

| Attribute | Vodacom AS65002 | TTCL AS65003 |
|---|---|---|
| Prefix | 203.0.113.0/24 | 203.0.113.0/24 |
| Next Hop | 192.168.10.1 | 10.0.0.46 |
| LOCAL_PREF | 200 | 100 |
| Path status | Valid, internal, best | Valid, external |
| Selection | Best path | Not selected |

The results confirmed that R3 preferred the Vodacom path with LOCAL_PREF 200 over the TTCL path with LOCAL_PREF 100.

The R1–R3 iBGP session remained established, and R3 received the Vodacom route with its LOCAL_PREF value preserved.

Evidence is stored in:

    evidence/local-pref-verification.txt

Result: LOCAL_PREF route selection successfully verified on R3.

Note: The comparison was verified on R3. R1 did not have the TTCL path for this prefix in its BGP table, so this test does not claim that R1 compared both paths.

## 14. Test Limitations and Further Investigation

The following tasks remain for the next advanced policy stage:

- Investigate and revalidate AS-PATH prepending.
- Perform final end-to-end connectivity tests.
- Capture final evidence for the remaining advanced policy tests.

The R6–R9 eBGP session currently exchanges no prefixes. This is documented as an observed design state rather than a successful route-exchange test.

## 15. Conclusion

The lab demonstrates:

- Internal routing using OSPF.
- External routing using eBGP.
- Internal BGP communication using iBGP.
- BGP route propagation across the Enterprise network.
- Multiple-path selection using BGP attributes.
- Verified LOCAL_PREF route selection on R3.
- Verified inbound prefix-list filtering using route-maps.
- Verified inbound AS-PATH filtering using AS-PATH access-lists and route-maps.
- AS-PATH prepending investigation.
- OSPF transit operation within the service-provider networks.

Baseline BGP neighbor and routing verification has been completed for the routers running BGP.

Additional advanced routing policies and final end-to-end verification remain part of the ongoing project.
