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

The LOCAL_PREF policy was configured on R1 for routes received from Vodacom.

Final verification on R3 showed two paths for `203.0.113.0/24`:
- Vodacom path with LOCAL_PREF 200, selected as the best path.
- TTCL path with the default LOCAL_PREF 100, not selected.

The comparison was verified on R3. R1 did not have the TTCL path for this prefix in its BGP table, so this test does not claim that R1 compared both paths. See Section 13 for the detailed verification.

## 8. AS-PATH Prepending

AS-PATH prepending was excluded from the final project scope.

No claim of successful AS-PATH prepending implementation or verification is made in this project.

The advanced BGP policy work focused on prefix-list filtering, AS-PATH filtering, and LOCAL_PREF route selection.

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

## 14. Final Policy State and Test Limitations

The advanced BGP policies were tested and their results documented. The final operational configuration was then adjusted to support end-to-end connectivity.

### 14.1 Prefix-list Policy Adjustment

During the initial prefix-list filtering test, R1 used the following rule:

    ip prefix-list VODA-IN seq 15 deny 172.16.10.0/24

This successfully demonstrated inbound prefix-list filtering by preventing R1 from receiving the Vodacom LAN prefix.

During final connectivity testing, PC1 could not reach PC5 because R1 had no route to `172.16.10.0/24`.

The deny entry was therefore replaced with:

    ip prefix-list VODA-IN seq 15 permit 172.16.10.0/24

The general permit entry remained:

    ip prefix-list VODA-IN seq 20 permit 0.0.0.0/0 le 32

After a soft inbound BGP refresh, R1 learned the Vodacom LAN route and PC1 successfully reached PC5.

The original filtering test remains documented as a verified policy demonstration. The final prefix-list configuration permits the Vodacom LAN to support end-to-end connectivity.

### 14.2 AS-PATH Policy Adjustment

The `BLOCK-TTCL` route-map was successfully tested on R1 against routes received from R3.

It denied the TTCL LAN prefix `172.17.10.0/24`, as expected from the AS-PATH access-list matching AS65003.

During final connectivity testing, this filtering prevented PC1 from reaching PC6. The inbound route-map was therefore detached from the R1–R3 iBGP neighbor using:

    router bgp 65001
    no neighbor 192.168.30.1 route-map BLOCK-TTCL in

A soft inbound refresh was then performed:

    clear ip bgp 192.168.30.1 soft in

R1 subsequently installed `172.17.10.0/24` in its routing table as an iBGP-learned route from `192.168.30.1`.

The AS-PATH filtering test remains a verified historical test. The `BLOCK-TTCL` route-map is not applied inbound to this neighbor in the final operational configuration.

### 14.3 Other Design Limitation

The R6–R9 eBGP session is Established but exchanges zero prefixes. This remains a documented design limitation and was not changed during final connectivity testing.

AS-PATH prepending was excluded from the final project scope.

## 15. Final End-to-End Connectivity Verification

End-to-end connectivity was tested using six VPCS hosts across the three Autonomous Systems.

### 15.1 Test Host Addressing

| PC | Autonomous System | IP Address | Default Gateway |
|---|---|---|---|
| PC1 | Enterprise AS65001 | 192.168.10.2/24 | 192.168.10.1 |
| PC2 | Enterprise AS65001 | 192.168.20.2/24 | 192.168.20.1 |
| PC3 | Enterprise AS65001 | 192.168.30.2/24 | 192.168.30.1 |
| PC4 | Enterprise AS65001 | 192.168.40.2/24 | 192.168.40.1 |
| PC5 | Vodacom AS65002 | 172.16.10.2/24 | 172.16.10.1 |
| PC6 | TTCL AS65003 | 172.17.10.2/24 | 172.17.10.1 |

### 15.2 Connectivity Test Results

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

### 15.3 Overall Results

- Total connectivity tests: 11
- Successful tests: 11
- Failed tests: 0
- ICMP requests sent: 55
- ICMP replies received: 55
- Packet loss: 0%

The results verified:
- Connectivity between Enterprise LANs.
- Connectivity between Enterprise and Vodacom.
- Connectivity between Enterprise and TTCL.
- Connectivity between Vodacom and TTCL.
- Bidirectional connectivity between the tested Vodacom and TTCL LAN endpoints.

### 15.4 Final Result

All 11 end-to-end connectivity tests passed after the final inbound policy adjustments.

These tests demonstrate successful LAN-to-LAN communication across the tested BGP-routed Autonomous Systems.

## 16. Conclusion

The BGP Internet Routing Lab demonstrates:

- OSPF internal routing within the participating Autonomous Systems.
- eBGP peering between Enterprise, Vodacom, and TTCL.
- iBGP full-mesh communication within Enterprise AS65001.
- BGP route propagation and routing table installation.
- Multiple-path selection using LOCAL_PREF.
- Verified inbound prefix-list filtering.
- Verified inbound AS-PATH filtering.
- OSPF transit operation within the service-provider networks.
- End-to-end IPv4 connectivity between Enterprise, Vodacom, and TTCL LANs.

The final end-to-end connectivity tests completed successfully with 11 tests passing. Each test received 5 out of 5 ICMP replies, resulting in 55 successful replies and 0% packet loss.

The final operational policies were adjusted after the filtering demonstrations to permit the required LAN routes and support end-to-end reachability.

The R6–R9 eBGP zero-prefix condition remains documented as a limitation. AS-PATH prepending was outside the final project scope.
