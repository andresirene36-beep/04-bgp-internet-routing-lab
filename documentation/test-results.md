# BGP Lab – Test Results

## 1. Introduction

This document records selected verification tests performed in the BGP Internet Routing Lab.

The tests cover BGP neighbor relationships, route advertisements, LOCAL_PREF, AS-PATH manipulation and routing information.

## 2. BGP Neighbor Verification

The following commands were used to inspect BGP neighbor relationships:

```text
show ip bgp summary
show ip bgp neighbors
```

These commands were used to examine BGP session status and neighbor information.

## 3. BGP Route Verification

The following command was used to inspect routes in the BGP table:

```text
show ip bgp
```

The BGP table was examined to identify learned prefixes, AS_PATH attributes, LOCAL_PREF values and selected paths.

## 4. LOCAL_PREF Test

An initial LOCAL_PREF test was performed to influence route preference within the enterprise AS65001.

The Vodacom path was assigned LOCAL_PREF 200, while the TTCL path retained LOCAL_PREF 100.

The observed results demonstrated that the route with the higher LOCAL_PREF was preferred.

These results will be revalidated during the final advanced policy stage.

## 5. AS-PATH Prepending Test

The enterprise prefix `192.168.10.0/24` was advertised toward both ISPs.

AS-PATH prepending was applied to the advertisement toward TTCL.

The observed AS_PATH values were:

| ISP | Observed AS_PATH |
|---|---|
| Vodacom (AS65002) | 65001 |
| TTCL (AS65003) | 65001 65001 65001 |

This demonstrates how additional AS65001 entries can be added to an advertised route's AS_PATH.

## 6. Advertised Routes Verification

The following command was used to inspect routes advertised to a BGP neighbor:

```text
show ip bgp neighbors <neighbor-ip> advertised-routes
```

This helped inspect the prefixes advertised by the router to its BGP neighbor.

## 7. iBGP Route Advertisement Investigation

During testing, a route learned by R3 through an iBGP peer was not advertised by R3 to another iBGP peer.

This behavior is consistent with the standard iBGP split-horizon rule, which prevents a route learned from one iBGP neighbor from being advertised to another iBGP neighbor.

This observation helped explain the route advertisement behavior within the enterprise AS.

## 8. Test Limitations and Further Investigation

The tests documented here represent selected results from the lab implementation.

Further verification is required for the complete advanced routing policy implementation, including prefix filtering, AS-PATH filtering, route-map behavior and final evidence collection.

## 9. Conclusion

The lab demonstrates internal routing using OSPF, external route exchange using eBGP and internal BGP communication using iBGP.

Initial LOCAL_PREF and AS-PATH prepending tests also demonstrate how BGP attributes influence route selection.

The remaining advanced policy tests and evidence collection are reserved for the final project stage.
